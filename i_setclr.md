# `IhashiSetClr` function

Sets the console color, given by the [`clr`](#clr) parameter.

## Syntax
```c
int IhashiSetClr(unsigned int clr)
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
This function aims at providing **similar** results across different platforms. If some feature is available on one but not on the other, this will ignore that feature for both of them.
**For Example:**
```c
IhashiSetClr(IFG_ITALICS);
```
Will show **un-italicized (normal) text on both Windows and Linux** because *italics* might be supported on most Linux distributions but is unavailable on Windows console by default.

## See Also
[`IhashiSetClrMax`](./i_setclrmax)