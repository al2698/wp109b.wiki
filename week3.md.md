## CSS 元素選擇器
在這裏，頁面上的所有 ```<p>``` 元素都將居中對齊，並帶有紅色文字顏色：
```
p {
  text-align: center;
  color: red;
}
```

| Selector           | Example    | Example description                             |
|--------------------|------------|-------------------------------------------------|
| #id                | #firstname | Selects the element with id="firstname"         |
| .class             | .intro     | Selects all elements with class="intro"         |
| element.class      | p.intro    | Selects only <p> elements with class="intro"    |
| \*                 | *          | Selects all elements                            |
| element            | p          | Selects all <p> elements                        |
| element,element,.. | div, p     | Selects all <div> elements and all <p> elements |
