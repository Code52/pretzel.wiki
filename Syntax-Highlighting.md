Pretzel render code block with the [HTML 5 convention](http://dev.w3.org/html5/spec-author-view/the-code-element.html#the-code-element): with `<pre><code>`.

### Supported syntaxes
 1) Liquid (like in Jekyll)
``` liquid
{% highlight ruby %}
def foo
  puts 'foo'
end
{% endhighlight %}
```

2) Markdown fenced block

With triple tick:

    ``` js
    var foo = bar();
    ```
Or triple tilde:

    ~~~ js
    var foo = bar();
    ~~~

3) Markdown indented block

With four spaces:
```
    var foo = bar();
```

### Highlighter
By default Pretzel use [highlight.js](https://highlightjs.org/) but any highlighter supporting the `<pre><code>` html tag can be used (like [Prism](http://prismjs.com)): you just have to replace the highlight.js css and js files by the chosen highlighter.