## Concept

The goal of this project is not "write once, run anywhere"
but different approaches to multi-platform development of game applications.


## Dependencies

### Compile-time and runtime dependencies

* zlib
* libpng
* GLEW (Windows + OpenGL, Linux)

### Build tools

* Python
* GYP

## Supported backends

### Mac OS X

* Cocoa + OpenGL 3.3/4.1
* (WIP) X11 (XQuartz) + OpenGL 2.1
* (WIP) Gamepad: IOKit (IOHIDManager)
* Audio: OpenAL
* (WIP) Audio: CoreAudio/AudioUnit Toolkit

### Win32

* Win32 + OpenGL 3.3/4.1
* Win32 + DirectX 11
* (WIP) Gamepad: DirectInput 8
* (WIP) Gamepad: XInput
* Audio: XAudio

### Ubuntu (Linux)

* (WIP) X11 + OpenGL 2.1
* (WIP) Gamepad: Linux kernel
* (WIP) Audio: OpenAL
* (WIP) Qt + Ubuntu SDK

### Windows Store App/Universal Windows App

* (WIP) WinRT + DirectX 11
