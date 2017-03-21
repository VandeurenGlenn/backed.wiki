## Backed

| Name                                               | Called when                                 |
| -------------------------------------------------- | ------------------------------------------- |
| created                                            | an instance of the element is created (upgraded) |
| connected                                          |	an instance was inserted into the document |
| disconnected                                       |	an instance was removed from the document  |
| ready                                              | Backed is finished setting up properties, attributes, etc |

## Custom Elements V1

| Name                                               | Called when                                 |
| -------------------------------------------------- | ------------------------------------------- |
| constructor                                        | An instance of the element is created or [upgraded](https://developers.google.com/web/fundamentals/getting-started/primers/customelements#upgrades). Useful for initializing state, settings up event listeners, or creating [shadow dom](https://developers.google.com/web/fundamentals/getting-started/primers/customelements#shadowdom). See the [spec](https://html.spec.whatwg.org/multipage/scripting.html#custom-element-conformance) for restrictions on what you can do in the constructor.                       |
| connectedCallback                                  | An instance of the element is inserted into the DOM. Useful for running setup code, such as fetching resources or rendering. Generally, you should try to delay work until this time. |
| disconnectedCallback                               | An instance of the element is removed from the DOM. Useful for running clean up code (removing event listeners, etc.).                                            |
| attributeChangedCallback(attrName, oldVal, newVal) | An attribute was added, removed, updated, or replaced. Also called for initial values when an element is created by the parser, or [upgraded](https://developers.google.com/web/fundamentals/getting-started/primers/customelements#upgrades). Note: only attributes listed in the observedAttributes property will receive this callback.                              |
| adoptedCallback                                    | The custom element has been moved into a new document (e.g. someone called document.adoptNode(el)).                                                                    |

## Custom Elements V0

| Name                                               | When                                        |
| -------------------------------------------------- | ------------------------------------------- |
| createdCallback                                    |  an instance of the element is created      |
| attachedCallback                                   |	an instance was inserted into the document |
| detachedCallback                                   |	an instance was removed from the document  |
| attributeChangedCallback(attrName, oldVal, newVal) | an attribute was added, removed, or updated |