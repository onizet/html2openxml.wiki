## Link and anchor
Only absolute or relative Uri are processed.
Javascript link are ignored.

Anchors are supported too but you can turn off the option to include them.
There is a predefined anchor inside Word that refers to the top of the document : &lt;a href="#**_top**"&gt;.

First, enable this option (for the _top anchor, no need to enable it, the converter always accepts it)
```c#
converter.ExcludeLinkAnchor = true;
```

```html
<div style="page-break-before: always"></div>
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis dictum leo quis ipsum tempor nec ultrices sapien elementum.
<div style="text-align: right">
   <a href="#_top">Back to summary</a>
</div>
```

![](https://github.com/onizet/html2openxml/blob/dev/docs/images/LinksAnchor_anchorlink.png)

## Embed an image inside an anchor:

```html
<a href="http://notesforhtml2openxml.codeplex.com">HtmlToOpenXml</a>
 <br><br>
<a  href="http://www.wikipedia.org">
    <img alt="Wikipedia, the Free Encyclopedia" src="wikipedia.png" />
</a>
```
![](https://github.com/onizet/html2openxml/blob/dev/docs/images/LinksAnchor_image%20link.png)