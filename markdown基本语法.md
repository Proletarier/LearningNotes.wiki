
<a name='header'>标题<a/>
---
```
# H1
## H2
### H3 
#### H4
##### H5
###### H6

还可以用下面两种方式代替

Alt-H1
======

Alt-H2
------
```
# H1
## H2
### H3 
#### H4
##### H5
###### H6

还可以用下面两种方式代替

Alt-H1
======

Alt-H2
------

强调显示
---
```
*打工是不可能打工的*，_这辈子不可能打工的_。

做生意又不会做，**就是偷这种东西**，__才能维持的了生活这样子__。

**进看守所感觉像回家一样，_在看守所里的感觉比家里感觉好多了_**！

里面个个都是人才，说话又好听，~~我超喜欢里面的~~！
```
*打工是不可能打工的*，_这辈子不可能打工的_。

做生意又不会做，**就是偷这种东西**，__才能维持的了生活这样子__。

**进看守所感觉像回家一样，_在看守所里的感觉比家里感觉好多了_**！

里面个个都是人才，说话又好听，~~我超喜欢里面的~~！

列表
---
```
1. 有序列表
2. 无序列表
   * 子项
1. Actual numbers don't matter, just that it's a number
1. Ordered sub-list
1. And another item.  

* 无序列表可以使用*号
- or 减号
+ Or 加号
```
1. 有序列表
2. 无序列表
  * 子项
1. Actual numbers don't matter, just that it's a number
  1. Ordered sub-list
1. And another item.  

* 无序列表可以使用*号
- or 减号
+ Or 加号

外部链接
---
```
[内联样式连接](http://www.laogewen.co)

[引用样式连接][引用文本]

[引用样式连接也可以定义数字][1]

或者直接使用引用连接[link text itself]

直接写https://www.baidu.com 或者 <https://www.baidu.com> 也可以

[引用文本]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com
```
[内联样式连接](http://www.laogewen.co)

[引用样式连接][引用文本]

[引用样式连接也可以定义数字][1]

或者直接使用引用连接[link text itself]

直接写https://www.baidu.com 或者 <https://www.baidu.com> 也可以

[引用文本]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

图片
---
```
两种连接方式

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "alt属性写入自定义文本")

Reference-style: 
![alt text][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "alt属性写入自定义文本"
```
两种连接方式

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "alt属性写入自定义文本")

Reference-style: 
![alt text][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "alt属性写入自定义文本"

代码和语法高亮显示
---
Code blocks are part of the Markdown spec, but syntax highlighting isn't. However, many renderers -- like Github's and Markdown Here -- support syntax highlighting. Markdown Here supports highlighting for dozens of languages (and not-really-languages, like diffs and HTTP headers); to see the complete list, and how to write the language names, see the highlight.js demo page.

```Inline `code` has `back-ticks around` it.```

Inline `code` has `back-ticks around it.

Blocks of code are either fenced by lines with three back-ticks ```, or are indented with four spaces. I recommend only using the fenced code blocks -- they're easier and only they support syntax highlighting.

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
 
```python
s = "Python syntax highlighting"
print s
```
 
```
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
```
var s = "JavaScript syntax highlighting";
alert(s);
s = "Python syntax highlighting"
print s
No language indicated, so no syntax highlighting in Markdown Here (varies on Github). 
But let's throw in a <b>tag</b>.
Again, to see what languages are available for highlighting, and how to write those language names, see the highlight.js demo page.

表格
---
```
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

Blockquotes
---
```
> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 
```
> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 

内联 HTML
---
```
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>
```
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

水平线
---
```
Three or more...

---

Hyphens

***

Asterisks

___

Underscores
```
Three or more...

---

Hyphens

***

Asterisks

___

Underscores

换行
---
```
Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.
```
Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...<br>
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.