> :warning: **This is the documentation for older version. Please see the new documentation [Setting Up Development Environment on Ubuntu](https://github.com/mogemimi/pomdog/blob/master/docs/Setting-Up-Development-Environment-on-Ubuntu.md) instead.**

## Requirements

* Ubuntu 15.10 and later

## Setup environment

#### Installing Git

```sh
sudo apt-get install git
```

#### Installing Clang and "libc++"

```sh
sudo apt-get install clang libc++-dev
```

#### Installing OpenGL and OpenAL utilities

```sh
# Installing OpenGL utilities
sudo apt-get install mesa-common-dev libglu1-mesa-dev freeglut3-dev

# Installing OpenAL utilities
sudo apt-get install libopenal1 libopenal-dev
```

## Check your OpenGL version

```sh
sudo apt-get install mesa-utils
glxinfo | grep "OpenGL version"
```

## Docker image and Dockerfile

Please see:

* <https://github.com/mogemimi/ubuntu-gamedev-docker>
* <https://hub.docker.com/r/mogemimi/ubuntu-gamedev-wercker/>
