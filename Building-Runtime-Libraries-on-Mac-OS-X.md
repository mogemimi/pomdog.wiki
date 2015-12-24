>:warning: **TODO: This is the documentation for older version. These sections needs updating for the latest version of the engine.**

## Build requirements

* Mac OS X 10.9 and Xcode 6.3
* Python 2.7+

## Get the sources

First, acquire the source code and all dependencies by cloning the git repository.

```sh
git clone https://github.com/mogemimi/pomdog.git
cd pomdog
python tools/download_dependencies.py
```

Please see [Download Build Dependencies](https://github.com/mogemimi/pomdog/wiki/Download-Build-Dependencies) for more information.

## Generating the Xcode project

Second, you need to generate the Xcode project file (.xcodeproj) using GYP wrapper script:

```sh
python tools/gyp.py build/pomdog.gyp -f xcode
```

## Compiling source code with Xcode

```sh
xcodebuild -project build.xcodefiles/build/pomdog.xcodeproj
```

To build in release mode, use `-configuration` option:

```sh
xcodebuild -project build.xcodefiles/build/pomdog.xcodeproj -configuration Release
```

After a complete build, you will find the "libpomdog.a" and "Pomdog.framework" file in `build/Release` (also `build/Debug`) directory.
