# Coding Standards
Coding standards allow all team members to quickly and consistently make changes to existing code or create new projects that will be easily modified later.

Since Drupal is our CMS platform of choice, our coding standards adopt and expand upon the [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards), as well as best practices for using the methodologies detailed later in this document.

## Indenting and whitespace
*	Use 2 spaces for each level of indentation.
  * Do not use tabs for indentation. Using tabs can lead to inconsistent display of the source code in different editors.
* Lines should have no trailing whitespace at the end.
* Files should be formatted with Unix line endings (`\n` or `LF`), not Windows line endings (`\r\n` or `CRLF`).
* All files should end in a single newline (`\n`).

## Naming conventions
* IDs, classes and variables should be named using only lowercase letters, underscores and hyphens. Do not use special characters.

## PHP
* Always use `<?php … ?>` to delimit PHP code, not the shorthand, `<? … ?>`.
* Always include semicolons at the end of PHP code lines and blocks.
