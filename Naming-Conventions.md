## Casing

C++ allows for arbitrary length identifier names, so there's no reason to be terse when naming variables. Use descriptive names, and be consistent in the style

 * `CamelCase`
 * `snake_case`
 
The C/C++ libraries use `snake_case` (think `size_type` or `std::unordered_map`) which has the advantage that it can also work with spell checkers.

## Common C++ Naming Conventions

 * Types start with capitals: `MyClass`
 * functions and variables start with lower case: `myMethod`
   * [SM] *Do we want to specify a preference for my_method over myMethod? The former is probably more common now. Qt and some libs use the latter. An exclusion when the case is vital to the meaning should be allowed.*
 * constants are all capital: `const int PI=3.14159265358979323;`
   * [SM] *That is more common for macros. Could be informative to readers on the other hand sometimes the constness is an implementation detail that shouldn't leak into the point of use. Also, it emphasizes the constants visually when they may be relatively unimportant:* `foo( arg, ROUTINENAME )` *is not lovely.*

*Note that the C++ standard does not follow any of these guidelines. Everything in the standard is lowercase only.*

### Distinguish Private Object Data

Name private data with a `m_` prefix to distinguish it from public data.
* [SM] *Name decorating by storage type is needed to distinguish the data from its accessors but putting the decoration at the front of the name obscures readability. Suggest `x` for public data, `x_` for private data, `x()` for accessors for readability.*

### Distinguish Function Parameters

Name function parameters with an `t_` prefix.
* [SM] *Suggest we reconsider this. Overemphasizes source of variable and sort of anti-OO in the sense that in a local scope the source of a variables is an external implementation detail.*

* [JT] *I hold no real strong preference for how variables are named, just attempting to have had something to start the discussion.*

### Well formed example

```cpp
class MyClass
{
public:
  MyClass(int t_data)
    : m_data(t_data)
  {
  }
  
  int getData() const
  {
    return m_data;
  }
  
private:
  int m_data;
};
```
