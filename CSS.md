### Centering an element
 - https://www.joshwcomeau.com/css/center-a-div/?from=newsletter

### attributes
 - inset: 0px, which is a shorthand that sets top, left, right, and bottom all to the same value, 0px
 - fit-content: will cause the element to shrink around its contents.

### concepts
 - Centering elements with unknown sizes: 
```
.element {
  position: fixed;
  inset: 0;
  width: fit-content;
  height: fit-content;
  margin: auto;
}
```