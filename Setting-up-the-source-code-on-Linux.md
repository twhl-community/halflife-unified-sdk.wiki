Follow these steps to set up the source code on Linux.

# Minimum requirements

The minimum requirements for this repository are:
* GCC 11 or newer
* CMake 3.21 or newer

# Install G++ and Make

Install G++ by running this command:

TODO: need to update this to cover GCC 11 installation.

`sudo apt-get install g++`

If you are running a 64-bit operating system you will also need to install this:

`sudo apt-get install g++-multilib`

Install Make by running this command:

`sudo apt-get install make`

# Clone the repository

Clone the repository.

If you do not have any experience working with Git, i recommend following this tutorial: https://www.linux.com/tutorials/introduction-using-git/

# Install CMake

You will need CMake 3.21 or newer to generate the project files. You can download CMake [here](https://cmake.org/download/).

If you are using a 32-bit operating system you will need to compile CMake yourself. Follow the instructions [here](https://cmake.org/install/) to build it.

By default you will only be able to use the command-line version of CMake. If you want to use the GUI version you will need to set up the Qt dependency.

Follow this tutorial to do so: https://askubuntu.com/a/1020188

Note that Qt has recently changed their binary distribution approach, so it may not be possible to download the binaries directly.

I recommend using the command-line as it is much simpler and faster to use for simple cases.

# Generating the project files

Let's go over the parameters we'll need to set up to generate the project files.

* "-S": This should point to the directory that you cloned the repository to
* "-B": This is where the actual project files will be generated. I typically create a directory next to the source code directory and name it `<source code directory>_build` or `<source code directory>-build`, which makes it obvious that the directory belongs to that repository. This will be referred to as the build directory from now on
* "-D <name=value>": This sets a CMake cache variable to a value

A few variables need to be set to build and install the mod libraries:
* `CMAKE_INSTALL_PREFIX`: This is a CMake variable used to define where files are installed to. For this project it should be set to your mod directory, e.g. `/home/<username>/.steam/steam/steamapps/common/Half-Life/halflife-updated-cmake`.
* `HLDS_DIRECTORY`: If you want to run a dedicated server side by side with a client then you can set this variable to the location containing `hlds_linux`. The mod libraries will be copied to this location.
* `CMAKE_TOOLCHAIN_FILE`: Specifies the path to a toolchain file used for cross-compiling a 32 bit program on a 64 bit architecture.

Run CMake with the following command-line, replacing paths as needed for your specific game installation and mod:

`cmake -D CMAKE_INSTALL_PREFIX="/home/<username>/.steam/steam/steamapps/common/Half-Life/halflife-updated-cmake" -S '/path/to/source/code' -B '/path/to/build/directory' 
`

If you are on a 64 bit architecture then you will also need to add this:
`-DCMAKE_TOOLCHAIN_FILE="path/to/source/code/cmake/LinuxToolchain.cmake"`

This will configure and generate the project build files.

See this page for more information about cross-compiling: https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling

# Building the projects

Open a terminal to the build directory. Enter the following command:

`make`

This will build the project. Now enter the following command:

`make install`

This will install the mod libraries to the mod directory.

You should now be able to run your mod by running the game with the command-line parameter `-game <modname>`.

# Building mods for a release

When releasing a mod you'll want to build a release version of your libraries. Release versions have optimizations enabled and typically contain less debug info.

To do so you'll need to set the CMake variable `CMAKE_BUILD_TYPE` to `Release`. You can do this on the command line when generating files by using `-D CMAKE_BUILD_TYPE=Release` or by filling it in through the GUI.