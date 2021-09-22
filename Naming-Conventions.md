## Casing

C++ allows for arbitrary length identifier names, so there's no reason to be terse when naming variables. I'm looking at you `EDIRSK`, `EINTSU`, and the rest.  You can use multiple full words in a name, what a concept.  There are two common styles for separating words in a name:

 * `CamelCase`
 * `snake_case`
 
The C/C++ libraries use `snake_case` (think `size_type` or `std::unordered_map`) which has the advantage that it can also work with spell checkers.  `CamelCase` is more common with Java.  I personally prefer `snake_case`, but all of those underscores can really do a number on your right pinky!

## Distinguishing Types from Variables

One important aspect of a naming convention is distinguishing types from variables.  There are a few options here:

* One somewhat common convention is for types start with capital letters (e.g., `MyClass`) and variable (and function) names start with lower-case letters (e.g., `myVariable`).
   * [SM] *Do we want to specify a preference for my_method over myMethod? The former is probably more common now. Qt and some libs use the latter. An exclusion when the case is vital to the meaning should be allowed.*
* Another convention I have seen is for types to start or end with a certain character group.  For instance, all `struct`/`class` types either start with `C_` or end with `_c` and all enumerated types start with `T_` or end with `_t`.  
* Another possibility is to use the keywords struct, class, and enum whenever declaring a variable of the appropriate type.  C++ does not require this, but it can help with "self documentation".  And sometimes syntax coloring too!

## Common C++ Naming Conventions

 * Types start with capitals: `MyClass`
 * functions and variables start with lower case: `myMethod`
 * constants are all capital: `const int PI=3.14159265358979323;`
   * [SM] *That is more common for macros. Could be informative to readers on the other hand sometimes the constness is an implementation detail that shouldn't leak into the point of use. Also, it emphasizes the constants visually when they may be relatively unimportant:* `foo( arg, ROUTINENAME )` *is not lovely.*

*Note that the C++ standard does not follow any of these guidelines. Everything in the standard is lowercase only.*

## Distinguish Private Object Data

Name private data with a `m_` prefix to distinguish it from public data.
* [SM] *Name decorating by storage type is needed to distinguish the data from its accessors but putting the decoration at the front of the name obscures readability. Suggest `x` for public data, `x_` for private data, `x()` for accessors for readability.*
