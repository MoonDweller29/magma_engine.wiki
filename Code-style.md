# Content
* [General](https://github.com/MoonDweller29/vulkan_3d/wiki/Code-style#general)

# General

## Tabulations and spacing

Use real tabs that equal 4 spaces. No tab symbols are allowed!
Unix style \n for new lines.
Special keywords-reminders to use in comment sections:

`// @TODO`

Use typically trailing braces everywhere (if, else, functions, structures, typedefs, class definitions, etc.) 

```C
if ( x ) {
}
``` 

or 

```C
if (x) {
}
```

The else statement starts on the same line as the last closing brace. 

```C
if ( x ) {
} else {
} 
```


Use precision specification for floating point values unless there is an explicit need for a double. 

```C 
float f = 0.5f; 
```

Instead of 

```C 
float f = 0.5; 
```

And 

```C
float f = 1.0f; 
```

Instead of 

```C
float f = 1.f;
``` 

Function names start with an lower case: 

```C
void function(); 
```

In multi-word function names each word starts with an upper case (camelCase): 

```C
void thisFunctionDoesSomething( void );
``` 

The standard header for functions is:

```C
/* ==================== FunctionName Description ==================== */ 
```

Variable names and class members are in snake_case.

```C
float var_name;
```

Enum names as Class names. 

The enum constants use all UPPER_CASE characters. Multiple words are separated with an underscore. 

```C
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

```C
#define SIDE_FRONT 0 
```

Use ‘const’ as much as possible. 

Use: 

```C
const int *p; // pointer to const int 
int * const p; // const pointer to int 
const int * const p; // const pointer to const int 
```

Don’t use: 

```C
int const *p; 
```

Use unique_ptr whenever it is possible instead of raw pointers.
Else use shared_ptr + weak_ptr.
Else raw pointers.
