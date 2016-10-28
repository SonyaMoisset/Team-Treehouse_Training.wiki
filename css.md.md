# CSS code guide

> Every line of code should appear to be written by a single person, no matter the number of contributors.

**Table of contents**
- CSS syntax
- Declaration order
- Media query placement
- Prefixed properties
- Rules with single declarations
- Shorthand notation
- Comments
- Classes
- Selectors
- Organization
------------------------

# Syntax
- Use soft tabs with two spaces
- When grouping selectors, keep individual selectors to a single line.
- Include one space before the opening brace of declaration blocks for legibility.
- Place closing braces of declaration blocks on a new line.
- Include one space after ```:``` for each declaration.
- Each declaration should appear on its own line for more accurate error reporting.
- End all declarations with a semi-colon.
- Always put a blank line (two line breaks) between rules.
- Use single quotation marks for attribute selectors and property values.
- Comma-separated property values should include a space after each comma (e.g., ```box-shadow```).
- Don't include spaces after commas within ```rgb()```, ```rgba()```, ```hsl()```, ```hsla()```, or ```rect()``` values. This helps differentiate multiple color values (comma, no space) from multiple property values (comma with space).
- Don't prefix property values or color parameters with a leading zero (e.g., ```.5``` instead of ```0.5``` and ```-.5px``` instead of ```-0.5px```).
- Lowercase all hex values, e.g., ```#fff```.
- Use shorthand hex values where available, e.g., ```#fff``` instead of ```#ffffff```
- Avoid specifying units for zero values, e.g., ```margin: 0;``` instead of ```margin: 0px;```

```CSS
/* Bad CSS */
.selector, .selector-secondary, .selector[type=text] {
  padding:15px;
  margin:0px 0px 15px;
  background-color:rgba(0, 0, 0, 0.5);
  box-shadow:0px 1px 2px #CCC,inset 0 1px 0 #FFFFFF
}

/* Good CSS */
.selector,
.selector-secondary,
.selector[type="text"] {
  padding: 15px;
  margin-bottom: 15px;
  background-color: rgba(0,0,0,.5);
  box-shadow: 0 1px 2px #ccc, inset 0 1px 0 #fff;
}
```


# Declaration order
Related property should be grouped together following the order:
1. Positioning
2. Box model
3. Typographic
4. Visual

Positioning comes first because it can remove an element from the normal flow of the document and override box model related styles.
The box model comes next as it dictates a component's dimensions and placement.
Everything else takes place inside the component or without impacting the previous two sections, and thus they come last.

```CSS
.declaration-order {
  /* Positioning */
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 100;

  /* Box-model */
  display: block;
  float: right;
  width: 100px;
  height: 100px;

  /* Typography */
  font: normal 13px "Helvetica Neue", sans-serif;
  line-height: 1.5;
  color: #333;
  text-align: center;

  /* Visual */
  background-color: #f5f5f5;
  border: 1px solid #e5e5e5;
  border-radius: 3px;

  /* Misc */
  opacity: 1;
}
```


# Media query placement
Place media queries as close to their relevant rule sets whenever possible.
Don't bundle them all in a separate stylesheet or at the end of the document.

```CSS
.element { ... }
.element-avatar { ... }
.element-selected { ... }

@media (min-width: 480px) {
  .element { ...}
  .element-avatar { ... }
  .element-selected { ... }
}
```


# Prefixed properties
When using vendor prefixed properties, indent each property such that the declaration's value lines up vertically for easy multi-line editing.


```CSS
/* Prefixed properties */
.selector {
  -webkit-box-shadow: 0 1px 2px rgba(0,0,0,.15);
          box-shadow: 0 1px 2px rgba(0,0,0,.15);
}
```


# Single declarations
In instances where a rule set includes only one declaration, consider removing line breaks for readability and faster editing. Any rule set with multiple declarations should be split to separate lines.

The key factor here is error detection. With a single declaration, there's no missing it. With multiple declarations, separate lines is a must for sanity.

```CSS
/* Single declarations on one line */
.span1 { width: 60px; }
.span2 { width: 140px; }
.span3 { width: 220px; }

/* Multiple declarations, one per line */
.sprite {
  display: inline-block;
  width: 16px;
  height: 15px;
  background-image: url(../img/sprite.png);
}
.icon           { background-position: 0 0; }
.icon-home      { background-position: 0 -20px; }
.icon-account   { background-position: 0 -40px; }
```


