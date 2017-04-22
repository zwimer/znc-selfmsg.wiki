# Table of Contents

- [FAQs](#faqs)
  * [This won't work with every mod. Why?](#this-wont-work-with-every-mod-why)
  * [Some mods don't work with this. Why?](#some-mods-dont-work-with-this-why)

# FAQs

### How do I setup and install this module?

### This won't work with every mod. Why?

This module sometimes won't work with other mods. Unfortunately, if another mod is dependent upon the data that this mod alters (the buffer that the user receives and contains *now* their own messages) then it is possible there may be unpredictable results. Unfortunately there is no solution to this other than to disable the mods that this mod is having problems with.

### Some mods don't work with this. Why?

Not every module will work with this module. Unfortunately, if another mod is dependent upon the data that this mod alters (the buffer that the user receives and contains *now* their own messages) then it is possible there may be unpredictable results. Unfortunately there is no solution to this other than to disable the mods that this mod is having problems with.

### What ZNC Version do I need to run this module?

This module requires ZNC version 1.6.4 to work.

### Will this work with private messages?

No, this module, as it is currently, will only work for public channel buffers. However, once a stable version of ZNC 1.7 is released we will change this module to work for private message buffers as well. For more information about this, please visit our [Changes for Private Channel](https://github.com/zwimer/znc-selfmsg/wiki/Changes-for-Private-Channels) wiki page.
