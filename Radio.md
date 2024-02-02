# Radio
The `radio` library provides a set of functions that allow computers to communicate with each other on a specific frequency.

Note that these aren't literal radio waves, as these signals are broadcasted throughout the entire world, and not just to the computers in proximity.

The frequencies range between 1 and 12782. Only the computers at the same frequency can communicate with each other.

## Setting the frequency
You can use the `radio.setFrequencyBand` function to set the frequency band of the radio.


```c
void radio.setFrequencyBand(int frequency);
```

### Getting the currently used frequency band
You can use the `radio.getFrequencyBand` function to get the frequency band of the radio.

```c
int radio.getFrequencyBand();
```

## Sending data
To send data to other computers, you can use the `radio.sendData` function.
This function sends the specified data to all the computers in the same frequency band, regardless of their location.

Any type of variable can be sent.

```c
void radio.sendData(var data);
```

### Example
```c
radio.setFrequencyBand(100);

radio.sendData("Hello, world!");
```

## Receiving data
There are two methods to receive data, either blocking or non-blocking (asynchronous).

### Blocking
You can use the `radio.receiveData` function to receive data from other computers.

This function will stop the execution of the program until data is received or until the timeout is reached.

```c
var radio.receiveData();
```

```c
var radio.receiveData(int timeout);
```

### Non-blocking
You can use the `radio.registerDataListener` function to register a function that will be called when data is received.

Keep in mind that only one asynchronous thread can be running at a time, so there may be lost data if too many messages are sent at once.

```c
void radio.registerDataListener(function callback);
```

### Example
```c
void onDataReceived(var data) {
    print(data);
}

radio.registerDataListener(onDataReceived);
```