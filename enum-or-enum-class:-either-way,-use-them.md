Enumerations, sometimes called enumerated sets, are an important part of any programming language.  Even Fortran had enumerations starting in 2003, but having started with older versions of Fortran EnergyPlus did not use them.  Enumerations were part of the original C language specifications using the keyword `enum`.  

```
enum TimeStepType {
   System, // implied value of first element is 0, can be overridden with = <value>
   HVAC, // implied value of element is value of previous element + 1, can be overridden with = <value>
   Zone,
   Plant
};
```

A C-style `enum` is essentially treated as subtype of `int`.  You can create an `enum` variable of and assign values of that `enum` to that variable.

```
enum TimeStepType ts = HVAC;
```

Because `enum` is an implicit subtype of `int`, you could also assign `enum` values to `int` variables and compare `enum` variables to `int` values directly.  And that is not considered great by many people, because ... well, it's just not.  Note, you could not assign an `int` value to an `enum` because subtyping does not work in that direction.  The right-hand side always has to be either the same type or a subtype of the left-hand side. 

```
int tsint = HVAC; // alright
bool isTSZone = (ts == 3); // this also works
enum TimeStepType ts = 3; // this is an error
```

Before C++-11 there was also the possibility of name clashing between different `enum`s or `enum`'s and variables because `enum`'s were considered part of the enclosing scope.  Starting in C++-11, `enum`'s are still considered part of the enclosing scope, but they can also be explicitly scope-resolved (using the `::` operator) to avoid name clashes.  Which is good.

```
enum TimeStepType ts = TimeStepType::HVAC;
```

The C++-11 standard introduced the `enum class` which was both its own scope (i.e., explicit scope resolution is required) and is not an implicit subtype of `int`.

```
enum class TimeStepType {
   System, // implied value of first element is 0, can be overridden with = <value>
   HVAC, // implied value of element is value of previous element + 1, can be overridden with = <value>
   Zone,
   Plant
};

TimeStampType ts = HVAC; // this is now an error, HVAC scope must be resolved
int tsint = TimeStepType::HVAC; // this is also an error now
bool isTSZone = (ts == 3); // this too
TimeStepType ts = 3; // this is still an error
```

The [internet](https://stackoverflow.com/questions/18335861/why-is-enum-class-preferred-over-plain-enum) considers `enum class` to be be preferable to `enum`, so there you have it.

`enum`'s of any kind are worlds of fun! Let's see some examples.

## enum's as array indices

`enum class`'s are explicitly not subtypes of `int`, but they actually _are_ `int`'s and it is often useful to treat them that way, e.g., for the purposes of using them as indices in arrays.  You can treat a `enum class` as an `int` using `static_cast<int>()`.  `static_cast<>()` does not generate a function call or any other runtime code, it is a way of telling the compiler "I know what I am doing! I know that treating a `enum class` as an `int` is unsafe in the general case, but in this specific case it is safe because I know something about the range of integers that will be generated."

Anyways, here is a common example: mapping `class enum`'s to strings and back.  (If interested, here are short tutorials on `constexpr` and `std::string_view`) 

```
enum class TimeStepType {
   Invalid = -1, // this is the only "good programming" use of a negative enum, i.e., error
   System, 
   HVAC, 
   Zone,
   Plant,
   NUM // good hygiene to name the last member of the enum NUM so that it can be used as the number of elements in the enum
};

constexpr std::array<std::string_view, TimeStepType::NUM> TimeStepTypeNamesUC = { // how NUM is used
   "SYSTEM", 
   "HVAC", 
   "ZONE", 
   "PLANT"};

// Print out all TimeStepTypes, note use of NUM and static_cast<int>
for (int i = 0; i < static_cast<int>(TimeStepType::NUM); ++i)
   std::cout << TimeStepTypeNamesUC[i] << std::endl; 

// A function that converts TimeStepType name to the enumeration.
TimeStepType
findTimeStepType(std::string_view name)
{
   for (int i = 0; i < static_cast<int>(TimeStepType::NUM); ++i)
      if (TimeStepTypeNamesUC[i] == name) 
         return static_cast<TimeStepType>(i);
   return TimeStepType::Invalid;
}

// A general function that converts any name to the corresponding enumeration.
int 
findEnumerationValue(gsl::span<std::string_view> list, std::string_view name)
{
   for (int i = 0; i < list.size(); ++i)
      if (list[i] == name)
         return i;
   return -1;
}
```

`findEnumerationValue` is an EnergyPlus function and the combination of this function and `constexpr std::array<std::string_view, NUM>` is the preferred way of converting enumeration names to values.  Please do not use a `std::map` to do this.  A `std::map` makes sense for some things , specially large dynamic data sets, but not for this.  A `std::map` is a heap-allocated red-black binary tree and cannot be made `constexpr`. EnergyPlus may spend more time setting up the `std::map` than actually doing lookups in it.  (See short tutorial on containers)