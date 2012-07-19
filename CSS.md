## Table of contents

- [Common](#common)
- [Cascading Style Sheets](#Cascading Style Sheets)
- [Stylus](#Stylus)

## Common

The following rule apply to CSS and Stylus.

### Use a .sprite class that contains the background-image

If sprites are used in the CSS, the image should be placed under one single CSS
selector. This eases maintaince and makes it possible to Base64 encode/inline
the images the CSS to reduce HTTP requests.

### Use the `<s>` tag for sprite

If sprites are used on empty elements, a `<s>` HTML element should be used.
Having one universal element makes the code easier to maintain. And as the HTML
element already starts with an `s` characture, its easier to identify.

### Clean up your floats

When you are using floats to position an element make sure that you restore the
the size of the parent's box by applying `overflow:hidden` to it.

### Use background-image for CSS3 gradients

If you are using CSS3 gradients in your CSS it's important to always have a
fallback color for browser that do not support this technique. Normally you
would do:

```css
background: red; background: -webkit-radial-gradient(..);
```

But this will override the actual background propery with an empty background
rule and remove the fallback color for browser that do not support gradients. To
bypass this behavior should apply the CSS gradient as `background-image` instead
so the background color will not be changed if the browser doesn't support the
gradient.

### Lint your CSS with CSSlint

CSS lint allows you to check the most common issues that people introduce when
writing CSS rules. When writing new CSS make sure that is passes CSSLint.

### Minify all your CSS for production

Allways run your CSS through a CSS minifier, your users don't really care on how
much white space you used

### CSS declarations should be ordered alphabetically

The CSS declarations should be ordered alphabetically so it's easier to spot
duplicate properties in one single CSS rule. If you where to use CSS hacks
in your declaration then these should be placed at the end or bottom of the
declaration.

### CSS hacks should be commented

When using CSS hacks such as the star or underscore hacks for Internet Explorer
you should be describing the exact usecase on why you are using that hack, what
it fixes, how you reproduce it and how it fixes the "bug".

## CSS

Please note that all new files should be written in [Stylus](#stylus) instead.
These guidelines are only for files that cannot be converted in to stylus files
or are legacy files.

### The last semi-colons IS FORBIDDEN!@!!@

- no last semicolon
- indents based on css structure
- props on one line

## Stylus

Stylus is an expressive CSS language, it's compiler is written in Node.js. And
we are using Stylus in conjuction with the
[square](https://github.com/observing/square) build system.

tl;dr

### prefix variables with an $

When using variables within stylus prefix them with a $ so it's easier to spot
in your code.

### variables should be lowercased

All the variable names should be lowercased. Because CSS is lower cased as
well.

### use transparent mixins when possible

When you are creating or using mixins, use the tranparent API of them. If you
don't know what transparent mixins are, you should either read the documentation
or change jobs.

### mixins should be saved in a seperate file

Mixins should be saved in a different file and imported using the `@import`
statement. This makes it easier to re-use different mixins through out the
project.

- properties are suffixed with a :
- Braces are removed.
- Code is indented per css namespace
- use mixins for vendor props
