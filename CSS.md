### Syntax
 - https://dev.to/lakshmananarumugam/front-end-practice-css-and-scss-5eea

### Centering an element
 - https://www.joshwcomeau.com/css/center-a-div/?from=newsletter

### attributes
 - inset: 0px, which is a shorthand that sets top, left, right, and bottom all to the same value, 0px
 - fit-content: will cause the element to shrink around its contents.
 - overflow: controls how content that is too large to fit into its container is handled. It specifies whether to clip the content, add   scrollbars, or display it in some other way when it exceeds the boundaries of the container.
The overflow property can take the following values:
     - visible: This is the default value. Content that overflows the container's boundaries is rendered outside of the container, potentially overlapping other content on the page.

     - hidden: Content that overflows the container is clipped and not visible. It will be effectively hidden from view.

     - scroll: Scrollbars are added to the container, allowing the user to scroll to see the overflowed content.

     - auto: Scrollbars are added to the container only if the content overflows its boundaries. If there's no overflow, no scrollbars are displayed.

     - overlay: Scrollbars are only added if the content overflows its boundaries. Unlike auto, the scrollbar doesn't take up space in the container, which means it won't affect the layout of the content.

    The overflow property can be applied to any block-level or inline-block element, including \<div\>, \<span\>, and many others. It's commonly   used in situations where the content inside a container may be larger than the container itself, such as in modals, dropdown menus, or text areas.

 -  display: inline-block // the link will behave similarly to text content, allowing it to break at spaces while still being inline with other content. This should prevent the link from wrapping onto the next line on smaller screens
## Concepts
 - display: contents is a CSS property value that causes an element's children to appear as if they were direct children of the element's parent, effectively making the element itself disappear from the document structure while keeping its children visible and intact.

This property value is particularly useful for styling purposes when you want to visually manipulate the layout without affecting the document structure. It essentially "flattens" the structure temporarily.
 #### Centering elements with unknown sizes: 
```
.element {
  position: fixed;
  inset: 0;
  width: fit-content;
  height: fit-content;
  margin: auto;
}
```

#### variables
```

$primary-color: #007bff;
$font-size-base: 16px;

// Usage
.header {
  background-color: $primary-color;
  font-size: $font-size-base;
}
```

#### mixin
```
// Mixin
@mixin button-styles {
  border: 1px solid #ccc;
  padding: 10px;
}

// Usage
.button {
  @include button-styles;
}

.submit-button {
  @include button-styles;
  background-color: #007bff;
}

.cancel-button {
  @include button-styles;
  background-color: #dc3545;
}
```

#### % Placeholder Selectors for Extending
```
/ Placeholder selector
%button-styles {
  border: 1px solid #ccc;
  padding: 10px;
}

// Usage
.button {
  @extend %button-styles;
}

.submit-button {
  @extend %button-styles;
  background-color: #007bff;
}

.cancel-button {
  @extend %button-styles;
  background-color: #dc3545;
}
```
### web flex example

https://www.linkedin.com/feed/update/urn:li:activity:7142872712078659585/?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7142872712078659585%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29

![image](https://github.com/ah584d/wiki/assets/30211873/a0b9831a-d6b6-4169-88c2-a72e88bca999)

```
form{
  display: flex:
  flex-wrap: wrap;
  gap: 6px;
}
.name{
 flex: 1 0 130px;
}
.email{
 flex: 1 0 130px;
}
button{
 flex: 1 0 40px;
 background:#dgdgd;
}
<form>
 <input class="name">
 <input class="email">
 <button>subscribe</button>
</form>
```