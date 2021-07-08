> :information_source: **Promissory follows the same JavaScript coding standards set forth by the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript/)**, which is also the [standard adopted by Drupal](https://www.drupal.org/docs/develop/standards/javascript/javascript-coding-standards). Basic standards and any minor variations are detailed below.

---

* Always include semicolons (`;`) at the end of JavaScript statements.

---

## Control Structures

Control structures include `if`, `else if`, `else`, `for`, `for-in`, `for-of` `while`, `do-while`, and `switch` statements.

* Control structures should have one space between the control keyword and opening parenthesis: `if (…`

### Curly Brace Syntax

* **Always** use curly braces `{ … }` even in situations where they are technically optional.
* The opening curly brace `{` should be on the same line as the opening statement, preceded by one space: ` {`
* The closing curly brace `}` should be on a line by itself and indented to the same level as the opening statement.

  ```javascript
  if (expr1) {
    result1;
  }
  else if (expr2) {
    result2;
  }
  else {
    default;
  }
  ```

---

## Operators
Operators evaluate one or more values and return the result. Operators can be grouped according to the number of values they take.

### Unary Operators
  
* Are used on only one value.
* Do **not** include a space between the operator and the variable or number it is operating on: `$a++`

Type | Operator
-----|---------
[Not](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_NOT) | `!`
[Increment/Decrement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#increment_and_decrement) | `++`, `--`

### Binary Operators

* Are used *between* two values.
* Always include a space before and after the operator: `$a + $b`

Type | Operator
-----|---------
[Assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Assignment) | `=`
[Arithmetic](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#arithmetic_operators) | `+`, `-`, `*`, `**`, `/`, `%`
[Arithmetic Assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#assignment_operators) | `+=`, `-=`, `*=`, `**=`, `/=`, `%=`
[Equality](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#equality_operators) | `==`, `===`, `!=`, `!==`
[Relational](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#relational_operators) | `<`, `<=`, `>`, `>=`
[Logical](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#binary_logical_operators) | `&&`, `\|\|`, `??`

### Ternary Operator
The ternary operator is a shorthand replacement for a simple if/else statement, and accepts three values.

```javascript
expr1 ? expr2 : expr3;
```
...is the same as:
```javascript
if (expr1) {
  expr2;
}
else {
  expr3;
}
```

---

## Comments
* JavaScript comments are written in **C-style**, which open with `/*` and close with `*/`.

### Single-line Comments
* Single-line comments must fit entirely on one line (less than 80 characters).

  ```javascript
  /* This is a single-line comment. It's no longer than 80 characters. */
  ```

### Multi-line Comments
Comments that require two or more lines are written in a "docblock" format.

* Include two asterisks in the opener (`/**`).
* The opener and closer are placed on their own lines.
* Each line of the comment body begins with an asterisk (`*`) aligned to the first asterisk in the opener, followed by a space.
* Lines should not be longer than 80 characters total, including asterisks.

  ```javascript
  /**
   * The first sentence of the long description starts here and continues on this
   * line for a while finally concluding here at the end of this paragraph.
   *
   * The long description is ideal for more detailed explanations and
   * documentation. It can include example HTML, URLs, or any other information
   * that is deemed necessary or useful.
   */
  $variable = "var";
  if ($variable === "var") {
    …
  }
  ```

---
