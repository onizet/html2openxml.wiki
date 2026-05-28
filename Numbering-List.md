Numbering lists are `ol` and `ul` tags. Nested lists are supported, with a maximum of 8 depths (limitation of MS Word).

## List Styles

### Standard 

Those are the W3C list types supported.

- decimal
- disc
- square
- circle
- upper-alpha and lower-alpha
- upper-roman and lower-roman
- upper-greek and lower-greek
- dash (which is not standard but convenient)
- custom, for example: `list-style-type: '+'`

Alternatively, you can use the [type](https://www.w3schools.com/tags/att_ol_type.asp) attribute: `<ol type="1|a|A|i|I">`

### Tiered numbering

Numbering on headings (i.e., 1.1, 1.2, 2.1, ...) are automatically detected and we apply a non-standardised list style: `decimal-tiered`. You may also use this value on your lists.

To disable the detection on headings, turn this flag off:

```c#
converter.SupportsHeadingNumbering = false;
```

## Reset or override first number

By default, the numbering continues between 2 consecutive lists.
If you want to reset the incremental of the next list -or- if you want to start on a defined value, you can use the attribute `start` on the `ol` tag.

```html
<ol start="0"><li>Item</li></ol>
<ol start="50"><li>Item</li></ol>
```

To globally always reset the numbering, you can just opt-out this flag:

```c#
HtmlConverter.ContinueNumbering = false;
```

## Nested tables

Tables inside a nested list are also aligned to respect the list hanging.

```html
<ol>
   <li>Item 1
       <table><tr><td>Cell1</td></tr></table>
       <ol>
           <li>Item 1.1
               <table><tr><td>Cell1.1</td></tr></table>
           </li>
      </ol>
   </li>
</ol>
```

<img width="606" alt="list nested table" src="https://github.com/user-attachments/assets/1d6606bc-8c9d-46ef-8806-d559928a4f97" />

