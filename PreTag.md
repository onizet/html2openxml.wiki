## Preformatted text (&lt;pre&gt;)
Inside a &lt;pre&gt; tag, the spaces are conserved.
```html
<pre>
Text in a pre element
is displayed in a fixed-width
font, and it preserves
both      spaces and
line breaks
</pre>
```
![](https://github.com/onizet/html2openxml/blob/dev/docs/images/PreTag_pre.jpg)

By default, the converter renders them as a single table but you can turn this option off.
This is useful for piece of code like what you see in the blog nowadays.

```c#
converter.RenderPreAsTable = false;
```

![](https://github.com/onizet/html2openxml/blob/dev/docs/images/PreTag_prenotable.png)