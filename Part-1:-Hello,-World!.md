## Choosing which compilers to use
To get CMake to use a specific compiler, set the `CC`, `CXX`, and `FC` environment variables. The `CC` variable is the name of or path to your C compiler. `CXX` is for your C++ compiler, and `FC` for your Fortran compiler. These can be set in your `~/.bashrc` or on the command line like so

```
export CC=icc
export CXX=icpc
export FC=ifort
```

The advantage of setting these in your `~/.bashrc`  is that they will automatically set whenever you log in. Remember to run `~/.bashrc` whenever you modify `~/.bashrc`. You can check that these variables are set with the following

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

Now that these are set, you're ready to start building software with CMake.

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

Notice that after running `cmake`, the directory has files in it. This is because `cmake` has now set it up as a build directory for compiling the source code in `Part1/`.

---

CMake is an **interactive tool** so you should **always read it's outupt** which is short and human-readable. There are two important things to see in the output above:
- CMake has configured the build to use the `icc` compiler
- The build's configuration finished (i.e. it succeeded), and CMake generated build files (i.e. the `Makefile`)

This is the extent of what CMake does. It configures a build directory, and once the configuration passes, it generates the `Makefile` that's in `build/`. 

**So, why is CMake so nice to use from a user's perspective?** During the configuration step above, CMake ran checks to ensure everything is configured correctly. Before CMake generates any build files, all these checks needed to pass. This "front-loads" the errors like missing paths so that they don't show up as compiler errors halfway through compiling. When you're compiling large projects, this is really helpful.


Now all that's left to do is compile the program and run it.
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