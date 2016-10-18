[PSR-0]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md
[PSR-1]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md 
[PSR-2]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md
[PSR-3]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md
[doxygen]: http://www.doxygen.org/
[our issues database]: http://issues.hotels.nl/
 
All hail to our glorious code standards!

General code style
==================

All PHP code adheres to the relevant [PHP Framework Interop Group](http://www.php-fig.org/) Recommendations:

* **[PSR-0][] Deals with namespacing, class names and the Autoloader**

  - A fully-qualified namespace and class must have the following structure
    `<Vendor Name>\(<Namespace>\)*<Class Name>`
  - Each namespace must have a top-level namespace ("Vendor Name").
  - Each namespace can have as many sub-namespaces as it wishes.
  - Each namespace separator is converted to a `DIRECTORY_SEPARATOR` when
    loading from the file system.
  - Each `_` character in the CLASS NAME is converted to a
    `DIRECTORY_SEPARATOR`. The `_` character has no special meaning in the
    namespace.
  - The fully-qualified namespace and class is suffixed with `.php` when
    loading from the file system.
  - Alphabetic characters in vendor names, namespaces, and class names may be
    of any combination of lower case and upper case.

  **Note:** There's plenty of (older) code that doesn't use namespacing yet;
  we'll tackle those as wel go.

* **[PSR-1][] Basic Coding Standard**

  - Files MUST use only `<?php` and `<?=` tags.
  - Files MUST use only UTF-8 without BOM for PHP code.
  - Files SHOULD *either* declare symbols (classes, functions, constants, etc.)
    *or* cause side-effects (e.g. generate output, change .ini settings, etc.)
    but SHOULD NOT do both.
  - Namespaces and classes MUST follow [PSR-0][].
  - Class names MUST be declared in `StudlyCaps`.
  - Class constants MUST be declared in all upper case with underscore separators.
  - Method names MUST be declared in `camelCase`

  **Note:** In the various Bootstraps, we somewhat trespass on rule 3: we
  declare a class, and instanciate it in one go, thereby causing side-effects.
  It's a *SHOULD*, however, not a *MUST*, so we're cool. Eventually, a proper
  router would be a better solution.

* **[PSR-2][]: Coding Style Guide**

  - Code MUST follow [PSR-1][].
  - Code MUST use 4 spaces for indenting, not tabs.
  - There MUST NOT be a hard limit on line length; the soft limit MUST be 120
    characters; lines SHOULD be 80 characters or less.
  - There MUST be one blank line after the `namespace` declaration, and there
    MUST be one blank line after the block of `use` declarations.
  - Opening braces for classes MUST go on the next line, and closing braces
    MUST go on the next line after the body.
  - Opening braces for methods MUST go on the next line, and closing braces
    MUST go on the next line after the body.
  - Visibility MUST be declared on all properties and methods; `abstract` and
    `final` MUST be declared before the visibility; `static` MUST be declared
    after the visibility.
  - Control structure keywords MUST have one space after them; method and
    function calls MUST NOT.
  - Opening braces for control structures MUST go on the same line, and closing
    braces MUST go on the next line after the body.
  - Opening parentheses for control structures MUST NOT have a space after
    them, and closing parentheses for control structures MUST NOT have a space
    before.

  **Note:** We've decided on ordering the `use` lines as such:

  * First, all the internal classes, like `Exception`
  * After that, the third-party vendor stuff, like `Zend_Db_Expr`
  * Finally, our own stuff.

  Within those groups, everything is ordered alphabetically.

  For example:
  ```php
  use Exception;
  use Pdo;
  use Zend_Db_Expr;
  use Zend_Db_Statement;
  use HotelsNL\ControllerAbstract;
  use HotelsNL\Http\Url;
  ```

  Though PHP allows you to import/alias core classes and interfaces, we prefer 
  *not* to add these to the `use` list but to call them in the code like 
  `new \Exception()`.

* **[PSR-3][]: Logger Interface**

  This is a work in progress. Our current logger already gets most of the things right.
  To be done:

  - It needs a couple more methods for log levels
  - The second argument to those methods should *not* silence the "me" part as it does now, but be used to provide a `$context` array

Additions to the PSRs listed above:
===================================

Indenting
---------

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
  If an `if` spans multiple lines, the closing parent and following code block
  are on a new line, and braces around code blocks are *always* used:

  ```php
  <?php
  if (<long comparison, we want to check more than fits in one go>
      && <another comparison>
  ) {
      // It checked out.
  }
  ```

- Fluent method calls are split up with one method call per line. The first
  method call SHOULD be on the next line, unless it's a `getInstance()`, or
  the preceding variable name is really short.

    ```php
    <?php
    // Edge case; $select is not that long, so you'd get away with putting
    // from() on the same line.
    $select
        ->from(
            'sometable',
            array()
        )
        ->where('someStatus = 1')
        ->order('someId');

    // First line is getInstance().
    Language::getInstance()
        ->getLanguages();

    // $db is so short that putting 'insert' on the next line would look
    // rather silly. No really, we tried.
    // Notice the indenting.
    $db->insert(
            'table',
            $data
        )
        ->chaining('like a boss');
    ```
- If a string doesn't fit on one line, the concatenation operator must be on the next line followed by the next string part, and they get one extra level of indent:

  ```php
  <?php
  $longString = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis a placerat risus.'
      . 'Nam in imperdiet augue. Duis malesuada fringilla lacus vel varius. Praesent'
      . 'quam nulla, commodo vitae feugiat posuere, porttitor dictum sapien.';

  $arrayHavingLongString = array(
      'title' => 'This is a title',
      'description' => 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis a placerat risus.'
          . 'Nam in imperdiet augue. Duis malesuada fringilla lacus vel varius.',
      'otherStuff' => true
  );
  ```



Naming
------

- Remember we have a `helpers.php` in frags/common/, as well as a Html.php in hotelmodules.
  Maybe that function you're about to write already exists.

- When writing a "conversion" function, it MUST use the word "To", not the
  number 2.  That means `arrayToAttributes` is OK, `array2Attributes` is not.

- Internal (private) data arrays SHOULD be named `$data`.

- A setter's first argument MUST be named `$value`.

- If you construct a return value over the course of a method or function, that variable SHOULD be named `$return` or `$rv`.

- File extensions SHOULD contain the output format of the script, followed by the script extension, except for controllers / scripts that serve a page to the browser. E.g.: `sitemap.xml.php`

- A read-only `Database` handle MUST be named `$db`; a read-write handle MUST be named `$dbrw`.

- For things not listed here: use sensible names for variables, and where possible, follow other code.
  Things like `$db` for a database handle and `$data` for passing a blob of
  data around are pretty standard around here. Following those makes code
  easier to grok and refactor.

  @todo: come up with a decent list of standard things.

Miscellaneous
-------------

- Contrary to [PSR-2][], we *do* use a hard line length limit of 100 characters.
  This is the maximum at which Github is able to show a line in its full glory.

- Comma-last, semicolons do not dangle on a line of their own. Concatinations
  get their concatinating period at the *start* of the next line, though.

- There are spaces around each and every operator and concatination period.

- The alternative forms for control structures are *not* used. That means no
  `foreach (...) : ... endforeach;`. Everything is wrapped in braces.

- Control blocks are wrapped with empty lines, except when the end of the
  control block is immediately followed with the end of another control block.

- Strings can be wrapped in single quotes or double quotes, depending on the
  situation. When expanding variables this way, keep in mind:

  ```php
  <?php
  // Scalars are used as-is:
  $somevariable = "String with $other $strings in them";

  // Arrays and objects are wrapped in braces, like so:
  $somevariable = "String with {$other['array']['stuff']} and {$object->thingies} in them";
  ```

- You can use `printf` and friends for formatting numbers, but it's too much of
  a performance hog to use it for concatting strings together.

Coding patterns
===============

- We've seen the amount of `define`s reach silly amounts. For newer code, prefer `const`s over them (if possible). We should move towards a unified Config class.

- Classes that (somewhat) map to database tables get a private `$data` array to contain the rows, and getters / setters for reaching the data:

  * It allows you to map camelCased method names to underscore_named database columns
  * It means that you can fine-tune what can and cannot be read and modified
  * It keeps an array you can use in a `$db->update()` call
  * Getters are named after the data they fetch, so `columnName()` fetches `column_name`. Note the lack of 'get' in the name.
  * Setters *do* get a 'set' in front of them, and use the column name as wel, so `setColumnName($value)` sets `column_name`.
  * Avoid magic methods (`__get()` and `__set()`). They are an easy shortcut at first, but lead to messy and hard to read code later on as your class grows.
  * Getters and setters come in pairs, that is, you don't *have* to have both of them, but when you do, you keep the two methods next to eachother.

  So:

  ```php
  <?php
  class myTable
  {
      private $data = array();

      // Logic for actually retrieving stuff.

      public function herp()
      {
          return $this->data['herp'];
      }

      public function setHerp($value)
      {
          $this->data['herp'] = $value;
      }
  }
  ```

- Exceptions are better than returning false in most cases.
      
Documenting
===========

Apart from short in-function comments, all documentation should adhere to the
[Doxygen][] syntax. We don't use all the different commands, but these are
expected:

- **At the start of a PHP non-class file:**

  A file documentation block containing:

  ```php
  <?php
  /**
    * This mandatory line contains the summary of file's purpose.
    *
    * Optionally more information about the purpose of the file which
    * is allowed to use multiple lines.
    *
    * Or even paragraphs when preferred.
    *
    * @package Package name, like Hotelmodules, Homerus, Secure...
    * @subpackage Submodule. Class name for modules, process for others
    */
  ```

- **A file representing a class which is loaded by the autoloader:**

  ```php
  <?php
  
  namespace Vendor\Foo;
  
  use Vendor\Submodule\Class;
  use Vendor\Submodule\ExtraClass;
  
  /**
    * A summary of the class/interface described in one line.
    *
    * Optionally more explanation of the class/interface using more
    * lines.
    *
    * Extra paragraphs are allowed. There is no need to document @package
    * or @subpackage since this can be distinguished by the supplied namespace.
    */
  class Bar
  {
      ..
  }
  ```

- **Before a function/method definition:**

  A block containing:

  ```php
  <?php
  /**
    * A short (one-line) description.
    *
    * Optionally, a longer description that can span multiple lines and gives
    * more in-depth info of what the function is trying to achieve.
    *
    * @param <type>[|<alternative_type>] $<argument> <description>.
    * @param ...
    * @return <type>[|<alternative_type>] <short description of function returns, "void" if none>
    * @throws <any Exceptions that this function might throw>
    */
  ```

  Whenever possible, typehint your functions and methods!
        
- **Before a property definition:**

  A block containing:

  ```php
  <?php
  /**
    * Short description of what this property is for.
    *
    * @var <type> $<property name>
    */
  ```
 
- There is *no* whitespace between the docblock and the code it precedes. All
  comments are in English, and the descriptive lines use proper grammar, like
  starting with a capital and ending in a period. `@param` descriptions and the
  like do not get the capital or period.

- Documentation that is *not* a docblock does *not* get the multiline-comment
  format. Rather, they get a double slash on each line. Apart from that they
  follow grammar, and as such start with a capital and end in a period.

- When adding a `@todo` in code, also add an issue at [our issues database][],
  and reference it in your `@todo`. This way we can keep track of things.

Template files
==============

- Echo blocks (`<?= $hurfblurf ?>`) do NOT have a semi-colon.

- When making `link` / `script` tags for CSS and JS, use the defines
  `VERSIONED_JS` and `VERSIONED_CSS` to get a workable path to the file, and
  replace `dev`/`min` in filenames with `<?= ASSET_TYPE ?>`. This ensures easy
  testing (since you can't debug against minified files) while also keeping
  things minified for production hosts.

- Try to keep as much of the logic in controllers and models, and out of
  templates. If you're writing 10 lines of code inside a `foreach`, you're most
  likely doing it wrong.

- Control structure blocks **do** add to the HTML indent:

  ```php
  <div class="niftyblock">
      <?php foreach ($hurf as $blurf) { ?>
          <p><?= $blurf ?></p>
      <?php } ?>
  </div>
  ```
