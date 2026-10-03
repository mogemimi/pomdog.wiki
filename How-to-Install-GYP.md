> Note:
>
> 1. For the latest Pomdog documentation, see the [docs directory in the Pomdog repository](https://github.com/mogemimi/pomdog/tree/main/docs).
> 2. Pomdog now uses [CMake for project generation](https://github.com/mogemimi/pomdog/blob/main/docs/developing-pomdog-game-engine.md) and no longer uses GYP.
> 3. The original GYP instructions below are preserved because many other projects, including Mozilla's open source projects, refer to this page.

Pomdog need a [Generate Your Projects (GYP)](https://code.google.com/p/gyp/) to build library and apps.

## Requirements

* Git
* Python 2.7+ (GYP does not support Python 3, at the moment)

## (Prerequisites) Installing setuptools

```shell
wget https://bootstrap.pypa.io/ez_setup.py -O - | python - --user
```

For details, please see https://pypi.python.org/pypi/setuptools#unix-wget.

## Installing GYP

First, install GYP from https://chromium.googlesource.com/external/gyp/.  
From the root of your engine directory, run:

```shell
cd pomdog
git clone https://chromium.googlesource.com/external/gyp.git tools/gyp
```

Second, run `setup.py`.

To install globally with gyp (Linux/Mac):

```shell
cd tools/gyp
[sudo] python setup.py install
```

On Windows systems you can do:

```shell
cd tools/gyp
python setup.py install
```

Finally, check if `gyp` is installed.

Linux and Mac:

```shell
which gyp
```
