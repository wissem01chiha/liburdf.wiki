| Platform | Compiler            | CMake Version |
|----------|---------------------|---------------|
| Windows  | MSVC 2017           | 3.22.1        |
| Linux    | GCC                | Latest        |
| MacOS    | AppleClang          | Latest        |

Other platforms or compilers have not yet been tested. Please open an issue on [GitHub Issues](https://github.com/wissem01chiha/liburdf/issues) for any suspected bugs.

liburdf currently depends on the following libraries:

- [TinyXML2](https://github.com/leethomason/tinyxml2)
- [loguru](https://github.com/emilk/loguru)
- [Eigen3](https://eigen.tuxfamily.org)
- [cxxopts](https://github.com/jarro2783/cxxopts)
- [assimp](https://github.com/assimp/assimp)

These are mainly for developers or for building language interfaces:

- [pybind11](https://github.com/pybind/pybind11)
- [googletest](https://github.com/google/googletest)

These dependencies are automatically fetched and compiled during the build process, no separate installation is required.
