
Create a build directory. This is where CMake is going to put files related to your build. **You build directory should always be a new directory**.
```console
liam:~/tutorial> mkdir build
liam:~/tutorial> cd build
```

To run `cmake` in a a new build directory, pass it the path to the source code you want to build. For this tutorial, pass it the path to `Part1/`. This is going to initialize this new directory as a build directory for `Part1/`.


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
Running `cmake` initializes `build/` as the build directory for the source code in `Part1/`.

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