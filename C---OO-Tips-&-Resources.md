## C++ Gotchas

### Static Initialization Order Bugs

Don't try to have global/namespace or class static constant values dependent on values defined in a different file. C++ does not guarantee the order in which such constants are defined in different files at startup. While such dependent values may work on some builds/compilers they will probably fail on others. Compilers don't yet detect such usage but PC-lint/Flexelint are claimed to find them so running this as part of the CI testing process is a good idea. If you can't define all related constants in one file then either use local versions of the needed dependencies or turn the constant into a static method with a local static constant to work around the issue.

## Resources

### C++ Resources

There are too many C++ gotchas and best practices to list here but some good resources are listed below.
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