While foneOS is intended for use on an actual device, you can build and run a simulator. This process has been tested on Windows, Ubuntu 14.04 LTS, and elementaryOS Freya, but should work on Mac OS X and other Linux distributions.

foneOS requires [CMake](http://www.cmake.org/) for building. You can download and install it [from this page](http://www.cmake.org/download/).

foneOS requires 4 different libraries for building a simulator:
* [SDL2](http://www.libsdl.org/)
* [FreeType](http://www.freetype.org/)
* [SQLite](http://sqlite.org/)
* [LuaJIT](http://luajit.org/)

You should know where the header files and binaries are.

This document assumes you're using the CMake GUI.

Open CMake and tell it where you have downloaded the source code. Then, go to that folder and create a subfolder called `bin`. This is where project files will be stored. Select `bin` as the location to build the binaries into.

Then, press the Configure button at the bottom of the window. You should see a bunch of options appear. The options you should change about are:
* `SDL2_INCLUDE_DIR` (the location of the SDL header files)
* `SDL2_LIBRARY_DEBUG` (the location of the SDL library)
* `SDL2_LIBRARY_RELEASE` (the location of the SDL library with optimizations. If you don't know what this means, set it to the same thing as `SDL2_LIBRARY_DEBUG`.)

Press Configure again. More options will appear, related to FreeType this time. Repeat this process of filling in options and click Configure until you see the message "Configuring done" at the bottom of the window. Then, press Generate. You will be prompted to select a generator. If you're using an IDE, select it from the list (like "Visual Studio 14" or "XCode"). If you're using `make`, select "Unix makefiles".

Once you've generated the files, go back to the `bin` folder. You should now see project files for the IDE you chose earlier (unless you chose "Unix makefiles", in which case you will now have a Makefile in the `foneOS` directory).

If you are using an IDE, open the project file (normally a .sln or .xcodeproj file). Change the current project from "ALL_BUILD" to "foneOS". In Visual Studio, right click "foneOS" in the Solution Explorer and select "Set as Startup Project". In XCode, use the dropdown at the top left. Once you've done this, press the "run" or "debug" button.

If you are using `make`, you can just go to the foneOS directory and run `make`. The executable is called `foneOS`, and is created in the same directory.

Once you run foneOS, you may see a window appear with 4 red squares. This means that foneOS could not load assets. [[See this wiki page|Setting up foneOS assets]] for information on downloading and setting up assets.