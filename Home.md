## How to start ?

Create a new console application. Add a reference to NuGet pacakge [DocumentFormat.OpenXml.dll](https://www.nuget.org/packages/DocumentFormat.OpenXml).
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
               If you like it, add me a rating on <a href="https://github.com/onizet/html2openxml">github</a>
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
using HtmlToOpenXml;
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
               await converter.ParseBody(html);

               mainPart.Document.Save();
          }

          File.WriteAllBytes(filename, generatedDocument.ToArray());
     }

     System.Diagnostics.Process.Start(filename);
}
```


Run your application and you will obtain:

![](https://github.com/onizet/html2openxml/blob/dev/docs/images/Documentation_demo.jpg)

## See Also

* [How to deliver a generated DOCX from server Asp.Net/SharePoint?](Serves-a-generated-docx-from-the-server)