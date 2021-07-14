The primary goal of Promissory Development is to create a consistent, predictable experience across all web properties and platforms. We can accomplish this goal by using object-oriented methodologies to develop reusable, component-based designs. Atomic Design principles form the basis of this approach, paired with a combination of coding architectures.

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

## Architectures
To facilitate Atomic, object-oriented code, we use a combination of architectures that 

### OOCSS

### BEM (Block-Element-Modifier)
<dfn><abbr title="Block-Element-Modifier">BEM</abbr></dfn> is a widely adopted naming convention used in component-based design. It is a class-based system that categorizes elements into three distinct roles, ensuring that components are rendered consistently across different use cases.
