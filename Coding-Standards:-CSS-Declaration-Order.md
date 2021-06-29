The following declaration groups and ordering should be adhered to as closely as possible when creating CSS or SCSS files. The list of declarations shown is not exhaustive, but represents those which are most likely to be used on a regular basis.

In general, declarations are ordered by:
* The scope of their effect on the targeted element.
* An "outside-in" reading of the box model.
* The order used in shorthand properties; i.e. `top`, `right`, `bottom`, `left`

**Note:** Blank lines shown between the declarations below are for readability purposes only and should not typically be included in production code.

---

## a. Pseudo-content
The `content` declaration can be used to inject content into a pseudo-element. In rare cases when `content` is used, it should be the first declaration in the ruleset.

```
content: ;
```

## 1. Positioning
If there is no pseudo-content, then positioning declarations should be added first, since they can remove the targeted element from the normal document flow and can take precedence over some related box model styles.

```
/* Positioning */
position: ;

top: ;
right: ;
bottom: ;
left: ;
z-index: ;

float: ;
clear: ;

justify-self: ;
align-self: ;
order: ;
```

## 2. Box model
Box model declarations should always follow positioning, since they dictate the targeted element's dimensions, behavior, and interaction with other elements. The order of declarations below is based on the `box-sizing` declaration value being set to `border-box`, whereas the default value is `content-box`.

```
/* Box model */
box-sizing: border-box;

display: ;

width: ;
min-width: ;
max-width: ;

height: ;
min-height: ;
max-height: ;

flex: ;
flex-grow: ;
flex-shrink: ;
flex-basis: ;

overflow: ;
overflow-x: ;
overflow-y: ;
resize: ;

margin: ;
margin-top: ;
margin-right: ;
margin-bottom: ;
margin-left: ;

border: ;
border-width: ;

border-top: ;
border-top-width: ;

border-right: ;
border-right-width: ;

border-bottom: ;
border-bottom-width: ;

border-left: ;
border-left-width: ;

padding: ;
padding-top: ;
padding-right: ;
padding-bottom: ;
padding-left: ;

transform: ;
```

## 3. Visual
Visual declarations determine how the targeted element looks.

```
/* Visual */
box-shadow: ;

border-style: ;
border-top-style: ;
border-right-style: ;
border-bottom-style: ;
border-left-style: ;

border-color: ;
border-top-color: ;
border-right-color: ;
border-bottom-color: ;
border-left-color: ;

border-radius: ;
border-top-left-radius: ;
border-top-right-radius: ;
border-bottom-right-radius: ;
border-bottom-left-radius: ;

background: ;
background-image: ;
background-position: ;
background-position-x: ;
background-position-y: ;
background-size: ;
background-repeat: ;
background-origin: ;
background-clip: ;
background-attachment: ;
background-color: ;

opacity: ;

outline: ;
outline-color: ;
outline-style: ;
outline-width: ;
```

## 4. Layout
Layout declarations affect the position of items *inside* the targeted element.

```
/* Layout */
flex-flow: ;
flex-direction: ;
flex-wrap: ;

justify-content: ;
justify-items: ;

align-content: ;
align-items: ;
```

## 5. Typography
Typography declarations typically determine the appearance of [heading](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#heading_content) and [phrasing](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#phrasing_content) elements.

```
/* Typography */
font: ;
font-style: ;
font-variant: ;
font-weight: ;
font-stretch: ;
font-size: ;
line-height: ;
font-family: ;

text-align: ;
vertical-align: ;

text-decoration: ;
text-shadow: ;
text-transform: ;

word-spacing: ;
letter-spacing: ;
white-space: ;

color: ;
```

## 6. Transition and Animation
After initial positioning, sizing and visual styling values are established, they can be altered or animated to new values.

```
/* Transition */
transition: ;
transition-delay: ;
transition-duration: ;
transition-property: ;
transition-timing-function: ;

/* Animation */
animation: ;
animation-name: ;
animation-duration: ;
animation-timing-function: ;
animation-delay: ;
animation-iteration-count: ;
animation-direction: ;
animation-fill-mode: ;
animation-play-state: ;
```

## 7. Miscellaneous
Additional declarations that do not directly affect the targeted element itself.

```
/* Miscellaneous */
cursor: ;
```
