## Native Arrays vs. Array Libraries

Here’s a trivia question. When it comes to arrays, what is the biggest difference between Fortran and C++? The most common answer you will get is “C++ arrays start at 0, Fortran arrays start at 1”. This answer is wrong. Another answer is “Fortran has multi dimensional arrays and C++ does not” and “Fortran arrays are column major and C++ arrays are row major”. These are also wrong.

The right answer is “Fortran has language support for arrays and C++ does not”. But “what about my beloved `[]` operator?” you say, “isn’t that support for arrays?” Not really, no. In C++, `array[ i ]` is syntactic sugar for `*(Array+i)`. If the C preprocessor could do such things, you could redefine `X[Y]` as `*(X+Y)` and everything would still work.  Anyways, the point is that support for array dereference is not enough. Support for arrays implies support for operators like adding two arrays to form a third array. C++ does not have this in part because in C++ arrays are just pointers and do not carry information about their own length with them. In C++, the application is supposed to carry information about the length of the array, the C++ language itself does not. There cannot be a C++ operator to add two arrays element-wise because it would not know how many elements there are. Fortran arrays carry their length with them and so Fortran can have language-based array operators.

Of course, you can use C++ templates to build arrays that track their own length, and you can overload C++ operators to
support array operators on those templates. This is called `std::array` and `std::vector`.  Or ObjexxFCL . Or Eigen. Or
YourFavoriteArrayLibraryHere. If you see anything in C++ that looks like deep support for arrays, it’s not C++ itself, it’s a
library. And that makes a difference.

The obvious question is "should use an array template library like the C++ standard library, ObjexxFCL, or Eigen" Or should we just use the minimal built in C/C++ support?  Well, what are the advantages of array libraries?

* Memory management is hidden within template constructors/destructors.
* Resizing is supported in a clean efficient function, with copying minimized speculatively.
* Range checking asserts for memory safety.
* Implementation of array operators like addition of two arrays (how useful are these really?).
* Support for multi-dimensional arrays.
* Implementation of multi-dimensional array “operators”, e.g., matrix multiplication, inversion, decomposition.

What are the disadvantages of array template libraries?
* The compiler cannot easily optimize across library calls, even for template libraries. This is the most important drawback in my opinion.
* Array slicing or subsetting requires at the very least creating a new object and potentially copying data rather than handing off a pointer. UPDATE: the C++20 `std::span` template reduces the cost of slicing substantially. 
* Compiler hints and directives have to “reach into” the actual data portions of the array and may not work.

## Multi-Dimensional Arrays

So C/C++ barely have language support for 1D arrays, and they certainly do not have language support for multi-dimensional arrays. What options do you have if you need a multi dimensional array? 

* Do you really need a multi dimensional array? Are you sure?
* A library. Maybe ObjexxFCL , maybe Eigen, maybe something
* An array of arrays.
* A multi dimensional indexing scheme (e.g., `Array[JNUM*i + j]` in a 2D array, `Array[KNUM*JNUM*i + KNUM*j + k]` in a 3D array,
etc.) inside a 1D array of size `INUM*JNUM` or `INUM*JNUM*KNUM`, etc.