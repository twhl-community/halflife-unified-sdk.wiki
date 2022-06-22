Follow these steps to set up the source code on Windows.

# Minimum requirements

The minimum requirements for this repository are:
* Windows 7 or newer
* Visual Studio 2019 or newer
* CMake 3.21 or newer

# Install Visual Studio

Install Visual Studio. You can download it [here](https://visualstudio.microsoft.com/downloads/).

During installation you will need to configure the installer to include a few components:
* Workloads:
    * Desktop development with C++
* Individual components:
    * MSVC v142 - VS2019 C++ x64/x86 build tools (Latest)
    * C++ profiling tools
    * Windows 10 SDK (select the latest version)

# Clone the repository

Clone the repository.

If you do not have any experience working with Git, i recommend downloading and installing [Sourcetree](https://www.sourcetreeapp.com) and following this tutorial: https://www.youtube.com/watch?v=5K4gong_lA0

# Install CMake

You will need CMake 3.21 or newer to generate the project files. You can download CMake [here](https://cmake.org/download/).

# Generating the project files

Start the CMake GUI; you will see a few options. Let's go over the ones we'll need to set up to generate the project files.

* "Where is the source code": This should point to the directory that you cloned the repository to
* "Where to build the binaries": This is where the actual project files will be generated. I typically create a directory next to the source code directory and name it `<source code directory>_build` or `<source code directory>-build`, which makes it obvious that the directory belongs to that repository. This will be referred to as the build directory from now on

A typical setup should look like this:

![CMake initial state](https://i.imgur.com/mf17yUD.png)

Now click the `Configure` button on the bottom left part of the screen. You will see this dialog:

![Configure dialog](https://i.imgur.com/0hXaJyU.png)

Enter the following settings:
* Generator: Visual Studio 16 2019
* Platform: Win32

Your settings should look like this now:

![Configure dialog set up](https://i.imgur.com/rx3INx9.png)

Click the `Finish` button. CMake will now perform first-run setup to prepare for project generation.

You should now see new variables marked red:

![Configured](https://i.imgur.com/xvQ1YLL.png)

Modify the `CMAKE_INSTALL_PREFIX` variable to point to your mod directory, e.g. `C:/Program Files (x86)/Steam/steamapps/common/Half-Life/halflife-updated-cmake`.

If you want to launch a dedicated server through Visual Studio you will need to point the `HalfLife_HLDS_DIRECTORY` variable to the directory that contains `hlds.exe`/`hlds_linux`.

You can set up the game for debugging by using these optional variables to provide command line arguments to the game:
* `HalfLife_ENABLE_CONSOLE`: If set, the console will be enabled on startup
* `HalfLife_ENABLE_CHEATS`: If set, cheats will be enabled on startup
* `HalfLife_DEVELOPER_LEVEL`: Sets the developer level to the given setting. Higher levels enable more console output and turn some runtime warnings into fatal errors
* `HalfLife_ADDITIONAL_COMMAND_ARGUMENTS`: Any additional command line arguments you require can be added here, for example to load the game into the map `c2a5` on startup you can add `+map c2a5`

Once all variables have been set, click the `Generate` button to generate the project files.

# Opening the project files

Open Visual Studio and open the solution file `HalfLifeMod.sln` that has been created in the build directory.

Visual Studio will open the solution and list 4 projects:
* ALL_BUILD: this is a CMake utility project used to build all projects in the solution
* client: this is the Half-Life mod client project
* hl: this is the Half-Life mod server project
* INSTALL: this is a CMake utility project used to build all projects and install files to the destination set in `CMAKE_INSTALL_PREFIX`. It installs the mod libraries as well as debug info to the mod directory
* ZERO_CHECK: this is a CMake utility project that handles internal details

The debugging settings have been initialized to point to your mod directory and the startup project has been set to the client, so all you need to do is build the `INSTALL` project and once completed press F5 to launch the game with your mod. Steam will need to be running for the game to launch successfully.

If all goes well you should now be able to make changes to your code, build the `INSTALL` project and press F5 to test your changes.