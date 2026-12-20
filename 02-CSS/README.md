# CSS Tutorial: Basic to Advanced

CSS is the language we use to style an HTML document. Describes how HTML elements should be displayed.

## 1. Introduction to CSS

**CSS** (Cascading Style Sheets) controls how HTML elements look: colors, fonts, spacing, layout, and more.

### Syntax

```css
selector {
  property: value;
}
```

```css
h1 {
  color: blue;
  font-size: 32px;
}
```

| Part | Example | Meaning |
|------|---------|---------|
| Selector | `h1` | Which element to style |
| Property | `color` | What to change |
| Value | `blue` | What to change it to |
| Declaration | `color: blue;` | One property and value pair |

## Basic selectors

CSS selectors are used to "find" (or select) the HTML elements you want to style.

We can divide CSS selectors into five categories:

1. Simple selectors (select elements based on name, id, class)
2. Combinator selectors (select elements based on a specific relationship between them)
3. Pseudo-class selectors (select elements based on a certain state)
4. Pseudo-elements selectors (select and style a part of an element)
5. Attribute selectors (select elements based on an attribute or attribute value)

## The CSS element Selector

The element selector selects HTML elements based on the element name.

```css
/* Element selector */
p { color: gray; }
```

## The CSS class Selector

The class selector selects HTML elements with a specific class attribute.

To select elements with a specific class, write a period (.) character, followed by the class name.

```css
/* Class selector (used on many elements) */
.highlight { background: yellow; }
```

## The CSS id Selector

The id selector uses the id attribute of an HTML element to select a specific element.

The id of an element is unique within a page, so the id selector is used to select one unique element!

