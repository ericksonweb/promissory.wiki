**Accessibility** (often abbreviated to "a11y" &mdash; "a" then 11 characters then "y") is the practice of making websites that are usable by as many people as possible &mdash; not only people with disabilities, but others such as those using mobile devices, or those with slow network connections. Correct use of things like semantic HTML, ARIA attributes, image `alt` tags and color contrast can help ensure our web properties are accessible to the widest range of users possible.

---

## Semantic HTML
**Semantics** refers to the *purpose or meaning* of a piece of code — i.e. "what role does this HTML element have?" (rather than "what does it look like?").

Using semantic elements is one of the main ways to achieve accessibility. HTML provides us with semantic elements which aim to precisely describe the content they contain. It is important to understand the inherent semantics of the elements you’re using and to use those elements correctly. Not only does semantic HTML improve accessibility, it also enhances a site's SEO.

> **Note:** When using semantic HTML elements, keep in mind that the semantic meaning of an element is in relation to its nearest *parent* element.

### Sectioning Elements
Sectioning elements define an HTML page's document "outline," which is how screen readers and search engines view the hierarchy of the content on the page.

<table>
<tr>
<th>Element</th>
<th>Description</th>
</tr>
<tr>
<td><code>&lt;main&gt;</code></td>
<td>
<p><b>The dominant content of the document.</b></p>
<ul>
<li>There must not be more than one <code>&lt;main&gt;</code> element in a document.</li>
<li>Can not be a descendant of an <code>&lt;article&gt;</code>, <code>&lt;aside&gt;</code>, <code>&lt;footer&gt;</code>, <code>&lt;header&gt;</code>, or <code>&lt;nav&gt;</code> element.</li>
<li>Should not contain any content that is repeated across multiple documents, i.e. site navigation links, copyright information, site logos, search forms, etc.</li>
</ul>
</td>
</tr>
<tr>
<td><code>&lt;section&gt;</code></td>
<td>
<p><b>A thematic grouping of content.</b></p>
<ul>
<li><code>&lt;section&gt;</code> elements should <b>always</b> begin with a heading element (<code>&lt;h1&gt;</code> - <code>&lt;h6&gt;</code>).</li>
<li><b>Do not</b> use <code>&lt;section&gt;</code> elements solely for layout or styling purposes (i.e., without a heading element). Use a <code>&lt;div&gt;</code> instead.</li>
<li>As a rule of thumb, when using <code>&lt;section&gt;</code> elements, there should typically be <em>multiple</em> <code>&lt;section&gt;</code> elements on the page &mdash; otherwise, the content may not actually need such distinct separation.</li>
</ul>
</td>
</tr>
<tr>
<td><code>&lt;article&gt;</code></td>
<td>
<p><b>A self-contained composition intended to be independently distributable or reusable (e.g., in syndication).</b> An <code>&lt;article&gt;</code> is essentially a mini web page in an HTML document, and can have its own header, footer, and document outline which are completely isolated from the rest of the page.</p>
</td>
</tr>
<tr>
<td colspan="2">
<blockquote><b>Note:</b> Depending on the context of the page, <code>&lt;section&gt;</code> and <code>&lt;article&gt;</code> elements can be nested interchangeably. For example, a <code>&lt;section&gt;</code> of a page could contain several unique <code>&lt;article&gt;</code> elements. Conversely, a single <code>&lt;article&gt;</code> could be divided into several <code>&lt;section&gt;</code> elements.</blockquote>
</td>
</tr>
<tr>
<td><code>&lt;h1&gt;</code>&nbsp;-&nbsp;<code>&lt;h6&gt;</code></td>
<td>
<p><b>The <code>&lt;h1&gt;</code> through <code>&lt;h6&gt;</code> heading elements define a page’s document outline.</b></p>
<ul>
<li>There must only be one <code>&lt;h1&gt;</code> element per page. Using more than one <code>&lt;h1&gt;</code> is allowed by the HTML specification, but is not considered a best practice, and using only one <code>&lt;h1&gt;</code> is beneficial for screenreader users. Multiple <code>&lt;h2&gt;</code> - <code>&lt;h6&gt;</code> elements can be used to further define the rest of the document outline.</li>
<li><b>Do not</b> use heading elements solely for styling purposes (size, weight, etc.). Use CSS instead.</li>
</ul>
</td>
</tr>
<tr>
<td><code>&lt;aside&gt;</code></td>
<td>
<p><b>A portion of a document whose content is indirectly related to the parent element's content.</b></p>
<ul>
<li>Asides frequently contain content such as sidebars, callouts or pull quotes.</li>
</ul>
</td>
</tr>
<tr>
<td><code>&lt;header&gt;</code></td>
<td><p><b>Introductory content, typically a group of introductory or navigational aids.</b></p>
<ul>
<li>May contain heading elements &mdash; but can also contain a logo, a search form, an author name, or other elements.</li>
</ul>
</td>
</tr>
<tr>
<td><code>&lt;footer&gt;</code></td>
<td><p>A footer for the nearest parent element. A <code>&lt;footer&gt;</code> typically contains content such as a bio of the author of an <code>&lt;article&gt;</code>, copyright information or links to related documents.</p></td>
</tr>
<tr>
<td><code>&lt;nav&gt;</code></td>
<td><p>A section of a page whose purpose is to provide navigation links, either within the current document or to other documents.</p></td>
</tr>
</table>

