## This is the complete list of tags supported by Html to OpenXml.
Please refer to this [w3schools site](http://www.w3schools.com_tags_default.asp) for any questions about a markup.

**&lt;a&gt;**
* href except if it starts with javascript: or is an anchor. The only one anchor accepted is:  #_top that generates a bookmark in Word.
* Image link are supported too. &lt;a&gt;&lt;img /&gt;&lt;/a&gt;
**&lt;abbr&gt;**
**&lt;acronym&gt;**
**&lt;article&gt;**
**&lt;aside&gt;**
**&lt;b&gt;**
**&lt;blockquote&gt;**
**&lt;body&gt;**
**&lt;br&gt;**
**&lt;caption&gt;**
* align
* style:
	* text-align
**&lt;cite&gt;**
**&lt;del&gt;**
**&lt;div&gt;**
* align
* border
**&lt;dd&gt;**
**&lt;dt&gt;**
**&lt;em&gt;**
**&lt;font&gt;**
* size
* face
* border
**&lt;h1&gt;** to **&lt;h6&gt;**
**&lt;hr&gt;**
**&lt;figcaption&gt;**
**&lt;i&gt;**
**&lt;img&gt;**
* src: absolute or relative url.
* alt
* width
* height
* border
* style:
	* border-style
	* border-width
	* border-color
**&lt;ins&gt;**
**&lt;li&gt;**
**&lt;ol&gt;**
**&lt;p&gt;**
* align
* margin-top/margin-bottom
**&lt;pre&gt;**
	* border
**&lt;span&gt;**
	* border
**&lt;s&gt;**
**&lt;strike&gt;**
**&lt;strong&gt;**
**&lt;sub&gt;**
**&lt;sup&gt;**
**&lt;table&gt;**
* align
* border
* padding
* margin
* width (px, pt, %)
**&lt;tbody&gt;**
**&lt;td&gt;**
* colspan
* rowspan
* width (px, pt, %)
* style:
	* writing-mode = tb-lr or tb-rl  (for vertical text)
	* padding
**&lt;tfoot&gt;**
**&lt;th&gt;**
**&lt;thead&gt;**
**&lt;tr&gt;**
* height (px, pt, %)
**&lt;u&gt;**
**&lt;ul&gt;**

+Common:+

**&lt;body&gt;** **&lt;div&gt;** **&lt;dt&gt;** **&lt;font&gt;** **&lt;p&gt;** **&lt;pre&gt;** **&lt;span&gt;**
* lang
* color
* style:
	* page-break-after = always, page-break-before = always
	* text-align (not for **&lt;font&gt;**)
	* color
	* background-color
	* text-decoration = underline | line-through
	* font-style = italic | oblique
	* font-weight = bold | bolder

**&lt;tr&gt;** **&lt;td&gt;** **&lt;table&gt;** **&lt;thead&gt;** **&lt;tbody&gt;** **&lt;tfoot&gt;**
* bgcolor
* valign
* align
* style:
	* background-color
	* vertical-align
	* text-align
	* width (px, pt, %)

## Ignored Tags

**&lt;button&gt;**
**&lt;head&gt;**
**&lt;input&gt;**
**&lt;script&gt;**
**&lt;select&gt;**
**&lt;style&gt;**
**&lt;textarea&gt;**
**&lt;xml&gt;**