>:warning: **TODO: This is the documentation for older version. These sections needs updating for the latest version of the engine.**

## Build requirements

* Git
* Python 2.7+
* Windows >= 10
* Visual Studio 2015+

## Prerequisites

### Cloning

```shell
git clone https://github.com/mogemimi/pomdog.git
```

### Pulling all dependencies using Git

Make sure git is installed. From the root of your engine directory, run:

```shell
cd pomdog
git clone https://github.com/mogemimi/pomdog-third-party.git third-party
git clone --depth=1 https://chromium.googlesource.com/external/gyp.git tools/gyp
```

### Updating all dependencies

Third-party libraries:
```shell
cd third-party
git pull origin master
```

GYP:
```shell
cd tools/gyp
git pull origin master
python setup.py install
```

## Generating project files

Generate visual studio project files:

**PowerShell**

```powershell
python tools\gyp\gyp_main.py test\TestApp\TestApp.gyp `
  --depth=. -f msvs -G msvs_version=2015 `
  --generator-output=build.msvs `
  -Dcomponent=static_library
```

**Windows command prompt (Cmd)**

```cmd
python tools\gyp\gyp_main.py test\TestApp\TestApp.gyp ^
  --depth=. -f msvs -G msvs_version=2015 ^
  --generator-output=build.msvs ^
  -Dcomponent=static_library
```

**Git Bath**
```shell
python tools/gyp/gyp_main.py test/TestApp/TestApp.gyp \
  --depth=. -f msvs -G msvs_version=2015 \
  --generator-output=build.msvs \
  -Dcomponent=static_library
```

You can also use `gyp` instead of `python tools/gyp/gyp_main.py`:

```shell
gyp test/TestApp/TestApp.gyp --depth=. -f msvs \
  -G msvs_version=2015 \
  --generator-output=build.msvs \
  -Dcomponent=static_library
```

For information on how to install gyp, see [How to Install GYP](https://github.com/mogemimi/pomdog/wiki/How-to-Install-GYP) on the wiki.

## Building under MSBuild (Visual Studio 2015)

**PowerShell**

```powershell
$env:Path += ";C:\Program Files (x86)\MSBuild\14.0\Bin"
MSBuild build.msvs\test\TestApp\TestApp.sln /t:Build /p:Configuration=Release
```

**Windows command prompt**

```cmd
set PATH=C:\Program Files (x86)\MSBuild\14.0\Bin;%PATH%
MSBuild build.msvs\test\TestApp\TestApp.sln /t:Build /p:Configuration=Release
```

**Git Bash (MinGW)**

```shell
export PATH="$PATH:/c/Program Files (x86)/MSBuild/14.0/Bin"
MSBuild.exe build.msvs/test/TestApp/TestApp.sln -t:Build -p:Configuration=Release
```

WIP :scream:

## NOTE

|Working Directory|
|:----------------|
|`$(ProjectDir)..\..\..\test\TestApp`|