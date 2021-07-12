As a CSS preprocessor, the majority of the [[CSS Coding Standards|Coding Standards: CSS]] apply to SCSS as well, with some variations which are detailed here. Compiled CSS written in SCSS should fulfill the CSS Coding Standards as closely as possible.

These standards assume familiarity with [SCSS language](https://sass-lang.com/documentation).

---

## Nested Selectors

SCSS allows selectors to be nested in order to more easily maintain relationships and reduce the need to manually write repetitive selectors.

* Nested selectors should be indented by one level and preceded by a blank line.

  ```scss
  .apple {
    font-weight: bold;
    
    &-nested {
      color: blue;
    }
  }
  ```

* Do not nest selectors more than three levels deep at maximum. If you find the need for more deeply nested selectors, explore an alternate solution.

## Declaration Order and Grouping
SCSS rulesets can contain additional code such as variables, mixins, nested selectors and others. Ordering these correctly within a ruleset is important to avoid conflicts. As such, the following order should be observed:

1. SCSS variables local to the ruleset, followed by a blank line.
2. Mixins that **do not** utilize `@content` blocks, followed by a blank line.
3. Declarations local to the ruleset, followed by a blank line.
4. Nested selectors, followed by a blank line.
5. Mixins that **do** utilize `@content` blocks.

  ```scss
  .apple {
    // Variables
    $seeds: 12;
    
    // Mixins without @content
    @include core;
    @include seeds($seeds);
    
    // Local declarations
    display: flex;
    color: red;
    
    // Nested selectors
    &:hover {
      color: green;
    }
    &:visited {
      color: brown;
    }
    
    // Mixins with @content
    @include breakpoint('small') {
      margin: 1.5em;
    }
  }
  ```

## Comments
* SCSS-specific comments **will not be compiled** into the final CSS. When commenting SCSS-specific code, use C++-style comments (`//`) instead of a C-style block.

  ```scss
  // This comment describes the '.apple' ruleset below.
  $color: red;
  .apple {
    color: $color;
  }
  
  // This is a multi-line comment that describes the SCSS-specific '.banana' 
  // ruleset below. It wraps at 80 characters just like a CSS multi-line comment.
  $color: yellow;
  .banana {
    color: $color;
  }
  ```

---

## File Directory Structure
<img src="images/itcss-triangle.png" width="300" style="float: right;">

Organize your SCSS files into the following <a href=""><abbr title="Inverted Triangle CSS">ITCSS</abbr></a>-based structure. ITCSS separates styles into seven "layers" &mdash; each of which is a logical progression from the last. Each layer increases in specificity and narrows the reach of the selectors used.

<table>
<tr>
<th>Layer</th>
<th>Folder</th>
<th>Description</th>
<td rowspan="9" width="45%"><img src="images/itcss-triangle.png"></td>
</tr>
<tr>
<td><b>1. Settings</b></td>
<td><i>/scss/<b>1__settings</b></i></td>
<td>Global variables (fonts, colors, etc.).</td>
</tr>
<tr>
<td><b>2. Tools</b></td>
<td><i>/scss/<b>2__tools</b></i></td>
<td>Global mixins and functions.</td>
</tr>
<tr>
<td colspan="3"><b>Note:</b> The first two layers in the ITCSS "triangle" do not output any CSS on their own. They are used to define the variables, mixins, functions, etc. which are used by the following layers.</td>
</tr>
<tr>
<td><b>3. Generic</b></td>
<td><i>/scss/<b>3__generic</b></i></td>
<td>
<p>Low-specificity, high-level, far-reaching rulesets (e.g. normalize, reset, box-sizing, etc.). <b>This is the first layer that generates actual CSS.</b></p>
</td>
</tr>
<tr>
<td><b>4. Elements</b> (Atoms/Base)</td>
<td><i>/scss/<b>4__elements</b></i></td>
<td>Bare, unclassed HTML elements (<code>&lt;a&gt;</code>, <code>&lt;button&gt;</code>, <code>&lt;input&gt;</code>, etc.)</td>
</tr>
<tr>
<td><b>5. Patterns</b> (Objects/Layout)</td>
<td><i>/scss/<b>5__patterns</b></i></td>
<td>Class-based selectors that define reusable layout and design patterns.</td>
</tr>
<tr>
<td><b>6. Components</b> (Molecules)</td>
<td><i>/scss/<b>6__components</b></i></td>
<td>Named, distinct, recognizable pieces of UI which can extend and/or modify Patterns.</td>
</tr>
<tr>
<td><b>7. Utilities</b></td>
<td><i>/scss/<b>7__utilities</b></i></td>
<td>High-specificity selectors, overrides and helper classes.</td>
</tr>
</table>
