<html>
<body>

<h1>HTML Links</h1>

<p><a href="https://www.w3schools.com/">Visit W3Schools.com!</a></p>

</body>
</html>

<html>
<body>

<h1>Markdown</h1>

<p><a href="https://zh.wikipedia.org/wiki/Markdown/">Visit Markdown維基百科!</a></p>

<h1>Markdown語法</h1>
{|class="wikitable"
! width="33%" | Markdown語法
! width="34%" | 由Markdown處理器產生的HTML 
! width="33%" | 瀏覽器顯示效果
|-valign="top"
|
<syntaxhighlight lang="md">
<p># 一级標題

<p>## 二级標題

段落以空白行分隔。

行末兩個空格  産生斷行。

文本屬性：_斜體_、
**粗體**、`等寬字型Monospace`。

水平線：

---

列表：

  * 張三
  * 李四
  * 王二

編號列表：

  1. 不論
  2. 三七
  3. 二十一

[連結](http://example.com)

![圖](Icon-pictures.png "icon")

> Markdown使用電郵用字元「>」來引用。

行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支援。
</syntaxhighlight>
|
<syntaxhighlight lang="html">
<h1>一级標題</h1>

<h2>二级標題</h2>

<p>段落以空白行分隔。</p>

<p>行末兩個空格<br />
產生斷行。</p>

<p>文本屬性<em>斜體</em>、
<strong>粗體</strong>、<code>等寬字型Monospace</code>。</p>

<p>水平線：</p>

<hr />

<p>列表：</p>

<ul>
<li>張三</li>
<li>李四</li>
<li>王二</li>
</ul>

<p>編號列表：</p>

<ol>
<li>不論</li>
<li>三七</li>
<li>二十一</li>
</ol>

<p><a href="http://example.com">連結</a>。</p>

<p><img alt="圖" title="icon" src="Icon-pictures.png" /></p>

<blockquote>
<p>Markdown使用電郵用字元「&gt;」來引用。</p>
</blockquote>

<p>行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支援。</p>
</syntaxhighlight>
|

<div style="color: #000000; background: none; overflow: hidden; page-break-after: avoid; 
font-size: 1.8em; font-family: Georgia,Times,serif; margin-top: 1em; margin-bottom: 0.25em; line-height: 1.3; padding: 0; border-bottom: 1px solid #AAAAAA;>一级標題</div>

<div style="color: #000000; background: none; overflow: hidden; page-break-after: avoid; 
font-size: 1.5em; font-family: Georgia,Times,serif; margin-top: 1em; margin-bottom: 0.25em; line-height: 1.3; padding: 0; border-bottom: 1px solid #AAAAAA;>二级標題</div>

段落以空白行分隔。

行末兩個空格<br />
產生斷行。

文本屬性：''斜體''、
'''粗體'''、<code>等寬字型Monospace</code>。

水平線：

<hr />

列表：

* 張三
* 李四
* 王二

編號列表：

# 不論
# 三七
# 二十一

[http://example.com 連結] {{Wayback|url=http://example.com/ |date=20180126153425 }}。

[[File:Icon-pictures.png|圖|link=|alt=icon]]

<blockquote>
Markdown使用電郵用字元「>」來引用。
</blockquote>

行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支持。
|}

</body>
</html>