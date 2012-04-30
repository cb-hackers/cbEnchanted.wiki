Stuff that isn't yet implemented are found [here][Not-yet-implemented]

Suggestions for custom functions can be made [here][Custom-Functions]

[Not-yet-implemented]: https://github.com/VesQ/cbEnchanted/wiki/Not-yet-implemented
[Custom-functions]: https://github.com/VesQ/cbEnchanted/wiki/Custom-Functions

## How cbEnchanted differentiates from CoolBasic
Besides using your video card potential to the fullest, there are some areas which you'll find to behave differently on cbEnchanted when compared to the regular CoolBasic. Most of these are not going to change, because they most likely are related to the functional difference between CPU and 3D card powered programs or they are improved versions.

* ESC doesn't close the program if there is no DrawScreen
* VSync is always set off. It is up to your graphics driver to force VSync, or you as a programmer to set proper Framelimit.
* PutPixel and PutPixel2 work the same way.
  - Without locking the buffer beforehand, these two operations are EXTREMELY slow
* cbE doesn't throw Memory access violation.
  - We plan to do checks for all possible errors and then report it with accurate error messages. The error messages can't have line numbers associated with them, though, as cbE doesn't have any clue about the structure of your human-readable source code.
  - If we haven't made the error check yet, the program will crash silently.
     * Although debug builds might get assertion errors beforehand. Please report your errors to us so we can fix the code!
  - Although if we HAVE made the error check, you will have the option to continue executing your program. We'll do our best to ensure your program will still work, even though some errors might have happened.
* Print and Write output goes to the console, not the program window. This is by design.