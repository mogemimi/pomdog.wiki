## Build Requirements

* Git
* Python 2.7+
* Mac OS X 10.9+
* Xcode 6.0+ (Apple LLVM 6.0/Clang 3.5)

## Prerequisites

### Cloning

```bash
git clone https://github.com/mogemimi/pomdog.git
```

### Pulling all dependencies using Git

Make sure git is installed. From the root of your engine directory, run:

```bash
cd pomdog
git clone https://github.com/mogemimi/pomdog-third-party.git third-party
git clone https://chromium.googlesource.com/external/gyp.git tools/gyp
```

### Updating all dependencies

```bash
cd pomdog
cd third-party
git pull origin master
cd ../tools/gyp
git pull origin master
```

## How to build

### Building under Mac OS X and Xcode

**1. Generating the Xcode project file**

```bash
tools/gyp/gyp build/TestApp.gyp --depth=. -f xcode --generator-output=./build.xcodefiles/
```

You can also use `gyp` instead of `tools/gyp/gyp`:

```bash
gyp build/TestApp.gyp --depth=. -f xcode --generator-output=./build.xcodefiles/
```

For information on how to install gyp, see [How to Install GYP](https://github.com/mogemimi/pomdog/wiki/How-to-Install-GYP) on the wiki.

**2. Building (Release/Debug)**

```
xcodebuild -project build.xcodefiles/build/TestApp.xcodeproj
```

To build in release mode, use `-configuration` option:

```bash
xcodebuild -project build.xcodefiles/build/TestApp.xcodeproj -configuration Release
```

**3. Running app**

```bash
open build/build/Release/TestApp.app
```
