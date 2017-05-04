# Table of Contents

- [Disclaimer](#disclaimer)
- [Requirements](#requirements)
- [Setup](#setup)
  * [How to compile](#compilation)
  * [How to install](#installation)
  * [Setup video](#setup-video)
- [Usage](#usage)
- [Documentation](#documentation)
  * [Build Doxygen files](#build-doxygen-files)
- [FAQs](#faqs)
  * [FAQ wiki page](https://github.com/zwimer/znc-selfmsg/wiki/FAQ)

## Disclaimer

This application is written for znc 1.6.4. Unfortunatly, the functions required for this to work for private channels do not yet exist. They will however be implemented in 1.7. Once 1.7 has been released and is stable, adding private message support should be trivial but unil then this will only work for public buffers. If you wish to know how it will be changed once 1.7 is released or wish to do it yourself, click [here](https://github.com/zwimer/znc-selfmsg/wiki/Changes-for-Private-Channels) to visit that page of our wiki.

## Requirements

1. This module __requires__ znc 1.6.4. 
2. The [documentation](#documentation) for this module is provided. However, if you wish to build it to build it yourself, [Doxygen](http://doxygen.org/) 1.8.3 is required.
3. For installation, it is _strongly recommended_ you have znc-buildmod (which you likely have if you built znc from source) unless you wish to compile and link this manually.

## Setup

### Compilation

First clone this repository
```bash
git clone https://github.com/zwimer/znc-selfmsg
```

Next cd into it and call znc-buildmod on SelfMsg.cpp
```bash
cd znc-selfmsg 
znc-buildmod SelfMsg.cpp
```

### Installation 

Relocate the .so file znc-buildmod created to znc's modules folder
```bash
mv ./SelfMsg.so ~/.znc/modules
```

If this fails because no modules folder exists in ~/.znc, simply create it first with
```bash
mkdir ~/.znc/modules
```

## Setup video

![](https://github.com/zwimer/znc-selfmsg/blob/master/ReadMeFiles/Installation.gif)

## Usage

To use this module you must first have znc load it. You can do this easily with the znc module [webadmin](http://wiki.znc.in/Webadmin), which is one of the default modules for znc and likely is already installed. You may also do this with the following command from your irc client:
```
/znc loadmod SelfMsg
```
For more information on how to do this, visit the [znc modules wiki](http://wiki.znc.in/Modules).

## Documentation

Documentation for this module is already built and provided. Furthermore, it is hosted on the gh-pages provided static website [here](https://zwimer.github.io/znc-selfmsg). If you wish to build your own documentation from source, you may do so via [Doxygen](http://doxygen.org/).

### Build Doxygen files

Once Doxygen is installed, to build the documentation, first change the current directory to the top level directory (containing the file: Doxyfile)
```bash
cd znc-selfmsg 
```
From there, simply run the following command
```bash
doxygen Doxyfile
```

## FAQs

To visit out FAQ wiki page, click [here](https://github.com/zwimer/znc-selfmsg/wiki/FAQ)