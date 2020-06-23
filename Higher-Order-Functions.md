## Looping

A loop is a piece of code that gets executed multiple times based on a condition. JavaScript has several kinds of loops. These include `for` loops, `while` loops, `do..while`, `forEach`, and you can create a loop yourself by using recursion.

### For Loop

This for loop creates a variable called `i`, loops over it as long as its value is lower than or equal to 10, and increments it by one on each iteration.

```js
for (let i = 0; i <= 10; i++) {
  console.log(`Current iteration: ${i}`);
}
```

### `forEach` Loop

A `.forEach` loop is a type of loop you can call on an array. Examine the following piece of code:

```js
const animals = ['cat', 'dog', 'fish', 'rabbit'];
```

We _could_ use a for loop to log every animal to the console:

```js
for (let i = 0; i < animals.length; i++) {
  console.log(`Check out my ${animals[i]}`); // check out my cat/dog/fish/rabbit
}
```

However, there is a quicker and—in my opinion—better way to loop over an array. That's where the `forEach` loop comes in. Here, we take an array, and for every element in that array we execute some code. We can name the element of the array by passing it as an argument to the function. The advantage here is you can't make mistakes by writing `<` instead of `<=` in your loop or vice versa.

```js
const animals = ['cat', 'dog', 'fish', 'rabbit'];

animals.forEach((animal) => {
  console.log(`Check out my ${animals[i]}`); // check out my cat/dog/fish/rabbit
});
```

### While Loop

A while loop is a loop that's executed _while_ a specific condition returns true.

```js
while (schoolAssignment !== 'good enough') {
  console.log('Work harder!');
}
```

### Do..While Loop

A do while loop is essentially a while loop with one major difference. Whatever code is inside the block is executed once before the condition is checked.

```js
do {
  console.log('Great job!');
} while (schoolAssignment !== 'good enough');
```

## Higher-Order Functions

A Higher-Order function is a function that either receives a function as an argument, or returns a function as its output.
Returning a function from a function is what's called a callback. Higher order functions, or HOF for short, are something that's quite frequently used in the JS language.

When talking about arrays, there are a couple of native HOFs built into the prototype. These include `map`, `filter`, `reduce`, `filter`, `some`, `sort` and `forEach`.

## Example

```js
const power = (number) => number ** number; // this returns a power of the given number

[1, 2, 3, 4].map(power); // returns a new array with powers: [1, 4, 27, 256]
```

## Resources

- Mozilla Developer Network (MDN), First-Class Function. (2020, Jan 3). Checked on June 17, 2020, from
  https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function#Example_Return_a_function
- Richards, A., The Difference Between For Loops and While Loops in JavaScript. (2019, Nov 5). Checked on June 22, 2020, from https://levelup.gitconnected.com/the-difference-between-for-loops-and-while-loops-in-javascript-6029f45faeba
