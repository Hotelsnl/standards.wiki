# General code style {#general}

- ## Indenting

  - All code is indented with 2 spaces.

    - If a ternary operator doesn't fit on one line, both the `?` and `:` get
      their own line, and they get one extra level of indent:

      ```php
      <?php
      $result = (this() && that() && hasSomeMoreStuffHere() && $yup)
        ? 'OK cool'
        : 'Narf';
      ```

    - `if ... ` blocks that span multiple lines will have one *extra* line of
      indent. They also have their logical operators at the start of the line.
      If an `if` spans multiple lines, the closing paren and following code block
      are on a new line, and braces around code blocks are *always* used:

      ```php
      <?php
      if ( <long comparison, we want to check more than fits in one go>
          && <another comparison>
      ) {
        // It checked out.
      }
      ```

  - One-liners are allowed for control structures, but only if they actually fit
    on one line:

      ```php
      <?php
      // This is OK:
      if ($shortAndSweet) nice();
      
      // Also OK:
      foreach ($array as &$value) $value += 10;

      // Not OK:
      if (<really long and complicated list of conditions>
          && <that span multiple lines>
          && <and make your head hurt from the complicatedness>) return true;
      ```
  - Fluent interfaces must be indented with two spaces:

      ```php
      <?php
        $select->from('sometable')
          ->where('someStatus = 1')
          ->order('someId');
      ```
- Comma-last, semicolons do not dangle on a line of their own. Concatinations
  get their concatinating period at the *start* of the next line, though.

- There are spaces around each and every operator and concatination period.

- There are no spaces directly inside angle brackets and parens.

- All lines should have a lenght of 80 characters or less. If really
  necessairy it's OK if you go a few characters over, but no more than 10.

- All (non-template) PHP files start with a full `<?php`. Do not use a closing
  `?>`.

- Opening and closing braces do not dangle on a line all by themselves.

  That means that the opening brace follows the function or control structure
they belong with, with a space preceding them. The same goes for `elseif` and
such.

- In non-template code, the alternative forms for control structures are *not*
  used.

  That means no `foreach (...) : ... endforeach;`. They are allowed (and
encouraged) in template files.

- Control blocks are wrapped with empty lines, except when the end of the
  control block is immediately followed with the end of another control block.

- Strings are always wrapped in single quotes. If you want to insert variable
  values somewhere, you concatinate them using periods.

# Naming

- All variables, functions, methods and properties have **camelCaps** names. Note that
the first letter is lowercase. Class names are **CamelCaps** and start with a capital.

- Defines and class constants are **UNDERSCORED_UPPERCASE**.

- Private methods and properties start with an **_underscore**.

- When writing a "conversion" function, it uses the word "**To**", not the number
**2**.  That means arrayToAttributes is OK, array2Attributes is not.

- PHP-defined values like `null`, `true` and `false` are lowercased.

- File names mirror the class name (if it's a class file), including
capitalisation. All other files are fully lowercase, words are separated with underscores. All files end with a single extension like `.php` (and nothing else; no `file.class.inc.php` or similar sillyness).

# Functions and methods

Methods are *always* explicitly declared to be public, private, protected and/or
static. There are no spaces betwee the function's name and it's argument parens,
but there *is* a space between the closing paren and the opening brace:

    <?php
    function hurfBlurf(array $hurf = true, $blurf) {
      //              ^                     ^
    }

When possible, use type hints.

If a function has a lot of arguments, you can spread them out over multiple
lines. In that case, the closing paren and opening brace go on a separate line.


# Documenting

Apart from short in-function comments, all documentation should adhere to the
[Doxygen][] syntax. We don't use all the different commands, but these are
expected:

- ## At the start of a (non-template) file:

  A docblock containing:
      ```php
      <?php
      /**
       * Short description of what this file's purpose is.
       *
       * @package Package name, like Hotelmodules, Homerus, Secure...
       * @subpackage Submodule. Class name for modules, process for others
       * @copyright 2012 Hotels.nl
       */
      ```

- ## Before a class definition:

  A block containing a short (one-line) description, and optionally a longer block giving more in-depth info.

- ## Before a function/method definition:

  A block containing:
      ```php
      <?php
      /**
       * A short (one-line) description.
       *
       * Optionally, a longer description that can span multiple lines and gives
       * more in-depth info of what the function is trying to achieve.
       *
       * @param <type> $<argument> <description>.
       * @param ...
       * @return <short description of function returns, "void" if none>
       * @throws <any Exceptions that this function might throw>
       */
      ```
      
- ## Before a property definition:

  A block containing:
      ```php
      <?php
      /**
       * Short description of what this property is for.
       *
       * @var <type> $<property name>
       */
      ```
 
There is *no* whitespace between the docblock and the code it precedes. All
comments are in English, and the descriptive lines use proper grammar, like
starting with a capital and ending in a period. `@param` descriptions and the
like do not get the capital or period.

Documentation that is *not* a docblock does *not* get the multiline-comment
format. Rather, they get a double slash on each line. Apart from that they
follow grammar, and as such start with a capital and end in a period.

# Exceptions for template files

Since template files are mostly HTML with some PHP sprinkled in, there are less
rules for them.

- Echo blocks (`<?= $hurfblurf ?>`) do NOT have a semi-colon.

- In templates, the short form of the opening / closing tags is used. That means
  `<?` and `<?=` rather than `<?php` and `<?php echo`.

- In templates, [alternative forms for control structures][alternative] are
  used. They lose the braces, but they keep the spaces.

- When making `link` / `script` tags for CSS and JS, use the defines `VERSIONED_JS` and `VERSIONED_CSS` to get a workable path to the file, and replace `dev`/`min` in filenames with `<?= ASSET_TYPE ?>`. This ensures easy testing (since you can't debug against minified files) while also keeping things minified for production hosts.

[doxygen]: http://www.doxygen.org/
[alternative]: http://php.net/manual/en/control-structures.alternative-syntax.php