### Inline Elements
Inline semantic elements define the meaning or function of a word, line, or any arbitrary piece of text. There are [many inline semantic text elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element#inline_text_semantics), but the four below are of particular note &mdash; historically, these four inline elements have been used (or misused) for styling purposes, but their *semantic* purpose now requires careful attention.

Browsers will typically style these elements with default CSS styles, but they **should not be used for styling purposes**.

<table>
<tr>
<td><code>&lt;b&gt;</code></td>
<td>
<p><code>&lt;b&gt;</code> is used to simply draw the reader's attention to the element's contents, but does not grant them any heightened importance. Browsers will typically render <code>&lt;b&gt;</code> in a bold font weight by default.</p>
<hr>
<pre><code>Learn how an Erickson Senior Living managed community adds &lt;b&gt;fun&lt;/b&gt;, &lt;b&gt;freedom&lt;/b&gt; & &lt;b&gt;peace of mind&lt;/b&gt; to your retirement.</code></pre>
<p>Learn how an Erickson Senior Living managed community adds <b>fun</b>, <b>freedom</b> & <b>peace of mind</b> to your retirement.</p>
</td>
</tr>
<tr>
<td><code>&lt;strong&gt;</code></td>
<td>
<p>Unlike <code>&lt;b&gt;</code>, the <code>&lt;strong&gt;</code> element indicates that its contents <em>do</em> have heightened importance, seriousness, or urgency. Browsers will typically render <code>&lt;strong&gt;</code> in a bold font weight by default.</p>
<hr>
<pre><code>The Priority List is more than just a waiting list; &lt;strong&gt;it's the only way to claim your home here and gain valuable perks&lt;/strong&gt;.</code></pre>
<p>The Priority List is more than just a waiting list; <strong>it's the only way to claim your home here and gain valuable perks</strong>.</p>
</td>
</tr>
<tr>
<td><code>&lt;i&gt;</code></td>
<td>
<p><code>&lt;i&gt;</code> represents a range of text that is set off from the normal text for some reason, such as idiomatic text, technical terms, taxonomical designations, among others. It does not grant the text any heightened importance or stressed emphasis. Browsers will typically render <code>&lt;i&gt;</code> in italics by default.</p>
<hr>
<pre><code>Matt graduated &lt;i&gt;summa cum laude&lt;/i&gt; from Yale University with a B.S. in molecular biochemistry and biophysics.</code></pre>
<p>Matt graduated <i lang="la">summa cum laude</i> from Yale University with a B.S. in molecular biochemistry and biophysics.</p>
</td>
</tr>
<tr>
<td><code>&lt;em&gt;</code></td>
<td>
<p><code>&lt;em&gt;</code> is for words or phrases that should be read with a stressed vocal emphasis compared to surrounding text. Browsers will typically render <code>&lt;em&gt;</code> in italics by default.</p>
<hr>
<pre><code>Here, you gain more than a stylish, maintenance-free apartment home&mdash;you gain a &lt;em&gt;whole community&lt;/em&gt; filled with amenities, activities, and services.</code></pre>
<p>Here, you gain more than a stylish, maintenance-free apartment home &mdash; you gain a <em>whole community</em> filled with amenities, activities, and services.</p>
</td>
</tr>
</table>

---

## ARIA
<abbr title="Accessible Rich Internet Applications">ARIA</abbr> (<dfn>Accessible Rich Internet Applications</dfn>) is a set of HTML attributes that can be applied to elements to provide additional semantics and improve accessibility when using a screen reader.

HTML semantic elements should be used first whenever possible, but ARIA is useful when certain design patterns or interactions make it impossible to do so. For example, a complex tab-based interface has no semantic equivalent with HTML, but a `role="tablist"` attribute can be added to an element to provide this detail to screen readers, and can also be useful for selecting elements via CSS.

There are three types of ARIA attributes: **Roles**, **Properties** and **States**.

### Roles
Roles define what an element is or does. Many ARIA roles duplicate the intrinsic semantic value of HTML sectioning elements and are not necessary when using semantic HTML &mdash; however, other roles describe different page structures that provide additional context to semantic elements.

An ARIA `role` attribute is added via a `role=[role type]` HTML attribute &mdash; for example:

```html
<form role="search">
```

> :information_source: **For more information, see the [full list of ARIA roles](https://www.w3.org/TR/wai-aria-1.1/#role_definitions).**

### Properties and States
**Properties** are attributes which are set once per element and do not change, whereas **states** define the current *condition* of an element and can be dynamically updated (usually via JavaScript).

ARIA properties and states are added via an `aria-[token]=[value]` HTML attribute &mdash; for example:

<b>Property</b>
```html
<input type="text" aria-required="true">
```

<b>State</b>
```html
<input type="checkbox" value="macaroni" aria-checked="true">
```

> :information_source: **For more information, see the [full list of ARIA properties and states](https://www.w3.org/TR/wai-aria-1.1/#state_prop_values).**

---

## Image 'alt' Attribute

Adding alternative ("alt") text to images is a tenet of web accessibility. Visually impaired users using screen readers will be able to read an `alt` attribute to better understand the content shown in the image. Alt text also enables search engine crawlers an added opportunity to index site content, increasing SEO benefits.

1. **Describe the image as specifically as possible.** &mdash; Alt text is, first and foremost, designed to provide text explanations of images for users who are unable to see them. If an image truly doesn't convey any meaning/value and is there only for decorative purposes, it should be implemented with CSS, not in HTML.
2. **Keep it (relatively) short.** &mdash; Most screen readers cut off alt text at around 125 characters, so it's advisable to keep it to that character count or less.
3. **Use your keywords...** &mdash; While the first priority should be describing and providing context to the image, if it makes sense to do so, include keywords in the alt text of at least one image on the page.
4. **..but avoid keyword stuffing.** &mdash; Focus instead on writing descriptive alt text that provides context to the image and, if possible, includes your target keyword.
5. **Don't use images as text.** &mdash; Screen readers and search engines can't read text within images, so avoid using images in place of words. If you must do so, explain what your photo says within your alt text.
6. **Don't include "image of," "picture of," etc. in your alt text.** &mdash; It's already assumed your alt text is referring to an image, so there's no need to specify it.

<table>
<tr>
<td rowspan="3" width="327"><img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="300" alt="A stack of pancakes with syrup and a pat of butter on top."></td>
<td>
<p>
<b>Okay:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="300" alt="pancakes"&gt;
</code>
</p>
</td>
</tr>
<tr>
<td>
<p>
<b>Better:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="300" alt="A stack of pancakes."&gt;
</code>
</p>
</td>
</tr>
<tr>
<td>
<p>
<b>Best:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="300" alt="A stack of pancakes covered with syrup and a pat of butter on top."&gt;
</code>
</p>
</td>
</tr>
</table>

---

## Color Contrast
<table>
<tr>
<td>
<p>Contrasting colors, also known as complementary colors, are colors from opposing segments of the color wheel. Colors that are directly across from one another on a basic color wheel provide maximum contrast.</p>
<p>This doesn't mean colors should only be limited to contrasting colors, but instead that care should be taken to ensure a sufficient level of contrast in body text, logos, and essential diagrams or other pieces of content.</p>
<p>A contrast ratio of <b>4.5:1</b> is the minimum <a href="https://www.w3.org/WAI/standards-guidelines/wcag/">Web Content Accessibility Guideline (<abbr title="Web Content Accessibility Guideline">WCAG</abbr>)</a> 2 standard for regular sized text. The level to which a pair of colors are contrasted is measured with a grade system, known as "levels of conformance". The highest attainable grade is AAA, which requires a <b>7:1</b> contrast ratio.</p>
<p>W3C states that because it is not always possible to reach the AAA level of conformance across entire sites, the goal is to get the highest level in crucial areas across a site, such as headlines and body text.</p>
</td>
<td width="277"><img src="https://mycommonaccess.com/admin/fm/source/3846_adotlabs2/color-wheel-vector-clipart.png" width="250"></td>
</tr>
</table>

---

```html
<body>
  <header class="site-header">
    <img src="" class="site-header__logo">
    <nav class="site-header__nav">
      …
    </nav>
    <form role="search" class="site-header__search">
      <input type="search" aria-required="true">
    </form>
  </header>
  <main>
    <h1>…</h1>
    <p>…</p>
    <section>
      <h2>…</h2>
      <p>…</p>
    </section>
    <section>
      <h2>…</h2>
      <p>…</p>
      <aside>…</aside>
    </section>
    <section>
      <h2>…</h2>
      <p>…</p>
      <article>
        <h2>…</h2>
        <p>…</p>
      </article>
      <article>
        <h2>…</h2>
        <p>…</p>
      </article>
      <article>
        <h2>…</h2>
        <p>…</p>
      </article>
    </section>
  </main>
  <footer class="site-footer">
    
  </footer>
</body>
```
