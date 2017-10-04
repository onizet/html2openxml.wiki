## Footnotes

You can easily add some footnotes to your document using standard Html tags <abbr> and <acronym>.
HtmlToOpenXml considers they are equals.

```html
The <abbr title="World Health Organization">WHO</abbr> was founded in 1948.
```

in the document:
![](https://github.com/onizet/html2openxml/blob/dev/docs/images/Footnotes_footnotes.png)

at the bottom of the page:
![](https://github.com/onizet/html2openxml/blob/dev/docs/images/Footnotes_footnotes2.png)

## Link in foot notes

You can define simple link (does not work for text + link). The link can be: http(s), file, ftp(s), mailto or file share.
These are all valid (regardless <abbr>/<acronym>)

```html
<abbr title="Organisation des nations unies">abbreviation NATO</abbr><br />
<abbr title="https://en.wikipedia.org/wiki/N ATO">abbreviation Link NATO</abbr><br />
<abbr title="file://C:\temp\NATO.html">abbreviation Link NATO</abbr><br />
<abbr title="\\server01\share\NATO.html">abbreviation Link NATO</abbr><br />
```

## Document notes
you can replace the footnotes by a document notes using:

```c#
converter.AcronymPosition = AcronymPosition.DocumentEnd;
```

![](https://github.com/onizet/html2openxml/blob/dev/docs/images/Footnotes_docnotes.png)