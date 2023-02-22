# `IhashiPrintClr` function

Sets the console color and prints the string provided, then resets the color back to the original color.

## Syntax
```c
int IhashiPrintClr(unsigned int clr, const char* str);
```

## Parameters
**`clr`**  
Type: **`unsigned int`**  
A combination of color macros `OR(|)`ed together.  
Refer to [Macros](./Macros) for a list of macros.  

**`str`**  
Type: **const char**  
A `NULL` terminated `C`string

## Return Values
|Return Value|Probable cause|  
|:----:|------|
|`EOF`|Error.|
|Any non negative integer|No error|  


## Details
This function sets color of `str` using the [`IhashiSetClr`](./i_setclr), therefore, it will produce similar results across different platforms.

If function fails to set the color of `str` refer to [`IhashiInit`](./i_init)

## See Also
[`IhashiSetClr`](./i_setclr),
[`IhashiPrintClrMax`](./i_printclrmax),
[`IhashiPrintfClr`](./i_printfclr),
[`IhashiPrintfClrMax`](./i_printfclrmax)