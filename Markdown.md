# Basic styling

STL supports basic styling of text

| Style       | Syntax  | Example                      | Output
| ----------- | ------- | ---------------------------- | -------
| Bold        | `** **` | `**This is bold**`           | **This is bold**
| Italic      | `* *`   | `*This is italic*`           | *This is italic*
| Underline   | `_ _`   | `_This is underlined text_`  | ![](https://github.com/svengetsilverfincom/sf-templates/blob/master/images/style_underlined.png)
| Bold & Italic & Underlined | `***_ _***` | `***_This is bold, italic and underlined_***` |  ![](https://github.com/svengetsilverfincom/sf-templates/blob/master/images/style_bold_italic_underlined.png)

<br>

We have other styling possibilities as well, that could be handy if we wish to create our own text template:

If we put following text: 

```
This is sentence 1. 


And this is 2. 
```

Notice that between those 2 sentences, there are 2 blank lines, but the output in Silverfin will be: 

>This is sentence 1. 

>And this is 2. 

There's only 1 blank line between the 2 sentences; no matter how many blank lines you put, it will always be rendered to 1 blank line. 

To create more space between 2 texts, you could use a  : 
```
This is sentence 1. 

<br>

And this is 2. 
```

Creates following: 

This is sentence 1.

<br>

And this is 2. 

Here's how you could list things: 
```
+ closure fiscal year 
+ taxes
  - vat
  - belcotax
```
+ closure fiscal year 
+ taxes
  - vat
  - belcotax

You can even quickly number a list, without numbering all those lines: 
```
1. reporting 
1. taxes 
1. accounts
```
1. reporting 
1. taxes 
1. accounts

If you want to give a title to a text, you could do something like this:
```
---------------------

->Title<-

---------------------
```
![](https://github.com/svengetsilverfincom/sf-templates/blob/master/images/Titel%20gecentreerd.png)

Mark the -> & <- that lets you center some text. 

<br>

# Tables

A table will be used quite often, because it lets you align text in columns (f.i. if you want to compare 2 book years).

A table is mainly constructed with `|`. It consists of an optional header line that defines the markup of the table, and rows. A simple table can look like this:

```
| A table header | Another table header  |
|----------------|-----------------------|
| Table content  | other table content   |
| 2nd row content| other 2nd row content |
```

* **Before and after a table there must be an empty line!**
* Alignment of the `|` is not necessary and only allows for better reading.
* The table header is optional

Alignment for a column is done by adding semi colons to the table header:

```
|:-----------------:|----------------------:|:----------------|
| centered content  | right aligned content | left aligned content (default)
```

Let's look into it, in more detail. 





