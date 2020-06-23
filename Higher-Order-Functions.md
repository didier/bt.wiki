A Higher-Order function is a function that either receives a function as an argument, or returns a function as its output.
Returning a function from a function is what's called a callback. Higher order functions, or HOF for short, are something that's quite frequently used in the JS language.

When talking about arrays, there are a couple of native HOFs built into the prototype. These include `map`, `filter`, `reduce`, `filter`, `some`, `sort` and `forEach`.


## Example
```js
const power = number => number**number // this returns a power of the given number

[1, 2, 3, 4].map(power) // returns a new array with powers: [1, 4, 27, 256]
```