Stuff that isn't yet implemented are found [here][Not-yet-implemented]

Suggestions for custom functions can be made [here][Custom-Functions]

[Not-yet-implemented]: https://github.com/VesQ/cbEnchanted/wiki/Not-yet-implemented
[Custom-functions]: https://github.com/VesQ/cbEnchanted/wiki/Custom-Functions

## How cbEnchanted differentiates from CoolBasic
Besides using your video card potential to the fullest, there are some areas which you'll find to behave differently on cbEnchanted when compared to the regular CoolBasic. Most of these are not going to change, because they most likely are related to the functional difference between CPU and 3D card powered programs.

* ESC doesn't close the program if there is no DrawScreen
* VSync is always set off
* PutPixel and PutPixel2 work the same way.
  - Without locking the buffer beforehand, these two operations are EXTREMELY slow