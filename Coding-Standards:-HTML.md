## Document Structure and Ordering
The basic required structure of a complete HTML document is as follows:

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title></title>
  </head>
  <body>
  </body>
</html>
```

### \<head\> Structure and Ordering
The `<head>` element (also called the "head tag" &mdash; and not to be confused with with the `<header>` element) contains information and configuration about the page being viewed. To ensure consistent rendering of the page in any context, the following structure and ordering of elements in the `<head>` tag should be followed as closely as possible.

> **Note:** Comments and blank lines shown below are for documentation purposes only and should not typically be included in production code.

```html
<head>
  <!--
    The following 2 meta elements *must* come first in the <head> to 
    consistently ensure proper document rendering. Any other head elements 
    should come *after* these tags.
    
    [1] Set the character encoding of the page so that all characters within 
        the standard UTF-8 space (such as emoji) are rendered correctly.
    [2] Set viewport behavior for mobile devices.
  -->
  <meta charset="utf-8"> <!-- [1] --->
  <meta name="viewport" content="width=device-width, initial-scale=1"> <!-- [2] -->
  
  <!-- Set the base URL for all relative paths within the document. -->
  <base href="https://example.com/page">
  
  <!--
    Load 'async' JavaScript(s) to begin the loading process ASAP.
    
    All JavaScript should be loaded from an external file, not inserted inline, 
    to allow for the use of attributes that prevent parser-blocking.
    
    Use the 'async' attribute to load critical JavaScript that needs 
    to run *before* the entire HTML page has been parsed (analytics tracking, 
    for example).
  -->
  <script async src="async.js"></script>
  
  <!--
    Add critical path or other inline CSS.
    
    Critical path CSS are styles that affect content a viewer sees immediately 
    on page load, before scrolling -- also known as "above the fold." There is 
    no universally defined viewport height of what is considered above the fold 
    content since there is a myriad of devices and screen sizes. However, a good
    rule of thumb is to consider anything within the header and first main 
    content block to be "critical."
  -->
  <style>
    …
  </style>
  
  <!--
    Link to non-critical CSS to begin the asynchronous loading process ASAP.
    
    This is not the standard way of loading CSS. This method allows stylesheets
    to load asynchronously without render-blocking the entire page.
    
    Here's how it works:

    - <link rel="preload" as="style"> requests the stylesheet asynchronously. 
      
    - The 'onload' attribute in the link allows the CSS to be processed when it 
      finishes loading.
      
    - "nulling" the onload handler once it is used helps some browsers avoid 
      re-calling the handler upon switching the 'rel' attribute.
      
    - The reference to the stylesheet inside of a <noscript> element works as a 
      fallback for browsers that don't execute JavaScript.
    
    See: https://www.filamentgroup.com/lab/load-css-simpler/
    
    The two lines of code below should be repeated for each stylesheet.
  -->
  <link rel="preload" href="/path/to/my.css" as="style" media="print" onload="this.media='all'; this.rel='stylesheet'; this.onload=null;">
  <noscript><link rel="stylesheet" href="/path/to/my.css"></noscript>
  
  <!-- Additional <link rel="preload"> non-CSS elements. -->
  <link rel="preload" … >

  <!-- Set the document's title. -->
  <title></title>
  
  <!-- Set the description <meta> element. -->
  <meta name="description" content="">
  
  <!-- Additional <meta> elements; i.e. Open Graph, social media, etc. -->
  <meta … >
  
  <!-- Additional <link> elements; i.e. icons, canonical URL, etc. -->
  <link … >
  
  <!--
    Load 'defer' JavaScript(s).
    
    All JavaScript should be loaded from an external file, not inserted 
    inline, to allow for the use of attributes that prevent parser-blocking.
    
    Use the 'defer' attribute to load JavaScript that requires the entire 
    HTML page to be parsed before running. This has the same functional effect 
    as placing the script before the closing </body> tag, but begins loading 
    the script sooner.
  -->
  <script defer src="defer.js"></script>
  
</head>
```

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

  > **Note:** Closing tag comments should be used on block-level elements whose closing tag is 10 or more lines away from its opening tag.

  ```html
  <div class="container">
    <div class="wrapper">
      <div class="pattern">
        <div class="component-a">
          <h2>…</h2>
          <p>…<span>…</span></p>
          <p>…</p>
          <div class="component-a__element">
            <h3>…</h3>
            <ul>
              <li>…</li>
              <li>…</li>
            </ul>
          </div>
        </div> <!-- /.component-a -->
        <div class="component-b">
          <h2>…</h2>
          <p>…</p>
        </div>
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

---

## Accessibility
**Accessibility** refers to tools and practices that enable as many people as possible to use a website, even if their abilities are limited in some way. ESL's core audience is an age group with an increased likelihood of physical, cognitive or technological limitations. As such, it is vitally important for us to embrace standards that will enable the largest number of people to easily access and navigate our web properties.

> :information_source: **For a detailed guide to our accessibility standards, see [[HTML: Accessibility|Coding Standards: HTML Accessibility]].**

---
