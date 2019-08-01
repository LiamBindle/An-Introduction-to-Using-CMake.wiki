## Objectives

This tutorial introduces CMake and gets you to use `cmake` to configure a simple program's build. The objectives of this lesson are to

- Explain how to select the compilers you to use
- Demonstrate what CMake actually does
- Get you to configure a build with `cmake`

If you have any comments or suggestions about how I could improve this tutorial, I would really appreciate the feedback! Please send me an email, or [submit an issue](<https://github.com/LiamBindle/Using-CMake-for-Beginners/issues/new>)!


## Selecting compilers

The `CC`, `CXX`, and `FC` environment variables control which compilers CMake uses. `CC`, `CXX`, and `FC` are the C, C++, and Fortran compilers that you want to use.

If you want these variables to be automatically set when you log in, add the following to your `~/.bashrc` file. Replace `icc`, `icpc`, and `ifort` with the compilers that you want to use.

```
export CC=icc
export CXX=icpc
export FC=ifort
```

**Note**: Run `source ~/.bashrc` whenever you modify `~/.bashrc` .

Check that these variables are set by running the following commands.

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

## Configuring a build with `cmake`

In this section you are going to configure a build with `cmake`. The source code that you are going to build is in the `Part1/` directory.

### 1. Initialize your build directory

To begin, create a new directory called `build1` and `cd` into it. This is going to be your build directory.

```console
liam:~/tutorial> mkdir build1
liam:~/tutorial> cd build1
```

A build directory is where CMake and your compilers are going to put files. To initialize a build directory, run `cmake` from inside the directory and pass it the path to the source code. **Always initialize a build directory from an empty directory**.

```console
liam:~/tutorial/build1> ls

liam:~/tutorial/build1> cmake ../Part1
-- The C compiler identification is Intel 17.0.5.20170817
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Configuring done
-- Generating done
-- Build files have been written to: /stetson-home/bindle/tutorial/build1
liam:~/tutorial/build1> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile
```

### What's happening?

Notice that after running `cmake` the directory has files in it. This is because `cmake` initialized the directory as a "build directory". Take a look at the `CMakeCache.txt` file. This files stores a bunch of variables that together make up your "build configuration". Whenever `cmake` runs, it loads these variables, updates them, and the writes them back to `CMakeCache.txt`. This means that you can run `cmake` as many times as you like, and each call builds off the last.

Run `cmake` again to reprint the status of your build's configuration. Because the build directory is already initialized, the last argument to `cmake` can be "`.`" (which is your current directory, i.e., your build directory).

```console
liam:~/tutorial/build1> cmake .
-- Configuring done 
-- Generating done 
-- Build files have been written to: /stetson-home/bindle/tutorial/build1
```

Read the output. It should say that the configuration finished (i.e. succeeded) and that build files were written to your build directory (i.e. `build1/Makefile`). 

In brief, `cmake` is a Makefile generator. When `cmake` runs, it processes the `CMakeLists.txt` in the source code, checks for problems like missing dependencies, and if everything looks good, the configuration succeeds and the Makefiles are generated. This means that most errors happen during the build's configuration rather than when you're actually compiling (i.e. errors are front-loaded).

### 2. Compile

In the previous step, you should have seen that your configuration passed and a Makefile was created in `build1/`. Run `make` to compile the program and then `./hello_world` to run the built executable.

```console
liam:~/tutorial/build1> make
Scanning dependencies of target hello_world
[ 50%] Building C object CMakeFiles/hello_world.dir/hello_world.c.o
[100%] Linking C executable hello_world
[100%] Built target hello_world
liam:~/tutorial/build1> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  part1  Makefile
liam:~/tutorial/build1> ./part1
Hello, World!
```

That's it for Part 1! The next tutorial introduces you to CMake errors, shows you how to modify CMake variables, and gets you to configure a build for debugging.

## Summary

- Set the `CC`, `CXX`, and `FC` environment variables to the compilers you want to use.
- CMake generates Makefiles when the configuration passes