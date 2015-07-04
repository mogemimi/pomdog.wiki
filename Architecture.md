## Concept

The goal of this project is not "write once, run anywhere"
but different approaches to multi-platform development of game applications.

## Overview

![Architecture Overview](images/RenderSystem-Architecture-Overview.png)

## Supported platforms

Pomdog is available on the following platforms:

* Mac OS X
* Windows Desktop (OpenGL, DirectX 11 and DirectX 12)

>**Note: Support Windows 8 Desktop and Windows Store**  
>Pomdog will support development of Windows 8 Desktop and Windows Store apps;
>however, Visual C++ Compiler (2015 RC) doesn't completely support C++14.

#### Runtime requirements

* Mac OS X 10.9 and higher
* Windows 8 and higher
* Direct3D 11 and 11.1
* Direct3D 12 (preliminary)
* OpenGL 4

#### Build requirements

* Xcode 6.3+ (Apple LLVM 6.1 based on Clang 3.6)
* Visual Studio 2015+
* Python 2.7 (Python 3 is not supported yet, for running the [GYP](https://github.com/mogemimi/pomdog/wiki/How-to-Install-GYP))

## Dependencies

#### Build tools

* GYP (Generate Your Projects)

#### Compile-time and runtime dependencies

* zlib
* libpng
* GLEW (for Linux, X11 and Windows Desktop + OpenGL)

#### External runtime dependencies

* RapidJSON
* stb
* UTF8-CPP

#### Dependencies to compile and run the unit tests

* iutest

## Supported backends

#### Mac OS X

* Cocoa + OpenGL 3.3/4.1
* (WIP) X11 (XQuartz) + OpenGL 2.1
* (WIP) Gamepad: IOKit (IOHIDManager)
* Audio: OpenAL
* (WIP) Audio: CoreAudio/AudioUnit Toolkit

#### Win32

* Win32 + OpenGL 3.3/4.1
* Win32 + Direct3D 11
* (WIP) Win32 + Direct3D 12
* (WIP) Gamepad: DirectInput 8
* (WIP) Gamepad: XInput
* Audio: XAudio

#### Ubuntu (Linux)

* (WIP) X11 + OpenGL 2.1
* (WIP) Gamepad: Linux kernel
* (WIP) Audio: OpenAL
* (WIP) Qt + Ubuntu SDK

#### Windows Store App/Universal Windows App

* (WIP) WinRT + Direct3D 11
* (WIP) WinRT + Direct3D 12

## Supported third-party editors (experimental features)

* MagicaVoxel
* Spine
* TexturePacker
* LibGDX Hiero
