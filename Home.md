Welcome to the html2openxml wiki!
* Summary
	* How to start ?
	* [Links and anchors](LinksAnchor)
	* [Image Processing](ImageProcessing)
	* [Table](Table)
	* [Preformatted text (&lt;pre&gt;)](PreTag)
	* [Footnote references](Footnotes)
	* [Page](PageBreak)
	* [Style](MissingStyles)
	* [Lists of Tags Supported](Tags-Supported)
	* [Logging](Logging)

## How to start ?

Create a new console application. Add a reference to DocumentFormat.OpenXml.dll (shipped with the [OpenXml SDK 2.0](http://www.microsoft.com/downloads/details.aspx?FamilyId=C6E744E5-36E9-45F5-8D8C-331DF206E0D0&displaylang=en)).
Add an html file and fill it with:

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
     <head>
          <title></title>
     </head>
     <body>
          Looks how cool is <font size="x-large"><b>Open Xml</b></font>.
          Now with <font color="red"><u>HtmlToOpenXml</u></font>, it nevers been so easy to convert html.
          <p>
               If you like it, add me a rating on <a href="http://notesforhtml2openxml.codeplex.com">codeplex</a>
          </p>
          <hr>
     </body>
</html>
```

Add a Resources.resx component and add your html file inside it.

In Program.cs, add these lines of code:
```c#
using System.IO;
using DocumentFormat.OpenXml;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;
using NotesFor.HtmlToOpenXml;
...

static void Main(string[]() args)
{
     const string filename = "test.docx";
     string html = Properties.Resources.DemoHtml;

     if (File.Exists(filename)) File.Delete(filename);

     using (MemoryStream generatedDocument = new MemoryStream())
     {
          using (WordprocessingDocument package = WordprocessingDocument.Create(generatedDocument, WordprocessingDocumentType.Document))
          {
               MainDocumentPart mainPart = package.MainDocumentPart;
               if (mainPart == null)
               {
                    mainPart = package.AddMainDocumentPart();
                    new Document(new Body()).Save(mainPart);
               }

               HtmlConverter converter = new HtmlConverter(mainPart);
               converter.ParseHtml(html);

               mainPart.Document.Save();
          }

          File.WriteAllBytes(filename, generatedDocument.ToArray());
     }

     System.Diagnostics.Process.Start(filename);
}
```


Run your application and you will obtain:


## See Also

* [How to deliver a generated DOCX from server Asp.Net/SharePoint?](Serves-a-generated-docx-from-the-server)