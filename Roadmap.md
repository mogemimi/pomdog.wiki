## Features

* DirectX 12/Metal based modern graphics API
* Work on DirectX 11 and OpenGL 3.3/4.1

Pomdog is a conformant implementation of Modern Graphics API (ex. Metal, DirectX 12 and Vulkan) specification, currently works on DirectX 11 and OpenGL 3.3/4.1.

> **EDIT (May 26, 2015)** :pencil2:  
> We migrate Pomdog to the new API. Its progress may cause many breaking changes.
> In particular, it (1) changes C++ coding style; (2) removes unused classes; and (3) replaces current DirectX 11/OpenGL 4-based API with DirectX 12/Metal/Vulkan-based API.

## Roadmap

### TODO

* [x] Add `.clang-format`
* [x] Remove japanese comments and UTF-8 BOM from C++ sources
* [ ] **Format new coding style (WIP)**
* [ ] **Migrate to the new API and redesign the game engine (WIP)**
* [ ] Add new samples and tutorials
* [ ] Add tutorial on the GitHub wiki
* [ ] Fix test/example applications
* [ ] Generate API reference with doxygen
* [ ] Use Travis CI
* [ ] Open a public Trello board using roadmapping

### Core

* [x] Direct3D 11 support
* [x] OpenGL 3.3/4.1 support
* [x] OpenAL support
* [x] Mac OS X suport
* [x] Win32 support
* [x] XAudio2 support
* [x] DirectInput support
* [x] Add HLSL custom shader support
* [x] Add Visual Studio 2015 support
* [ ] **Add Windows Universal Apps support (WIP)**
* [ ] **Add DirectX 12 support (WIP)**
* [ ] Add Ogg/Vorbis format support
* [ ] Add XInput support
* [ ] Add Gamepad support for DirectInput and Cocoa
* [ ] Replace OpenAL based AudioEngine with CoreAudio (AudioUnit) on Mac
* [ ] Content pipeline
* [ ] Add WinRT (Windows Store App) support
* [ ] Add Windows Phone (>= 8.0) support
* [ ] Add iOS (>= 8.0) support
* [ ] Add Android (>= 5.0) support
* [ ] Add Vulkan API support
* [ ] Add Metal support

### Experimental Features

* [x] 2D/3D graphics and gameplay
* [x] Entity-Component System (ECS) based runtime architecture
* [x] A fast sprite batch rendering with hardware instancing
* [x] 2D skeletal animation
* [x] 2D animation blending, blending tree, and animation state machine
* [x] Import Spine animation file
* [x] Import MagicaVoxel's VOX file
* [x] Tween animation (easings)
* [x] FXAA
* [x] Image effects (vignette, grayscale, sepia-tone, chromatic aberration...)
* [ ] Reactive scripting and debug with real-time preview
* [ ] Editor support