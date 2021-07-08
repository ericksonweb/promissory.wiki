Coding standards allow all team members to quickly and consistently make changes to existing code or create new projects that will be easily modified later.

Drupal is the CMS platform of choice for <abbr title="Erickson Senior Living">ESL</abbr> &mdash; and as such, the Promissory Development coding standards adopt and expand upon the [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards). However, on their own, Promissory Development standards can be applied to any platform and should supersede any other platform-specific standards, except in cases where platform-specific code is required to enable proprietary functionality.

---

## Global Standards
These standards apply to all programming languages in all use cases.

### Whitespace and Formatting
* Use **2 spaces** for each level of indentation.
    * Do not use tabs for indentation. Using tabs can lead to inconsistent display of the source code in different editors.
* In general, lines of code should be **no longer than 80 characters**, but exceptions are allowed if absolutely necessary.

* For values that are literal text strings, use double quotes instead of single quotes to avoid the need to escape characters...

  ```javascript
  var literalString = "This value is a literal text string.";
  ```
  
* ...otherwise, use single quotes within values where applicable:

  ```css
  background-image: url('path/image.png');
  font-family: 'Sutro', serif;
  ```

* Lines should have **no trailing whitespace at the end**.
* Files should be formatted with Unix line endings (`\n` or `LF`), not Windows line endings (`\r\n` or `CRLF`).
* All files should end in a single newline (`\n`).

### Naming conventions
* Files, IDs, classes and variables should be named using only **lowercase letters, numbers, underscores and hyphens**. Do not use special characters.

---

## Language-specific Standards
Further coding standards apply to the following languages:
* [[HTML|Coding Standards: HTML]]
* [[CSS|Coding Standards: CSS]]
* [[SCSS|Coding Standards: SCSS]]
* [[JavaScript|Coding Standards: JavaScript]]
* [[PHP|Coding Standards: PHP]]

---
