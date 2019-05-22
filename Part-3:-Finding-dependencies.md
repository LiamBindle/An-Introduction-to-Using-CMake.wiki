### Learning objectives
- Learn to specify the location of a dependencies that wasn't found automatically

```console
liam:~/tutorial/build3> cmake ../Part3
-- The C compiler identification is Intel 17.0.5.20170817 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc 
-- Check for working C compiler: /software/parallel_studio_xe_2017_update5/bin/icc -- works 
-- Detecting C compiler ABI info 
-- Detecting C compiler ABI info - done 
CMake Error at /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:148 (message):  
  Could NOT find NetCDF (missing: NETCDF_LIBRARIES NETCDF_INCLUDE_DIRS)
Call Stack (most recent call first):
  /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:388 (_FPHSA_FAILURE_MESSAGE) 
  FindNetCDF.cmake:126 (find_package_handle_standard_args)
  CMakeLists.txt:14 (find_package)


-- Configuring incomplete, errors occurred!
See also "/data10/bindle/tutorial/build3/CMakeFiles/CMakeOutput.log".
```


```console
liam:~/tutorial/build2> nc-config --prefix
/software/netcdf-4.5.0
```

```console
liam:~/tutorial/build3> cmake -DCMAKE_PREFIX_PATH=/software/netcdf-4.5.0 .
-- Found NetCDF: /software/netcdf-4.5.0/lib/libnetcdf.so   
-- Configuring done 
-- Generating done 
-- Build files have been written to: /data10/bindle/tutorial/build3
```

```console
liam:~/tutorial/build3> cmake .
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