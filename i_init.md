# `IhashiInit` function
---
Initializes context used by `ihashi`.

## Syntax
```c
int IhashiInit()
```

## Parameters
**None**

## Return Value
`0` --- Always returns 0

## Details
For Windows, this function initializes the context which include storing the console color information **at the time this function was called** and stores the console `HANDLE`.  
For Linux, this function does nothing...  

For all purposes it is recommended calling this function at the beginning, to maintain cross-platform compatibility.