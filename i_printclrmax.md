# `IhashiPrintClrMax` function

Sets the console color and prints the string provided, then resets the color back to the original color.

## Syntax
```c
int IhashiPrintClrMax(unsigned int clr, const char* str);
```

## Parameters
**`clr`**  
Type: **`unsigned int`**  
A combination of color macros `OR(|)`ed together.  
Refer to [Macros](./Macros) for a list of macros.  

**`str`**  
Type: **`const char*`**  
A `NULL` terminated `C`string

## Return Values
|Return Value|Probable cause|  
|:----:|------|
|`EOF`|Error|
|Any non negative integer|No error|  


## Details
The function sets the color of `str` using the [`IhashiSetClrMax`](./i_setclrmax), i.e. it may produce different results across different platforms.

If function fails to set the color of `str` refer to [`IhashiInit`](./i_init)


## See Also
[`IhashiSetClrMax`](./i_setclrmax),
[`IhashiPrintClr`](./i_printclr),
[`IhashiPrintfClr`](./i_printfclr),
[`IhashiPrintfClrMax`](./i_printfclrmax)