## About the CSS framework  

`css/ci-framework.css` is a mini CSS framework to help you achieve complex CSS effects without writing any code. The most popular CSS framework is [Bootstrap](http://getbootstrap.com/).

## What's included?  

### A Basic CSS Reset  
A CSS reset fixes common CSS quirks and cross-browser inconsistencies. [Normalize](https://necolas.github.io/normalize.css/) is a popular reusable reset.
```css
/* sample reset rules */
body {
  margin: 0;
}
a{
  text-decoration: none;
}
``` 

### CSS Centering Classes
These classes help you effortlessly center an element. **Note** you need to set a `position: relative` rule on the parent element to get a child to center inside the parent.

```css
section{
  position: relative;
}
```
```html
<section>
  <div class='center'></div>
</section>
```

#### Other Classes
```html
<div class='center-x'></div>
<div class='center-y'></div>
```

### CSS Layout Classes
When you want to control the layout direction on a parent container.

```html
<ul class='horizontal-layout'>
  <li>Item One</li>
  <li>Item Two</li>
</ul>

<ul class='vertical-layout'>
  <li>Item One</li>
  <li>Item Two</li>
</ul>
```

**Note** by default the layouts will space items 16px apart. 

**To override spacing on a horizontal layout**
```css
.horizonal-layout > *{
  margin-right: 8px; /* set to the desired value */
}
```

**To override spacing on a vertical layout**
```css
.vertical-layout > *{
  margin-bottom: 8px; /* set to the desired value */
}
```

### A Responsive Grid System  
Columns in the responsive grid will stack on viewports below 1025px.  

There's a 12 column grid with column widths between 1-12.
```
<div class='grid'>
  <div class='column-4-of-12'></div>
  <div class='column-8-of-12'></div>
</div>
```

...and a 10 column grid with column widths between 1-10.
```
<div class='grid'>
  <div class='column-4-of-10'></div>
  <div class='column-6-of-10'></div>
</div>
```

Columns will wrap.
```
<div class='grid'>
  <div class='column-4-of-10'></div>
  <div class='column-6-of-10'></div>
  <!-- this column will wrap to a new line -->
  <div class='column-4-of-10'></div>
</div>
```
