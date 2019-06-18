
#### CSS modules- styling in javascript
- Get acquainted with CSS modules quickly [CSS tricks](https://css-tricks.com/css-modules-part-1-need/)
## Naming Convention 
- For local class names, PascalCase naming is recommended, but not enforced.
  if we compare `styles.class-name` and `styles.ClassName` the camelCase option looks more cleaner.
## Composing selectors
- it is possible to combine selectors but be keen not to inherint properties that you don't require since it might cause some side effects during rendering.
```
 .ClassName {
  color: green;
  background: red;
}
 .OtherClassName {
  composes: ClassName;
  color: yellow;
}
```
- It's possible to compose class names from other CSS Modules.
```
.OtherClassName {
  composes: className from "./style.css";
}
```
## Usage with preprocessors
 
### Enjoy leveling up