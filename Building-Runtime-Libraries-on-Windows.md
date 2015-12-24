>:warning: **TODO: This is the documentation for older version. These sections needs updating for the latest version of the engine.**

## Build requirements

* Windows 8 and Visual Studio 2015
* Python 2.7+

## Get the sources

First, acquire the source code and all dependencies by cloning the git repository.

```sh
git clone https://github.com/mogemimi/pomdog.git
cd pomdog
python tools/download_dependencies.py
```

Please see [Download Build Dependencies](https://github.com/mogemimi/pomdog/wiki/Download-Build-Dependencies) for more information.

## Generating the Visual Studio project

Second, you need to generate the Visual Studio project files (.sln and .vcxproj) using GYP wrapper script:

```sh
python tools/gyp.py build/pomdog.gyp -f msvs
```

## Compiling source code with MSBuild

**PowerShell**

```powershell
$env:Path += ";C:\Program Files (x86)\MSBuild\14.0\Bin"
MSBuild build.msvs\test\TestApp\TestApp.sln /t:Build /p:Configuration=Release
```

**Git Bash (MinGW)**

```sh
export PATH="$PATH:/c/Program Files (x86)/MSBuild/14.0/Bin"
MSBuild.exe build.msvs/build/pomdog.sln -t:Build -p:Configuration=Release
```

To switch between Debug/Release modes, use the `p:Configuration` option:

```powershell
# PowerShell
/p:Configuration=Debug
/p:Configuration=Release
```

```sh
# Git Bash
-p:Configuration=Debug
-p:Configuration=Release
```

After a complete build, you will find the "libpomdog.lib" file in `build\Release` (also `build\Debug`) directory.
