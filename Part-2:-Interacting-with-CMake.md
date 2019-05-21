Create and initialize a new build directory called `build2/`. The source code for this tutorial is `Part2/`. I set this project up so that you have to set the variable `FOO` equal to "`BAR`".  

```console
liam:~/tutorial/build2> cmake ../Part2
-- The C compiler identification is Intel 17.0.5.20170817
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works 
-- Detecting C compiler ABI info 
-- Detecting C compiler ABI info - done 
-- Current built type: Release
-- The current value of FOO is ""
CMake Error at CMakeLists.txt:17 (message):  
  You haven't set CMake variable FOO to BAR. 

      Set FOO to "BAR"


-- Configuring incomplete, errors occurred!
liam:~/tutorial/build2> ls
CMakeCache.txt  CMakeFiles
```

The output tells us that because the variable `FOO` didn't have a value of "`BAR`", the configuration failed. Also, notice that because the configuration failed no build files were generated (i.e. no Makefiles were created). CMake only generates build files if the configuration passed.

```console
liam:~/tutorial/build2> cmake -DFOO=BAR .
-- Current built type: Release       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done 
-- Generating done
-- Build files have been written to: /data10/bindle/tutorial/build
liam:~/tutorial/build2> cmake .
-- Current built type: Release       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done 
-- Generating done
-- Build files have been written to: /data10/bindle/tutorial/build
```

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

```console
liam:~/tutorial/build2> cmake .
-- Current built type: Release       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build
```

```console
liam:~/tutorial/build2> cmake -DCMAKE_BUILD_TYPE=Debug .
-- Current built type: Debug       
-- The current value of FOO is "BAR" 
-- FOO was set correctly!
-- Configuring done
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build
```

```console
liam:~/tutorial/build2> make
Scanning dependencies of target part2 
[ 50%] Building C object CMakeFiles/part2.dir/part2.c.o 
[100%] Linking C executable part2 
[100%] Built target part2
liam:~/tutorial/build2> ./part2
Hello Part 2! 
This executable was built for debugging!
```