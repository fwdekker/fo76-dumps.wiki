The scripts used to generate the dumps are written in [a special form of Object Pascal](https://tes5edit.github.io/docs/13-Scripting-Functions.html), and a Python wrapper manages the post-processing.
This article details the style guide used for these scripts.

## Python
See [PEP 8](https://peps.python.org/pep-0008/) and the [Black Code Style](https://black.readthedocs.io/en/stable/the_black_code_style/index.html).

To correctly format Python code, use [Black](https://black.readthedocs.io/en/stable/).
To install Black, activate your venv (see [Generating dumps](Generating-dumps)), and run `pip install .[contribute]`.
After Black has been installed, run `black .` to fix formatting in all Python files.

## Pascal
### Line length
* Lines _must_ be at most 120 columns long.
* Files _must_ end with a trailing newline.

### Capitalisation
* Units and types _must_ be written in Pascal case (e.g. `PascalCase`).
  * This includes `Integer`, `String`, and `Boolean`.
* Functions/procedures _must_ be written in dromedary case (e.g. `dromedaryCase`).
* Variables and parameters _must_ be written in dromedary case (e.g. `dromedaryCase`).
* Keywords (e.g. `result`, `break`, `and`, `true`, `false`) _must_ be written in lowercase.
  * **Exception:** `NULL` _must_ be written in uppercase.

### Documentation and comments
* Documentation blocks (`(** ... *)`)
  * _must_ be placed above each function/procedure.
  * _must_ start with a one-sentence description of the function/procedure.
  * _may_ contain more detailed prose after the first sentence.
  * _may_ describe parameters in more detail with `@param` tags.
  * _must_ align parameter descriptions horizontally.
  * _must_ separate parameter name from parameter description by at least two spaces.
  * _may_ describe the output in more detail with a `@return` tag.
  * _must_ use a line containing only an indented `*` to separate (1) first line, (2) prose, and (3) tags.
  * _must not_ separate tags with any lines.
  <details>
  <summary>Examples</summary>

  * **Bad:** (starts with `(*`, is broken by empty line, does not align parameter descriptions)
    ```pascal
    (*
     * Returns the sum of [number] and [anotherNumber].

     * @param number the number to sum
     * @param anotherNumber the other number to sum
     * @return the sum of [number] and [anotherNumber]
     *)
    function sum(number: Integer; anotherNumber: Integer): Integer;
    ```
  * **Bad:** (does not separate first line from prose, and adds line between tags)
    ```pascal
    (**
     * Returns the sum of [number] and [anotherNumber].
     * The inputs are integers, and so is the output.
     *
     * @param number         the number to sum
     * @param anotherNumber  the other number to sum
     *
     * @return the sum of [number] and [anotherNumber]
     *)
    function sum(number: Integer; anotherNumber: Integer): Integer;
    ```
  * **Good:** (though excessively verbose)
    ```pascal
    (**
     * Returns the sum of [number] and [anotherNumber].
     *
     * @param number         the number to sum
     * @param anotherNumber  the other number to sum
     * @return the sum of [number] and [anotherNumber]
     *)
    function sum(number: Integer; anotherNumber: Integer): Integer;
    ```
  </details>
* Comments
  * Super-block comments (`(*** ... **)`) _may_ be used to separate large groups of functions/procedures.
  * Block comments (`(* ... *)`) _should_ be avoided, except to document function/procedure signatures.
  * Inline comments _must_ be preceded by exactly two spaces.
  * Inline comments _must not_ be terminated by a period.
    * **Exception:** Inline comments spanning multiple lines _may_ be terminated by a period if it contains multiple proper sentences.

### Indentation
* Lines _must_ be indented in increments of 4 spaces.
* Lines _must_ use a continuation indent of 4 spaces, except when no ambiguity exists.
  <details>
  <summary>Examples</summary>

  * **Bad:**
    ```pascal
    foo(
    bar
    );
    ```
  * **Bad:**
    ```pascal
    foo(
        bar,
        baz +
        qux
    );
    ```
  * **Good:**
    ```pascal
    foo(
        bar
    );
    ```
  * **Good:**
    ```pascal
    foo(
        bar,
        baz +
            qux
    );
    ```
  * **Good:** (no ambiguity)
    ```pascal
    foo(
        baz +
        qux
    );
    ```
  </details>
* When a statement is split at an operator, the operator _must_ be placed at the end of the first line.
  <details>
  <summary>Examples</summary>

  * **Bad:**
    ```pascal
    result :=
       foo()
       + bar();
    ```
  * **Good:**
    ```pascal
    result :=
       foo() +
       bar();
    ```
  </details>

### Spacing
* Operators _must_ be surrounded by whitespace on both ends.
* Symbols `:` and `,` _must not_ be preceded by whitespace.
* Symbols `:` and `,` _must_ be followed by whitespace.

### Statements
* Lines _must not_ contain multiple statements.
* The first variable of a function/procedure _must_ be placed on the same line as the `var` keyword.
* Conditions _must not_ be surrounded by unnecessary parentheses.
    * **Bad:** `if (foo = 'bar') then begin baz(); end`
    * **Good:** `if foo = 'bar' then begin baz(); end`
* `if`, `for`, `while`, `repeats`, `case`, and `try` _must_ always use compound blocks (`begin ... end`).
    * **Bad:** `if condition then foo();`
    * **Good:** `if condition then begin foo(); end;`
* The last statement in a compound statement _must_ be followed by a semicolon.
* The `begin` keyword _must_ be placed on the same line as the condition.
* The `begin` keyword _must not_ be followed directly by a semicolon.
* The `else` keyword _must_ be placed on the same line as the preceding `if`'s `end`.
* An `if-then-else` chain _must_ be terminated by a semicolon.
* `if` blocks _may_ be written as a one-liner when its contents are short and simple and there is no `else` block.
  A one-line `if` block _must_ still use a compound block.

### Parentheses
Procedure definitions and invocations _must_ use parentheses, even if there are no arguments.

### Global variables
* Global variables _should_ be avoided whenever possible.
* Global variables _must_ be prefixed with the originating unit's name and an underscore.
