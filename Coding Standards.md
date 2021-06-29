Coding standards allow all team members to quickly and consistently make changes to existing code or create new projects that will be easily modified later.

Drupal is the CMS platform of choice for <abbr title="Erickson Senior Living">ESL</abbr> &mdash; and as such, the Promissory Development coding standards adopt and expand upon the [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards). However, on their own, Promissory Development standards can be applied to any platform and should supersede any other platform-specific standards, except in cases where platform-specific code is required to enable proprietary functionality.

---

## Global Standards
These standards apply to all programming languages in all use cases.

### Whitespace and Formatting
*	Use **2 spaces** for each level of indentation.
    * Do not use tabs for indentation. Using tabs can lead to inconsistent display of the source code in different editors.
* In general, lines of code should be **no longer than 80 characters**, but exceptions are allowed if absolutely necessary.
* Lines should have **no trailing whitespace at the end**.
* Files should be formatted with Unix line endings (`\n` or `LF`), not Windows line endings (`\r\n` or `CRLF`).
* All files should end in a single newline (`\n`).

### Naming conventions
* Files, IDs, classes and variables should be named using only **lowercase letters, numbers, underscores and hyphens**. Do not use special characters.

### Comments
* All comments are written in **C-style**, which open with `/*` and close with `*/`.

#### Single-line Comments
* Single-line comments must fit entirely on one line (less than 80 characters).

  ```
  /* This is a single-line comment. It is no longer than 80 characters. */
  ```

#### Multi-line Comments
Comments that require two or more lines are written in a "docblock" format.

* Include two asterisks in the opener (`/**`).
* The opener and closer are placed on their own lines.
* Each line of the comment body begins with an asterisk (`*`) aligned to the first asterisk in the opener, followed by a space.
* Lines should not be longer than 80 characters total, including asterisks.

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

## Language-specific Standards
Further coding standards apply to the following languages:
* HTML
* [[CSS|Coding Standards: CSS]]
* [[SCSS|Coding Standards: SCSS]]
* JavaScript
* [[PHP|Coding Standards: PHP]]
