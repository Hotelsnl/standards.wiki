# Table of contents

- [Documenting](#documenting)
- [Basics](#basics)
- [Linting](#linting)
- [Variable definitions]()
 - [variable](#variables)
 - [constants](#constants)
- [First](#first)
 - [variables, objects, arrays, functions]()
 - [operators]()
 - [ternary]()
- [Looping](#looping)
 - [while](#while)
 - [for](#for)
 - [forEach](#forEach)
- [Whitespace](#whitespace)
 - [linebreaks](#linebreaks)
 - [spaces](#spaces)

## Documenting

All the functions should be documented using the [JDoc syntax](http://code.google.com/p/jsdoc-toolkit/w/list). We currenlty don't use the full range of available tags. Those that we do use to comment our code are currently limited to:

- `{@const}` for constants
- `{@API}` for visibility for the functions should always be last in your documentation block.
- `{@param}` for arguments
- `{@type}` for type definitations
- `{@returns}` type indication for the returned value, should be added above the `{@api}` block.
- `{@see}` referencing
- `{@constructor}` function constructors, should be the first item in your documentation block.

For license headers we allow the following tags:

- `{@author}` File author, should include Hotels.nl
- `{@copyright}`, File copyright
- `{@license}`, Usage license
- `{@version}`, File versioning

When you specify a documentation comment it should be a multi-line comment, starting with 2 stars `/**`. The description should end with a period `.`. A new line is added below the description when tags are added to the block. Once you are done with the documentation, another new line is added below the comment for readablity.

#### Example

```js
/**
 * My foo prototype stuff.
 *
 * @constructor
 * @param {String} bar
 * @api public
 */

function foo (bar) {
  this.bar = bar;
}

/**
 * The baz.
 *
 * @returns {String} baz
 * @api private
 */

foo.prototype.baz = function baz () {
  return this.bar + 'mitzwa';
};
```
## basics

The following base rules apply when working with JavaScript:

- Indent with spaces, not tabs
- Do not mix spaces with tabs, not even when working with third party content.
- Do create lines longer than 80 columns, with an optional overlap to 90 for edge cases.
- All code should be wrapped in an anonymous closure.
- Don't introduce global variables.
- Code should be written under Application namespace.
- HTML code does not belong in JavaScript files and should be placed in HTML and read out with JavaScript.
- Use single quotes instead of double quotes.

## Linting

All the JavaScript you write should be tested using a Linter, we currently use [jshint/jshint](jshint/jshint) for our checks to ensure that most of your JavaScript is up to par with our standards and that most common issues are caught before testing and deployment.

If you are using VIM (you really should) you can install the [scrooloose/syntastic](scrooloose/syntastic) for syntax checking.

You should then install jshint globally on your system, this is done using Node.js's Package Manager `npm install jshint -g` and then update your `.vimrc` with: `let g:syntastic_javascript_checker = 'jshint'`.

## Variable definitations

### Variables

Variables should always be specified using `var`, multiple variable declarations should use one single `var` keyword identifier and the rest of the variables should be using comma-first. The comma should start at the `r` characture of the `var` keyword.

The semicolon should be placed behind the last specified variable and not a single line below it.

#### Example

```js
// multiple variables
var foo = 'bar'
  , bar = 'baz';

// single variable
var baz = 'foobar';

// wrong
var foo = 'bar';
var bar = 'baz';
var foobar = 'foobar'
  , barfoo = 'barfoo'
  ;
```

#### Reasoning

When you fail to specify a `var`, the variable gets placed in the global context, potentially clobbering existing values. Also, if there's no declaration it's hard to tell which scope the variable lives in. In addition to this, there is also a performance implication when using global variables and there for it should be reduced to a minimum.

### Constants

If you want to specify constants's in your code use the `@const` JSDoc comments to clarify this. The short version prefered over the longer `@constant` See [JSDOC/constant](http://code.google.com/p/jsdoc-toolkit/wiki/TagConstant) for the related documentation.

Constants can be writting in full UPPERCASE to make it clear that you are dealing with a constant in your code.

#### Example

```js
/**
 * The worlds most amazing linebreak
 *
 * @const
 * @type {String}
 */

var LINEBREAK = '\n\r';
```

#### Reasoning

There are some JavaScript engine's that support the `const` keyword to generate true JavaScript constants it should not be used as there performance implications. As JIT (Just In Time) compilers are not optimized for this usage because there isn't to much adoption for it.

## First

### Variables, Array and Objects

When specifing variables, arrays and objects comma first should be use for indenting. 2 spaces should be used for indenting.

The first item of an Array and Object should be started with 4 spaces so the next item aligns with the first item.

#### Reasoning

JavaScript files are known to break in certain engines when a comma is missing or if an extra comma is used. By using the comma-first code style you can easily spot the missing or extra comma's.

#### Example
```js
[
    'hello'
  , 'pewpew'
];

{
    key: 'value'
  , foo: 'bar'
}
```

For an example of indenting with variables, see the [variables](#variables) section.

### Operator first

Use operator first when writing a long if-statement that does not fit on one single line.

When you if statement spans more than one line, make sure that the closing `) {` starts at the same level as `if (`.

#### Example

```js
if (thisIsAReallyLongStatement === 10
  && foo == bar
  && toys.length > 0
  || shizzle === 'mynizzle'
) {
 .. code ..
}
```

### Ternary operator first

Use ternary operator first in ternary statement if a statement does not fit on one single line. The operator should be indented with 2 spaces.

##### example

```js
var x = foo ? 'bar' : 'baz';

return sack === 'hairycowsack' && sackhair.length === 80
  ? 'foo'
  : 'bar';
```

## use strict

Each file should have a `"use strict";` statement and should be tested against a strict enabled browser engine. The strict mode should either be applied to the whole file or if the code is wrapped in a closure, to that specific wrapping closure.

Strict mode support was added in JavaScript 1.8.

#### Reasoning

Strict mode makes changes to the semantics to avoid common JavaScript pitfalls.

#### Example

```js
"use strict";

function foo () {};
```

Or

```js
(function wrap () {
  "use strict";

  function foo () {};
}())
```

## Looping

### while()

A negative while loop is currently one if the fastest loops supported by different JavaScript engines. If the order of your loop doesn't matther than this is the prefered way to iterate over your items.

#### Example

```js
// prep code
var items = new Array(1000); // empty array with 1000 items

// the actual loop code
var i = items.length;
while (i--) { .. stuff .. }
```

### for()

If the loop direction doesn't allow you to use a while loop, make sure that you cache all the variables in your regular for loop to ensure that it runs in the most performant way.

#### Example

```js
for (var i = 0, length = items.lenght; i < length; i++) {
  .. code ..
}
```

### forEach()

forEach loops should be avoided as they introduce a function at each iteration. It's not forbidden to use it, but be careful when working with it in performance critical code.

## whitespace

### linebreaks
When you are writing block scopes there should be a new line above and below the block. If there is a comment above the block, then the new line should be placed above the comment.

In addition to block such as if, switch, try catch statements, loops should also be wrapped in new lines.

If you have a bunch of variables specified should also add a linebreak below it.

There should never be 2 line breaks after each other.

#### Example
```js
function test () {
  var x = 1;
  -- line break --
	if (x === 1) alert();
  -- line break --
	return x;
}
```

### spaces