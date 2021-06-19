## 什麼是 DOM？
DOM 是 W3C（萬維網聯盟）的標準。

DOM 定義了存取 HTML 和 XML 文件的標準：

"W3C 文檔物件模型 （DOM） 是中立於平臺和語言的介面，它允許程式和腳本動態地訪問和更新文檔的內容、結構和樣式。"
W3C DOM 標準被分為 3 個不同的部分：
* 核心 DOM - 針對任何結構化文件的標準模型
* XML DOM - 針對 XML 文件的標準模型
* HTML DOM - 針對 HTML 文件的標準模型

編者注： DOM 是 Document Object Model（文檔物件模型）的縮寫。

## 存取 HTML 元素（節點）
訪問 HTML 元素等同於訪問節點

您可以使用不同的的方式來存取 HTML 元素：
* 通過使用 getElementById（） 方法
* 通過使用 getElementsByTagName（） 方法
* 通過使用 getElementsByClassName（） 方法

## getElementById（） 方法
getElementById（） 方法傳回指定 ID 的元素：
```js
node.getElementById("id");
```

## getElementsByTagName（） 方法
下面的例子傳回包含文件中所有
```js
node.getElementsByTagName("tagname");
```

## getElementsByClassName（） 方法
```js
document.getElementsByClassName("intro");
```
上面的例子傳回含有 class="intro' 的所有元素的一個清單