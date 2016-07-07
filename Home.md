Welcome to the VVASE wiki!

User documentation is provided in the [PDF user manual](https://github.com/KerryL/VVASE/blob/master/manual/vvase%20manual.pdf).

This page contains instructions for building VVASE from source.

## Prerequisites
VVASE depends on three different 3rd party libraries:
* [wxWidgets](http://www.wxwidgets.org/) (v3.1.0)
* [FTGL](https://sourceforge.net/projects/ftgl/) (v2.1.3 or newer)
* [FreeType2](http://sourceforge.net/projects/freetype/files/freetype2/) (currently using v2.4.10, anything in the 2.4 series should be OK)
* [GLEW](http://glew.sourceforge.net/) (v1.13.0)

### Windows

Download from above links and build from source.  I used dynamic libraries for Debug configuration and static libraries for the Release configuration.  Also, I used static linking (/MT flag) to the MSVC++ runtime libraries, too, which is not the default setting for any of the 3rd part libraries.  You'll need to change this when building the libraries, or you can leave the libraries alone and change this within the DataPlotter project.  The advantage of static linking is that the users don't need to install MSVC++ redistributable packages (so you can run it off of a thumb drive, for example).

TODO:  Add step-by-step instructions

After getting these libraries built, you'll need to define some environment variables.  To do this, go to the _Property Manager_ tab (bottom of Solution Explorer, by default), expand the project and a configuration (either one works), then right-click on _Microsoft.Cpp.Win32.User_ and choose _Properties_.  Go to _User Macros_, click _Add Macro_, and define the following macros.  Be sure to check _Set this macro as an environment variable in the build environment_ before clicking OK for each macro.

* _WXWIN_, pointing to your root wxWidgets directory
* _FTGL_, pointing to your root FTGL directory
* _FREETYPE_, pointing to your root FreeType2 directory
* _OPENGL_, pointing to the location of your OpenGL v3.3+ headers (if not already on your path)
* _GLEW_, pointing to your GLEW install directory

### Linux

#### Beginners
If you're new to Linux development, the following steps will get your system set up to build VVASE and it's dependencies.
`$ sudo apt-get install git build-essential gnome-devel`

#### Building wxWidgets
With recent versions of Ubuntu, I haven't had much luck with the pre-built packages (or they don't exist), so I always end up building wxWidgets from source.  If starting from a fresh install of Ubuntu, the entire process took about 30 minutes on a modest machine.  Here are the required steps to accomplish this:

1.  Install FreeType2, GLEW and OpenGL headers

   `$ sudo apt-get install libfreetype6 libfreetype6-dev mesa-common-dev libglu1-mesa-dev libftgl-dev libglew-dev`

2. Download the [source tarball here](http://wxwidgets.org/downloads/)

   wxWidgets 3.1.0 is required to support modern OpenGL functionality.

3.  Extract the tarball to your location of choice, then build and install the libraries and development files:
```
$ tar -xjf wxWidgets-3.1.0.tar.bz2
$ cd wxWidgets-3.1.0
$ mkdir gtk-build
$ cd gtk-build
$ ../configure --with-opengl
$ make
$ sudo make install
```

### Mac
Currently not supported - but it might not take much to get it working!  If you're interested in porting to Mac, let me know.

## Getting the source
Unless you're new to GitHub, you probably know what to do here.  It's easy:
`$ git clone https://github.com/KerryL/VVASE.git`

## Building
### Windows

Building should be self explanatory for anyone familiar with MSVC++.  Two configurations are provided - Debug and Release.

### Linux

There is a _makefile_ and a _makfile.inc_ included in the repository.  These are set up to use the GNU toolchain.  Just type _make_ to build and _make clean_ to clean.  Compiling and liking should complete without any warnings (unless you're building an older version of wxWidgets with a newer compiler, in which case you might get many warnings about unused typedefs within wx headers).  By default, the object files will be put in _.obj/_ and the binary will be put in _bin/_.

In order to execute VVASE on my system, I had to edit my ~/.bashrc file to include the following:
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`