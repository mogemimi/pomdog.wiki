## Running the tests

### Building under Mac OSX and Xcode

To run all unit tests, use:

```bash
gyp build/unittest.gyp --depth=. -f xcode --generator-output=./build.xcodefiles/
xcodebuild -project build.xcodefiles/build/unittest.xcodeproj
build/build/Release/unittest
```

### Building under Windows and MSVC2015+

To run all unit tests, use:

```bash
gyp build/unittest.gyp --depth=. -f msvs -G msvs_version=2013 --generator-output=./build.msvs/
```

(work in progres... :scream:)
