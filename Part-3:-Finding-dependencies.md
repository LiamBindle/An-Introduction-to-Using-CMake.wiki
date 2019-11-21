## Objectives

This tutorial shows you how to point CMake to a dependency that it failed to find automatically. If you have any suggestions for how I could improve this tutorial, please send me an email or [submit an issue](https://github.com/LiamBindle/Using-CMake-for-Beginners/issues/new)!



**Note**: For this tutorial, you need NetCDF-C and NetCDF-F.

## Pointing CMake to a dependency that wasn't found

When a project has a dependency (e.g. NetCDF), CMake searches your system for that libraries files (i.e. NetCDF's files) that your compilers are going to need when they're compiling the project. If CMake can't find a required dependency's files automatically, it will throw an error saying so. This is an area where CMake shines because how you point CMake to the missing dependency is the same regardless of the dependency or project. Furthermore, when the configuration passes, you confidently know that all of the project's dependencies' file locations are known.

I set up CMake's files in `Part3/` so that CMake won't automatically find NetCDF. To do this I disabled all the paths CMake searches automatically. This tutorial gets you to build the code in `Part3/` so that you can try pointing CMake to a dependency it couldn't find automatically for yourself.

Create and initialize a build directory for the source code in `Part3/` called `build3/`. You should get an error message saying a number of NetCDF files weren't found.

```console
liam:~/tutorial/build3> cmake ../Part3
-- The C compiler identification is Intel 17.0.5.20170817 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works 
-- Detecting C compiler ABI info 
-- Detecting C compiler ABI info - done 
CMake Error at /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:148 (message):


  Couldn't find the following directories files:

      NETCDF_F_LIBRARY: Path to "libnetcdff.so"
      NETCDF_C_LIBRARY: Path to "libnetcdf.so"
      NETCDF_C_INCLUDE_DIR: Directory containing "netcdf.h"
      NETCDF_F90_INCLUDE_DIR: Directory containing "netcdf.mod"
      NETCDF_F77_INCLUDE_DIR: Directory containing "netcdf.inc"



   Set CMAKE_PREFIX_PATH to a semicolon-separated list of directories with these files.



   (missing:  NETCDF_F_LIBRARY NETCDF_C_LIBRARY NETCDF_C_INCLUDE_DIR NETCDF_F90_INCLUDE_DIR NETCDF_F77_INCLUDE_DIR)  
Call Stack (most recent call first):
  /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:388 (_FPHSA_FAILURE_MESSAGE)
  FindNetCDF.cmake:135 (find_package_handle_standard_args)
  CMakeLists.txt:14 (find_package)


-- Configuring incomplete, errors occurred!
See also "/stetson-home/bindle/tutorial/build3/CMakeFiles/CMakeOutput.log".
```

Again, read the output! The error message should say that CMake couldn't find a 5 files related to the NetCDF (which the `Part3/` source code depends on). CMake is trying to find NetCDF by finding `libnetcdff.so`, `libnetcdf.so`, `netcdf.h`, `netcdf.mod`, and `netcdf.inc`. Your error message should say it couldn't find any of these files.

When you get an error message like this, your job is to point CMake to the location of the missing files. Set the `CMAKE_PREFIX_PATH` to a semicolon-separated list of directories that you want CMake to search when it's searching for files.

In practice, if you don't know where the missing files are located on your system, ask your system administrator. For NetCDF, though, we can get this with the `nc-config` and `nf-config` programs. Run `nc-config --prefix` to see where NetCDF-C is installed. Then, list the contents of the `include/` directory.

```console
liam:~/tutorial/build2> nc-config --prefix
/software/netcdf-4.5.0
liam:~/tutorial/build2> ls /software/netcdf-4.5.0/include
netcdf.h  netcdf_mem.h  netcdf_meta.h
```

You should see `netcdf.h` is in the `include/` subdirectory of wherever NetCDF-C is installed. To point CMake to this file, set `CMAKE_PREFIX_PATH` to this file's location.

**Note**: In addition to the paths specified by `CMAKE_PREFIX_PATH`, CMake will also try appending some standard path suffixes like `include/` to each path in `CMAKE_PREFIX_PATH`. Therefore, pointing CMake to `/software/netcdf-4.5.0` or `/software/netcdf-4.5.0/include` should work.

**Note (if the command above errored)**: If NetCDF isn't installed on your machine the command above will give you an error message like `nc-config: command not found`. Assuming you're using Ubunutu, you can quickly install NetCDF with `sudo apt install libnetcdf-dev libnetcdff-dev`.

Run `cmake` and set `CMAKE_PREFIX_PATH` to the where NetCDF-C is installed (i.e. the path given by `nc-config --prefix`).

```console
liam:~/tutorial/build3> cmake -DCMAKE_PREFIX_PATH=/software/netcdf-4.5.0 .
CMake Error at /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:148 (message): 
  

  Couldn't find the following directories files:

      NETCDF_F_LIBRARY: Path to "libnetcdff.so"
      NETCDF_F90_INCLUDE_DIR: Directory containing "netcdf.mod"
      NETCDF_F77_INCLUDE_DIR: Directory containing "netcdf.inc"

  

   Set CMAKE_PREFIX_PATH to a semicolon-separated list of directories with these files.

  

   (missing:  NETCDF_F_LIBRARY NETCDF_F90_INCLUDE_DIR NETCDF_F77_INCLUDE_DIR) 
Call Stack (most recent call first):
  /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:388 (_FPHSA_FAILURE_MESSAGE)
  FindNetCDF.cmake:135 (find_package_handle_standard_args)
  CMakeLists.txt:14 (find_package)


-- Configuring incomplete, errors occurred! 
See also "/stetson-home/bindle/tutorial/build3/CMakeFiles/CMakeOutput.log".
```

Now, the output should say that `libnetcdff.so`, `netcdf.mod`, and `netcdf.inc` are missing. This means that CMake found `netdf.h` and `libnetcdf.so`! You can get the location of your NetCDF-F install with `nf-config --prefix`.

```console
liam:~/tutorial/build3> nf-config --prefix
/software/netcdf-fortran-4.4.4
liam:~/tutorial/build3> cmake -DCMAKE_PREFIX_PATH=/software/netcdf-fortran-4.4.4 .
-- Found NetCDF: /software/netcdf-fortran-4.4.4/lib/libnetcdff.so   
-- Configuring done
-- Generating done 
-- Build files have been written to: /stetson-home/bindle/tutorial/build3
```

Finally, compile and run `part3`.

```console
liam:~/tutorial/build3> make
Scanning dependencies of target part3 
[ 50%] Building C object CMakeFiles/part3.dir/part3.c.o 
[100%] Linking C executable part3 
[100%] Built target part3
liam:~/tutorial/build3> ls
CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile  part3
liam:~/tutorial/build3> ./part3
Hello Part 3! 
NetCDF is linked in this executable!
```

## Summary

- CMake will search the directories specified in `CMAKE_PREFIX_PATH` for files that are used to identify where a dependency is installed

## A useful command

This is just a side note, but here is a useful command for finding files on your system. 

_Recursively search subdirectories for files matching '\<pattern\>' and print their paths._
```
find -L <directories to search> -name '<pattern>'
```
For example
```console
liam:~/tutorial/build3> find -L /software/netcdf* -name 'netcdf.h'
/software/netcdf-4.5.0/include/netcdf.h
liam:~/tutorial/build3> find -L /software/netcdf* -name 'netcdf.mod'
/software/netcdf-fortran-4.4.4/include/netcdf.mod
```
