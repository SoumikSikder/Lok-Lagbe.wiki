# What is JSDoc ?

JSDoc is an open-source documentation generator for JavaScript. It allows developers to write specially formatted comments in their JavaScript source code and automatically generates professional HTML documentation from those comments.

## Installation
Click [here](https://www.youtube.com/watch?v=cMKmMpzgxos)


## Common JSDoc Tags

* @param  : Describes a function parameter

* @returns: Describes return value

* @example: Adds example code

* @class  : Documents a class

* @throws : Documents thrown exceptions


## Writing Documentation Comments

JSDoc comments always begin with:  /**  comments  */

### Example: addition

```javascript
/**
 * Adds two numbers.
 * @param {number} a First number
 * @param {number} b First number
 * @returns {number} Sum of two numbers
 */
function add(a, b) {
    return a + b;
}
```


### Generate Documentation for single file: 

```javascript
jsdoc addition.js 
```

### Generate documentation for multiple files:

```javascript
jsdoc src/*.js
```

### Generate documentation into a custom folder:

```javascript
jsdoc src -d docs
```

The generated HTML files will be placed inside the docs/ directory.


## Advantages

* Easy to learn.
* Generates professional HTML documentation automatically.
* Supports classes, modules, namespaces, and functions.
* Improves maintainability of projects.
* Provides IntelliSense support in IDEs.
* Free and open source.
* Works well with JavaScript projects of any size


## Disadantages

* Designed mainly for JavaScript projects.
* Documentation quality depends on well-written comments.
* Requires developers to keep comments updated.



