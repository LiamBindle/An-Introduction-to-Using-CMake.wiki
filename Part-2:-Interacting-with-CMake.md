## Learning objectives
- Learn to set and unset variables
- User variables to configure a build for debugging

## Setting and unsetting variables with `cmake`



Create and initialize a new build directory called `build2/`. The source code for this tutorial is `Part2/`. I set this project up so that you have to set some variables for the configuration to pass.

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
See also "/data10/bindle/tutorial/build2/CMakeFiles/CMakeOutput.log".
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles
```

The output tells us the configuration failed because `VAR1` didn't have a value of `"FOO"`. Also, notice that no build files were generated because the configuration failed. CMake only generates build files (i.e. Makefiles) if the configuration passes.

To resolve the error, the output tells us to set `VAR1` to "FOO". Variables are set with the `-D` option which has the following syntax
```
cmake -D<name>=<value> .
```
**Note:** Don't forget the trailing "`.`" (the path to your build directory).

```console
liam:~/tutorial/build2> cmake -DVAR1=FOO .
-- Current built type: Release
-- The current value of VAR1 is "FOO"
-- VAR1 is set correctly!
-- The current value of VAR2 is ""
CMake Error at CMakeLists.txt:25 (message):
  You haven't set CMake variable VAR2 to BAR.

      Set VAR2 to "BAR"


-- Configuring incomplete, errors occurred!
See also "/data10/bindle/tutorial/build2/CMakeFiles/CMakeOutput.log".
```

Now the output tells us that `VAR1` is set correctly but that the configuration is failing because `VAR2` needs a value of `BAR`.

```console
liam:~/tutorial/build2> cmake -DVAR2=BAR .
-- Current built type: Release        
-- The current value of VAR1 is "FOO" 
-- VAR1 is set correctly!
-- The current value of VAR2 is "BAR"
-- VAR2 is set correctly!
-- Configuring done 
-- Generating done
-- Build files have been written to: /data10/bindle/tutorial/build2
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile
```

Now the output tells us that the configuration finished, and we can see that the build files were created. Now compile and run the `part2` executable.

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

In practice, the general workflow of building software with `cmake` is
1. Create and initialize a build directory
2. Run `cmake` until you successfully configure the build
3. Compile

## Build for debugging

Now, lets use variables to do something useful. Rerun `cmake` to reprint the state of the build's configuration.

```console
liam:~/tutorial/build2> cmake .
-- Current built type: Release       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build
```

The output says the current build type is "`Release`". The variable `CMAKE_BUILD_TYPE` specifies whether the code should be optimized (`CMAKE_BUILD_TYPE=Release`) or built for debugging (`CMAKE_BUILD_TYPE=Debug`). Build `Part2` for debugging. Check that the resulting executable says it was built for debugging.

```console
liam:~/tutorial/build2> cmake -DCMAKE_BUILD_TYPE=Debug .
-- Current built type: Debug       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build
liam:~/tutorial/build2> make
Scanning dependencies of target part2 
[ 50%] Building C object CMakeFiles/part2.dir/part2.c.o 
[100%] Linking C executable part2 
[100%] Built target part2
liam:~/tutorial/build2> ./part2
Hello Part 2! 
This executable was built for debugging!
```