## Prerequisites

#### Build requirements

* Git
* Python 2.7
* Xcode 6.3 (Mac)
* Visual Studio 2015 (Windows)
* Clang 3.6 (Linux)

#### Cloning unit testing framework

First, you need to download build dependencies and unit testing framework.

```sh
cd path/to/pomdog
python tools/download_dependencies.py
```

Please see [Download Build Dependencies](https://github.com/mogemimi/pomdog/wiki/Download-Build-Dependencies) for more details.

## Build and run the unit tests on Linux

```sh
# Generate Makefiles
python tools/generate_projects.py

# Compiling source code
export CC=clang
export CXX=clang++
export LINK=clang++
export CXXFLAGS="-std=c++14 -stdlib=libc++"
export LDFLAGS="-stdlib=libc++"
make -C build.makefiles

# Run the unit tests
build.makefiles/out/Release/unittest
```

## Build and run the unit tests on Mac OS X

To run all unit tests, use:

```sh
# Generating Xcode project files
python tools/gyp_main.py test/FrameworkTest/unittest.gyp --depth=. -f xcode --generator-output=build.xcodefiles

# Compiling source code
xcodebuild -project build.xcodefiles/test/FrameworkTest/unittest.xcodeproj

# Run the unit tests
test/FrameworkTest/build/Release/unittest
```

## Build and run the unit tests on Windows

#### 1. Generate project files

**PowerShell**
```powershell
python tools\gyp\gyp_main.py test/FrameworkTest/unittest.gyp `
  --depth=. -f msvs -G msvs_version=2015 --generator-output=build.msvs
```

**Git Bash (MinGW)**
```sh
python tools/gyp/gyp_main.py test/FrameworkTest/unittest.gyp \
  --depth=. -f msvs -G msvs_version=2015 --generator-output=build.msvs
```

#### 2. Build using MSBuild

**PowerShell**
```powershell
$msbuild = "${env:ProgramFiles(x86)}\MSBuild\14.0\Bin\MSBuild.exe"
$solution = 'build.msvs\test\FrameworkTest\unittest.sln'
$options = '/t:Build', '/p:Configuration=Release'
& $msbuild $solution $options
```

**Git Bash (MinGW)**
```sh
export MSBUILD="/c/Program Files (x86)/MSBuild/14.0/Bin/MSBuild.exe"
"$MSBUILD" build.msvs/test/FrameworkTest/unittest.sln -t:Build -p:Configuration=Release
```

#### 3. Run

To run all unit tests, use:

**PowerShell**
```powershell
build.msvs\test\FrameworkTest\Release\unittest
```

**Git Bash (MinGW)**
```sh
build.msvs/test/FrameworkTest/Release/unittest.exe
```
