# Help and FAQs

## Table of Contents

- [Disclaimer](#disclaimer)
- [Requirements](#requirements)
- [Setup](#setup)
  * [How to compile](#compilation)
  * [How to install](#installation)
- [Usage](#usage)
  * [Usage example](#usage-example)
- [Documentation](#documentation)
  * [Build Doxygen files](#build-doxygen-files)
- [FAQs](#faqs)
  * [This won't work with every mod. Why?](#this-wont-work-with-every-mod-why)
  * [Some mods don't work with this. Why?](#some-mods-dont-work-with-this-why)

## Disclaimer

This application is written for znc 1.6.4. Unfortunatly, the functions required for this to work for private channels do not yet exist. They will however be implemented in 1.7. Once 1.7 has been released and is stable, adding private message support should be trivial but unil then this will only work for public buffers. If you wish to know how it will be changed once 1.7 is released or wish to do it yourself, click [here](https://github.com/zwimer/znc-selfmsg/wiki/Changes-for-Private-Channels) to visit that page of our wiki.

## Requirements

1. This module __requires__ znc 1.6.4. 
2. To build the [documentation](#documentation) for this module, [Doxygen](http://doxygen.org/) 1.8.3 is required.
  - If you wish to see the documentation without using Doxygen, most of the documentation is build from the comments within SelfMsg.cpp
3. For installation, it is _strongly recommended_ you have znc-buildmod (which you likely have if you built znc from source) unless you wish to compile and link this manually.

## Setup

### Compilation

First clone this repository
Then git clone this repository
```bash
git clone https://github.com/zwimer/znc-selfmsg
```

Next cd into it and call znc-buildmod on selfmsg.cpp
```bash
cd znc-selfmsg 
znc-buildmod selfmsg.cpp
```

### Installation 

Relocate the .so file znc-buildmod created to znc's modules folder
```bash
mv ./selfmsg.so ~/.znc/modules
```

If this fails because no modules folder exists in ~/.znc, simply create it first with
```bash
mkdir ~/.znc/modules
```

## Usage

To use this module you must first have znc load it. You can do this easily with the znc module [webadmin](http://wiki.znc.in/Webadmin), which is one of the default modules for znc and likely is already installed. You may also do this with the following command from your irc client:
```
/znc loadmod SelfMsg
```
For more information on how to do this, visit the [znc modules wiki](http://wiki.znc.in/Modules).

### Usage example

TODO

## Documentation]

For developers, additional documentation of this class, the helper classes used, and more is provided and can be build via Doxygen. If you do not have Doxygen, click [here](http://doxygen.org/) to get it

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

### This won't work with every mod. Why?

This module sometimes won't work with other mods. Unfortunately, if another mod is dependent upon the data that this mod alters (the buffer that the user receives and contains *now* their own messages) then it is possible there may be unpredictable results. Unfortunately there is no solution to this other than to disable the mods that this mod is having problems with

### Some mods don't work with this. Why?

This module sometimes won't work with other mods. Unfortunately, if another mod is dependent upon the data that this mod alters (the buffer that the user receives and contains *now* their own messages) then it is possible there may be unpredictable results. Unfortunately there is no solution to this other than to disable the mods that this mod is having problems with
