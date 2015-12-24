>:warning: **TODO: This is the documentation for older version. These sections needs updating for the latest version of the engine.**

## Build requirements

* Clang 3.6 and libc++
* Python 2.7+
* OpenGL 3.3
* OpenAL

For more details about installation of build requirements, please see [Setting Up Development Environment on Ubuntu](Setting-Up-Development-Environment-on-Ubuntu).

## Get the sources

First, acquire the source code and all dependencies by cloning the git repository.

```sh
git clone https://github.com/mogemimi/pomdog.git
cd pomdog
python tools/download_dependencies.py
```

Please see [Download Build Dependencies](https://github.com/mogemimi/pomdog/wiki/Download-Build-Dependencies) for more information.

## Generating Makefiles

Second, you need to generate Makefiles using GYP wrapper script:

```sh
python tools/gyp.py build/pomdog.gyp -f make
```

## Compiling source code

```sh
export CC=clang
export CXX=clang++
export LINK=clang++
export CXXFLAGS="-std=c++14 -stdlib=libc++"
export LDFLAGS="-stdlib=libc++"
make -C build.makefiles
```

To choose build mode, use the `BUILDTYPE="Debug"` or `BUILDTYPE="Release"` option:

```sh
make -C build.makefiles BUILDTYPE="Debug"
make -C build.makefiles BUILDTYPE="Release"
```

After a complete build, you will find the "libpomdog.a" file in `build.makefiles/out/Release/obj.target/build/` (also `build.makefiles/out/Debug/obj.target/build/`) directory.
