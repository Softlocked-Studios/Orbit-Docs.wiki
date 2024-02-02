# Input
`Input` library is used to get input from the user.

## Basic
The base input functions are used to get WASD, mouse, shift, Q and F keys input. It requires locking the player's mouse and preventing them from moving.

This library is also available in JavaLib, but mouse position is somewhat limited.

### Keep in mind
The input of the player is stored until the next time it is checked. This means that if the player moves the mouse and the program only checks the mouse position after a few seconds, the program will get all the movement that happened in those seconds.

### input.enable
```c
void input.enable()
```
> Enables the input library. That will lock the player's mouse and prevent them from moving.

> It is required to call this function before using any other base input functions.

> In JavaLib, this function does nothing, but should still be called to keep the code consistent.

### input.disable
```c
void input.disable()
```
> Disables the input library. That will unlock the player's mouse and allow them to move again.

> In JavaLib, this function does nothing, but should still be called to keep the code consistent.

### input.getX
```c
int input.getX()
```
> Returns the horizontal (A/D buttons) movement of the player.

> 0 means no movement, -1 means left (A button) and 1 means right (D button).

### input.getY
```c
int input.getY()
```
> Returns the vertical (W/S buttons) movement of the player.

> 0 means no movement, -1 means back (S button) and 1 means forward (W button).

### input.getMouseX
```c
float input.getMouseX()
```
> Returns the horizontal movement of the mouse.

> The value is measured by the change in the player's yaw.

### input.getMouseY
```c
float input.getMouseY()
```
> Returns the vertical movement of the mouse.

> The value is measured by the change in the player's pitch.

### input.getNum
```c
bool input.getNum(int num)
```
> Returns true if the provided number (0 to 9) key is pressed and false otherwise.

> Due to Minecraft's limitations, if a `Map display` is open, the number of the slot with the map will not be detected.

> In JavaLib, there are no limitations, so the number will be detected regardless of the open display.

### input.getSpace
```c
bool input.getSpace()
```
> Returns true if the space key is pressed and false otherwise.

### input.getShift
```c
bool input.getShift()
```
> Returns true if the shift key is pressed and false otherwise.

### input.getQ
```c
bool input.getQ()
```

> Returns true if the Q key is pressed and false otherwise.

### input.getF
```c
bool input.getF()
```
> Returns true if the F key is pressed and false otherwise.

### input.getLeftClick
```c
bool input.getLeftClick()
```

> Returns true if the left mouse button is pressed and false otherwise.

> Due to Minecraft's limitations, the left click button can't be held so it will return true only when the button was pressed down.

> In JavaLib, there are no limitations, so the button will be detected regardless of the click duration.

### input.getRightClick
```c
bool input.getRightClick()
```

> Returns true if the right mouse button is pressed and false otherwise.

## Book
It is possible to read the book content the player is currently holding, if any.

### input.getBook
```c
map input.getBook()
```

> Returns a map with the book content. If the player is not holding any book, it will return null.

> The map has the following keys:
- `author` (string): The author of the book.
- `pages` (list of strings): The content of the book.