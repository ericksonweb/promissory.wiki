The primary goal of Promissory Development is to create a consistent, predictable experience across all web properties and platforms. We can accomplish this goal by using object-oriented methodologies to develop reusable, component-based designs. **Atomic Design** principles form the basis of this approach, paired with a combination of coding architectures.

## Atomic Design
Atomic Design is a core methodology for creating modular, component-based web applications. It takes cues from the language of chemistry – atoms, molecules and organisms – as a method for building components out of smaller, repeatable elements. The full book detailing the Atomic Design methodology can be read at https://atomicdesign.bradfrost.com.

<dl>
<dt>Atoms</dt>
<dd>Basic HTML elements that can’t be broken down without ceasing to be functional, i.e. <code>&lt;label&gt;</code>, <code>&lt;input&gt;</code>, <code>&lt;button&gt;</code>, and others.</dd>
<dt>Molecules</dt>
<dd>Relatively simple groups of UI elements functioning together as a unit. For example, a <code>&lt;label&gt;</code>, <code>&lt;input&gt;</code>, and <code>&lt;button&gt;</code> can be combined to create a <code>&lt;form&gt;</code> molecule.</dd>
<dt>Organisms</dt>
<dd>Relatively complex UI components composed of groups of molecules and/or atoms and/or other organisms, forming a distinct section of an interface.</dd>
</dl>

---

## Architectures
We use a combination of development architectures to facilitate Atomic, object-oriented code.

### OOCSS (Object-Oriented CSS)
<dfn><abbr title="Object-Oriented CSS">OOCSS</abbr></dfn> is a development model which abstracts HTML and CSS classes into reusable "objects" that are component-agnostic; i.e. not explicitly tied to any one component. OOCSS enables "separation of concerns," allowing structure, skin and content to be combined at-will and styled independently from one another.

### BEM (Block-Element-Modifier)
<dfn><abbr title="Block-Element-Modifier">BEM</abbr></dfn> is a widely adopted naming convention that categorizes CSS classes into three distinct roles, ensuring that components are rendered consistently across different use cases.

* Block name is given to the outermost container of the object or component: `block`
* Elements are appended to a Block name with two underscores: `__element`
* Modifiers are appended to a Block or Element with two dashes: `--modifier`

```html
<div class="block">
  <div class="block__element"></div>
  <div class="block__element block__element--modifier"></div>
  <div class="block__element"></div>
  <div class="block__element"></div>
</div>
```

#### BEMIT
BEMIT takes the BEM naming convention a step further by incorporating [prefixed namespaces](https://csswizardry.com/2015/03/more-transparent-ui-code-with-namespaces/) which indicate where a class falls within the scope of the ITCSS triangle.

Prefix           | Namespace
---------------- | ---------------
`l-`             | Layout
`o-`             | Object
`c-`             | Component
`is-` or `has-`  | State
`t-`             | Theme
`u-`             | Utility
`_` (underscore) | Hack/Temporary

The following example shows how a hypothetical `video-playlist` component (which is an instance of a `carousel` object) might be coded using BEMIT:

```html
<div class="o-carousel c-video-playlist">
  <div class="o-carousel__slides c-video-playlist__slides">
    <div class="o-carousel__slide c-video-playlist__slide"></div>
    <div class="o-carousel__slide c-video-playlist__slide is-active"></div>
    <div class="o-carousel__slide c-video-playlist__slide"></div>
    <div class="o-carousel__slide o-carousel__slide--highlight c-video-playlist__slide"></div>
    <div class="o-carousel__slide c-video-playlist__slide"></div>
  </div>
  <div class="o-carousel__controls">
    <button class="o-carousel__prev"></button>
    <ol class="o-carousel__pagination">
      <li><a href="#" class="o-carousel__pagn-1">1</a></li>
      <li><a href="#" class="o-carousel__pagn-2 is-active">2</a></li>
      <li><a href="#" class="o-carousel__pagn-3">3</a></li>
      <li><a href="#" class="o-carousel__pagn-4">4</a></li>
      <li><a href="#" class="o-carousel__pagn-5">5</a></li>
    </ol>
    <button class="o-carousel__next"></button>
  </div>
</div>
```
