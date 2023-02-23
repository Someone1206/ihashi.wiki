# Getting Started!

To use `ihashi` you need to decide whether you want to use the static library or the dynamic counterpart.  
Since the library is small (In my opinion), it is recommended to use the static library.  
You can access the pre-compiled library binaries or compile them for yourself. Again compiling for yourself is recommended.

## Setting Up
Getting the binaries and the header.  

## Hewwo World!
The standard exercise!

Firstly, include the header (Yes, Only one!):
```c
#include <ihashi.h>
```
Add the `main`:
```c
int main(int argc, char const *argv[])
{
    return 0;
}
```
Then Initialize `ihashi` by:
```c
    IhashiInit();
```
Lastly Add:
```c
    IhasiPrintfClr(IFG_BLUE | IBG_PURPLE, "Hewwo World!");
```

The Code in its Entirety with comments:
```c
#include <ihashi.h> // include ihashi

int main(int argc, char const *argv[])
{
    IhashiInit(); // initialize ihashi context
    IhasiPrintfClr(IFG_BLUE | IBG_PURPLE, "Hewwo World!");
    // printf Hewwo World! in
    // BLUE foreground
    // and purple/magenta background

    return 0;
}
```


It's that simple!