# JavaScript
## Introduction
```
JavaScript can change 
 HTML Content
 HTML Attribute Values
 HTML Styles (CSS)
JavaScript can hide HTML Elements
JavaScript can show HTML Elements
```
## First JavaScript
```js
<!DOCTYPE html>
<html>
<body>

<h2>My First JavaScript</h2>

<button type="button"
onclick="document.getElementById('demo').innerHTML = Date()">
Click me to display Date and Time.</button>

<p id="demo"></p>

</body>
</html> 
```
## 安裝Deno
```
https://deno.land/manual/getting_started/installation?fbclid=IwAR0pzD5hFOP1Znday_-W5zauqSoZuPqafqVGydbooBRvkCy726kfU6udnNY

```
```
In HTML, JavaScript code is inserted between <script> and </script> tags.

JavaScript function is a block of JavaScript code, that can be executed when "called" for.
For example, a function can be called when an event occurs, like when the user clicks a button.

Scripts can be placed in the <body>, or in the <head> section of an HTML page, or in both.
```
## Output
JavaScript can "display" data in different ways:

Writing into an HTML element, using ```innerHTML```.
Writing into the HTML output using ```document.write()```.
Writing into an alert box, using ```window.alert()```.
Writing into the browser console, using ```console.log()```.
Statement
Keyword	| Description
---|---
break	| Terminates a switch or a loop
continue	| Jumps out of a loop and starts at the top
debugger	| Stops the execution of JavaScript, and calls (if available) the debugging function
do ... while	| Executes a block of statements, and repeats the block, while a condition is true
for	| Marks a block of statements to be executed, as long as a condition is true
function	| Declares a function
if ... else	| Marks a block of statements to be executed, depending on a condition
return	| Exits a function
switch	| Marks a block of statements to be executed, depending on different cases
try ... catch	| Implements error handling to a block of statements
var	| Declares a variable