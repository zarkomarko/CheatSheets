# MarkDown Syntax
## Headers, paragraphs and text formatting

Headings are created by putting 1-6 hashes ("#" to "######") at line-start for level 1 to 6 Headers

```md
# Main Header
## Subheader
###### Header Level 6
```

---

Normal text will be stripped of redundant white space, as well as Line Breaks. 
This is actually another line of text, but it should show up right after the first.
This is, if there is enough space in the previous line.

Emtpy lines between text create a new paragraph.

Lines ending with 2 spaces `  ` at the end  
add a line break!

---

Line separators are done by 3 dashes

---

Text can be formatted _italic_ or __bold__ or ___both___ in three different ways.  

- Put 1 `_` or `*` back & front like:  
`_italic_` and `*italic as well*` become _italic_ and *italic as well*
- Put 2 `__` or `**` back & front like:  
`__bold__` and `**bold as well**` become __bold__ and **bold as well**
- Put 3 `___` or `***` back & front like:  
`___bold and italic___` and `***this as well***` become ___bold and italic___ and ***this as well***


## Lists (Heading 2)
### Ordered Lists

1. First
2. Second
3. Numbers
    1. Numbers
    1. Don't matter

### Unordered Lists

* Put asterisks in
* front of text
* for unordered lists
    * and nest with
    * identation

+ Can also use plus sign

- Can also use dash

## Links and Images
### Links

Link are created by Linkttext in Brackets followed by address in parentheses
[Linktext to click](https://github.com).
```
[Linktext to click](https://github.com)
```

### Images

Images are done almost the same:  
put an exclamation mark in front of the brackets and the alt-text into the brackets ...

```
![A image of the cheatsheet](/sheet4.png)
```
![A image of the cheatsheet](/sheet4.png)
![Alt Text for screenreader or missing file](/nofile.png)

#### Code Heading 4

```js
let x = 42;

function meaningOfLife()
{
    return x;
}
```

##### Heading 5
###### Heading 6



> This is a quote
>
>> And this is a nested quote

🩹

- [ ] Must_include_space
- [x] Completed

![Relative](/sheet1.png)
![Relative](/sheet2.png)
![Relative](/sheet3.png)
![Relative](/sheet4.png)