**Accessibility** (often abbreviated to "a11y" &mdash; "a" then 11 characters then "y") is the practice of making websites that are usable by as many people as possible &mdash; not only people with disabilities, but others such as those using mobile devices, or those with slow network connections. Correct use of things like semantic HTML, `alt` tags, WAI-ARIA attributes and color contrast can help ensure our web properties are accessible to the widest range of users possible.

---

## Semantic HTML
**Semantics** refers to the *purpose or meaning* of a piece of code — i.e. "what role does this HTML element have?" (rather than "what does it look like?").

Using semantic elements is one of the main ways to achieve accessibility. HTML provides us with semantic elements which aim to precisely describe the content they contain. It is important to understand the inherent semantics of the elements you’re using and to use those elements correctly. Not only does semantic HTML improve accessibility, it also enhances a site's SEO.

**NOTE:** When using semantic HTML elements, keep in mind that the semantic meaning of an element is in relation to its nearest *parent* element.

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
<p><b>NOTE:</b> Depending on the context of the page, <code>&lt;section&gt;</code> and <code>&lt;article&gt;</code> elements can be nested interchangeably. For example, a <code>&lt;section&gt;</code> of a page could contain several unique <code>&lt;article&gt;</code> elements. Conversely, a single <code>&lt;article&gt;</code> could be divided into several <code>&lt;section&gt;</code> elements.</p>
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
Inline semantic elements define the meaning or function of a word, line, or any arbitrary piece of text. There are [many inline semantic text elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element#inline_text_semantics), but the four below are of particular note &mdash; historically, these elements have been used solely for styling purposes, but their semantic purpose now requires careful attention. Browsers will typically style these elements with default CSS styles, but they should not be used only for styling purposes.

<table>
<tr>
<td><code>&lt;b&gt;</code></td>
<td>
<p><code>&lt;b&gt;</code> is used to draw the reader's attention to the element's contents, but does not grant them special importance. Typically rendered in bold weight by default.</p>
<p><pre><code>The most popular animals at the zoo are &lt;b&gt;lions&lt;/b&gt;, &lt;b&gt;giraffes&lt;/b&gt; and &lt;b&gt;monkeys&lt;/b&gt;.</code></pre></p>
</td>
</tr>
<tr>
<td><code>&lt;strong&gt;</code></td>
<td>
<p>Unlike <code>&lt;b&gt;</code>, the <code>&lt;strong&gt;</code> element indicates that its contents <em>do</em> have importance, seriousness, or urgency. Typically rendered in bold weight by default.</p>
<p><pre><code>When you visit the zoo, &lt;strong&gt;do not enter the animal enclosures&lt;/strong&gt;.</code></pre></p>
</td>
</tr>
<tr>
<td><code>&lt;i&gt;</code></td>
<td>
<p><code>&lt;i&gt;</code> represents a range of text that is set off from the normal text for some reason, such as idiomatic text, technical terms, taxonomical designations, among others. It does not grant the text any special importance or emphasis. Typically rendered in italics by default.</p>
<p><pre><code>The newest animal at the zoo is &lt;i&gt;Diomedea epomophora&lt;/i&gt;, or southern royal albatross.</code></pre></p>
</td>
</tr>
<tr>
<td><code>&lt;em&gt;</code></td>
<td>
<p><code>&lt;em&gt;</code> is for words that have a stressed emphasis compared to surrounding text. Typically rendered in italics by default.</p>
<p><pre><code>I &lt;em&gt;cannot wait&lt;/em&gt; to see the zebras!</code></pre></p></td>
</tr>
</table>

---

## Image 'alt' Attribute

Adding alternative ("alt") text to images is a tenet of web accessibility. Visually impaired users using screen readers will be able to read an `alt` attribute to better understand the content shown in the image. Alt text also enables search engine crawlers an added opportunity to index site content, increasing SEO benefits.

1. **Describe the image as specifically as possible.** &mdash; Alt text is, first and foremost, designed to provide text explanations of images for users who are unable to see them. If an image truly doesn't convey any meaning/value and is just there for design purposes, it should live within the CSS, not HTML.
2. **Keep it (relatively) short.** &mdash; The most popular screen readers cut off alt text at around 125 characters, so it's advisable to keep it to that character count or less.
3. **Use your keywords...** &mdash; Alt text provides you another opportunity to include your target keyword on a page, and thus another opportunity to signal to search engines that your page is highly relevant to a particular search query. While your first priority should be describing and providing context to the image, if it makes sense to do so, include your keyword in the alt text of at least one image on the page.
4. **..but avoid keyword stuffing.** &mdash; Focus on writing descriptive alt text that provides context to the image and if possible, includes your target keyword, and leave it at that.
5. **Don't use images as text.** &mdash; This is less of an alt text-specific best practice and more of a general SEO-friendly web development tenet. Because search engines can't read text within your images, you should avoid using images in place of words. If you must do so, explain what your photo says within your alt text.
6. **Don't include "image of," "picture of," etc. in your alt text.** &mdash; It's already assumed your alt text is referring to an image, so there's no need to specify it.

<table>
<tr>
<td rowspan="3" width="327"><img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="300" alt="A stack of pancakes with syrup and a pat of butter on top."></td>
<td>
<p>
<b>Okay:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="200" alt="pancakes"&gt;
</code>
</p>
</td>
</tr>
<tr>
<td>
<p>
<b>Better:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="200" alt="A stack of pancakes."&gt;
</code>
</p>
</td>
</tr>
<tr>
<td>
<p>
<b>Best:</b><br>
<code>
&lt;img src="https://preppykitchen.com/wp-content/uploads/2019/08/Pancakes-recipe-1200.jpg" width="200" alt="A stack of pancakes with syrup and a pat of butter on top."&gt;
</code>
</p>
</td>
</tr>
</table>

## Image Optimization

## WAI-ARIA

## Color Contrast
