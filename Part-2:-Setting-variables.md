## Objective

This tutorial goes over how you modify variables with the `cmake` command. The objectives of this tutorial are to 

- Explain how to set and unset CMake variables from the command line
- Configure a build for debugging by setting the `CMAKE_BUILD_TYPE` variable

Again, if you have any suggestions for how I could make this tutorial better, please let me know! Feel free to email me, or [submit an issue](https://github.com/LiamBindle/Using-CMake-for-Beginners/issues/new)!

## Setting variables with `cmake`

Create and initialize a new build directory called `build2/`. The source code of this tutorial is in `Part2/`. When you try to initialize the build directory, you should get an error.

```console
liam:~/tutorial/build2> cmake ../Part2
-- The C compiler identification is Intel 17.0.5.20170817 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works 
-- Detecting C compiler ABI info 
-- Detecting C compiler ABI info - done 
-- Current built type: Release
-- The current value of VAR1 is ""
CMake Error at CMakeLists.txt:17 (message):
  You haven't set CMake variable VAR1 to FOO.

      Set VAR1 to "FOO"


-- Configuring incomplete, errors occurred!
See also "/stetson-home/bindle/tutorial/build2/CMakeFiles/CMakeOutput.log".
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles
```

The output should say that the configuration failed because the `VAR1` variable needs a value of "`FOO`". Also, notice that no build files (i.e. Makefiles) were generated because the configuration failed. CMake only generates build files if the configuration passes.

Variables are set with the `-D` option

```
cmake -D<name>="<value>" .
```

**Note**: There is no space between the `-D` and the name of the variable. Also, don't forget the trailing "`.`" (the path to your build directory).

If you need to unset a variable (i.e. clear it completely), use the `-U` option

```
cmake -U<name> .
```

Set the `VAR1` variable to "`FOO`".

```console
liam:~/tutorial/build2> cmake -DVAR1="FOO" .
-- Current built type: Release
-- The current value of VAR1 is "FOO"
-- VAR1 is set correctly!
-- The current value of VAR2 is ""
CMake Error at CMakeLists.txt:25 (message):
  You haven't set CMake variable VAR2 to BAR.

      Set VAR2 to "BAR"


-- Configuring incomplete, errors occurred!
See also "/stetson-home/bindle/tutorial/build2/CMakeFiles/CMakeOutput.log".
```

Now it should say that the `VAR2` variable has the wrong value. Set `VAR2` to the proper value.

```console
liam:~/tutorial/build2> cmake -DVAR2="BAR" .
-- Current built type: Release        
-- The current value of VAR1 is "FOO" 
-- VAR1 is set correctly!
-- The current value of VAR2 is "BAR"
-- VAR2 is set correctly!
-- Configuring done 
-- Generating done
-- Build files have been written to: /stetson-home/bindle/tutorial/build2
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile
```

Read the output. It should say that the configuration finished and that CMake generated build files. 

Compile and then run the `part2` executable.

```console
liam:~/tutorial/build2> make
Scanning dependencies of target part2 
[ 50%] Building C object CMakeFiles/part2.dir/part2.c.o 
[100%] Linking C executable part2 
[100%] Built target part2
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile  part2
liam:~/tutorial/build2> ./part2
Hello Part 2!
```

## Setting the build type to Debug

There are some special variables in CMake that are use to control common things like whether the build should be optimized for performance or built for debugging. The variable that controls this is `CMAKE_BUILD_TYPE`. To build a project and optimize for performance, set `CMAKE_BUILD_TYPE` to "`Release`". To build a project for debugging, set  `CMAKE_BUILD_TYPE` to "`Debug`". 

Rerun `cmake` to reprint the state of the build's configuration.

```console
liam:~/tutorial/build2> cmake .
-- Current built type: Release        
-- The current value of VAR1 is "FOO" 
-- VAR1 is set correctly!
-- The current value of VAR2 is "BAR" 
-- VAR2 is set correctly!
-- Configuring done 
-- Generating done
-- Build files have been written to: /stetson-home/bindle/tutorial/build2
```

Read the output. It should say that the current build type is `Release`. Change the build type to `Debug`, recompile, and then run the resulting executable. I'm not going to give the snippet showing the exact commands to use, but if you do it correctly, you should get the following output.

```console
         <omitted commands>	

liam:~/tutorial/build2> ./part2
Hello Part 2! 
This executable was built for debugging!
```

Variables are commonly used for things like setting the build type, specifying an install location, or pointing CMake to a dependency it wasn't able to find automatically. In the next tutorial, I set up the `CMakeLists.txt` in the `Part3/` source code so that CMake won't find NetCDF automatically, and you are going to resolve the error.

## Summary

- Set variables with the `-D` option: `cmake -D<name>="<value>" .`
- The `CMAKE_BUILD_TYPE` variable is used to build for `Release` or `Debug`.