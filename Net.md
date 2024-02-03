# Net
`Net` is a library that provides a set of functions to make HTTP requests to the real internet.

## Getting data
You can use the `net.get` function to get the content of a webpage or any other resource from the internet. This function sends a `GET` request to the specified URL and returns the content of the response.

```c
string net.get(string url);
```

### Example
```c
string content = net.get("https://example.com");
```

Keep in mind that the `net.get` function is blocking, so it will stop the execution of the program until the request is completed.

## Getting data asynchronously
You can use the `net.asyncGet` function to get the content of a webpage or any other resource from the internet asynchronously. This function sends a `GET` request to the specified URL and once the request is completed, it will call the specified function with the content of the response as an argument.

```c
void net.asyncGet(string url, function callback);
```

### Example
```c
void onContentReceived(string content) {
    print(content);
}

net.asyncGet("https://example.com", onContentReceived);
```

## Sending data
You can use the `net.post` function to send data to a server. This function sends a `POST` request to the specified URL with the specified data and returns the content of the response.

```c
void net.post(string url, var data);
```

### Example
```c
net.post("https://example.com", "name=John&age=30");

map data = map.of("name", "John", "age", 30);

net.post("https://example.com", data);
```

`data` can be any type of variable, which will be converted either to plain text, or if the variable is a `map`, to JSON.

## Sending data asynchronously
Similarly to the `net.asyncGet` function, you can use the `net.asyncPost` function to send data to a server asynchronously. This function sends a `POST` request to the specified URL with the specified data and once the request is completed, it will call the specified function with the content of the response as an argument.

```c
void net.asyncPost(string url, var data, function callback);
```

### Example
```c
void onContentReceived(string content) {
    print(content);
}

net.asyncPost("https://example.com", "name=John&age=30", onContentReceived);