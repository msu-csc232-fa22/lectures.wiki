# The Big Five

The phrase "The Big Five" refers to an important set of five methods that are provided by the C++ language that in certain circumstances, should be overload.

## Method Signatures

The following method signatures assume we implementing a class named `Demo`.

```c++
~Demo( );                             // Destructor
Demo( const Demo & src );             // Copy constructor
Demo( Demo && src );                  // Move constructor
Demo & operator=( const Demo & rhs ); // Copy assignment operator
Demo & operator=( Demo && rhs );      // Move assignment operator
```