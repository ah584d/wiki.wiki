### Syntax
 - https://dev.to/lakshmananarumugam/front-end-practice-css-and-scss-5eea

### Centering an element
 - https://www.joshwcomeau.com/css/center-a-div/?from=newsletter

### attributes
 - inset: 0px, which is a shorthand that sets top, left, right, and bottom all to the same value, 0px
 - fit-content: will cause the element to shrink around its contents.

## Concepts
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