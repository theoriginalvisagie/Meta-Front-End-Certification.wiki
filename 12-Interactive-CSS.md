# Creating Layouts:

## CSS Web Layout:

Layouts are one of the most important things to understand when budling a webpage. CSS layouts are all about organizing content on a web page. 
The `display` property is important to us as it dictates how the elements on an HTML page are displayed i.e. _inline_ or _block_

![Screenshot 2022-12-19 171422](https://user-images.githubusercontent.com/67701001/208457940-d2c273f9-7a7d-413e-8b4d-27d3125e5486.png)


Flex box is short for flexible box model and it was introduced before the grid layout. For example, the flex box property with an `id` named _sample_ contains the `display` property with `flex` as its value, flex box adds responsiveness to CSS with float elements and positioning one dimensional refers to the fact that a given flex box container will arrange items in either a column or a row along its axis. 

```css
#sample{
  display: flex;
}
```

CSS `grid` is similar to the flex box except it creates a two dimensional grid along both the row and column axes. For example, the grid rules for the sample `id` can be added after adding the display property with the grid as its value while the grid increases dimensionality and helps to create an advanced layout with relative ease. It can also lead to increased complications later if the element rules are not systematically defined.
```css
#sample{
  display: grid;
}
```

## Flexbox:

Much like the div and box container that you can create using HTML, flexbox is a type of container. Flexbox can overcome the limitations caused by containers such as block and inline because it does a better job of scaling over larger web pages and also provides more dynamic control of the containers. This is because it can grow, shrink and align the items inside it which give better control to the programmer over the contents and styling of the items inside the container. 

Flexbox is single-dimensional, which means you can align it either along a row or a column and it is set to row alignment by default. There are two axes, the main and cross-axis, much like the x and y-axis used in coordinate geometry.

 For the items present inside the flexbox container, the placement starts from the top-left corner moving along the main or horizontal axis. When the row is filled, the items continue to the next row. Note that with the help of a property called flex-direction, you can instead flip the main axis to run vertically and the cross axis will then be horizontal.

![Screenshot 2022-12-19 174033](https://user-images.githubusercontent.com/67701001/208463682-eb3e83bd-b883-4cbe-9411-26cd78a7ccd9.png)

Below is an example:

`HTML` file:
```html
<body>
  <div class="flex-container">
    <div class="box box1">  One..</div>
    <div class="box box2">  Two..</div>
    <div class="box box3">  Three..</div>
    <div class="box box4">  Four..</div>
    <div class="box box5">  Five..</div>
    <div class="box box6">  Six..</div>
    <div class="box box7">  Seven..</div>
  </div>
</body>
```

`CSS` file:
```css
.box{
    background-color: aquamarine;
    border-radius: 5px;
    margin: 2px;
    padding: 10px;
}

.flex-container{
    display: flex;
}
```

Here is a [Cheat Sheet](https://css-tricks.com/snippets/css/a-guide-to-flexbox/).

## Units Of Measurement:
A web page, as you know it, is two-dimensional. In other words, it has width and height. There are a number of other ways you can express this such as vertical and horizontal, length and breadth, x and y axis and so on. Another property of a web page is its size which can either be static or dynamic. When you’ve encountered enough CSS code, you will note a number of different ways in which the values for the same property can be declared using different units of measurement. Most of these units of measurement are used to account for the dynamism and dimensionality of a web page. 

### Absolute Units:
Absolute units are constant across different devices and have a fixed size. They are useful for activities like printing a page. 

| Unit | Name | Comparison |
|------|------|------------|
|Q|Quarter-millimeters|1Q = 1/40th of 1cm|
|mm|Millimeters|1mm = 1/10th of 1cm|
|cm|Centimeters|1cm = 37.8px = 25.2/64in|
|in|Inches|1in = 2.54cm = 96px|
|pc|Picas|1pc = 1/6th of 1in|
|pt|Points|1pt = 1/72nd of 1in|
|px|Pixels|1px = 1/96th of 1in|

### Relative values:
When you create a web page, you will almost never have only a single element present inside it. Even in case of containers such as flexboxes and grids, there’s usually more than one element present that rules are applied to. Relative values are defined **‘in relation’** to the other elements present inside the parent element.

|Unit|Description and relativity|
|----|--------------------------|
|em|Font size of the parent where present.|
|ex|x-co-ordinate or height of the font element.|
|ch|Width of the font character.|
|rem|Font size of the root element.|
|lh|Value computed for line height of parent element. |
|rlh|Value computed for line height of root element which is <html>. |
|vw|1% of the viewport width.|
|vh|1% of the viewport height.|
|vmin|1% of the smaller dimension of viewport.|
|vmax|1% of the larger dimension of viewport.|
|%|Denotes a percentage value in relation to its parent element. |

## Grid:
CSS Grid layouts are important when it comes to designing a good webpage. This is because layouts are a way to provide visual cues for a user by organizing relevant content to make it easier to comprehend. CSS Grids are two-dimensional design layouts that are responsive and compatible with browser variations.

![Screenshot 2022-12-20 113328](https://user-images.githubusercontent.com/67701001/208633400-e4bfff1f-a323-4f87-b2a4-ff0b5dc03c98.png)

Below is a grid that created a grid with three rows and two rows:
```css
.container{
    display: grid;   
    grid-template-columns: 100px 100px 100px;
    grid-template-rows: 2fr 1fr;
}
```

## Selectors:

CSS selectors corresponds to elements or elements groups in a HTML document. We know of the `name`, `id` and `class` selectors. There are a couple of other selectors we can use.

The _atribute_, `attr` selector match the attribute of a given element:
```css
a[class]{
  color: darkgreen;
}

a[href*="meta"]{
   color: darkgreen;
}
```

The next is the _nth-of-type_ and _nth-child_ selectors. They target the nth type of a specific parent.

```css
li:nth-of-type(2){
  color: aqua;
}

li:nth-child(2){
  color: aqua;
}
```

The _adjacent sibling combinator_ is used to select an element that is the sibling of another element and immediately follows it in the document tree. The adjacent sibling combinator is represented by the `+` symbol.

```css
h1 + p {
  color: red;
}
```

The _general sibling combinator_ is used to select an element that is the sibling of another element, but may not be immediately adjacent to it in the document tree. The general sibling combinator is represented by the `~` symbol.

```css
div.warning ~ p {
  font-weight: bold;
}
```

The _descendant combinator_ is used to select an element that is a descendant of another element. A descendant is an element that is a child, grandchild, great-grandchild, and so on of the element specified in the selector. The descendant combinator is represented by a single space character.

```css
div p {
  color: red;
}
```

The _child combinator_ is used to select an element that is a direct child of another element. A direct child is an element that is immediately nested within another element, with no other elements in between. The child combinator is represented by the `>` symbol.

```css
div > p {
  color: red;
}
```

## Pseudo-classes:

Pseudo-classes are used to select elements based on their state or characteristics, rather than their type, class, or ID. Pseudo-classes are indicated by a colon (`:`) followed by the name of the pseudo-class.

Some examples of common pseudo-classes:

|class|use|
|-----|---|
|`:hover`|Used to select an element when the user's mouse pointer is hovering over it.|
|`:active`|Used to select an element when it is in an active state, such as when it is being clicked or pressed.|
|`:focus`|Used to select an element that has focus, such as a form input that is currently being edited by the user.|
|`:visited`|Used to select a link that has been visited by the user.|
|`:first-child`|Used to select the first child element of its parent.|
|`:last-child`|Used to select the last child element of its parent.|


# CSS Effects:

We have tons of effects in CSS, one of which is Animations. With some practice, CSS can create outstanding effects to your webpage. 

## Text Effects:

The effects developers use on text items on a web page are chosen mainly because of their styling and layout style. Interesting effects can be created by combining these with other CSS properties. 

The visual representation of text content can be changed by four main properties: text-transform, font-style, font-weight and text-decoration.

## Keyframe:

The `@keyframe` rule in CSS allows you to create animations by defining the styles at various points in the animation timeline. The @keyframes rule is used to specify the styles for each keyframe in the animation.

Here's an example of how you can use the @keyframes rule to create a simple animation that fades an element in and out:
```css
@keyframes fadeInOut {
  0% {
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}
```

This creates a keyframe animation called "fadeInOut" that changes the element's opacity from 0 to 1 at the 50% mark, and back to 0 at the end of the animation.

To apply the animation to an element, you can use the animation property in your CSS:
```css
.fade-element {
  animation: fadeInOut 3s ease-in-out infinite;
}
```

# Debugging:

CSS does not handle errors the same way as other languages, for more accurate errors we need 3rd party libraries. One such is the **stylelint** extension for VS Code.

After you have installed it add a file called `.stylelinttrc.json` to your project directory and add the following to it:
```json
{ 
  "rules": { 

        "alpha-value-notation": "number", 
        "selector-type-case": "lower", 
        "color-no-hex": true 
  } 
} 
```