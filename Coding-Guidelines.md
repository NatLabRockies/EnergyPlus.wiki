# Introduction

This is the preliminary EnergyPlus C++ coding guidelines. It is likely that this will evolve and grow considerably over time.

# Source Files
* Header file names have a .hh extension
* Source file names have a .cc extension
* Header and source files (we call these both "source" files in some contexts) have Linux-style (\n) line terminators (dos2unix can convert to this)

# Source Structure

## Header Files
* Header files have include guards wrapping the whole file of the form
```cpp
#ifndef NamespaceName_FileName_hh_INCLUDED
#define NamespaceName_FileName_hh_INCLUDED
...
#endif
```

## Source Files



# Includes

* Includes must be complete and minimal:
  * Headers should include everything they need so that they can be compiled
  * Headers should not include anything they don't need: forward declarations or forward declaration headers should be used instead of full headers wherever they suffice
* Includes should be grouped by category in this order and with these comments:
```cpp
// Some_Specialize_Package Headers
...
// ObjexxFCL Headers
...
// EnergyPlus Headers
...
```
* A .cc file should include its own header file first in the EnergyPlus Headers section
* A .hh file should include any base header(s) first in the EnergyPlus Headers section

# Namespaces

* namespaces are normally given lowercase names
* No extra indentation in namespaces
* namespaces are marked like this:
```cpp
namespace thing1 {
namespace thing2 {
...
} // thing2
} // thing1
```
