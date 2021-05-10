## CSS 元素選擇器
在這裏，頁面上的所有 ```<p>``` 元素都將居中對齊，並帶有紅色文字顏色：
```
p {
  text-align: center;
  color: red;
}
```
<html>
<style> table th:first-of-type { width: 1000px; } </style></html>

Selector           | Example    | Example description                            
---|---|---
#id                | #firstname | <div style="width: 150pt">Selects the element with id="firstname"</div>
.class             | .intro     | Selects all elements with class="intro"        
element.class      | p.intro    | Selects only <p> elements with class="intro"   
\*                 | *          | Selects all elements                           
element            | p          | Selects all <p> elements                       
element,element,.. | div, p     | Selects all <div> elements and all <p> elements
