# Serialization

The abstract syntax of ReduceExpressions makes it easy to reason about them as polyhedral constructs, but becomes an issue when it comes time to generate code for an Alpha program. Because the program syntax does not specify in what order reductions are performed, the code generator must make a naive guess--and as a result, the generated code performs suboptimally, in general.

More specifically, the code generator takes the schedule of whatever variable contains the reduction, and attempts to perform an entire reduction when the corresponding point in the variable is scheduled to be computed. Because reductions do not generally take constant time to compute, this often slows the program down by a linear factor or greater (assuming perfect parallelism).

Observe the following program, in which each point Y[i] is a convolution of the previous i-1 points in Y, using a given array of weights as input:

```
affine recursive_convolution [N] -> { : N>0}
	inputs
		W : {[i] : 0<=i<N}
	outputs
		Y : {[i] : 0<=i<N}
	let
		Y[i] = case {
			{:i>1} : reduce(min, (i,j->i), {: 0<j<=i} : Y[i-j] * W[j]);
			{:i<=1} : W[i];
		};
.
```

Any sane scheduling algorithm will decide on the same schedule for this program: Y[i] -> [i]. This schedule appears linear, but because a total of i values need to be accumulated at each timestep, the generated code will in actuality take quadratic time to execute.

If one wants a reduction to be scheduled more efficiently, it must be **serialized**. Serialization is the process of transforming an explicit reduction expression into a variable with a self-dependence. In general, this dependence ought to be from points with a higher timestamp onto points with a lower timestamp. For example, we could serialize `recursive_convolution` to obtain the following:

```
affine recursive_convolution_serial [N] -> { : N>0}
	inputs
		W : {[i] : 0<=i<N}
	outputs
		Y : {[i] : 0<=i<N}
	locals
		R : {[i,j] : 0<j<=i<N}
	let
		Y[i] = case {
			{:i>1} : R[i, i];
			{:i<=1} : W[i];
		};
		R[i,j] = case {
			{:j>1} : R[i, j-1] + Y[i-j]*W[i];
			{:j=1} : Y[i-j]*W[i];
		};
	.
```

This new program admits a better schedule: Y[i]->[i,0], R[i,j]->[i-j,i+1]. With this new schedule, the generated code is nearly perfectly parallelizable.

Note that if we were to instead serialize the reduction such that R[i, j] had a dependence on R[i, j+1], there would be no such linear-time schedule. Furthermore, if all the points in the reduction became available at the same timestamp, there would be no possible beneficial direction of serialization. Finally, the process of finding a 'good' serialization becomes much more difficult when a reduction has more than one scheduled dependence; and this process often involves splitting the variable into multiple pieces such that different serialization directions may be applied to each piece.

[Scheduling reductions on realistic machines](https://dl.acm.org/doi/abs/10.1145/564870.564888) goes into more detail about serialization, and related concepts.