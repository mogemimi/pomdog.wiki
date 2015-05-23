## Prerequisites

* Git
* Python
* Xcode (Mac)
* Visual Studio 2015 (Windows)

### Cloning unit testing framework

From the root of your engine directory, run:

```shell
git clone --depth=1 git@github.com:srz-zumix/iutest.git third-party/iutest
```

## Build and run the unit tests on Mac OS X

To run all unit tests, use:

```shell
gyp test/FrameworkTest/unittest.gyp --depth=. -f xcode --generator-output=build.xcodefiles
xcodebuild -project build.xcodefiles/test/FrameworkTest/unittest.xcodeproj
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
```shell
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
```shell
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
```shell
build.msvs/test/FrameworkTest/Release/unittest.exe
```