To select an element with a specific id, write a hash (#) character, followed by the id of the element.

```css
/* ID selector (used on one element) */
#title { font-size: 40px; }
```

## The CSS Grouping Selector

The grouping selector selects all the HTML elements with the same style definitions. To group selectors, separate each selector with a comma.

```css
/* Group selector */
h1, h2, h3 { font-family: Arial; }
```

## Descendant selector (or descendant combinator)

The CSS descendant combinator (a single space) is used to select elements inside elements.

Elements matched by the second selector are selected if they have an ancestor (parent, parent's parent, parent's parent's parent, etc.) element matching the first selector.
```css
/* Descendant selector */
div p { color: red; }
```

## The CSS Universal Selector

The universal selector (*) selects all HTML elements on the page.

```css
/* Universal selector */
* { margin: 0; }
```

```html
<p class="highlight">Highlighted text</p>
<h1 id="title">Title</h1>
```

### Comments in CSS

```css
/* This is a CSS comment */
```

### Cascading, in short

When rules conflict, the browser decides using:

1. **Importance:** `!important` wins over everything (avoid it).
2. **Specificity:** `#id` beats `.class`, and `.class` beats `element`.
3. **Order:** if all else is equal, the rule written last wins.

---

## 2. Inline CSS

CSS written directly in an element using the `style` attribute.

```html
<p style="color: red; font-size: 20px;">This is red text.</p>
```

| Pros | Cons |
|------|------|
| Quick for a single element | Cannot be reused |
| Highest priority over other CSS | Mixes style with HTML, hard to maintain |
| Good for quick tests | Not recommended for real projects |

---

## 3. Internal CSS

CSS written inside a `<style>` tag in the `<head>` of the same HTML file.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      body {
        background-color: #f4f4f4;
      }
      h1 {
        color: darkblue;
      }
      .note {
        color: green;
      }
    </style>
  </head>
  <body>
    <h1>Hello</h1>
    <p class="note">Styled with internal CSS.</p>
  </body>
</html>
```

| Pros | Cons |
|------|------|
| Styles a whole page in one place | Only works for that one page |
| No extra file needed | Makes the HTML file larger |

---

## 4. External CSS

CSS written in a separate `.css` file and linked to the HTML with `<link>`.

**style.css**

```css
body {
  font-family: Arial, sans-serif;
  background-color: #fafafa;
}

h1 {
  color: crimson;
}
```

**index.html**

```html
<head>
  <link rel="stylesheet" href="style.css" />
</head>
```

| Pros | Cons |
|------|------|
| One file can style many pages | Needs an extra file request |
| Clean, easy to maintain | |
| Browser caches the file | |

### Comparison

| | Inline | Internal | External |
|---|--------|----------|----------|
| Location | `style` attribute | `<style>` in head | Separate `.css` file |
| Reusable | No | One page only | Many pages |
| Best for | Quick tests | Single-page sites | Real projects |

Priority order (when rules conflict at equal specificity): **Inline > Internal > External**, depending on which is loaded last. Best practice is to use **external CSS**.

---

## 5. Colors

### Color formats

```css
p {
  color: red;                    /* Named color */
  color: #ff0000;                /* Hex */
  color: rgb(255, 0, 0);         /* RGB */
  color: rgba(255, 0, 0, 0.5);   /* RGB with opacity */
  color: hsl(0, 100%, 50%);      /* Hue, Saturation, Lightness */
  color: hsla(0, 100%, 50%, 0.5);/* HSL with opacity */
}
```

| Format | Example | Notes |
|--------|---------|-------|
| Name | `tomato` | 140+ built-in names |
| Hex | `#ff6347` | `#RRGGBB`; short form `#f63` |
| RGB | `rgb(255, 99, 71)` | Values 0-255 |
| RGBA | `rgba(255, 99, 71, 0.5)` | Last value is opacity (0-1) |
| HSL | `hsl(9, 100%, 64%)` | Hue 0-360, then percentages |

### Where colors are used

```css
.box {
  color: white;                  /* Text color */
  background-color: #3498db;     /* Background color */
  border: 2px solid #2c3e50;     /* Border color */
}
```

### Gradients

```css
.gradient {
  background: linear-gradient(to right, #ff7e5f, #feb47b);
}

.radial {
  background: radial-gradient(circle, yellow, orange);
}
```

### Opacity

```css
.faded {
  opacity: 0.5; /* Whole element becomes 50% transparent */
}
```

### CSS variables for colors

```css
:root {
  --primary: #3498db;
  --text: #2c3e50;
}

h1 {
  color: var(--primary);
}
p {
  color: var(--text);
}
```

---

## 6. Fonts

### font-family

Sets the typeface. Always give fallback fonts.

```css
body {
  font-family: "Poppins", Arial, sans-serif;
}
```

Generic families: `serif`, `sans-serif`, `monospace`, `cursive`, `fantasy`.

### font-size

```css
p { font-size: 16px; }
h1 { font-size: 2rem; }
```

| Unit | Meaning |
|------|---------|
| `px` | Fixed pixels |
| `em` | Relative to the parent's font size |
| `rem` | Relative to the root (`html`) font size |
| `%` | Percentage of the parent's size |
| `vw` | Percentage of the viewport width |

### font-weight

```css
p { font-weight: bold; }   /* or 700 */
p { font-weight: 400; }    /* normal */
p { font-weight: 300; }    /* light */
```

### font-style

```css
p { font-style: italic; }
```

### Google Fonts

Add the font in `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap" rel="stylesheet">
```

Then use it in CSS:

```css
body {
  font-family: "Poppins", sans-serif;
}
```

### @font-face (custom font files)

```css
@font-face {
  font-family: "MyFont";
  src: url("fonts/MyFont.woff2") format("woff2");
}

body {
  font-family: "MyFont", sans-serif;
}
```

### Shorthand

```css
p {
  font: italic bold 18px/1.5 Arial, sans-serif;
  /* style weight size/line-height family */
}
```

---

## 7. Typography

Typography is how text is styled and arranged to be readable.

```css
p {
  color: #333;
  font-size: 18px;
  line-height: 1.6;
  letter-spacing: 1px;
  word-spacing: 4px;
  text-transform: uppercase;
  text-decoration: underline;
  text-indent: 30px;
  text-shadow: 2px 2px 4px gray;
}
```

| Property | Purpose | Values |
|----------|---------|--------|
| `line-height` | Space between lines | `1.5`, `24px` |
| `letter-spacing` | Space between letters | `2px` |
| `word-spacing` | Space between words | `5px` |
| `text-transform` | Change letter case | `uppercase`, `lowercase`, `capitalize` |
| `text-decoration` | Underline, strikethrough | `underline`, `line-through`, `overline`, `none` |
| `text-indent` | Indent the first line | `30px` |
| `text-shadow` | Shadow behind text | `2px 2px 4px gray` |
| `white-space` | How spaces and wrapping behave | `nowrap`, `pre`, `normal` |
| `text-overflow` | What to do with overflowing text | `ellipsis`, `clip` |

### Remove underline from links

```css
a {
  text-decoration: none;
}
```

### Truncate text with "..."

```css
.title {
  width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

### Good typography tips

- Use `line-height` between `1.4` and `1.8` for body text.
- Keep lines of text around 50-75 characters wide.
- Use 2 fonts at most (one for headings, one for body).
- Make sure text color has enough contrast with the background.

---

## 8. Text alignment

### text-align (horizontal)

```css
p { text-align: left; }      /* default */
p { text-align: right; }
p { text-align: center; }
p { text-align: justify; }   /* stretches lines to equal width */
```

### vertical-align

Works for inline elements and table cells.

```css
img { vertical-align: middle; }
td  { vertical-align: top; }
```

### Centering things

**Center text:**

```css
h1 { text-align: center; }
```

**Center a block element horizontally:**

```css
.box {
  width: 300px;
  margin: 0 auto;
}
```

**Center anything (horizontally and vertically) with Flexbox:**

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

---

## 9. Box Model

Every HTML element is a rectangular box. The box model describes the space that box takes up.

From inside to outside:

```
+------------------------------------+
|              MARGIN                |
|   +----------------------------+   |
|   |          BORDER            |   |
|   |   +--------------------+   |   |
|   |   |      PADDING       |   |   |
|   |   |   +------------+   |   |   |
|   |   |   |  CONTENT   |   |   |   |
|   |   |   +------------+   |   |   |
|   |   +--------------------+   |   |
|   +----------------------------+   |
+------------------------------------+
```

| Layer | Meaning |
|-------|---------|
| Content | The actual text or image |
| Padding | Space **inside** the border, around the content |
| Border | The line around the padding |
| Margin | Space **outside** the border, between elements |

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

### Total size calculation (default)

```
Total width  = width + left/right padding + left/right border
             = 200 + 40 + 10 = 250px
Total height = height + top/bottom padding + top/bottom border
```

### box-sizing

By default (`content-box`), padding and border are **added** to the width. With `border-box`, they are **included** in it, which is much easier to work with.

```css
* {
  box-sizing: border-box;
}
```

With `border-box`, `width: 200px` stays 200px in total, even with padding and border.

### Other size properties

```css
.box {
  min-width: 100px;
  max-width: 600px;
  min-height: 50px;
  max-height: 400px;
  overflow: auto;   /* what to do if content is too big */
}
```

---

## 10. Margin

Margin is the space **outside** an element's border. It pushes other elements away.

```css
.box {
  margin: 20px;
}
```

### Individual sides

```css
.box {
  margin-top: 10px;
  margin-right: 20px;
  margin-bottom: 30px;
  margin-left: 40px;
}
```

### Shorthand

```css
margin: 10px;                 /* all four sides */
margin: 10px 20px;            /* top/bottom  left/right */
margin: 10px 20px 30px;       /* top  left/right  bottom */
margin: 10px 20px 30px 40px;  /* top  right  bottom  left (clockwise) */
```

### Center a block element

```css
.box {
  width: 600px;
  margin: 0 auto;
}
```

`auto` splits the leftover space equally on the left and right. It needs a set `width`.

### Negative margin

```css
.box {
  margin-top: -10px; /* pulls the element upward */
}
```

### Margin collapse

When the **vertical** margins of two block elements touch, they merge into the larger one instead of adding up.

```css
.a { margin-bottom: 30px; }
.b { margin-top: 20px; }
/* Gap between them = 30px, not 50px */
```

This only happens vertically, not horizontally. It does not happen inside flex or grid containers.

### Reset default margins

```css
* {
  margin: 0;
  padding: 0;
}
```

---

## 11. Padding

Padding is the space **inside** an element, between its content and its border. The element's background color covers the padding area.

```css
.box {
  padding: 20px;
}
```

### Individual sides

```css
.box {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 30px;
  padding-left: 40px;
}
```

### Shorthand (same as margin)

```css
padding: 10px;                 /* all four sides */
padding: 10px 20px;            /* top/bottom  left/right */
padding: 10px 20px 30px;       /* top  left/right  bottom */
padding: 10px 20px 30px 40px;  /* top  right  bottom  left */
```

### Example: button

```css
.btn {
  background-color: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
}
```

### Margin vs padding

| Margin | Padding |
|--------|---------|
| Space outside the border | Space inside the border |
| Background color not applied | Background color applied |
| Can be negative | Cannot be negative |
| Can be `auto` | Cannot be `auto` |
| Can collapse vertically | Never collapses |

---

## 12. Borders

A border is a line drawn around an element, between the padding and the margin.

```css
.box {
  border: 2px solid black;
}
```

The shorthand is `border: width style color;`

### border-style

```css
border-style: solid;
border-style: dashed;
border-style: dotted;
border-style: double;
border-style: groove;
border-style: ridge;
border-style: none;
```

A border will not show unless it has a `style`.

### Individual properties

```css
.box {
  border-width: 3px;
  border-style: solid;
  border-color: tomato;
}
```

### Individual sides

```css
.box {
  border-top: 2px solid red;
  border-bottom: 4px dashed blue;
  border-left: none;
}
```

### border-radius (rounded corners)

```css
.box {
  border-radius: 10px;       /* all corners */
  border-radius: 10px 20px;  /* top-left+bottom-right  top-right+bottom-left */
}

.circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;        /* perfect circle */
}
```

### outline

Like a border, but drawn **outside** the border and does not take up space.

```css
button:focus {
  outline: 2px solid orange;
  outline-offset: 3px;
}
```

### box-shadow

```css
.card {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  /* x-offset  y-offset  blur  color */
}
```

---

## 13. Flexbox

Flexbox is a one-dimensional layout system. It arranges items in a **row or column**, and makes it easy to align, space and distribute them.

### Basic setup

Make a parent a flex container. Its direct children become **flex items**.

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container {
  display: flex;
}
```

### Main axis and cross axis

- **Main axis:** the direction items are laid out (row by default, left to right).
- **Cross axis:** perpendicular to the main axis.

```
flex-direction: row

Main axis  ------------------>
           +-----+ +-----+ +-----+     |
           |  1  | |  2  | |  3  |     | Cross axis
           +-----+ +-----+ +-----+     v
```

---

### Properties for the container

#### flex-direction

```css
.container {
  flex-direction: row;            /* default, left to right */
  flex-direction: row-reverse;    /* right to left */
  flex-direction: column;         /* top to bottom */
  flex-direction: column-reverse; /* bottom to top */
}
```

#### justify-content (alignment on the main axis)

```css
.container {
  justify-content: flex-start;    /* default, items at the start */
  justify-content: flex-end;      /* items at the end */
  justify-content: center;        /* items in the center */
  justify-content: space-between; /* equal space between items */
  justify-content: space-around;  /* equal space around each item */
  justify-content: space-evenly;  /* equal space everywhere */
}
```

#### align-items (alignment on the cross axis)

```css
.container {
  align-items: stretch;     /* default, items fill the height */
  align-items: flex-start;  /* top */
  align-items: flex-end;    /* bottom */
  align-items: center;      /* middle */
  align-items: baseline;    /* align text baselines */
}
```

#### flex-wrap

By default, items stay on one line and shrink. `wrap` lets them move to the next line.

```css
.container {
  flex-wrap: nowrap;        /* default */
  flex-wrap: wrap;
  flex-wrap: wrap-reverse;
}
```

#### align-content

Aligns multiple lines of items on the cross axis. It only works when `flex-wrap: wrap` creates more than one line.

```css
.container {
  align-content: flex-start | center | space-between | space-around | stretch;
}
```

#### gap

Space between items (cleaner than margins).

```css
.container {
  gap: 20px;               /* row and column gap */
  gap: 10px 30px;          /* row-gap column-gap */
}
```

#### flex-flow (shorthand)

```css
.container {
  flex-flow: row wrap;   /* flex-direction + flex-wrap */
}
```

---

### Properties for the items

#### flex-grow

How much an item grows to fill extra space.

```css
.item { flex-grow: 1; }   /* takes an equal share of free space */
.big  { flex-grow: 2; }   /* takes twice the share */
```

#### flex-shrink

How much an item shrinks when there is not enough space.

```css
.item { flex-shrink: 1; }  /* default, can shrink */
.fixed { flex-shrink: 0; } /* never shrinks */
```

#### flex-basis

The starting size of an item before growing or shrinking.

```css
.item { flex-basis: 200px; }
```

#### flex (shorthand)

```css
.item { flex: 1; }           /* grow 1, shrink 1, basis 0 */
.item { flex: 0 0 200px; }   /* fixed 200px: no grow, no shrink */
/* flex: grow shrink basis */
```

#### align-self

Overrides `align-items` for one item.

```css
.item { align-self: flex-end; }
```

#### order

Changes the visual order (default is `0`).

```css
.item { order: -1; }  /* moves to the front */
.item { order: 2; }
```

---

### Common Flexbox examples

#### 1. Perfect centering

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

#### 2. Navigation bar

```html
<nav class="navbar">
  <div class="logo">MySite</div>
  <ul class="links">
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background: #2c3e50;
  color: white;
}

.links {
  display: flex;
  gap: 20px;
  list-style: none;
}
```

#### 3. Equal-width columns

```css
.row {
  display: flex;
  gap: 16px;
}

.col {
  flex: 1;
}
```

#### 4. Responsive card grid

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 250px;  /* grow, shrink, min width of 250px */
}
```

#### 5. Sticky footer layout

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;   /* pushes the footer to the bottom */
}
```

