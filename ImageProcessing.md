# Image processing

By default, the image are automatically downloaded and inserted inside the word document.
You can also provide your own mechanism to retrieve the image or provide credentials to read the data.

## Supported Formats

Those image formats are supported by OpenXml: `bmp`, `emf`, `gif`, `ico`, `jp2`, `jpe`, `jpeg`, `pcx`, `png`, `svg`, `tif`, `tiff`, `wmf`.
Other extension such as `webP` must be first transformed to a supported format. You can achieve this by shipping your own implementation of `HtmlToOpenXml.IO.IWebRequest` or inherits from `HtmlToOpenXml.IO.DefaultWebRequest`.

Example with nuget package [SixLabors.ImageSharp](https://www.nuget.org/packages/SixLabors.ImageSharp)
```c#
class WebPWebRequest : DefaultWebRequest
{
    protected override async Task<Resource> DownloadHttpFile(Uri requestUri, CancellationToken cancellationToken)
    {
        var resource = await base.DownloadHttpFile(requestUri, cancellationToken);
        if (resource.Content is not null &&
            requestUri.OriginalString.EndsWith(".webp", StringComparison.OrdinalIgnoreCase))
        {
            using var img = await Image.LoadAsync(resource.Content, cancellationToken);

            var convertedStream = new System.IO.MemoryStream();
            await img.SaveAsPngAsync(convertedStream, cancellationToken);
            convertedStream.Position = 0L;
            resource.Content.Dispose();
            resource.Content = convertedStream;
        }
        return resource;
    }
}


HtmlConverter converter = new HtmlConverter(mainPart, new WebPWebRequest());
await converter.ParseBody(@"<img src='https://www.gstatic.com/webp/gallery/1.webp'>");
```

## Inline (base 64)

The library support the data URI format as specified by the IETF.
More detailed information available on [wikipedia](http://en.wikipedia.org/wiki/Data_URI_scheme).

```html
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUA
AAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO
9TXL0Y4OHwAAAABJRU5ErkJggg==" alt="Red dot" />
```

# Download of images

The default behavior of the library is to download images through a static instance of `System.Net.Http.HttpClient`.
The main class `HtmlConverter` accepts a `HtmlToOpenXml.IO.IWebRequest` interface.
You can either override the existing implementation `HtmlToOpenXml.IO.DefaultWebRequest`, create a new instance and providing your `System.Net.Http.HttpClient` (typically for IoC scenario), or rolling out your own `HtmlToOpenXml.IO.IWebRequest`.

# Border support

The _border_, _border-style_, _border-width_ and _border-color_ style attributes are interpreted.
border-style could take these values:   dotted, dashed, solid, double, inset, outset or none.
border-width only support px units or these reserved keywords: medium, thick or thin.

# Legend

You can add a legend above or below an image.

![](https://github.com/onizet/html2openxml/blob/dev/docs/images/ImageProcessing_figcaption.jpg)

The synthax is similarly to the [&lt;figcaption&gt; tag](http://www.w3schools.com/html5/tag_figcaption.asp) included in Html5:
```html
<figure>
  <img src="img_pulpit.jpg" width="304" height="228" />
  <figcaption>A view of the pulpit rock in Norway</figcaption>
</figure>
```

or inverse the line &lt;figcaption&gt; and &lt;img&gt; to display the legend above.

# Legacy documentation based on version prior to 2.2

## Automatic Download

The automatic download uses a [classic System.Net.WebClient](http://msdn.microsoft.com/en-us/library/system.net.webclient%28VS.80%29.aspx) in anonymous mode.
Since v1.4, you can specify your credentials and/or the proxy or still handling the ProvisionImage event.

```c#
converter.WebProxy.Credentials = new NetworkCredential("john", "123456", "codeplex");
converter.WebProxy.Proxy = new System.Net.WebProxy("http://proxy-isa:8080");
```

## Manually download image

HtmlToOpenXml automatically download the image. However, you can either ignore any &lt;img&gt; tag or manually read the image from a data cache or provide some credentials to grab them.
You can set the property that control this behavior like this:

```c#
converter.ImageProcessing = ImageProcessing.ManualProvisioning;
converter.ProvisionImage += converter_ProvisionImage;

...

private void converter_ProvisionImage(object sender, ProvisionImageEventArgs e)
{
       // Read the image from the file system:
        e.Data = File.ReadAllBytes(@"c:\inetpub\wwwroot\mysite\images\" + e.ImageUrl);
}
```

You can set manually the image size or leave empty (0,0) to let the converter detects the image size.

```c#
e.ImageSize = new System.Drawing.Size(50, 50);
```

## Resolve relative image link

If you let the default image processing to "AutomaticDownload", the converter will not be able to resolve url like :  **"/_layouts/images/pic.gif"**.
These images will be ignored unless you set the property:

```c#
converter.BaseImageUrl = new Uri("http://myserver:8080/");
```

It's possible to work with local images

```c#
converter.BaseImageUrl = new Uri("C:\inetpub\wwwroot\static-assets\");
```

## Specify the dimension of an image

The converter take care of the **width** and **height** attributes on the &lt;img&gt; tag.
The size should be in **pixels** (px).

If no dimension is specified, the image size is automatically detected through HtmlToOpenXml.ImageHeader.GetDimensions().
This class give you the image size without reading the entire file. This code was found on [stackoverflow forum](http://stackoverflow.com/questions/111345)

If only one of the two attributes is specified, the image is resized regarding the **aspect ratio**.
