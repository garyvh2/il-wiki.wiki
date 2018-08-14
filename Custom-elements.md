## Custom Elements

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

<img src="https://github.com/garyvh2/il-wiki/blob/master/img/element.PNG?raw=true" width="60%">

_This is an example of the inheritance diagram for the DOM Input Element_

<img src="https://github.com/garyvh2/il-wiki/blob/master/img/polymer-element.png?raw=true?raw=true" width="60%">

_This is the inheritance diagram for Polymer's PolymerElement Class_

---

There are two types of custom elements:

* **Autonomous custom elements** are standalone, they don't inherit from standard HTML elements. You use these on a page by literally writing them out as an HTML element. For example

```
<popup-info>, or document.createElement("popup-info").
```

* **Customized built-in elements** inherit from basic HTML elements. To create one of these, you have to specify which element they extend (as implied in the examples above), and they are used by writing out the basic element but specifying the name of the custom element in the is attribute (or property). For example

```
<p is="word-count">, or document.createElement("p", { is: "word-count" }).
```

Polymer takes advantage of this API to allow us to define **Autonomous custom elements** based on `PolymerElement`. 

---

**Custom elements:**
* It allows associating code classes with a custom element name (HTML-directive)
* When an instantiated custom element changes it's state a series of callbacks (custom element reactions) 
    * **constructor**
    * **constructor**
    * **constructor**
    * **constructor**
    * **constructor**


---
<a name="CustomEl"></a> [1]: _Extracted from `Using custom elements` article by MDN_ (https://is.gd/NidV0K)

<a name="HTMLInterface"></a> [2]: _Is important to review `HTMLElement` article by MDN (https://is.gd/4IPnjo) and related articles within `Related pages for HTML DOM` section_

_Relevant Links_
* [MDN Custom Elements Doc](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements)
* [W3 DOM Documentation](https://www.w3.org/TR/html50/dom.html)
* [Blink (for Chrome) HTML Renderer](https://is.gd/zJlVEU)