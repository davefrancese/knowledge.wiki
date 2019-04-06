# CSS Position property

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