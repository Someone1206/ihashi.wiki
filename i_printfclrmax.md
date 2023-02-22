# `IhashiPrintfClrMax` function

Sets the console color and prints the formatted string then resets the color. The string format specifiers are the same as `printf`

## Syntax
```c
int IhashiPrintfClrMax(
    unsigned int clr, const char* fmt, ...
)
```

## Parameters
**`clr`**

Type: **`unsigned int`**

A combination of color macros `OR(|)`ed together.

Refer to [Macros](./Macros) for a list of macros.

**`str`**

Type: **`const char*`**
A `NULL` terminated `C` string with format specifiers the same as any `printf` function.

**`...`**

The extra parameters required by format of `str`

## Return Values
The length of the final formatted string including `NULL` terminating character and `1 byte` padding.  
So length of string + 2.

## Details
The function uses [`IhashiSetClrMax`](./i_setclrmax) under the hood to print the formatted string in color. Also it uses `vsnprintf` to format the string, therefore, the format specifiers are the same as `printf`.

If function fails to set the color of `str` refer to [`IhashiInit`](./i_init)

## See Also
[`IhashiSetClrMax`](./i_setclrmax),
[`IhashiPrintClr`](./i_printclr),
[`IhashiPrintClrMax`](./i_printclrmax),
[`IhashiPrintfClr`](./i_printfclr)