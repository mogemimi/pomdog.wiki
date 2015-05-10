## Prerequisites

### Cloning unit testing framework

From the root of your engine directory, run:

```shell
git clone --depth=1 git@github.com:srz-zumix/iutest.git third-party/iutest
```

## Running the tests

### Building under Mac OSX and Xcode

To run all unit tests, use:

```shell
gyp test/FrameworkTest/unittest.gyp --depth=. -f xcode --generator-output=build.xcodefiles
xcodebuild -project build.xcodefiles/test/FrameworkTest/unittest.xcodeproj
test/FrameworkTest/build/Release/unittest
```

### Building under Windows and MSVC2015+

To run all unit tests, use:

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

(work in progres... :scream:)
