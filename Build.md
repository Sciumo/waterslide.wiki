#Set up the build environment

The WaterSlide package is distributed as either a compressed tarball (typically
named waterslide<datetag>.tar.bzip2) or via a git repository. Set up your build
environment based on your distribution environment.

If using Debian or Ubuntu you will need the following packages:
----------------------------------------------------
build-essential flex bison zlib1g-dev

Extract the tarball:
--------------------
$ tar xvfj waterslide<datetag>.tar.bzip2

Or, clone the git repository:
-------------------------
$ git clone ssh://<server>/<path-to-repository>

A directory named "waterslide" will be created in the current directory.

waterslide relies on the following libraries that must be installed in the build 
environment:
  * bison
  * flex

#Build the package

$ cd waterslide
$ make -j

Note: In most situations, the -j option should be used to take advantage of
multi-threaded compilation in order to complete the building process more 
efficiently.  If there are resource limitations, the number of threads can 
be limited via a parameter (e.g., -j 8).

Note: In cases where your build environment already has protobuf libraries, you 
will need to add the waterslide/bin directory to the $PATH before compiling (see 
Step 3). This will ensure that the waterslide protobuf libraries are properly 
linked during compilation.

When compilation is complete, the following executables will be placed in the
waterslide/bin directory, with symbolic links in the waterslide directory:
     * waterslide
     * waterslide-parallel
     * wsman
     * wsalias

#Add waterslide to the path

The WaterSlide tools can be directly invoked within the waterslide directory. For
more flexibility, add the waterslide/bin directory to the execution $PATH shell
variable.

$ source wssetup.sh