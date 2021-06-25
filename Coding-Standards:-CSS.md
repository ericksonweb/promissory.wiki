## Terminology
* A **ruleset** (also called a rule) consists of a selector followed by a declaration block.
  <pre><code><b>selector {
    property: value;
  }</b></code></pre>
* A **selector** consists of everything up to (but not including) the first left curly brace (`{`).
  <pre><code><b>selector</b><i> ·
    ········· ······
  ·</i></code></pre>
* A **declaration block** starts with the left curly brace (`{`) and ends with the matching right curly brace (`}`). In between there must be a list of zero or more semicolon-separated (`;`) declarations.
  <pre><code><i>········</i> <b>{
    property: value;
  }</b></code></pre>
* A **declaration** consists of a property name, followed by a colon (`:`), followed by a value.
  <pre><code><i>········ ·</i>
    <b>property: value;</b>
  <i>·</i></code></pre>

---

## Whitespace

### Indentation

* Declarations should be indented one level relative to their selector.

  ```
  selector {
    property: value;
  }
  ```

* Rulesets within a media block or a media query should be indented one level relative to the `@media` statement.

  ```
  @media screen {
    selector {
      property: value;
    }
  }
  ```

### Blank Lines

* Do not separate logically related rulesets with a blank line.
* If rulesets are not logically related to one another, add a blank line and a comment describing the next ruleset.

  ```
  /**
   * This comment describes the '.apple' ruleset and its logically related 
   * rulesets below.
   */
  .apple {
    property: value;
  }
  .apple__core {
    property: value;
  }
  @media {
    .apple {
      property: value;
    }
  }
  
  /**
   * This comment describes the '.orange' ruleset below, which is not related to 
   * the '.apple' ruleset above.
   */
  .orange {
    property: value;
  }
  ```

---

## Formatting

### Rulesets

* Use one selector per line when targeting multiple selectors, separated by commas.
* The opening brace (`{`) of a ruleset’s declaration block should be on the same line as the selector (or the same line as the last selector in a group of selectors.) The opening brace should be preceded by a single space.
* Place the closing brace (`}`) of a ruleset in the same column as the first character in the selector of the ruleset.

  ```
  .apple,
  .orange {
    counter-reset: section;
    text-transform: small-caps;
  }
  ```

* Rulesets containing a single declaration can use a single-line format. In this case, include a space after the opening curly brace and before the closing curly brace.

  ```
  .apple { width: 10%; }
  ```

### Selectors
* Use double quotes for attribute values in selectors.

  ```
  input[type="checkbox"]
  ```

### Declarations
* Include one declaration per line in a declaration block.
* Properties should be immediately followed by a colon, then a single space, and then the property’s value.
* Include a semi-colon (`;`) at the end of all declarations.

  ```
  property: value;
  ```

#### Values
* When using hex values for colors, use lowercase letters and, when applicable, use shorthand syntax. For example, use `#aaa` instead of `#aaaaaa`.
* Long, comma-separated property values&mdash;such as collections of gradients or shadows&mdash;can be arranged across multiple lines in an effort to improve readability and produce more useful diffs. In these cases, each comma-separated value should be indented one level relative to the property.

  ```
  .apple {
    background-image:
      linear-gradient(#fff, #ccc),
      linear-gradient(#f3c, #4ec);
    box-shadow:
      1px 1px 1px #000,
      2px 2px 1px 1px #ccc inset;
  }
  ```
  
* For property values that require quotes, use double quotes instead of single quotes.

  ```
  content: "";
  font-family: "Arial Black", Arial, sans-serif;
  ```
  
* For property values that do not require quotes, do not add them. For example, use `background-image: url(path/image.png)` instead of `background-image: url("path/image.png")` or `background-image: url('path/image.png')`.

* Avoid specifying units for zero-values. For example, use `margin: 0;` instead of `margin: 0px;`.
* Include a space after each comma in comma-separated property or function values.

  ```
  color: rgba(0, 136, 18, 0.8);
  ```
  
* Do not use spaces around the parentheses in a function.
* Do not use uppercase function names.

#### Declaration Order and Grouping
* CSS declarations should be grouped by type and ordered logically, so that the purpose of the declaration block is easily understood.
* Structurally important (positioning and box model) declarations should be placed before others.
* Use comments to group declarations.

---

:information_source: **For a detailed guide to our CSS ordering and grouping standards, see [[CSS: Declaration Order|Coding Standards: CSS: Declaration Order]].**

---

## Comments
* Comments should be indented to the same level as the ruleset or declaration they describe.

  ```
  /* This comment describes the '.apple' ruleset below. */
  .apple {
    color: red;
  }
  ```

#### Single-line Comments
* Single-line comments must fit entirely on one line (less than 80 characters).
* Single-line comments are written in C style, which open with `/*` and close with `*/`.
* Single-line comments can be placed above the ruleset or group of declarations they describe...

  ```
  /* This comment describes the '.apple' ruleset below. */
  .apple {
    /* Positioning declarations */
    position: absolute;
    top: 0;
    left: 0;
    z-index: 10;
    
    /* Box model declarations */
    width: 100%;
    margin: 0.5rem;
    padding: 1.5rem;
  }
  ```
  
* ...or, when describing a single declaration within a ruleset, place the comment inline with the declaration.

  ```
  .apple {
    color: lightblue; /* This is a very unique apple! */
  }
  ```

#### Multi-line Comments
* Comments that require two or more lines (wrapped at 80 characters) must follow the Doxygen comment style (also called a “docblock”).

  ```
  /**
   * Short description using Doxygen-style comment format.
   *
   * The first sentence of the long description starts here and continues on this
   * line for a while finally concluding here at the end of this paragraph.
   *
   * The long description is ideal for more detailed explanations and
   * documentation. It can include example HTML, URLs, or any other information
   * that is deemed necessary or useful.
   */
  .apple {
    …
  }
  ```
