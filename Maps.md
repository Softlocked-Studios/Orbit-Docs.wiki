# Map

The `Map` object is a collection of key-value pairs. It is similar to a dictionary in Python. The keys are unique and the values can be any data type.

## Definition
Maps are defined using the `map` keyword. The map can be created in two ways, either by using `map.new()`, which will create a completely empty map, or by using `map.of(...)`, which will create a map with the specified key-value pairs. The key-value pairs are specified as `key1, value1, key2, value2, ...`.

When creating a map using `map.of(...)`, the number of key-value pairs must be even.

### Example
```c
map phoneNumbers = map.new();

map contacts = map.of("Alice", "123-456-7890", "Bob", "987-654-3210");
```

## Accessing, Adding, and Modifying Elements
Similarly to lists, elements can be accessed, added, and modified using the `[]` operator.

### Example
```c
map phoneNumbers = map.of("Alice", "123-456-7890", "Bob", "987-654-3210");

string alicesNumber = phoneNumbers["Alice"]; // Accessing Alice's phone number
```

## Removing Elements
Elements can be removed using the `map.remove` method.

### Example
```c
map phoneNumbers = map.of("Alice", "123-456-7890", "Bob", "987-654-3210");

map.remove(phoneNumbers, "Alice"); // Removing Alice's phone number
```

## Getting the Size of the Map
The size of the map can be obtained using the `map.size` method.

### Example
```c
map phoneNumbers = map.of("Alice", "123-456-7890", "Bob", "987-654-3210");

int size = map.size(phoneNumbers);
```

## Other Methods
There are several other methods that can be used with maps, such as `map.containsKey`, `map.containsValue`, `map.clear`, and so on. These methods are as follows:

### map.containsKey
```c
bool map.containsKey(map m, var key)
```

> Returns `true` if the map contains the specified key, and `false` otherwise.

### map.containsValue
```c
bool map.containsValue(map m, var value)
```

> Returns `true` if the map contains the specified value, and `false` otherwise.

### map.clear
```c
void map.clear(map m)
```

> Removes all key-value pairs from the map.

### map.keys
```c
list map.keys(map m)
```

> Returns a list of all keys in the map.
> For example, `map.keys(phoneNumbers)` would return `list.of("Alice", "Bob")`.

### map.values
```c
list map.values(map m)
```

> Returns a list of all values in the map.
> For example, `map.values(phoneNumbers)` would return `list.of("123-456-7890", "987-654-3210")`.

### map.put
```c
void map.put(map m, var key, var value)
```

> Adds the specified key-value pair to the map.
> Used as an alternative to `map[key] = value`.

### map.get
```c
var map.get(map m, var key)
```

> Returns the value to which the specified key is mapped, or `null` if the map contains no mapping for the key.
> Used as an alternative to `map[key]`.