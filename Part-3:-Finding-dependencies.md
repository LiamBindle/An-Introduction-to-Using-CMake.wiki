## Learning objectives
- Learn to specify the location of a dependency that wasn't found automatically

## Todo

In this section, you will learn to point CMake to a dependency that it wasn't able to find automatically. If a dependency like NetCDF is installed in a standard location, CMake will usually find it. If it fails though, you use the `CMAKE_PREFIX_PATH` variable to specify additional directories for CMake to search.

The source code in `Part3/` depends on NetCDF-C, but I setup the `CMakeLists.txt` in this project so that CMake won't NetCDF automatically.

Create and initialize a build directory for the source code in `Part3/`. You should get an error.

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
See also "/data10/bindle/tutorial/build3/CMakeFiles/CMakeOutput.log".
```

The error message says that CMake failed to find NetCDF. In CMake, dependencies are found by searching for files that are unique to the library. In this case, CMake failed to find `libnetcdff.so`, `libnetcdf.so`, `netcdf.h`, `netcdf.mod`, and `netcdf.inc`. To point CMake to where it can find these files, use the `CMAKE_PREFIX_PATH` which is a semicolon-separated list of directories that CMake will search. 

In practice, if you don't know where the missing files are located on your system, ask your system administrator. For NetCDF, though, we can get this with the `nc-config` and `nf-config` programs. Run `nc-config --prefix` to see where NetCDF-C is installed. Then, list the contents of the `include/` directory.

```console
liam:~/tutorial/build2> nc-config --prefix
/software/netcdf-4.5.0
liam:~/tutorial/build2> ls /software/netcdf-4.5.0
netcdf.h  netcdf_mem.h  netcdf_meta.h
```

The `netcdf.h` file shown in `ls` command above is one of the files CMake said it couldn't find. To point CMake to this file, set `CMAKE_PREFIX_PATH` to this file's location. 

**Note**: In addition to the paths specified by `CMAKE_PREFIX_PATH`, CMake will also try appending some standard path suffixes like `include/` to each path in `CMAKE_PREFIX_PATH`. Therefore, pointing CMake to `/software/netcdf-4.5.0` or `/software/netcdf-4.5.0/include` should work.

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
See also "/data10/bindle/tutorial/build3/CMakeFiles/CMakeOutput.log".
```

Now, the output should say that `libnetcdff.so`, `netcdf.mod`, and `netcdf.inc` are missing. This means that CMake found `netdf.h` and `libnetcdf.so`! You can get the location of your NetCDF-F install with `nf-config --prefix`. 

**Note**: You don't need to specify where NetCDF-C was installed to any longer, so it is perfectly fine to overwrite `CMAKE_PREFIX_PATH`. 

```console
liam:~/tutorial/build3> nf-config --prefix
/software/netcdf-fortran-4.4.4
liam:~/tutorial/build3> cmake -DCMAKE_PREFIX_PATH=/software/netcdf-fortran-4.4.4 .
-- Found NetCDF: /software/netcdf-fortran-4.4.4/lib/libnetcdff.so   
-- Configuring done
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build3
```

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

### Useful commands

Recursively searches all subdirectories for files matching '<pattern>'.
```
find <path to directory to search> -name '<pattern>'
```