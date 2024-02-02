# Standard Types

Standard types are the basic data types that are used to store data in a program. These types are used to store different types of data such as whole numbers, decimal numbers, characters, etc.

## Integer
`Integer` values represent whole numbers and are defined with `int`.

### Example
```c
int number = 10;
```

## Long
`Long` values represent large whole numbers and are defined with `long`.

These are used when the `int` type is not large enough to store the required value.

### Example
```c
long number = 1000000000;
```

## Float
`Float` values represent decimal numbers and are defined with `float`.

### Example
```c
float number = 10.5;
```

## Double
`Double` values represent large decimal numbers and are defined with `double`.

These are used when the `float` type is not large enough to store the required value.

### Example
```c
double number = 1000400000.605;
```

## Character
`Character` values represent a single character and are defined with `char`.

### Example
```c
char character = 'A';
```

## String
`String` values represent a sequence of characters and are defined with `string`.

### Example
```c
string string1 = "Hello, World!";
``` 

## Boolean
`Boolean` values represent `true` or `false` and are defined with `bool`.

### Example
```c
bool isTrue = true;
```

## Byte
`Byte` values represent a single byte and are defined with `byte`.

Bytes range from -128 to 127.

### Example
```c
byte byte1 = 127;
```

## Var
`var` is used to define a variable without specifying its type. The type of the variable is inferred from the value assigned to it, but can also be changed later.

### Example
```c
var a = 10;

a = "foo"; // This is allowed
```

## Void
`void` is used to define a function that does not return any value.

These are NOT usable as a type for a variable.

You can use `void` as the type of a variable, in theory, but it is not useful.

# Functions 

Functions are a set of statements that perform a specific task. They are defined with a name, a return type, and a set of parameters (optional).

## General Syntax
```c
void function_name(parameter1_type parameter1_name, parameter2_type parameter2_name, ...) {
    // Function body
}
```

or

```c
return_type function_name(parameter1_type parameter1_name, parameter2_type parameter2_name, ...) {
    // Function body
    return value;
}
```

## Example
```c
int add(int a, int b) {
    return a + b;
}

int sum = add(5, 10);

print(sum); // 15
```

## Referencing functions as variables
In Orbit, you can reference a function by using its name. This is useful for event handling.

### Example
```c
void onClickEvent(int slot) {
    // Do something
}

gui.registerClickEvent(onClickEvent);
```

These can also be executed using the `function` function.

### Example
```c
function("onClickEvent", 5);
```

The following are also valid:

```c
string function_name = onClickEvent;

function(function_name, 5);
```

```c
function(onClickEvent, 5);
```