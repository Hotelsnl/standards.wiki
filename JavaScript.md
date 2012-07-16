# Table of contents

- [Documenting]()
- [Variable definitions]()
 - [variable]()
 - [constants]()
- [Comma first]
 - [variables, objects, arrays, functions]()
 - [operators]()
 - [ternary]()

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

## Comma-first

## Variables, Array and Objects

When specifing variables, arrays and objects comma first should be use for indenting.

The first item of an Array and Object should be started with 4 spaces so the items.

## Operator first

Use operator first when writing a long if-statement that does not fit on one single line.

## Ternary operator first

Use ternary operator first in ternary statement if a statement does not fit on one single line. The operator should be indented with 2 spaces.

##### example

```js
var x = foo ? 'bar' : 'baz';

return sack === 'hairycowsack' && sackhair.length === 80
  ? 'foo'
  : 'bar';
```
