# Getting Started!

To use `ihashi` you need to decide whether you want to use the static library or the dynamic counterpart.  
Since the library is small (In my opinion), it is recommended to use the static library.  
You can access the pre-compiled library binaries or compile them for yourself. Again compiling for yourself is recommended.

## Setting Up
Getting the binaries and the header.  

### Getting The Library
If you want to compile the library for yourself, follow the following steps:
#### Prerequisites
 * Python
 * CLI
 * GNU Make
 * GNU C Compiler (gcc)
 * GNU Archiver (ar)

#### Windows
1. Clone the repository locally:
```
git clone https://github.com/Someone1206/ihashi.git --depth=1
```
2. Browse to the repository in through a Command Line Interface (Windows Command Prompt / PowerShell / Cygwin)
3. Run build.py with the suitable options.  
For a list of help option
```
python .\build.py help
```
We recommend:
```
python .\build.py rel dbg sta dyn
```
This builds Release and Debug static and dynamic libraries, found in `libs` directory. The following structure is followed:
* `libs`
  * `win32`
    * `debug`
      * `libihashi.a`  # static library
      * `libihashi.so` # dynamic library
    * `rel`
      * `libihashi.a`  # static library
      * `libihashi.so` # dynamic library

#### Linux
1. Clone the repository locally:
```
git clone https://github.com/Someone1206/ihashi.git --depth=1
```
2. Browse to the repository in through a Command Line Interface
3. Run build.py with the suitable options.  
For a list of help option
```
python .\build.py help
```
We recommend:
```
python .\build.py rel dbg sta dyn
```
This builds Release and Debug static and dynamic libraries, found in `libs` directory. The following structure is followed:
* `libs`
  * `linux` or `linux2`
    * `debug`
      * `libihashi.a`  # static library
      * `libihashi.so` # dynamic library
    * `rel`
      * `libihashi.a`  # static library
      * `libihashi.so` # dynamic library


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
    IhashiPrintfClr(IFG_BLUE | IBG_PURPLE, "Hewwo World!\n");
    // printf Hewwo World! in
    // BLUE foreground
    // and PURPLE/MAGENTA background

    return 0;
}
```


It's that simple!


## Compilation
If you want to compile the above program use:
```
gcc omg.c -o omg -lihashi -I<folder where ihashi.h is, if it is not in your system path>
```
