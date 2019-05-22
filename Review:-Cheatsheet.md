### Command usage
See official documentation [here](https://cmake.org/cmake/help/latest/manual/cmake.1.html).

|Action|Command|Description|
|---|---|---|
| Initialize a build directory | `cmake <path to source code>` | Initializes your current working directory as a build directory |
| Set a variable | `cmake -D<var>=<value> .` | Sets variable, `<var>`, to `<value>`|
| Unset a variable | `cmake -U<var> .` | Unsets the variable `<var>`|

### Important variables

| Special variable | Description | Official documentation |
|---|---|:---:|
| `CMAKE_BUILD_TYPE` | Specifies whether the compiled binaries should be optimized (`Release`) or built for debugging (`Debug`)| [Here](https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html) | 
|`CMAKE_PREFIX_PATH` | Specifies additional paths that CMake will search when looking for dependencies | [Here](https://cmake.org/cmake/help/latest/variable/CMAKE_PREFIX_PATH.html)|
| `CMAKE_COLOR_MAKEFILE` | Sets whether or not output will be colorized | [Here](https://cmake.org/cmake/help/latest/variable/CMAKE_COLOR_MAKEFILE.html) |
| `CMAKE_INSTALL_PREFIX` | Specifies where built software will be installed to | [Here](https://cmake.org/cmake/help/latest/variable/CMAKE_INSTALL_PREFIX.html) | 

### General workflow
1. Initialize your build directory with `cmake <path to source code>`
2. Resolve errors with `cmake <arguments> .`
3. Build with `make`
4. Install with `make install`