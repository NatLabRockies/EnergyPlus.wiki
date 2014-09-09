## C++ Tips

### Pass "Large" Objects By Reference

It is normally fastest to pass objects larger than the pointer size (64-bits on a 64-bit OS) by reference and small, built-in types like int and double by value, such as in `void foo( std::string const & name, int const age );` Passing large objects by value causes expensive copy operations on every call: this is a common performance bug made by developers new to C++.

There are some exceptions to this:
* Proxy objects that need to be created at the time of a function call are always pass-by-value.
* If you will be creating a copy from the argument object passing it by value can save writing the copy construction declaration: this should be weighed against the concern that passing large objects by value may cause users of the function.
* `std::initializer_list` looks like a container but doesn't hold its own data and is therefore small and best passed by value.

### Avoid C Arrays and Strings

C style arrays and strings require careful memory management and don't provide any bounds checking so they expose code to bugs. Even if you use them correctly the next person to modify that code can too easily break it.

C++ provides `std::string` and safe array-like data structures in addition to the ObjexxFCL FArrays, that handle memory allocation and release and most of them perform bounds checking in debug builds. Release builds should have essentially the same performance as the C equivalents for most purposes.

If you need C style arrays or strings for use with an external library it is a good idea to use safe wrappers that auto-convert to the C arrays or strings but handle the memory allocation and bounds checking, such as the CArray and Cstring types in the ObjexxFCL.

### Static Initialization Order Bugs

Don't try to have global/namespace or class static constant values dependent on values defined in a different file. C++ does not guarantee the order in which such constants are defined in different files at startup. While such dependent values may work on some builds/compilers they will probably fail on others. Compilers don't yet detect such usage but PC-lint/Flexelint are claimed to find them so running this as part of the CI testing process is a good idea. If you can't define all related constants in one file then either use local versions of the needed dependencies or turn the constant into a static method with a local static constant to work around the issue.

### Constructor Member Initialization Order

The order in which class members are initialized is determined by their order of declaration within the class, not the order in which their initializers appear in a constructor's initialization list. If there are interdependencies in the member initialization this can be important.

### Move Constructors

The new C++11 move constructors are very useful for performance, especially for larger objects that own heap-allocated data or other expensive resources. Understanding what they are, when the default move constructors are provided and suffice, and how to write them is worth the effort.

## Resources

### C++ Resources
* [C++ Reference](http://en.cppreference.com/w/)
* [C++ Reference Guide](http://www.informit.com/guides/guide.aspx?g=cplusplus)
* [C++ Annotations](http://www.icce.rug.nl/documents/cplusplus/)
* [C++ FAQ Lite](http://www.parashift.com/c++-faq/)
* [C++ Tutorial](http://www.learncpp.com/)
* [C++ Tutorials](http://www.cs.wustl.edu/~schmidt/C++/index.html)
* [C++ Language and Library](http://www.glenmccl.com/lang.htm)
* [C++ Programming (wiki book)](http://en.wikibooks.org/wiki/C%2B%2B_Programming)
* [Accelerated C++ (book)](http://www.informit.com/store/accelerated-c-plus-plus-practical-programming-by-example-9780201703535)

### OO Resources
* [OO Tips](http://ootips.org/)
* [Design Patterns](http://sourcemaking.com/design_patterns)