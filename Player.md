# Player

The `player` object is used for storing information about players. It can be used to get information about them, such as their name, position, and so on.

## Definition
Player objects are defined using the `player` keyword. Reference to a player can be obtained in three distinct ways:
1. By using `system.getUser()`, which will return the player object of the user who is running the program.
2. By using `player.getByName()`, which will return the player object of the player with the specified name if the player is online.
3. By using `player.getInRadius()`, which will return a list of player objects of the players within the specified radius of the specified position. The maximum radius is TODO blocks.

<!-- no max range for anything yet, im still waiting on nimari to be not dead. Some stuff should also be limited or straight up disabled during wars. -->

### Example
```c
player p = player.getByName("AndrejFish_");
``` 

## Methods

### player.getName
```c
string player.getName(player p)
```

> Returns the name of the specified player.

> Useful when used with `player.getInRadius()`, as otherwise you wouldn't know who the player is.

### player.sendMessage
```c
void player.sendMessage(player p, string message)
```

> Sends a message to the specified player.

### player.getHealth
```c
float player.getHealth(player p)
```

> Returns the health of the specified player.

### player.getDistance
```c
float player.getDistance(player p)
```

> Returns the distance between the specified player and the computer running the program.

### player.getX
```c
float player.getX(player p)
```

> Returns the x-coordinate of the specified player.

### player.getY
```c
float player.getY(player p)
```

> Returns the y-coordinate of the specified player.

### player.getZ
```c
float player.getZ(player p)
```

> Returns the z-coordinate of the specified player.

