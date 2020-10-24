# Content
* [General](https://github.com/MoonDweller29/vulkan_3d/wiki/Code-style#general)
* [Classes](https://github.com/MoonDweller29/vulkan_3d/wiki/Code-style#classes)
* [File names](https://github.com/MoonDweller29/vulkan_3d/wiki/Code-style#file-names)

# General

## Tabulations and spacing

Use real tabs that equal 4 spaces. No tab symbols are allowed!
Unix style \n for new lines.
Special keywords-reminders to use in comment sections:

```C++
// @TODO
```

Use typically trailing braces everywhere (if, else, functions, structures, typedefs, class definitions, etc.) 

```C++
if ( x ) {
}
``` 

or 

```C++
if (x) {
}
```

The else statement starts on the same line as the last closing brace. 

```C++
if ( x ) {
} else {
} 
```

Use precision specification for floating point values unless there is an explicit need for a double. 

```C++ 
float f = 0.5f; 
```

Instead of 

```C++ 
float f = 0.5; 
```

And 

```C++
float f = 1.0f; 
```

Instead of 

```C++
float f = 1.f;
``` 

Function names start with an lower case: 

```C++
void function(); 
```

In multi-word function names each word starts with an upper case (camelCase): 

```C++
void thisFunctionDoesSomething( void );
``` 

The standard header for functions is:

```C++
/* ==================== FunctionName Description ==================== */ 
```

Variable names and class members are in snake_case.

```C++
float var_name;
```

Enum names as Class names. 

The enum constants use all UPPER_CASE characters. Multiple words are separated with an underscore. 

```C++
enum Contact {
    CONTACT_NONE,
    CONTACT_EDGE,
    CONTACT_MODELVERTEX,
    CONTACT_TRMVERTEX
};
```

Minimize the amount of preprocessor directives as much as possible!
Use constexpr whenever possible.
Defined names use all UPPER_CASE characters.
Multiple words are separated with an underscore.

```C++
#define SIDE_FRONT 0 
```

Use ‘const’ as much as possible. 

Use: 

```C++
const int *p; // pointer to const int 
int * const p; // const pointer to int 
const int * const p; // const pointer to const int 
```

Don’t use: 

```C++
int const *p; 
```

Use unique_ptr whenever it is possible instead of raw pointers.
Else use shared_ptr + weak_ptr.
Else raw pointers.

# Classes

The standard header for a class is: 

```C++
/* =============================================================================== Description =============================================================================== 
*/ 
```

```@TODO : choose project name and namespace name```

Class names are written in CamelCase. 

```C++
class Vec3;
```

Class variables have the same naming convention as variables (snake_case).
Class variables start with an underscore (‘_’) prefix.
For POD data types use struct keyword and name members without underscore prefix

```C++
class Vec3 {
public: 
    float _x;
    float _y;
    float _z;
};

struct Point {
    float x;
    float y;
};
```

Class methods have the same naming convention as functions. 

```C++
class Vec3 { 
    float length( void ) const;
};
```

Indent the names of class variables and class methods to make nice columns. The variable type or method return type is in the first column and the variable name or method name is in the second column. 

```C++
class Vec3 { 
    float            _x; 
    float            _y; 
    float            _z; 
    float            length( void ) const; 
    const float *    toFloatPtr( void ) const; 
};
```

The * of the pointer is in the first column because it improves readability when considered part of the type inside class declaration.
For local variables keep * closer to variable name:
```C++
void f(...) {
    const int *local_variable; 
}
```

Ordering of class variables and methods should be as follows: 


1. list of friend classes 
2. public variables 
3. public methods 
4. protected variables 
5. protected methods 
6. private variables 
7. private methods 

This allows the public interface to be easily found at the beginning of the class. 

Always make class methods ‘const’ when they do not modify any class variables. 

Avoid use of ‘const_cast’. When object needs to be modified, but only const versions are accessible, create a function that clearly gives an editable version of the object. This keeps the control of the ‘const-ness’ in the hands of the object and not the user. 

Return ‘const’ objects unless the general usage of the object is to change its state. For example, media objects like idDecls should be const to a majority of the code, while idEntity objects tend to have their state modified by a variety of systems, and so are ok to leave non-const. 


Function overloading should be avoided in cases when it can shoot your leg. For example, instead of: 

```C++
const idAnim * getAnim( int index ) const; 
const idAnim * getAnim( const char *name ) const; 
const idAnim * getAnim( float randomDiversity ) const;
``` 

Use: 

```C++
const idAnim * getAnimByIndex( int index ) const; 
const idAnim * getAnimByName( const char *name ) const; 
const idAnim * getRandomAnim( float randomDiversity ) const; 
```

Explicitly named functions tend to be less prone to programmer error and inadvertent calls to functions due to wrong data types being passed in as arguments. Example: 

```C++
anim = getAnim( 0 ); 
```

This could be meant as a call to get a random animation, but the compiler would interpret it as a call to get one by index. 
For a media type, which is normally const, operator overloading should be avoided: 

```C++
class DeclMD5 : public Decl { 
    const MD5Anim * getAnim( AnimHandle handle ) const;
    MD5Anim *       getEditableAnim( AnimHandle handle ); 
};
```

# File Names

Each class should be in a separate source file unless it makes sense to group several smaller classes. The file name should be the same as the name of the class. (Upper/lower case is preserved.)
class Winding; 

files: 

```
Winding.cpp 
Winding.h 
```

If a file does not contain class definition it should be named in camelCase starting with lower case letter.

```
testConfig.cpp
```

When a class spans across multiple files these files have a name that starts with the name of the class, followed by an underscore and a subsection name. 

```C++
class RenderWorld; 
```

files: 

```
RenderWorld_load.cpp 
RenderWorld_demo.cpp 
RenderWorld_portals.cpp
``` 

Interface class names start with capital I and follow class naming conventions:

```C++
class IRenderWorld;
```

```
IRenderWorld.h // public virtual IRenderWorld interface
```

