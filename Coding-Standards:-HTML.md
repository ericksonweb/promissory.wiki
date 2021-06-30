**NOTE:** The HTML coding standards detailed on this page apply to <abbr title="Erickson Senior Living">ESL</abbr> websites and other browser-based web properties. Please read [[Coding Standards: HTML Email]] for alternate coding standards which address the many idiosyncrasies to consider when developing HTML emails.

---

## Formatting
The elements **required** in an HTML file are as follows:

1. **Doctype** &mdash; always use HTML5: `<!DOCTYPE html>`
2. **html**

* The basic structure of your HTML should be as follows:

  ```html
  <!DOCTYPE html>
  <html lang="en" dir="ltr">
    <head>
      <meta charset="utf-8">
      <title></title>
    </head>
    <body>
    </body>
  </html>
  ```

---

## Accessibility and Semantics
ESL's core audience is an age group with an increased likelihood of physical or cognitive limitations. As such, it is vitally important for us to embrace standards that will enable the largest number of people to easily access and navigate our web properties.

* Accessibility (often abbreviated to "a11y" &mdash; "a" then 11 characters then "y") means enabling as many people as possible to use websites, even when those people's abilities are limited in some way.
* Semantics refers to the *purpose or meaning* of a piece of code — i.e. "what role does that HTML element have?" (rather than "what does it look like?").

Accessibility and semantics go hand-in-hand to ensure that our web presence can reach the widest audience possible.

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