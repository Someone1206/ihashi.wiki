# `IhashiSetClrMax` function

Sets the console color, given by the [`clr`](#clr) parameter.  

## Syntax
```c
int IhashiSetClrMax(unsigned int clr)
```

## Parameters
#### `clr`
A combination of color macros `OR(|)`ed together.  
Refer to [Macros](./Macros) for a list of macros.

## Return Values
**On Windows**  
|Return Value|Probable cause|  
|:----:|------|
|`-1`|If the console `HANDLE` is invalid.  Refer to [`IhashiInit`](./i_init)|
|`0`|No error|  

**On Linux**  
Always `0`

## Details
This function aims to use the full potential of the underlying platform. Unlike [`IhashiSetClr`](./i_setclr), this function may provide different results on different platforms based on the [Parameters](#parameters).  
**For Example:**  
```c
IhashiSetClrMax(IFG_ITALICS);
```
May show *italicized* text on **most** Linux environments but will not do so in Windows as it is not supported there by default.