# `IhashiSetClr` function
---
Sets the console color, given by the `[clr](#clr)` parameter.

## Syntax
```c
int IhashiSetClr(unsigned int clr)
```

## Parameters
#### `clr`
A combination of color macros `OR(|)`ed together.  
Refer to [Macros](./Macros.md) for a list of macros.

## Details
**On Windows**  
|--------|--------|
|`-1`|If the console `HANDLE` is invalid.  Refer to `[IhashiInit](./i_init.md)`|
|`0`|No error|
|-----|-----|


**On Linux**
Always `0`