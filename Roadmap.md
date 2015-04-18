## Roadmap

> **EDIT (May 26, 2015)** :pencil2:  
> We migrate Pomdog to the new API. Its progress may cause many breaking changes.
> In particular, it (1) changes C++ coding style; (2) removes unused classes; and (3) replaces current DirectX 11/OpenGL 4-based API with DirectX 12/Metal/Vulkan-based API.

### TODO

* [x] Add `.clang-format`
* [x] Remove japanese comments and UTF-8 BOM from C++ sources
* [x] Format new coding style
* [ ] **Migrate to the new API and redesign the game engine (WIP)**
* [x] Add Win32 empty project to quickstart
* [ ] Add new samples and tutorials
* [ ] Add tutorial on the GitHub wiki
* [ ] Fix test/example applications
* [ ] Generate API reference with doxygen
* [x] Use Travis CI
* [x] Add [Gitter](https://gitter.im/mogemimi/pomdog) chat
* [x] Open a public [Trello](https://trello.com/b/lqd3nwrK/pomdog-game-engine) board using roadmapping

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
* [ ] :fire: :fire: **Add DirectX 12 support (WIP)** :fire: :fire:
* [ ] Add Windows Universal Apps support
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