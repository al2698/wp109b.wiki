## CSS 元素選擇器
在這裏，頁面上的所有 ```<p>``` 元素都將居中對齊，並帶有紅色文字顏色：
```
html
<script src="https://github.com/al2698/wp109b/blob/ebf7065afa1073ccb2008d7ee88f4165f151778a/Homework/week3.html"></script>
## [All CSS Simple Selectors](https://www.w3schools.com/css/css_selectors.asp)
```
Selector           | Example    | Example description
---|---|---
#id                | #firstname | Selects the element with id="firstname"
.class             | .intro     | Selects all elements with class="intro"
element.class      | p.intro    | Selects only \<p> elements with class="intro"  
\*                 | *          | Selects all elements
element            | p          | Selects all \<p> elements
element,element,.. | div, p     | Selects all \<div> elements and all \<p> elements


## [All CSS Combinator Selectors](https://www.w3schools.com/css/css_combinators.asp)
Selector | Example | Example description
---|---|---
element element   | div p   | Selects all <p> elements inside <div> elements
element>element	  | div > p | Selects all <p> elements where the parent is a <div> element
element+element	  | div + p | Selects the first <p> element that are placed immediately after <div> elements
element1~element2 | p ~ ul  | Selects every <ul> element that are preceded by a <p> element
