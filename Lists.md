# List

The `List` object is a collection of elements. It is an array that can store elements of any type, and the size of the list is automatically adjusted when elements are added or removed.

It is important to note that lists are zero-indexed, meaning that the first element is at index 0, the second element is at index 1, and so on.

## Definition
Lists are defined using the `list` keyword. The list can be created in two ways, either by using `list.new()`, which will create a completely empty list, or by using `list.of(...)`, which will create a list with the specified elements.

### Example
```c
list numbers = list.new();

list names = list.of("Alice", "Bob", "Charlie");
```

## Accessing, Adding, and Modifying Elements
Elements can be accessed, added, and modified using the `[]` operator.

### Example
```c
list numbers = list.of(1, 2, 3, 4, 5);
int size = 5;

int firstNumber = numbers[0]; // Accessing the first element

numbers[2] = 10; // Modifying the third element

numbers[size] = 6; // Adding a new element, which will be added to the end of the list
```

## Removing Elements
Elements can be removed using the `list.remove` method.

### Example
```c
list numbers = list.of(1, 2, 3, 4, 5);

list.remove(numbers, 2); // Removing the third element
```

## Getting the Size of the List
The size of the list can be obtained using the `list.size` method.

### Example
```c
list numbers = list.of(1, 2, 3, 4, 5);

int size = list.size(numbers);
```

## Other Methods
There are several other methods that can be used with lists, such as `list.contains`, `list.clear`, and so on. These methods are as follows:

### list.contains
```c
bool list.contains(list l, var element)
```

> Returns `true` if the list contains the specified element, and `false` otherwise.

### list.clear
```c
void list.clear(list l)
```

> Removes all elements from the list.

### list.join
```c
string list.join(list l, string delimiter)
```

> Joins all elements of the list into a single string, separated by the specified delimiter.

### list.fill
```c
void list.fill(list l, var element)
```

> Replaces all elements in the list with the specified element.

### list.fill
```c
void list.fill(list l, int start, int end, var element)
```

> Replaces the elements in the specified range with the specified element.

### list.indexOf
```c
int list.indexOf(list l, var element)
```

> Returns the index of the first occurrence of the specified element in the list, or -1 if the element is not found.

### list.lastIndexOf
```c
int list.lastIndexOf(list l, var element)
```

> Returns the index of the last occurrence of the specified element in the list, or -1 if the element is not found.

### list.add
```c
void list.add(list l, var element)
```

> Adds the specified element to the end of the list.
> Used as an alternative to `list[size] = element`.

### list.get
```c
var list.get(list l, int index)
```

> Returns the element at the specified index.
> Used as an alternative to `list[index]`.

> To access nested lists, use `list.get` for each level of nesting, as `[]` only works for the top level.

### list.set
```c
void list.set(list l, int index, var element)
```

> Replaces the element at the specified index with the specified element.
> Used as an alternative to `list[index] = element`.

> To modify nested lists, use `list.set` for each level of nesting, as `[]` only works for the top level.

> Note that `list.set` works the same way as `[]` do, meaning that if you set an element at an index that is out of bounds, the list will be resized to accommodate the new element.