## Page Break

Sometimes it's useful to insert some page break inside a Word document.
These tags support the break: &lt;p&gt;, &lt;pre&gt;, &lt;div&gt;, &lt;span&gt; and &lt;body&gt;.

You can either  add the break before (_page-break-before_) or after (_page-break-after_) the tag.
Only the **always** attribute value is supported.
The 2 attributes can be on the same tag.

```html
<div style="page-break-after:always">
    Lorem ipsum dolor sit amet,
    consectetur adipiscing elit.
</div>

Duis dictum leo quis ipsum tempor nec ultrices sapien elementum.
```

## Page Orientation

It's possible to switch the orientation of a page to landscape. As this is not standard in Html, I create a new unofficial attribute: **page-orientation**.
For the time being, this attribute is limited to &lt;body&gt; and is apply on the main document. But in a future, we are working to apply it on <div> in order to switch only a single page.

```html
<body style="page-orientation: landscape">
    Lorem ipsum dolor sit amet,
    consectetur adipiscing elit.
</body>
```