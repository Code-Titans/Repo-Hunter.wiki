## What will CSS look like in Repo-Hunter?

We will use CSS Modules in writing CSS, a further description is on [css modules](https://github.com/css-modules/css-modules)


#### CSS modules- styling in javascript
- Get acquainted with CSS modules quickly [CSS tricks](https://css-tricks.com/css-modules-part-1-need/)
## Naming Convention 
- For local class names, PascalCase naming is recommended, but not enforced.
  if we compare `styles.class-name` and `styles.ClassName` the PascalCase option looks more cleaner.
## Composing selectors
- By using composition, we can declare our component in terms of reusable parts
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
.element {
  composes: PaddingLarge MarginasSmall from "./layout.css";
}
```
## Usage with preprocessors
```
.Login {
  height: max-content;
  width: 40%;

  .LoginForm {
    display: flex;
    flex-direction: column;
  }
}

```
- Note how it has been used within React components. The outermost CSS property is first used at the topmost `div` container and then the nested properties can be used after the outermost property has been loaded to our component.
```
<div className={styles.Login}>
  <form className={styles.LoginForm}>
   <span>Sign Up</span>
  </form>
</div>

```
## Naming CSS files
- File naming convention will ensure that we name our CSS files using the exact name of the component file that they are associated with.

```
Header.js
Header.scss
```
 