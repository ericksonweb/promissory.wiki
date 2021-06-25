* Always use `<?php … ?>` to delimit PHP code, not the shorthand, `<? … ?>`.
* Always include semicolons (`;`) at the end of PHP code lines and blocks.
* Omit the closing `?>` tag from the end of a PHP code block if it is at the end of the file.

---

## Control Structures

Control structures include `if`, `elseif`<sup>[1]</sup>, `else`, `for`, `foreach`, `while`, `do-while`, and `switch` statements.

* <sup>[1]</sup> To prevent parsing errors, use `elseif` not `else if`.
* Control structures should have one space between the control keyword and opening parenthesis: `if (…`

### Curly Brace Syntax

* **Always** use curly braces `{ … }` even in situations where they are technically optional.
* The opening curly brace `{` should be on the same line as the opening statement, preceded by one space: ` {`
* The closing curly brace `}` should be on a line by itself and indented to the same level as the opening statement.

  ```
  if (expr1) {
    result1;
  }
  elseif (expr2) {
    result2;
  }
  else {
    default;
  }
  ```

### Colon Syntax

For templates or other files that mix both PHP and HTML, an alternate control statement syntax is allowed for selected control structures; namely, `if`, `elseif`, `else`, `for`, `foreach`, `while`, and `switch`. In each case, the basic form of this alternate syntax is to change the opening curly brace to a colon (`:`) and the closing curly brace to `endif;`, `endwhile;`, `endfor;`, `endforeach;`, or `endswitch;`, respectively.

* Unlike the curly brace syntax, there should **not** be a space between the closing parenthesis after the control keyword, and the colon: `):`
* Any HTML/PHP inside the control structure should be indented.

  ```
  <?php if (!empty($item)): ?>
    <p><?php print $item; ?></p>
  <?php endif; ?>
  
  <?php foreach ($items as $item): ?>
    <p><?php print $item; ?></p>
  <?php endforeach; ?>
  ```

**Note:** Mixing syntaxes (curly braces + colons) in the same control structure code block is **not supported**. Different control structure blocks in the same file *can* use different syntaxes, but in order to maintain consistency it is **not recommended**.

---

## Operators
Operators evaluate one or more values and return the result. Operators can be grouped according to the number of values they take.

### Unary Operators
  
* Are used on only one value.
* Do **not** include a space between the operator and the variable or number it is operating on: `$a++`

Type | Operator
-----|---------
[Not](https://www.php.net/manual/en/language.operators.logical.php#language.operators.logical) | `!`
[Increment/Decrement](https://www.php.net/manual/en/language.operators.increment.php#language.operators.increment) | `++`, `--`

### Binary Operators

* Are used *between* two values.
* Always include a space before and after the operator: `$a + $b`

Type | Operator
-----|---------
[Assignment](https://www.php.net/manual/en/language.operators.assignment.php#language.operators.assignment) | `=`
[Arithmetic](https://www.php.net/manual/en/language.operators.arithmetic.php#language.operators.arithmetic) | `+`, `-`, `*`, `**`, `/`, `%`
[Arithmetic Assignment](https://www.php.net/manual/en/language.operators.assignment.php#language.operators.assignment.arithmetic) | `+=`, `-=`, `*=`, `**=`, `/=`, `%=`
[Comparison](https://www.php.net/manual/en/language.operators.comparison.php#language.operators.comparison) | `==`, `===`, `!=`, `!==`, `<`, `<=`, `>`, `>=`
[Concatenate](https://www.php.net/manual/en/language.operators.string.php#language.operators.string) | `.`
[Concatenate Assignment](https://www.php.net/manual/en/language.operators.string.php#language.operators.string) | `.=`
[Logical](https://www.php.net/manual/en/language.operators.logical.php#language.operators.logical) | `&&`, `\|\|`, `and`, `or`, `xor`

### Ternary Operator
The ternary operator is a shorthand replacement for a simple if/else statement, and accepts three (or optionally two) values.

#### With three values:
```
expr1 ? expr2 : expr3;
```
...is the same as:
```
if (expr1) {
  expr2;
}
else {
  expr3;
}
```

#### With two values:
```
expr1 ?: expr2;
```
..is the same as:
```
if (expr1) {
  return expr1;
}
else {
  return expr2;
}
```
