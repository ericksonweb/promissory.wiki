## Document Structure and Ordering
The basic required structure of a complete HTML document is as follows. Items declared in comments `<!-- -->` are placeholders for optional content. Partials, snippets or other HTML code fragments are exempt from following this structure.

* Use the HTML5 doctype.
* Character encoding should be set to `utf-8`.
* Always include the `viewport` meta tag to ensure mobile-friendliness.

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title></title>
    <meta name="description" content="">
    
    <!-- additional <meta> tags -->
    
    <!-- <link> tags -->
    
    <!-- <meta> open graph and social media tags -->
    
    <!-- <script> tags required before page load -->
  </head>
  <body>
    <!-- page content -->
    
    <!-- <script> tags not required before page load -->
  </body>
</html>
```

## Accessibility and Semantics
ESL's core audience is an age group with an increased likelihood of physical or cognitive limitations. As such, it is vitally important for us to embrace standards that will enable the largest number of people to easily access and navigate our web properties.

* **Accessibility** (often abbreviated to "a11y" &mdash; "a" then 11 characters then "y") means enabling as many people as possible to use a website, even if their abilities are limited in some way.
* **Semantics** refers to the *purpose or meaning* of a piece of code — i.e. "what role does that HTML element have?" (rather than "what does it look like?").

Accessibility and semantics go hand-in-hand to ensure that our web presence can reach the widest audience possible.

---

:information_source: **For a detailed guide to our accessibility and semantics standards, see [[HTML: Accessibility and Semantics|HTML: Accessibility and Semantics]].**

---

## Comments
* HTML comments open with `<!--` and close with `-->`.

### Single-line Comments
* Must fit entirely on one line (less than 80 characters).
* Can be placed above the element or content they describe...

  ```html
  <!-- This comment describes the <header> element below. -->
  <header class="site-header">
    …
  </header>
  ```
  
* ...or can be placed inline to describe singular elements or lines of code; for example, to document the closing tags of multiple nested elements.

  ```html
  <div class="container">
    <div class="wrapper">
      <div class="pattern">
        <div class="component-a">
          …
        </div> <!-- /.component-a -->
        <div class="component-b">
          …
        </div> <!-- /.component-b -->
      </div> <!-- /.pattern -->
    </div> <!-- /.wrapper -->
  </div> <!-- /.container -->
  ```

### Multi-line Comments
* Place the opener and closer on their own lines.
* Indent each line of the comment body one level relative to the opener.
* Lines should not be longer than 80 characters total, including indentation.

  ```html
  <!--
    The first sentence of a multi-line HTML comment starts here and continues 
    for a while finally concluding here at the end of this paragraph.
    
    Multi-line HTML comments are ideal for more detailed explanations and
    documentation. They can include example HTML, URLs, or any other information
    that is deemed necessary or useful.
  -->
  ```