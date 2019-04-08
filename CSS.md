This page only covers certain CSS properties that I tend to frequently forget or lookup, or ones that could be useful in the future.

# Position

#### Relative

- Relative says that the block element remains where it is, however using the offset attributes like 'top' or 'bottom', and 'left' or 'right' moves the element from that position. Example: A div with position set to relative and top: 20px moves the div down 20 pixels.

#### Absolute

- Absolute locks an element to its parent element. Unlike the relative position, this removes the element from the normal flow of the document, so surrounding items ignore it. The CSS offset properties (top or bottom and left or right) are used to adjust the position. Note: If the element has margins, they are added to the offset.

- One nuance with absolute positioning is that it will be locked relative to its closest positioned ancestor. If you forget to add a position rule to the parent item, (this is typically done using position: relative;), the browser will keep looking up the chain and ultimately default to the body tag.

#### Fixed

- A type of absolute positioning that locks an element relative to the browser window. Similar to absolute positioning, it's used with the CSS offset properties and also removes the element from the normal flow of the document. Other items no longer "realize" where it is positioned, which may require some layout adjustments elsewhere.

- One key difference between the fixed and absolute positions is that an element with a fixed position won't move when the user scrolls.

#### Sticky

- It's treated as relatively positioned until its containing block crosses a specified threshold (such as setting top to value other than auto) within its flow root (or the container it scrolls within), at which point it is treated as "stuck" until meeting the opposite edge of its containing block.

# Hue or hsl

- This property is very useful when you have your color scheme set for a website but you later find you need variations of those colors for small accents within the site. Use hsl() to adjust a color's hue, saturation, and lightness, respectively. hsl: hue, saturation, lightness: hue - takes in 0 to 360, saturation and lightness take in % values.

```CSS
.body {
 background: hsl(120, 20%, 20%);
}
```

# Gradients

- Applying a color on HTML elements is not limited to one flat hue. CSS provides the ability to use color transitions, otherwise known as gradients, on elements. This is accessed through the background property's linear-gradient() function.

- The first argument specifies the direction from which color transition starts - it can be stated as a degree, where 90deg makes a vertical gradient and 45deg is angled like a backslash. The following arguments specify the order of colors used in the gradient. Example:

```CSS
background: linear-gradient(90deg, red, yellow, rgb(204, 204, 255));
```

- You can also repeat gradients over and over again. The angle value is the direction of the gradient. Color stops are like width values that mark where a transition takes place, and are given with a percentage or a number of pixels. For this example, it helps to think about the color stops as pairs where every two colors blend together. Example:

```CSS
repeating-linear-gradient(
  90deg,
  red 0px,
  blue 20px,
  orange 20px,
  gray 80px
);
```

# Flexbox

### Align-Items / Align-Self

When using display: flex; you can then use properties such as 'align-items'. The align-items property is to align flex items along the cross axis. For a row, it tells CSS how to push the items in the entire row up or down within the container. And for a column, how to push all the items left or right within the container.

#### flex-start
- aligns items to the start of the flex container. For rows, this aligns items to the top of the container. For columns, this aligns items to the left of the container.
#### flex-end
- aligns items to the end of the flex container. For rows, this aligns items to the bottom of the container. For columns, this aligns items to the right of the container.
#### center
- align items to the center. For rows, this vertically aligns items (equal space above and below the items). For columns, this horizontally aligns them (equal space to the left and right of the items).
#### stretch
- stretch the items to fill the flex container. For example, rows items are stretched to fill the flex container top-to-bottom.
#### baseline
- align items to their baselines. Baseline is a text concept, think of it as the line that the letters sit on.

Note: align-item goes into the parent container, where display: flex; is called. However, Align-self can be added to each individual child element. This property allows you to adjust each item's alignment individually, instead of setting them all at once. This is useful since other common adjustment techniques using the CSS properties float, clear, and vertical-align do not work on flex items. Align-self accepts the same values as align-items and will override any value set by the align-items property.

# CSS Grid

Turn any HTML element into a grid container by setting its display property to grid. This gives you the ability to use all the other properties associated with CSS Grid.

In CSS Grid, the parent element is referred to as the container and its children are called items.

### Columns

#### Grid-template-columns

To add some columns to the grid, use the grid-template-columns property on a grid container. The number of parameters given to the grid-template-columns property indicates the number of columns in the grid, and the value of each parameter indicates the width of each column.

```CSS
.container {
  display: grid;
  grid-template-columns: 50px 50px;
}
```

This will give your grid two columns that are 50px wide each.

GTC (grid-template-columns) Not only takes in values like 'px' for pixels but %, em, and fr, for fractions.

##### Repeat Function

If you wanted to make a grid that had 100 columns that are 50px in width. You would have to type out 50px 100 times. But there is a repeat function that will do this for you.

```CSS
grid-template-rows: repeat(100, 50px);
```
##### Auto-fill

The repeat function comes with an option called auto-fill. This allows you to automatically insert as many rows or columns of your desired size as possible depending on the size of the container. You can create flexible layouts when combining auto-fill with minmax (minmax - see below).
```CSS
repeat(auto-fill, minmax(60px, 1fr));
```

##### Auto-fit

Auto-fit works almost identically to auto-fill. The only difference is that when the container's size exceeds the size of all the items combined, auto-fill keeps inserting empty rows or columns and pushes your items to the side, while auto-fit collapses those empty rows or columns and stretches your items to fit the size of the container.

##### Minmax Function

Used to limit the size of items when the grid container changes size. To do this you need to specify the acceptable size range for your item. Here is an example:
```CSS
grid-template-columns: 100px minmax(50px, 200px);
```
In the code above, grid-template-columns is set to create two columns; the first is 100px wide, and the second has the minimum width of 50px and the maximum width of 200px.

#### Grid-column

Grid-column is used to control the amount of columns an item will consume, you can use the grid-column property in conjunction with the line numbers you want the item to start and stop at.

```CSS 
grid-column: 1 / 3;
```

### Rows

#### Grid-template-columns

To adjust the rows manually, use the grid-template-rows property in the same way you used grid-template-columns. See above.

#### Grid-row

This works the same as grid-column. See above.

### Justify-self / Justify-items

Justify-self allows you to adjust content within each cell of a grid. Say you have text or an image in one cell. You can apply justify-self: center; to center the content only within that one cell horizontally. In addition to center, there is also start, that justifies the content to the left, and end, which justifies the content to the right.

Justify-items applies center, start, or end to all items within the grid.

### Align-self / Align-items

Just like with justify-self, align-self works the same way except along the vertical axis.

Align-items applies center, start, or end to all items within the grid.

### Grid-template-areas / Grid-area

On the container, declare grid-template-areas like so:

```CSS
grid-template-areas:
  "header header header"
  "advert content content"
  "footer footer footer";
```

Use a period (.) instead of words to indicate an empty cell.

After creating an areas template for your grid container, you can place an item in your custom area by referencing the name you gave it. To do this, you use the grid-area property on an item like this:

```CSS
.item1 { grid-area: header; }
```

This lets the grid know that you want the item1 class to go in the area named header. In this case, the item will use the entire top row because that whole row is named as the header area.

If there is no grid-template-areas defined within the container. You can still use grid-area on the fly like so:

```CSS
item1 { grid-area: 1/1/2/4; }
```
this is like saying:
```CSS
grid-area: horizontal line to start at grid line 1 / vertical line to start at grid line 1 / horizontal line to end at grid line 2 / vertical line to end at grid line 4;
```




