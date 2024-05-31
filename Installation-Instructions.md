This document describes how to install AlphaZ.
Currently, we only support Linux and Mac (both Intel and ARM chips).
These instructions assume you already have installed Java 11 on your machine.

Windows is not directly supported, as the [isl bindings for Java](https://gitlab.inria.fr/gecos/gecos-tools/gecos-tools-isl)
don't build on Windows (and neither does [isl](https://libisl.sourceforge.io/)).
If you're running on Windows, it is technically possible to set this all up in a [WSL2 instance](https://learn.microsoft.com/en-us/windows/wsl/install),
but this is buggy and not recommended.
 
## Download Eclipse
AlphaZ requires Eclipse 2022-06 (4.24).
These steps will have you download a self-contained folder (minus the Java install) for the Eclipse IDE.

1. Navigate to https://archive.eclipse.org/eclipse/downloads/drops4/R-4.24-202206070700/#EclipseSDK
1. Go to the "Eclipse SDK" section (the link should bring you right there).
1. Download the correct zip file for your OS and architecture.
1. Unzip the folder somewhere you can easily access it.
    1. For example: `~/eclipse-alpha-language/`.

## Add Plugin Sources
The AlphaZ system is written as a series of Eclipse Plugins you can install,
that way you don't need to recompile every project in the repo (just the necessary ones).
This significantly speeds up development.
Plus, there are a few plugins from Inria that you'll need as well.
These steps will add the source locations for the plugins you need so you can install and update them.

1. Download the `Eclipse Plugins Import.xml` file from the `alpha-language` repo, or copy/paste the [text below](#eclipse-plugins-import-xml-file) into a file.
    1. Note: this has not been uploaded yet (as of 31-May-2024). See issue [#75](https://github.com/CSU-CS-Melange/alpha-language/issues/75).
1. Launch eclipse via the `eclipse` executable in the folder you unzipped previously.
1. Select a folder to use as your workspace. This SHOULD NOT be your copy of the `alpha-language` repository.
    1. For example: `~/workspace-alpha-language`.
1. From the top menu bar, select "Help > Install New Software...".
1. In the "Available Software" window, click "Manage".
1. In the "Available Software Sites" window, click "Import".
1. Open the `Eclipse Plugins Import.xml` file.
1. Click "Apply and Close".

### Eclipse Plugins Import XML File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bookmarks>
   <site url="https://csu-cs-melange.github.io/alpha-language/" selected="true" name="Alpha Language"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-tools-emf/artifacts/" selected="true" name="GeCoS EMF"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-framework/artifacts/" selected="true" name="GeCoS Framework"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-tools-graph/artifacts/" selected="true" name="GeCoS Graph"/>
   <site url="https://gecos.gitlabpages.inria.fr/gecos-tools/gecos-tools-isl/artifacts/" selected="true" name="GeCoS ISL"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-tools-jnimapper/artifacts/" selected="true" name="GeCoS JNI Mapper"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-tools-tommapping/artifacts/" selected="true" name="GeCoS Tom Mapping"/>
   <site url="https://www.cs.colostate.edu/AlphaZ/gecos-mirror/gecos-tools-tomsdk/artifacts/" selected="true" name="GeCoS Tom SDK"/>
   <site url="https://groovy.jfrog.io/artifactory/plugins-release/e4.24" selected="true" name="Groovy Eclipse"/>
</bookmarks>
```

## Install Plugins
Now that you have pointed Eclipse to the source websites for the plugins, you can install them.
These steps will have you install them.

1. In the "Available Software" window, in the "Work with" dropdown menu, select "--All Available Sites--".
1. Check the checkboxes for all of the plugins listed below.
    - Alpha
        - alpha Language
    - EMF Tools
        - GeCoS EMF Tools
        - GeCoS EMF Tools Developer Resources
    - Framework
        - GeCoS Framework
        - GeCoS Framework Developer Resources
    - Graph Tools
        - GeCoS Graph Tools
        - GeCoS Graph Tools Developer Resources
    - ISL
        - GeCoS JNI ISL bindings
        - GeCoS JNI ISL bindings Developer Resources
    - JNI Mapper
        - GeCoS JNI Mapper Tools
        - GeCoS JNI Mapper Tools Developer Resources
    - Main Package (required)
        - Eclipse Groovy Development Tools
    - Modeling
        - EMF - Eclipse Modeling Framework Xcore SDK
        - Xtext Complete SDK
    - TOM Mapping
        - GeCoS TOM Mapping Tools
        - GeCoS TOM Mapping Tools Developer Resources
    - TOM SDK
        - GeCoS TOM Tools
        - GeCoS TOM Tools Developer Resources
    - Uncategorized
        - GeCoS JNI Barvinok bindnigs
        - GeCoS JNI Barvinok bindnigs Developer Resources
1. Click "Next".
1. At the "Installation Details" screen, click `Next`.
1. At the "Review Licenses" screen, select the radio button for I accept the terms of the license agreements" and click "Finish".
1. At the bottom-right of the Eclipse window, it will say "Installing Software". Wait for the installation to proceed.
    1. To see the progress, you can double-click the "Installing Software" icon.
1. Eventually, a "Trust" window will appear. Click the "Select All" button, then "Trust Selected".
1. Wait while Eclipse finishes the installation.
1. Eventually, a window will appear asking to restart Eclipse. Click "Restart Now" and wait for Eclipse to load again.

## Import the Alpha Language Packages
To use AlphaZ system, you will most likely want to import some of the important packages from the `alpha-language` repository.
You do not need to (and should not) import all of the packages.
Mostly it's because this will severely slow down the build times, making it more difficult to develop.
However, we also want to test that the plugins are actually working correctly, and if you import every package, Eclipse will use the code from the package instead of the installed plugin.

These steps will have you import the base packages you will most likely want to have.

1. Clone a copy of the `alpha-language` repository (if you haven't already done this).
1. In Eclipse, from the top menu bar, select "File > Import".
1. In the "Select" window, select "General > Existing Projects into Workspace".
1. Next to the "Select root directory" dropdown menu, click "Browse".
1. Navigate to your copy of the `alpha-language` repo, then click "Open".
1. In the "Import Projects" window, in the "Options" section, select "Search for nested projects".
1. To the right of the "Projects" box, click "Deselect All".
1. Check the boxes for the projects listed below.
    - `alpha.model`
    - `alpha.codegen`
    - `alpha.commands`
    - Optional: the `.test` packages for these (if they exist).
    - Any other projects you know you will for sure need
1. Click "Finish".
1. Eclipse should start compiling everything automatically.

### Fixing Some of the Packages
Some of the packages need to be fixed.
The ones recommended above do not, so if you stuck with those, skip this subsection.
Here is how you fix the packages.

The following packages are broken, so do not import them:
- `alpha-language/bundles/alpha.model.wizard`
- `alpha-language/bundles/alpha.targetmapping.xtext`
- `alpha-language/tests/alpha.targetmapping.tests`

For the `alpha.loader` project:
1. These are the steps to fix [Issue #76](https://github.com/CSU-CS-Melange/alpha-language/issues/76).
1. In the "Project Explorer" window, right-click the project and select "New > Folder".
1. Name the folder `src-gen` and click "Finish".
1. Right-click the project again and select "New > Folder" again.
1. Name the folder `xtend-gen` and click "Finish".

## Test the Installation
Finally, you should test your installation to verify everything actually works correctly.
These steps will help you create a local project with a basic test.
You can then use this local project in the future for code you want to write but don't want to push to the `alpha-language` repo.

1. From the menu bar, select "File > New > Other...".
1. In the window that appears, in the "Select a wizard" menu, select `Plug-in Development > Plug-in Project` and click `Next`.
1. In the "Plug-in Project" menu, give the project a name, leave all other options as their default, and select `Next`.
1. In the "Content" menu, leave all options as their default and select `Finish`.
1. If an "Open Associated Perspective?" window appears, select `No`.
1. If Eclipse does not automatically open the `MANIFEST.MF` file, open it manually from the "Package Explorer" window by double-clicking `META-INF/MANIFEST.MF`.
1. In the window with the manifest file information (should be the center window), go to the "Dependencies" tab (near the bottom of that window).
1. In the "Required Plug-ins" portion of the window, click "Add".
1. Select the `alpha.commands` plugin, then click "Add".
1. Save the file either with the `Ctrl+s` keyboard shortcut or by clicking the "Save" icon at the top of the Eclipse window.
1. In the "Project Explorer" window, right-click the project you created and select "New > Folder".
1. Using the "Folder name" textbox, name the folder "resources" and click "Finish".
1. Copy the `InstallTest.alpha` file from the `alpha-language` repo into the "resources" folder, or copy/paste the [text below](#install-test-alpha-file) into a file with that name.
    1. Note: this has not been uploaded yet (as of 31-May-2024). See issue [#75](https://github.com/CSU-CS-Melange/alpha-language/issues/75).
1. In the "Project Explorer" window, right-click the project you created and select "New > Package".
1. In the "Java Package" screen that appears, name the package "installTest".
1. Leave all other options as the defaults and click `Finish`.
1. Copy the `InstallTestCompile.xtend` file from the `alpha-language` repo into the "installTest" package, or copy/paste the [text below](#install-test-compile-xtend-file) into a new file with that name.
    1. Note: this has not been uploaded yet (as of 31-May-2024). See issue [#75](https://github.com/CSU-CS-Melange/alpha-language/issues/75).
1. In the "Project Explorer", right-click the Xtend class file and select "Run As > Java Application".
1. When the program runs, Eclipse should show the console with the program output.
1. In the example above, it will output the "InstallTest` Alpha program, with a few changes.

Congratulations! You have now fully set up your Eclipse instance for use with the `alpha-language` repository!

### Install Test Alpha File

```
affine InstallTest [N] -> {: N>0}
    inputs  X: [N]
    outputs Y: [N]
    let Y[i] = X[N-i-1];
.
```

### Install Test Compile Xtend File

```xtend
package installTest

import alpha.model.AlphaModelLoader
import alpha.model.util.Show

class InstallTestCompile {
    def static void main(String[] args) {
        val root = AlphaModelLoader.loadModel("resources/InstallTest.alpha")
        println(Show.print(root))
    }
}
```