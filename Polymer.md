## Polymer
### **_Documentation:_** [Link](https://www.polymer-project.org/3.0/docs/devguide/feature-overview)

The Polymer library provides a set of features for creating custom elements. These features are designed to make it easier and faster to make custom elements that work like standard DOM elements. Similar to standard DOM elements, Polymer elements can be:

Instantiated using a constructor or document.createElement.
Configured using attributes or properties.
Populated with internal DOM inside each instance.
Responsive to property and attribute changes.
Styled with internal defaults or externally.
Responsive to methods that manipulate its internal state

---
## Polymer Main Topics
### Custom elements
One of the key features of the Web Components standard is the ability to create custom elements that encapsulate your functionality on an HTML page, rather than having to make do with a long, nested batch of elements that together provide a custom page feature. [[1]](#CustomEl)

Custom Elements API allows you to take advantage of the `HTMLElement` child interfaces, exposing each DOM element custom methods and extending their default implementation.

**I.E**

```
class WordCount extends HTMLParagraphElement {
  constructor() {
    // Always call super first in constructor
    super();

    // Element functionality written in here

    ...
  }
}
customElements.define('word-count', WordCount, { extends: 'p' });
```

On HTML, each DOM Element has an `Interface` that extends the default [HTMLElement]() with additional methods in reference to the specific functionality of the DOM element, this interfaces are implemented by each browser engine (`V8`, `Gecko`, `WebKit`, etc) following the W3 recommendations and standards. [[2]](#HTMLInterface)

To fulfill this purpose, Polymer presents the class `PolymerElement` which provides the API for Polymer's key meta-programming features including template stamping, data-binding, attribute deserialization, and property change observation.

| HTMLInputElement | PolymerElement |
| --- | --- |
| <img src="https://github.com/garyvh2/il-wiki/blob/master/img/element.PNG?raw=true" width="500px"> | <img src="https://github.com/garyvh2/il-wiki/blob/master/img/polymer-element.png?raw=true?raw=true" width="500px"> |
| _This is an example of the inheritance diagram for the DOM Input Element_ | _This is the inheritance diagram for Polymer's PolymerElement Class_ |

| About Custom Elements |
| ------------------------- |
| **[Custom Element Types](https://github.com/garyvh2/il-wiki/wiki/Custom-Element-Types)** |
| **[Life Cycle Callbacks](https://github.com/garyvh2/il-wiki/wiki/Life-Cycle-Callbacks)** |

---

### [](https://github.com/garyvh2/il-wiki/wiki/Custom-elements/)
### [Shadow DOM & styling]()
### [Data system]()
### [Events]()
### [Tools]()



---
<a name="CustomEl"></a> [1]: _Extracted from `Using custom elements` article by MDN_ (https://is.gd/NidV0K)

<a name="HTMLInterface"></a> [2]: _Is important to review `HTMLElement` article by MDN (https://is.gd/4IPnjo) and related articles within `Related pages for HTML DOM` section_

### _Relevant Links_
* [MDN Custom Elements Doc](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements)
* [MDN Web Component Examples](https://github.com/mdn/web-components-examples)
* [W3 DOM Documentation](https://www.w3.org/TR/html50/dom.html)
* [Blink (for Chrome) HTML Renderer](https://is.gd/zJlVEU)


