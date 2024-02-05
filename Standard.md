# Standard
`Standard` is a collection of libraries that provide basic functionality and access to system or evaluation-specific features.
It contains the following sub-libraries:
- `basic`: Provides basic functionality such as printing to the console, sleeping, and time.
- `system`: Provides access to system-specific features, such as OS settings and environment variables.
- `collection`: Provides functions which operate on collections, such as `map` and `list`.
- `string`: Provides functions for manipulating strings.
- `math`: Provides mathematical functions and constants.
- `eval`: Provides functions for evaluating expressions and code, but also providing low-level access to the interpreter.
- `speaker`: Provides functions for playing sounds and broadcasting.
- `base64`: Provides functions for encoding and decoding base64 strings.

## Basic
The `basic` library provides basic functionality such as printing to the console, sleeping, and time.

### print
```c
void print(var message)
```

> Prints the specified message to the console.

### sleep
```c
void sleep(int milliseconds)
```

> Pauses the program for the specified number of milliseconds.

### time
```c
long time()
```

> Returns the current time in milliseconds since the Unix epoch. (January 1, 1970)

### toString
```c
string toString(var value)
```

> Converts the specified value to a string.

### isNull
```c
bool isNull(var value)
```

> Returns `true` if the specified value is `null`, and `false` otherwise.

> It is required to use this function instead of `var == null` because the latter is unsupported.

### typeof
```c
string typeof(var value)
```

> Returns the type of the specified value.

## System
The `system` library provides access to system-specific features, such as OS settings and environment variables.

### system.getOS
```c
string system.getOS()
```

> Returns the name of the operating system.

> Common names:
> - NR OS (Used by Personal Computers and Laptops)
> - Controller Hub (Used by Controllers)
> - JavaLib (When ran using The JavaLib program)

### system.getUser
```c
player system.getUser()
```

> Returns the current user.

> If the program is being run by a player, it will return the player object.

> If the program is being run by a controller, it will return null.

> If the program is run in JavaLib, it will return a placeholder player object.

### system.getEnv
```c
string system.getEnv(string name)
```

> Returns the value of the specified environment variable.

### system.setEnv
```c
void system.setEnv(string name, string value)
```

> Sets the value of the specified environment variable.

> Keep in mind that environment variables can only be set using controllers, This is because computers and laptops don't remove the disk when running a program.

### system.unlockRCE
```c
void system.unlockRCE()
```

> Unlocks the RCE (Remote Code Execution) feature.

> This feature allows you to run code on this computer from another computer. RCE is disabled by default.

### system.lockRCE
```c
void system.lockRCE()
```

> Locks the RCE (Remote Code Execution) feature.

### system.disableDebug
```c
void system.disableDebug()
```

> Disables disk debugging. This will prevent the code of the program from being publicly accessible. Enabling this feature is recommended for sensitive and private programs.

> Environment variables can however still be accessed, even when debugging is disabled.

## Collection
The `collection` library provides functions which can operate on both maps and lists.

### collection.get
```c
var collection.get(collection c, var key)
```

> Returns the value associated with the specified key in the map, or the element at the specified index in the list.

### collection.set
```c
void collection.set(collection c, var key, var value)
```

> Sets the value associated with the specified key in the map, or the element at the specified index in the list.

## String
The `string` library provides functions for manipulating strings.

### string.length
```c
int string.length(string s)
```

> Returns the length of the specified string.

### string.substring
```c
string string.substring(string s, int start, int end)
```

> Returns a substring of the specified string, starting at the specified index and ending at the specified index.

### string.trim
```c
string string.trim(string s)
```

> Returns a copy of the specified string with leading and trailing whitespace removed.

### string.split
```c
list string.split(string s, string delimiter)
```

> Splits the specified string into a list of substrings, using the specified delimiter.

## string.toLowerCase
```c
string string.toLowerCase(string s)
```

> Returns a copy of the specified string with all uppercase letters converted to lowercase.

### string.toUpperCase
```c
string string.toUpperCase(string s)
```

> Returns a copy of the specified string with all lowercase letters converted to uppercase.

### string.contains
```c
bool string.contains(string s, string substring)
```

> Returns `true` if the specified string contains the specified substring, and `false` otherwise.

### string.startsWith
```c
bool string.startsWith(string s, string prefix)
```

> Returns `true` if the specified string starts with the specified prefix, and `false` otherwise.

### string.endsWith
```c
bool string.endsWith(string s, string suffix)
```

> Returns `true` if the specified string ends with the specified suffix, and `false` otherwise.

### string.replace
```c
string string.replace(string s, string old, string new)
```

> Returns a copy of the specified string with all occurrences of the specified substring replaced with the specified replacement.

### string.replaceFirst
```c
string string.replaceFirst(string s, string old, string new)
```

> Returns a copy of the specified string with the first occurrence of the specified substring replaced with the specified replacement.

