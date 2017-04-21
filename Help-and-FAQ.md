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
  * [Builld Oxygen files](#build-doxygen-files)
- [FAQs](#faqs)
  * [This doesn't work with other mods] TODO

## Disclaimer

This application is written for znc 1.6.4. Unfortunatly, the functions required for this to work for private channels do not yet exist. They will however be implemented in 1.7. Once 1.7 has been released and is stable, adding private message support should be trivial but unil then this will only work for public buffers. If you wish to know how it will be changed once 1.7 is released or wish to do it yourself, click [here](https://github.com/zwimer/znc-selfmsg/wiki/Changes-for-Private-Channels) to visit that page of our wiki.

## Requirements

1. This module __requires__ znc 1.6.4. 
2. To build the [documentation](#documentation) for this module, [Doxygen](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjl8PCJsLbTAhUM6iYKHQ0pATIQFgglMAA&url=http%3A%2F%2Fwww.doxygen.org%2F&usg=AFQjCNGA9Lo4ZIKrHHGjIDEkdj4xC96cGQ&sig2=Fymh2euoLN568tTGaPP2fQ) 1.8.3 is required.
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