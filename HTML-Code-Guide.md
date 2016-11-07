> Every line of code should appear to be written by a single person, no matter the number of contributors.

------------------------

# Table of contents
- [Syntax](#syntax)
- [Formatting](#formatting)
- [Quotation marks](#quotation-marks)
- [Spacing](#spacing)
- [Reducing markup](#reducing-markup)
- [HTML Validity](#html-validity)
- [HTML5 doctype](#html5-doctype)
- [Language attribute](#language-attribute)
- [Character encoding](#character-encoding)
- [IE compatibility mode](#ie-compatibility-mode)
- [CSS and JS includes](#css-and-js-includes)
- [Attribute order](#attribute-order)
- [Boolean attributes](#boolean-attributes)
- [Multimedia fallback](#multimedia-fallback)
- [Forms](#forms)
- [Comments](#comments)
- [Action items](#action-items)

------------------------

# Purpose
- Strive to maintain HTML standards and semantics, but not at the expense of practicality.        
- Use the least amount of markup with the fewest intricacies whenever possible.           
- Use HTML elements for what they are meant to be used for.            

###<strong>Using HTML according to its purpose is important for accessibility, reuse, and code efficiency reasons.</strong>

------------------------

## Separation of Concerns
Strictly keep structure (markup), presentation (styling), and behavior (scripting) apart, and try to keep the interaction between the three to an absolute minimum.   

Make sure documents and templates contain only HTML that is solely serving structural purposes. Move everything presentational into style sheets, and everything behavioral into scripts.

Separating structure from presentation from behavior is important for maintenance reasons. It is always more expensive to change HTML documents and templates than it is to update style sheets and scripts.

```HTML
<!-- Not recommended -->
<!DOCTYPE html>
<title>Title</title>
<link rel="stylesheet" href="base.css" media="screen">
<link rel="stylesheet" href="grid.css" media="screen">
<h1 style="font-size: 3rem;">This is a H1 header/h1>
<p>This is a paragraph</p>
<center>I can’t believe there’s no way to control the styling of
  my website without doing everything all over again!</center>

<!-- Recommended -->
<!DOCTYPE html>
<title>Title</title>
<link rel="stylesheet" href="default.css">
<h1>My first CSS-only redesign</h1>
<p>Separating concerns and avoiding anything in the HTML of
  the website that is presentational.</p>
<p>It’s awesome!</p>
```

------------------------

## Syntax [top](#table-of-contents)
- Use soft tabs with four spaces.
- Nested elements should be indented once.
- Don't include a trailing slash in self-closing elements (HTML5 spec).

```HTML
<html>
  <head>
    <title>Worldremit</title>
  </head>
  <body>
    <img src="images/company-logo.png" alt="Company">
    <h1 class="hello-world">Hello, MISH!</h1>
  </body>
</html>
```

------------------------

## Formatting [top](#table-of-contents)
- Use the minimal, versionless and lowercase doctype.
- Define which language the page is written in.
- Include ```html```, ```head```, and ```body``` tags.
- Use a new line for every block, list, or table element, and indent every such child element.
- Independent of the styling of an element, put every block, list, or table element on a new line.
- Use lowercase names for elements and attributes.

```HTML
<blockquote>
  <p><em>Space</em>, the final frontier.</p>
</blockquote>

<ul>
  <li>Red</li>
  <li>Green</li>
  <li>Blue</li>
</ul>
```

------------------------

## Quotation Marks [top](#table-of-contents)
Use double ```("")``` rather than single quotation marks ```('')``` around attribute values.

```HTML
<!-- Not recommended -->
<a class='maia-button maia-button-secondary'>Sign in</a>

<!-- Recommended -->
<a class="maia-button maia-button-secondary">Sign in</a>
```

------------------------

## Spacing [top](#table-of-contents)
In general, liberal spacing is encouraged for improved human readability.

No whitespace at the end of line or on blank lines.

Separate attributes with a space.

------------------------

## Reducing Markup [top](#table-of-contents)
Whenever possible, avoid superfluous parent elements when writing HTML.

Many times this require iteration and refactoring, but produces less HTML.

```HTML
<!-- Not recommended -->
<span class="avatar">
    <img src="assets/img/img.png" alt="A picture of Jane Doe">
</span>

<!-- Recommended-->
<img class="avatar" src="assets/img/img.png" alt="A picture of Jane Doe">
```

------------------------

## HTML Validity [top](#table-of-contents)
Use a linter to detect errors and potential problems, such as the [W3C HTML validator](https://validator.w3.org/nu/).

Using valid HTML is a measurable baseline quality attribute that contributes to learning about technical requirements and constraints, and that ensures proper HTML usage.

------------------------

## HTML5 doctype [top](#table-of-contents)
- Enforce standards mode and more consistent rendering in every browser possible.

```HTML
<!doctype html>
<html>
  <head>
  </head>
</html>
```

------------------------

## Language attribute [top](#table-of-contents)
From the HTML5 spec:
> Authors are encouraged to specify a lang attribute on the root html element, giving the document's language. This aids speech synthesis tools to determine what pronunciations to use, translation tools to determine what rules to use, and so forth.

```HTML
<html lang="en-us">
  <!-- ... -->
</html>
```

------------------------

## Character encoding [top](#table-of-contents)
Ensure proper rendering of the content by declaring an explicit character encoding.

Most pages should use utf-8. The encoding should be defined as early as possible and must be in the first 1024 bytes of the document.

```HTML
<head>
  <meta charset="UTF-8">
</head>
```

------------------------

## IE compatibility mode [top](#table-of-contents)
IE supports the use of a document compatibility ```<meta>``` tag to specify what version of IE the page should rendered as.

It's most useful to instruct IE to use the latest supported mode with **edge mode**.

```HTML
<meta http-equiv="X-UA-Compatible" content="IE=Edge">
```

------------------------

##  CSS and JS includes [top](#table-of-contents)
There is no need to specify a type when including CSS and JS files as ```text/css``` and ```text/javascript``` are their respective defaults (HTML5 spec)

```HTML
<!-- Not recommended -->
<link rel="stylesheet" href="//www.google.com/css/maia.css"
  type="text/css">

<!-- Recommended -->
<link rel="stylesheet" href="//www.google.com/css/maia.css">
```

------------------------

## Attribute order [top](#table-of-contents)
HTML attributes should come in this particular order for easier reading of code:
- ```class```
- ```id```, ```name```
- ```data-*```
- ```src```, ```rel```, ```for```, ```type```, ```href```, ```value```
- ```title```, ```alt```
- ```role```, ```aria-*```

------------------------

## Boolean attributes [top](#table-of-contents)
A boolean attribute is one that needs no declared value.

XHTML required to declare a value, but HTML5 has no such requirement.

```HTML
<input type="text" disabled>

<input type="checkbox" value="1" checked>

<select>
  <option value="1" selected>1</option>
</select>
```

------------------------

## Multimedia Fallback [top](#table-of-contents)
For multimedia, offer alternative access.
- For images, use meaningful alternative text (alt)
- For video and audio use transcripts and captions, if available

Providing alternative contents is important for accessibility reasons

```HTML
<!-- Not recommended -->
<img src="spreadsheet.png">

<!-- Recommended -->
<img src="spreadsheet.png" alt="A picture of a cat lying on its back">
```

------------------------

## Forms [top](#table-of-contents)
Always include a ```for``` attribute for ```label``` elements.

```HTML
<!-- Not recommended -->
<label><input type="radio" name="input" value="first"> First</label>

<!-- Recommended -->
<input type="radio" name="input" id="input-1" value="first">
<label for="input-1">First</label>
```

Don't use the ```placeholder``` attribute for labeling; always use a ```label``` element.

```HTML
<!-- Not recommended -->
<input type="text" id="name" placeholder="Enter your name">

<!-- Recommended -->
<label for="name">Name</label>
<input id="name" type="text" placeholder="Enter your name">
```

------------------------

## Comments [top](#table-of-contents)        
Use comments to explain code: what does it cover, what purpose does it serve, why is respective solution used or preferred?

Comments are always preceded by a blank line.                     

```HTML
<!-- Good single line comment -->

<!--
Good example of a multi-line comment.
If your comment takes up multiple lines, please do this.
-->
```

------------------------

## Action items [top](#table-of-contents)
Mark todos and action items with ```TODO```.

Always report todos in TeamCity.   

```HTML
<!-- TODO: remove optional tags -->
<ul>
  <li>Red</li>
  <li>Green</li>
  <li>Blue</li>
</ul>
```
