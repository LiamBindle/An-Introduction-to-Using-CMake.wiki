## Choosing which compilers to use
The `CC`, `CXX`, and `FC` environment variables control which compilers CMake uses. Set `CC` to the C compiler, `CXX` to the C++ compiler, and `FC` to the Fortran compiler that you want to use. Adding the following to your `~/.bashrc` file will automatically set these variables when you log in to your system.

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

Now, when `cmake` initializes a new build directory (explained below) it will be configured to use `CC`, `CXX`, and `FC` compilers.

## Compiling a simple program
For this tutorial we are going to compile a simple "Hello, World!" program. The source code for this is in `Part1/`. To begin, create a build directory. This is where CMake and your compilers are going to put files related to your build. **Your build directory should always be a new directory**.

```console
liam:~/tutorial> mkdir build
liam:~/tutorial> cd build
```

To initialize this new directory as a build directory, run `cmake` and pass it the path to the source code (i.e. the path to `Part1/`).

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

Notice that after running `cmake` the directory has files in it. This is because `cmake` set the directory up as a build directory. CMake's state is persistent (variables are stored in `CMakeCache.txt`), so you can run `cmake` repeatedly. Run `cmake` again to reprint the status of the build configuration. 

**Note:** You can pass "`.`" as the last argument to `cmake` because you are in an existing build directory. This is usually more convenient than the path to the source code.

```console
liam:~/tutorial/build> cmake .
-- Configuring done 
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build1
```

The output of `cmake` tells us that the configuration finished (i.e. succeeded) and the build files (i.e. the Makefiles) were written to our build directory. 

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