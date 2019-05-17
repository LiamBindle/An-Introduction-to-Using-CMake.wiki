**Note**: The terms "compile" and "build" are used interchangeably in this tutorial.

## Choosing which compilers to use
To tell CMake which compilers you want to use, set the `CC`, `CXX`, and `FC` in your shell. `CC` is the C compiler that you want to use, and similarly, `CXX` for C++ and `FC` for Fortran. You can set these in your `~/.bashrc` file or on the command line like so
```
export CC=icc
export CXX=icpc
export FC=ifort
```
Setting `CC`, `CXX`, and `FC` in your `~/.bashrc` makes their values persistent, so that the next time you log in, they have the same value. Remember to run `source ~/.bashrc` whenever you modify `~/.bashrc`. You can check to see if they are set like so
```console
liam:~/tutorial> $CC --version
icc (ICC) 17.0.5 20170817
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
liam:~/tutorial> $CXX --version
icpc (ICC) 17.0.5 20170817
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
liam:~/tutorial> $FC --version
ifort (IFORT) 17.0.5 20170817
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
```
These are the only environment variables that CMake needs, and now, you're ready to start building software with CMake.

## Compiling a simple program
For this tutorial, we're going to compile a simple "Hello, World!" program whose source code is in `Part1/`. To begin, create a build directory. This directory is where CMake and your compilers are going to put a bunch of files that they generate. **You build directory should always be a new directory**.
```console
liam:~/tutorial> mkdir build
liam:~/tutorial> cd build
```

To initialize this new directory as a build directory, run `cmake` and pass it the path to `Part1/`.

```console
liam:~/tutorial/build> ls

liam:~/tutorial/build> cmake ../Part1
-- The C compiler identification is Intel 17.0.5.20170817
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Configuring done
-- Generating done
-- Build files have been written to: /stetson-home/bindle/tutorial/build
liam:~/tutorial/build> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile
```

Notice that after we run `cmake`, what was an empty directory now has files in it. This is because `cmake` has set it up as a build directory for compiling the `Part1/` source code. 

CMake is an **interactive tool** so you should **always read it's outupt** which is short and human-readable. There are two important things to see in the output above:
- CMake has configured the build to use the `icc` compiler
- The build's configuration finished (i.e. it succeeded), and CMake generated build files (i.e. the `Makefile`)

This is the extent of what CMake does. It configures a build directory, and once the configuration passes, it generates the `Makefile` that's in `build/`. 

**So, why is CMake so nice to use from a user's perspective?** During the configuration step above, CMake ran a bunch of test and checks to detect any problems. If the configuration passed, so did the checks. This means errors like missing include directories show up during configuration (when you're calling `cmake`), rather than halfway through compiling. For a trivial project like "Hello, World!" CMake is probably more trouble than it's worth; but, for _large_ projects, it's really helpful.


```console
liam:~/tutorial/build$ make
Scanning dependencies of target hello_world
[ 50%] Building C object CMakeFiles/hello_world.dir/hello_world.c.o
[100%] Linking C executable hello_world
[100%] Built target hello_world
liam:~/tutorial/build> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  hello_world  Makefile
liam:~/tutorial/build> ./hello_world
Hello, World!
```