### string.replaceAll
```c
string string.replaceAll(string s, string regex, string replacement)
```

> Returns a copy of the specified string with all occurrences of the specified regular expression replaced with the specified replacement.

### string.isEmpty
```c
bool string.isEmpty(string s)
```

> Returns `true` if the specified string is empty, and `false` otherwise.

## Math
The `math` library provides mathematical functions and constants.

### math.abs
```c
double math.abs(double value)
```

> Returns the absolute value of the specified value.

### math.ceil
```c
double math.ceil(double value)
```

> Returns the smallest integer that is greater than or equal to the specified value.

### math.floor
```c
double math.floor(double value)
```

> Returns the largest integer that is less than or equal to the specified value.

### math.round
```c
long math.round(double value)
```

> Returns the closest integer to the specified value.

### math.max
```c
double math.max(double a, double b)
```

> Returns the larger of the two specified values.

### math.min
```c
double math.min(double a, double b)
```

> Returns the smaller of the two specified values.

### math.pow
```c
double math.pow(double base, double exponent)
```

> Returns the value of the first argument raised to the power of the second argument.

### math.sqrt
```c
double math.sqrt(double value)
```

> Returns the square root of the specified value.

### math.cbrt
```c
double math.cbrt(double value)
```

> Returns the cube root of the specified value.

### math.hypot
```c
double math.hypot(double x, double y)
```

> Returns the square root of the sum of the squares of the two specified values.

### math.sin
```c
double math.sin(double angle)
```

> Returns the sine of the specified angle.

### math.cos
```c
double math.cos(double angle)
```

> Returns the cosine of the specified angle.

### math.tan
```c
double math.tan(double angle)
```

> Returns the tangent of the specified angle.

### math.asin
```c
double math.asin(double value)
```

> Returns the arcsine of the specified value.

### math.acos
```c
double math.acos(double value)
```

> Returns the arccosine of the specified value.

### math.atan
```c
double math.atan(double value)
```

> Returns the arctangent of the specified value.

### math.atan2
```c
double math.atan2(double y, double x)
```

> Returns the angle theta from the conversion of rectangular coordinates (x, y) to polar coordinates (r, theta).

### math.toDegrees
```c
double math.toDegrees(double angle)
```

> Converts the specified angle from radians to degrees.

### math.toRadians
```c
double math.toRadians(double angle)
```

> Converts the specified angle from degrees to radians.

### math.log
```c
double math.log(double value)
```

> Returns the natural logarithm of the specified value.

### math.log10
```c
double math.log10(double value)
```

### math.E
```c
double math.E()
```

> Returns the base of the natural logarithm, e.

### math.PI
```c
double math.PI()
```

> Returns the value of pi.

### math.random
```c
double math.random()
```

> Returns a random number between 0.0 and 1.0.

### math.random
```c
double math.random(double min, double max)
```

> Returns a random number between the specified minimum and maximum values.

### math.isNaN
```c
bool math.isNaN(var value)
```

> Returns `true` if the specified value is `NaN`, and `false` otherwise.

## Eval
The `eval` library provides functions for evaluating expressions and code.

It also provides memory and low-level access to the interpreter.

Given the limitations of the interpreter, manually removing memory is sometimes necessary, but not always recommended.

### eval
```c
var eval(string expression)
```

> Evaluates the specified expression and returns the result.

### function
```c
var function(string function_name, var... args)
```

> Evaluates the specified function with the specified arguments and returns the result.

### remove
```c
void remove(var name)
```

> Removes the specified variable or function from memory.

## Speaker
The `speaker` library provides functions for playing sounds and broadcasting.

Keep in mind that sounds are only usable in-game, so they won't work in JavaLib.

The usable sounds can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).

### speaker.sound
```c
void speaker.sound(string sound, float volume)
```

> Plays the specified sound at the specified volume.

### speaker.sound
```c
void speaker.sound(string sound, float volume, float pitch)
```

> Plays the specified sound at the specified volume and pitch. Pitch is a float value between 0.5 and 2.0.

### speaker.broadcast
```c
void speaker.broadcast(string mode, string message)
```

> Broadcasts the specified message to players, using the specified mode.

> Keep in mind that broadcasting has a maximum range of 80 blocks.

> Modes:
> - `NATION`: Broadcasts to all players in the same nation as the broadcaster.
> - `LAND`: Broadcasts to all players in the same land as the broadcaster.
> - `LOCAL`: Broadcasts to all players within 80 blocks of the broadcaster.
> - `GLOBAL`: Sends a mail to the phone of all players.

## Base64
The `base64` library provides functions for encoding and decoding base64 strings.

### base64.encode
```c
string base64.encode(string s)
```

> Encodes the specified string to a base64 string.

### base64.decode
```c
string base64.decode(string s)
```

> Decodes the specified base64 string to a string.