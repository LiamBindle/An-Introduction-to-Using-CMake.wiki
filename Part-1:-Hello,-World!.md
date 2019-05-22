## Learning objectives
- Know how to select the compilers you want to use
- Use CMake to configure the build of a simple "Hello, World!" program

## Selecting which compilers you want to use
The `CC`, `CXX`, and `FC` environment variables control which compilers CMake uses. Set `CC` to the C compiler, `CXX` to the C++ compiler, and `FC` to the Fortran compiler you want to use. 

Adding the following to your `~/.bashrc` file will set these variables automatically when you log in to your system.

```
export CC=icc
export CXX=icpc
export FC=ifort
```

**Note**: You should run `source ~/.bashrc` whenever you modify your `~/.bashrc` file.

Check that these variables are set by running the following commands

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

Now, when `cmake` initializes a new build directory (explained below), that build directory will be configured to use `CC`, `CXX`, and `FC` compilers.

## Configuring a simple program's build
Next, we will configure the build of a simple "Hello, World!" program using CMake. The source code for this program is in `Part1/`.

To begin, create a new directory called `build1` and `cd` into it. This is going to be your build directory.

```console
liam:~/tutorial> mkdir build1
liam:~/tutorial> cd build1
```

A build directory is where CMake and your compilers are going to put files. To initialize a build directory, run `cmake` from inside the directory and pass it the path to the source code. **Always initialize a build directory from an empty directory**.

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

Notice that after running `cmake` the directory has files in it. This is because `cmake` initialized the directory as a build directory.  An important file to take note of is `CMakeCache.txt`. This file stores all the variables that together make up your "build configuration". Every time `cmake` runs, these variables are loaded, updated, and then written back to `CMakeCache.txt`. This means you can run `cmake` as many times as you like, and each call builds off the last. 

Run `cmake` again to reprint the status of your build's configuration. Because the build directory is already initialized, the last argument to `cmake` can be the path to your build directory which is "`.`" (which is more convenient than passing the path to the source code).

```console
liam:~/tutorial/build> cmake .
-- Configuring done 
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build1
```

The output says that the configuration finished (i.e. succeeded) and the build files were created (i.e. `build1/Makefile`). CMake only generates the build files once the configuration succeeds. In Part 2, the build's configuration will fail initially, and you will see that the `Makefile` isn't generated until the configuration passes.

Now that the build files exist, run `make` to compile and then `./part1` to run the resulting executable.

```console
liam:~/tutorial/build> make
Scanning dependencies of target hello_world
[ 50%] Building C object CMakeFiles/hello_world.dir/hello_world.c.o
[100%] Linking C executable hello_world
[100%] Built target hello_world
liam:~/tutorial/build> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  hello_world  Makefile
liam:~/tutorial/build> ./hello_world
Hello, World!
```