# Macros
List of all of the macros required by the users and their functions and values.
## Color Macros
Used to define the color to use by various functions
### Foreground
Modifies foreground color.
|Macro Name|Value|Function|
|:-----:|:-----:|:-----|
|`IFG_BLUE`|`0x0000 0001`|Defines Blue Foreground|
|`IFG_GREEN`|`0x0000 0002`|Defines Green Foreground|
|`IFG_RED`|`0x0000 0004`|Defines Red Foreground|
|`IFG_BLUE_GREEN`|`IFG_BLUE \| IFG_GREEN` (`0x0000 0003`)|Defines Cyan Foreground|
|`IFG_CYAN`|`IFG_BLUE_GREEN` (`0x0000 0003`)|Defines Cyan Foreground|
|`IFG_PURPLE`|`IFG_BLUE \| IFG_RED` (`0x0000 0005`)|Defines Purple Foreground|
|`IFG_MAGENTA`|`IFG_PURPLE` (`0x0000 0005`)|Defines Purple Foreground|
|`IFG_YELLOW`|`IFG_RED \| IFG_GREEN` (`0x0000 0006`)|Defines Yellow Foreground|
|`IFG_WHITE`|`IFG_RED \| IFG_BLUE \| IFG_GREEN` (`0x0000 0007`)|Defines White Foreground|
|`IFG_BLACK`|`0x0000 0008`|Defines Black Foreground|
|`IFG_GREY`|`0x0000 0400`|Defines Grey Foreground, overrides all other color combinations|
|`IFG_GRAY`|`IFG_GREY` (`0x0000 0400`)|Defines Grey Foreground, overrides all other color combinations|
|`IFG_INTENSE`|`0x0000 0800`|Defines Foreground Intensity|
### Background
Modifies background color.
|Macro Name|Value|Function|
|:-----:|:-----:|:-----|
|`IBG_BLUE`|`0x0001 0000`|Defines Blue Background|
|`IBG_GREEN`|`0x0002 0000`|Defines Green Background|
|`IBG_RED`|`0x0004 0000`|Defines Red Background|
|`IBG_BLUE_GREEN`|`IBG_BLUE \| IBG_GREEN` (`0x0003 0000`)|Defines Cyan Background|
|`IBG_CYAN`|`IBG_BLUE_GREEN` (`0x0003 0000`)|Defines Cyan Background|
|`IBG_PURPLE`|`IBG_BLUE \| IBG_RED` (`0x0005 0000`)|Defines Purple Background|
|`IBG_MAGENTA`|`IBG_PURPLE` (`0x0005 0000`)|Defines Purple Background|
|`IBG_YELLOW`|`IBG_RED \| IBG_GREEN` (`0x0006 0000`)|Defines Yellow Background|
|`IBG_WHITE`|`IBG_RED \| IBG_BLUE \| IBG_GREEN` (`0x0007 0000`)|Defines White Background|
|`IBG_BLACK`|`0x0008 0000`|Defines Black Background|
|`IBG_GREY`|`0x0000 2000`|Defines Grey Background, **overrides all other color combinations**|
|`IBG_GRAY`|`IBG_GREY` (`0x0000 2000`)|Defines Grey Background, **overrides all other color combinations**|
|`IBG_INTENSE`|`0x0000 8000`|Defines Background Intensity|
### Text Modifiers
Modifies the text.
|Macro Name|Value|Function|
|:-----:|:-----:|:-----|
|`IFG_NORMAL`|`0x0000 0000`|Normal Foreground text|
|`IFG_BOLD`|`0x0100 0000`|Bold Foreground Text|
|`IFG_FAINT`|`0x0200 0000`|Faint Foreground Text|
|`IFG_ITALICS`|`0x0300 0000`|Italic  Foreground Text|
|`IFG_UNDERLINE`|`0x0400 0000`|Underlined Foreground Text|
|`IFG_UNDERLINED`|`IFG_UNDERLINE` (`0x0400 0000`)|Underlined Foreground Text|
### Color Modifiers
Modifies color.
|Macro Name|Value|Function|
|:----:|:----:|:----|
|`IFG_CLR_NORM`|`0x4000 0000`|Preserves Foreground color|
|`IBG_CLR_NORM`|`0x8000 0000`|Preserves Background color|
|`ICLR_NORMAL`|`IFG_CLR_NORM \| IBG_CLR_NORM`|Preserves both colors|

## Optimization Macros
These macros allow access to the global variables used by `ihashi`.

You can use these variables to make your project more optimized by using whatever is already there, instead of recalling system functions and allocating extra memory.

`IHASHI_PLATFORM_OPTIMISE`

The macro gives you access to:
 * On Windows:

|Datatype|Name|Details|
|-----:|:-----:|:-----|
|`HANDLE`|`ihashiConsoleHandle`|`HANDLE` to the `STD_OUTPUT_HANDLE`|
|`DWORD`|`ihashiConsoleState`|The color attributes of the handle|

 * On Linux:

|Datatype|Name|Details|
|-----:|:-----:|:-----|
|`char`|`ihashiClrCode[20]`|buffer to store the color code|



### Usage
Before including `ihashi` define the macro.
```c
#define IHASHI_PLATFORM_OPTIMISE
#include <ihashi.h>
```
It is recommended to put this in a separate file so that you don't need to redefine the macro every time you want to use the header.