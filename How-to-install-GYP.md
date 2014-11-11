Pomdog need a [Generate Your Projects (GYP)](https://code.google.com/p/gyp/) to build library and apps.

## Requirements

* Git
* Python 2.7+

## Installing GYP

First, install GYP from https://chromium.googlesource.com/external/.  
From the root of your engine directory, run:

```bash
cd pomdog
git clone https://chromium.googlesource.com/external/gyp.git tools/gyp
```

Second, run ```setup.py```.

To install globally with gyp (Linux/Mac):

```bash
cd tools/gyp
[sudo] python setup.py install
```

On Windows systems you can do:

```bash
cd tools/gyp
python setup.py install
```

Finally, check if `gyp` is installed.

Linux and Mac:

```bash
which gyp
```
