# Building EnergyPlus
Now the fun part, building EnergyPlus.  The build process is setup by CMake.  On all platforms, you will need to install [git](https://www.git-scm.com/downloads) and an optional [git GUI client](https://www.git-scm.com/downloads/guis), clone the repository to your machine, then create a folder for building.  This build folder is commonly placed right next to the source folder, but doesn't have to be.   The repository folder will be called the **source tree**, and the build folder is called the **build tree**.  The steps for each platform are described in the following sections, followed by instructions for building installer packages, documentation, and Fortran utilities.

## Windows

When installing git, watch for options about line endings and select "automatic" so that local files will use Windows CRLF line endings and they will be automatically converted to/from the unix line endings in GitHub.

The C++ code in EnergyPlus utilizes many modern C++ features, and so a modern compiler is required.  On Windows, as of Fall 2016, the requirement is Visual Studio 2015 or later.  Using GCC on Windows is fine, but instructions aren't provided here.  These instructions are for building the base EnergyPlus executable.

1. Install Visual Studio Community. For best results use VS Community 2017 15.7.0 or later which includes ClangFormat support.  This is available [here](https://www.visualstudio.com/downloads/). The installer presents several "Workloads" to choose from, select "Desktop development with C++".
2. Install the latest [Python 2 release](https://www.python.org/downloads/). Python 3 may not work with all of the build scripts.
3. Install cmake from [here](http://www.cmake.org/cmake/resources/software.html).  This includes a GUI.  From the start menu, you should be able to launch the gui (it is called cmake-gui).  
4. Point cmake source code to the root of the repository, the root of the source tree. e.g. C:\GitHubClones\EnergyPlus
5. Point cmake build to the folder you created, the root of the build tree.  CMake will offer to create this folder if it doesn't exist. e.g. C:\GitHubClones\EnergyPlus\Build (This may be anywhere on your system, but this arrangement is convenient, because the EnergyPlus repo ignores folders named Build or build.)
6. Click configure.  This may bring up a dialog box where you choose the build environment to use. Choose Visual Studio 15 or Visual Studio 15 Win64 (for 64-bit builds), which is the 2017 version of the toolchain.
*If you are upgrading an existing build folder, delete the CMake cache first.*
*If Visual Studio 15 does not show in the list, check to see if you have the latest version of CMake.*
7. Check the configuration settings, keeping them default should suffice, and click Generate.
8. Browse to the build folder and there will be a Visual Studio solution file you can click on, EnergyPlus.sln. It will include multiple projects for each build target. The build type typically defaults to Debug, which will allow you to step through the execution of the program. Debug executables are typically slower than Release executables, so if you intend to run real simulations, you will probably want to do a Release build. Choose the type of build (Debug or Release), then right click on EnergyPlus in the solution explorer and "Build". This will build EnergyPlus and all of its dependencies.  The target executables will be found in the Products subfolder.
9. The solution will include the ZERO_CHECK project as the default target to run when you execute, so when you are ready to debug, manually set the default target to EnergyPlus.
10. In the EnergyPlus and EnergyPlusLib projects: right click on each project and select Properties. Under Configuration Properties select Debugging. In the Environment field, enter ```_NO_DEBUG_HEAP=1```.  The debug heap in Visual Studio doesn't play nicely with the input processor in EnergyPlus, and for debug builds, skipping this will result in a _very_ long IDD reading time. If unit tests are active (BUILD_TESTING is checked in CMake) then also set this for energyplus_tests.
11. For the EnergyPlus project, right click on the project and select Properties. Under Configuration Properties select Debugging. In the Working Directory field, enter $(SolutionDir)\Products. This is the target path for the Energy+.idd file and will be the working directory for interactive debugging.  Put in.idf, in.epw and the like here.  Or enter command line arguments in the Command Arguments field to specify the locations of files.

## Linux

These instructions were written around Ubuntu, but should be valid for other Debian/*buntu and Linux-in-general distributions.  The differences will be in the package-management system commands, and possibly in the shell being used (sh, bash, zsh, etc.).

1. Make sure the installed compilers are sufficient for compiling the code.  The main EnergyPlus solver is written in C++, but some utilities are written in Fortran. For C++, it is recommended to have g++ 4.8.1+.  This version is not currently available in the default Ubuntu 12.04 repositories, but can be installed alongside 4.6.  Ubuntu 14.04 includes a modern enough version in the main repositories. On Debian/Ubuntu, `apt-get install g++` will install the compiler. To also build the Fortran utilities, use `apt-get install g++ gfortran` instead.
2. Install the latest [Python 2 release](https://www.python.org/downloads/). Python 3 may not work with all of the build scripts.
3. Install CMake tools. For Debian/Ubuntu, `apt-get install cmake cmake-curses-gui` installs CMake and a terminal-based user interface.
4. Navigate in the terminal to the root of the **build tree** (see above).  You will launch CMake from this location.  CMake also needs to know where the source code is located, the **source tree**. The program must be passed an argument that specifies the location of the root of the **source tree**.  For example, if the **build tree** is directly next to the **source tree** and the **source tree** is named "EnergyPlus", the command could be called for the default build environment by executing the CMake GUI as: `ccmake ../EnergyPlus`
5. Configure the build in ccmake by pressing `c`. By default, the build type is set to "Release", but this can be changed to "Debug" (or other build types) from within ccmake. If the Fortran utilities and/or installation packages are to be built, turn on the BUILD_FORTRAN and/or the BUILD_PACKAGES options at this step. If changes have been made to the source, consider building the unit tests by turning on BUILD_TESTING. Press `c` again to complete configuration, then `g` to generate Makefiles.
6. Staying in the **build tree**, run `make -j N`, where N is the number of process to employ to build the project. To build installation packages, run `make -j N package`

At the completion of this process, the **build tree** will contain a subdirectory named "Products" that contains the built executables. If installation packages have been built, these will be in the root of the **build tree**.

## Mac

These instructions were written for Mac OS X Version 10.9.  Newer versions of OS X are expected to work, but not yet tested.  Older versions of Mac OS X may work with some tweaking of the project configuration, but are not supported at this time.

1. Install Xcode which is available on the App Store.
2. Install the latest [Python 2 release](https://www.python.org/downloads/). Python 3 may not work with all of the build scripts.
3. Install CMake from http://www.cmake.org/download/.
4. Launch CMake.app and click the "Browse Source" button, then select the directory where the source is located. (Alternatively, you may use ccmake from the command line similar to the Linux instructions.)
5. Make a new directory at the root of the source tree called build.
6. In CMake.app "Browse Build" and select the new build directory.
7. Press Configure. By default, the build type is set to "Release", but this can be changed to "Debug" (or other build types) from within CMake.app.
8. When prompted to specify the generator choose "Unix Makefiles" and default native compilers.
9. Press Generate.
10. Using the command line interface of Terminal.app navigate to the build directory.
11. Type make -j N, where N is the number of processes you'd like to employ to build the project.

# Building Installer Packages

Building an installer package is simply a matter of compiling the "Package" target.  On Windows you must install [NSIS](https://sourceforge.net/projects/nsis/) (version 2.5 or later).  On Mac you must install PackageMaker (From developer tools: Auxiliary Tools for XCode, Late July 2012).  Once the appropriate packaging tool is installed, use the CMake interface to turn on the "BUILD\_PACKAGE" option and regenerate the project.  A separate repository contains many binary pieces that are downloaded during the process of compiling the installer.  These are being transitioned to build from source where possible, in which case they will end up in this repository along with the other source.  Because this content is automatically downloaded from a separate GitHub repository during the packaging process, you will need to have an internet connection while generating an installer.  The completed installer package will be copied into the root of the build directory.

# Building Documentation

EnergyPlus documentation source is written in LaTeX. To build the document PDFs you will need a working LaTeX compiler (specifically, xelatex) for your operating system:

- Windows: [MiKTeX](http://miktex.org/)

    **Note:** When installing, set "Install missing packages on-the-fly" to "Yes", not "Ask me first".
    **Note:** Set the Windows operating system path environment variable to point to the MiKTex binary files, e.g. C:\Program Files\MiKTeX 2.9\miktex\bin\x64

- Mac: [MacTeX](https://tug.org/mactex/)
- Linux: [TeX Live](https://www.tug.org/texlive/)

Use the CMake interface to turn on the "BUILD\_DOCS" option and the PDFs should be built the next time you build/make the project. Each document has it's own build command, and CMake will only re-compile documents where the source files have changed. The compiled PDFs are written to your build directory in a sub-directory called "doc-build".

# Building Fortran

The ExpandObjects and Transition utilities are written in Fortran. 

For Windows, install [MinGW - Minimalist GNU for Windows](https://sourceforge.net/projects/mingw/) mingw-get-setup.exe

- Select Basic Setup and mark minggw32-base and mingw32-gcc-fortran for installation, 
- Under Installation select Apply Changes   (5.3.0-3)
- In CMake turn on "BUILD_FORTRAN" (CMake may report "Looking for a Fortran compiler - NOTFOUND".  This is OK.)
- The EnergyPlus.sln in Visual Studio should now include projects named ExpandObjects_build, Transition_build, and others which may be built separately and will build automatically when building a package.
