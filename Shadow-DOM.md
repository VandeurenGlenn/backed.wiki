````js
Backed(class CoolElement extends HTMLElement {
  ready() {
    // When on Custom Elements V0 running attachShadow will actually call createShadowRoot().
    this.root = this.attachShadow({mode: 'open'});
  }
});
```