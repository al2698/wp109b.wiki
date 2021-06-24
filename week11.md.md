# Hash
**Example**  
Return the anchor part of a URL. Assume that the current URL is http://www.example.com/test.htm#part2:

```js
var x = location.hash;
```

The result of x will be:
```js
>#part2
```

## Include Modules
To include a module, use the require() function with the name of the module:
```js
var http = require('http');
```
Now your application has access to the HTTP module, and is able to create a server:
```js
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello World!');
}).listen(8080);
```