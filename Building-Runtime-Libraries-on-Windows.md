## Build requirements

* Windows 10
* Python 2.7+
* Visual Studio 2017
* [MSBuild 15.0](https://www.visualstudio.com/downloads/)
  * Please see this link: [How can I install the VS2017 version of msbuild on a build server without installing the IDE?](https://stackoverflow.com/questions/42696948/how-can-i-install-the-vs2017-version-of-msbuild-on-a-build-server-without-instal)

## Get the sources

First, acquire the source code and all dependencies by cloning the git repository.

```sh
git clone https://github.com/mogemimi/pomdog.git
cd pomdog
git submodule update --init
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
$env:Path += ";${env:ProgramFiles(x86)}\Microsoft Visual Studio\2017\BuildTools\MSBuild\15.0\Bin"
MSBuild build.msvs\test\TestApp\TestApp.sln /t:Build /p:Configuration=Release
```

**Git Bash (MinGW)**

```sh
export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/2017/BuildTools/MSBuild/15.0/Bin"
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
