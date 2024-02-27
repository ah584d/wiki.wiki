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