### Flexbox cheat sheet

| Property | Applies to | Purpose |
|----------|------------|---------|
| `display: flex` | Container | Turns on Flexbox |
| `flex-direction` | Container | Row or column |
| `justify-content` | Container | Align on the main axis |
| `align-items` | Container | Align on the cross axis |
| `flex-wrap` | Container | Allow items to wrap |
| `gap` | Container | Space between items |
| `flex-grow` | Item | Grow to fill space |
| `flex-shrink` | Item | Shrink when short on space |
| `flex-basis` | Item | Starting size |
| `flex` | Item | Shorthand for grow, shrink, basis |
| `align-self` | Item | Override alignment for one item |
| `order` | Item | Change the visual order |

---

## Summary

- **Inline, internal, external CSS** are three ways to add CSS. Use external for real projects.
- **Colors** can be set with names, hex, RGB, RGBA and HSL.
- **Fonts and typography** control the look and readability of text.
- **Text alignment** uses `text-align`, with Flexbox for centering elements.
- **Box model:** content + padding + border + margin. Use `box-sizing: border-box`.
- **Margin** is outside space, **padding** is inside space, **border** is the line between them.
- **Flexbox** arranges items in a row or column with powerful alignment controls.

*Next up: CSS Grid, Positioning, Responsive Design, Animations*