# Shorthand notation
Use shorthand properties where possible. Common shorthand properties include:
- padding
- margin
- font
- background
- border
- border-radius

CSS offers a variety of shorthand properties (like font) that should be used whenever possible, even in cases where only one value is explicitly set.       
Using shorthand properties is useful for code efficiency and understandability.

```CSS
/* Bad example */
.element {
    border-top-style: none;
    font-family: palatino, georgia, serif;
    font-size: 100%;
    line-height: 1.6;
    padding-bottom: 2em;
    padding-left: 1em;
    padding-right: 1em;
    padding-top: 0;
}

/* Good example */
.element {
    border-top: 0;
    font: 100%/1.6 palatino, georgia, serif;
    padding: 0 1em 2em;
}
```


# Comments
Code is written and maintained by people. Ensure your code is descriptive, well commented, and approachable by others. Great code comments convey context or purpose.
Do not simply reiterate a component or class name.
Be sure to write in complete sentences for larger comments and succinct phrases for general notes.

```CSS
/* Bad example */
/* Modal header */
.modal-header {
  ...
}

/* Good example */
/* Wrapping element for .modal-title and .modal-close */
.modal-header {
  ...
}
```


# ID and Class Naming
- Keep classes lowercase and use dashes (not underscores or camelCase). Dashes serve as a natural breaks in related class
- Avoid excessive and arbitrary shorthand notation. ```.btn``` is useful for button, but ```.s``` doesn't mean anything.
- Keep classes as short and succinct as possible.
- Instead of presentational or cryptic names, always use ID and class names that reflect the purpose of the element in question, or that are otherwise generic.
- Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change.
- Using functional or generic names reduces the probability of unnecessary document or template changes.
- Prefix classes based on the closest parent or base class.
- Use ```.js-*``` classes to denote behavior (as opposed to style), but keep these classes out of your CSS.

```CSS
/* Not recommended: meaningless */
#yee-1901 {}

/* Not recommended: presentational */
.button-green {}
.clear {}

/* Recommended: specific */
#gallery {}
#login {}
.video {}

/* Recommended: generic */
.aux {}
.alt {}
```

- Try to convey what an ID or class is about while being as brief as possible.
- Using ID and class names this way contributes to acceptable levels of understandability and code efficiency.

```CSS
/* Not recommended */
#navigation {}
.atr {}
/* Recommended */
#nav {}
.author {}
```


# Selectors
- Use classes over generic element tag for optimum rendering performance.
- Avoid using several attribute selectors on commonly occuring components. Browser performance is known to be impacted by these.
- Keep selectors short and strive to limit the number of elements in each selector to three.
- Scope classes to the closest parent **only** when necessary (when not using prefixed classes).

```CSS
/* Bad example */
span { ... }
.page-container #stream .stream-item .tweet .tweet-header .username { ... }
.avatar { ... }

/* Good example */
.avatar { ... }
.tweet-header .username { ... }
.tweet .avatar { ... }
```

- Avoid qualifying ID and class names with type selectors.
- Unless necessary (for example with helper classes), do not use element names in conjunction with IDs or classes.
- Avoiding unnecessary ancestor selectors is useful for performance reasons.

```CSS
/* Not recommended */
ul#example {}
div.error {}
/* Recommended */
#example {}
.error {}
```


# Organization
- Organize sections of code by component.
- Develop a consistent commenting hierarchy.
- Use consistent white space to your advantage when separating sections of code for scanning larger documents.
- When using multiple CSS files, break them down by component instead of page. Pages can be rearranged and components moved.

```CSS
/*
 * Component section heading
 */

.element { ... }


/*
 * Component section heading
 *
 * Sometimes you need to include optional context for the entire component. Do that up here if it's important enough.
 */

.element { ... }

/* Contextual sub-component or modifier */
.element-heading { ... }
```


# Editor preferences
- Use soft-tabes set to two spaces.
- Trim trailing white space on save.
- Set encoding to UTF-8.
- Add new line at end of files.


# CSS Validity
Unless dealing with CSS validator bugs or requiring proprietary syntax, use valid CSS code.
Use tools such as the [W3C CSS validator](https://jigsaw.w3.org/css-validator/) to test.
Using valid CSS is a measurable baseline quality attribute that allows to spot CSS code that may not have any effect and can be removed, and that ensures proper CSS usage.
