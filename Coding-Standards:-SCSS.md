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
Organize your SCSS files into an <a href=""><abbr title="Inverted Triangle CSS">ITCSS</abbr></a> structure. ITCSS separates styling into seven "layers" &mdash; each of which is a logical progression from the last. Each layer increases in specificity, gets more explicit and intentioned, and narrows the reach of the selectors used.

<table width="100%">
<tr>
<td style="text-align: center;">

<table width="100%">
<tr>
<td style="text-align: center; width: 295px;">
<p>
<b>1. Settings (Variables)</b><br>
<i>/scss/1__settings/</i>
</p>
</td>
<td>
<p>Global SCSS variables (fonts, colors, etc.). Accessible from anywhere. Does not output any CSS.</p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="2.5%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>2. Tools (Functions)</b><br>
<i>/scss/2__tools/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="2.5%"></td>
</tr>
</table>

<table width="100%">
<tr>
<td width="5%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>3. Generic (Resets)</b><br>
<i>/scss/3__generic/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="5%"></td>
</tr>
</table>

<table width="100%">
<tr>
<td width="7.5%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>4. Elements (Base/Atoms)</b><br>
<i>/scss/4__elements/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="7.5%"></td>
</tr>
</table>

<table width="100%">
<tr>
<td width="10%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>5. Objects (Patterns/Molucules)</b><br>
<i>/scss/5__objects/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="10%"></td>
</tr>
</table>

<table width="100%">
<tr>
<td width="12.5%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>6. Components (Organisms)</b><br>
<i>/scss/6__components/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="12.5%"></td>
</tr>
</table>

<table width="100%">
<tr>
<td width="15%"></td>
<td style="text-align: center; width: 295px;">
<p>
<b>7. Utilities</b><br>
<i>/scss/7__utilities/</i>
</p>
</td>
<td>
<p>Global SCSS mixins and functions. Accessible from anywhere. Does not output any CSS.</p>
</td>
<td width="15%"></td>
</tr>
</table>

</td>
</tr>
</table>
