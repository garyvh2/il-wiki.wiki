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
## Custom Element Types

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
## Life Cycle Callbacks
The `HTMLElement` have a list of default life cycle callbacks which are called under certain circumstances regarding the element rendering or manipulation.

| Callback | Description |
| :------: | :---------- |
| constructor | This is the space where you can set `default variables` or `event listeners`, this is called when the `element is created` or a previously created one `gets defined` (defined on DOM but the JS containing the component haven't been read yet).<br>The constructor can't examine the element's attributes or children, and the constructor can't add attributes or children.<br>If you weren't working with Polymer this is the place were you should work on the CustomElement template, setting up it's Shadow Root and Host and attaching the respective DOM and styles to it. |
| connectedCallback | This callback is executed whenever the element is attached to the DOM, this can also be triggered when the node is moved and can be called before the element contents are fully charged, on it's execution is common to setup document-level callbacks such as `on-click` (_Annotated event listeners https://is.gd/qFVUW2_) |
| disconnectedCallback | This callback is called when the element is removed from the document, on it's execution is common to remove the event listeners added during `connectedCallback` |
| ready | The `CustomElements API` doesn't provide a one-time initialization callback. For that reason Polymer includes the callback `ready()` to cover this functionality, the `PolymerElement` class initializes your element's template and data system during the ready callback, so if you override ready, you must call super.ready() before accessing the element's shadow tree.<br><br><ul><li>`Creates` and attaches the element's `Shadow DOM` tree.</li><li>`Initializes` the `data system`, propagating intial values to data bindings.</li><li>Allows `observers and computed properties to run` (as soon as any of their dependencies are defined).</li>|
| adoptedCallback | This callback is called when the element is moved to a new document, this means, when you are working with `email`, `iframe` or any multi-document context |
| attributeChangedCallback | This callback is triggered each time a non-declared property is changed, for declared properties Polymer handles attribute changes as described in [attribute deserialization](https://www.polymer-project.org/3.0/docs/devguide/properties#attribute-deserialization) |

For each reaction, the first line of your implementation must be a call to the superclass constructor or reaction. For the constructor, this is simply the super() call.

```
constructor() {
  super();
  // …
}
```

For other reactions, call the superclass method. This is required so Polymer can hook into the element's lifecycle.

```
connectedCallback() {
  super.connectedCallback();
  // …
}
```

---
## Defer non-critical work
When possible, defer work until after first paint. The `render-status` module provides an `afterNextRender` utility for this purpose.
In most cases, you can call `afterNextRender` from either the `constructor` or the `ready` callback with similar results. For anything `requiring` access to the element's `shadow tree`, use the `ready` callback.

**I.E**
```
class DeferElement extends PolymerElement {
  ...
  constructor() {
    super();
    // When possible, use afterNextRender to defer non-critical
    // work until after first paint.
    afterNextRender(this, function() {
      this.addEventListener('click', this._handleClick);
    });
  }
}
```

---
<a name="CustomEl"></a> [1]: _Extracted from `Using custom elements` article by MDN_ (https://is.gd/NidV0K)

<a name="HTMLInterface"></a> [2]: _Is important to review `HTMLElement` article by MDN (https://is.gd/4IPnjo) and related articles within `Related pages for HTML DOM` section_

### _Relevant Links_
* [MDN Custom Elements Doc](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements)
* [MDN Web Component Examples](https://github.com/mdn/web-components-examples)
* [W3 DOM Documentation](https://www.w3.org/TR/html50/dom.html)
* [Blink (for Chrome) HTML Renderer](https://is.gd/zJlVEU)