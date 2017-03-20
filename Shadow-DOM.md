```js
Backed(class CoolElement extends HTMLElement {
  created() {
    // When on Custom Elements V0, attachShadow will actually call createShadowRoot().
    this.root = this.attachShadow({mode: 'open'});
    this.root.innerHTML = '<slot></slot>';
  }
});
```