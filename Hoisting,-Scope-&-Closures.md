## Hoisiting
Hoisting is when functions and variables get 'moved' to the top of the executed document, even if they're defined after they're called. Hoisting consists of two phases; the execution phase and the creation phase. together, they form the runtime's _execution context_

### Creation Phase

In the creation phase the JavaScript engine (such as V8) runs through the script in search of functions. If it finds functions, it puts them at the top of the document so that when they're called, they're already known to the compiler. This is the essence of hoisting.


```js
myFunction()

function myFunction(){
  console.lo('Hello world!')
}
```
gets interpreted as:
```js
function myFunction(){
  console.lo('Hello world!')
}

myFunction() // called after definition
```

With variables, its a bit of a different story. In short, variables get _defined_ but not _assigned_. This means the following peace of code will only register the variable's name, not its meaning.
```js
const myObject = {
  firstName: 'Rick',
  lastName: 'Astley'
}
```

### Execution Phase

During the Execution Phase, the variables get assigned to their given values and the code is executed for the first time in full. When retrieving the value of `myObject`, the compiler will now know that value is 

```js
console.log(myObject) // returns { firstName: 'Rick', lastName: 'Astley' }
```

## Closures

As MDN says:
"A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time."

In laymans terms, a closure is the presence of a function and its parent elements. If you define a variable inside a function, and call a function inside that function, it too will have access to the upper variable. To give an example:

```js

function shoutName(){
  const name = 'John Cena'

  const shoutedName = name.toUpperCase()

  console.log(`AND HIS NAME IS ${shoutedName}`)

  function(){
    console.log(`We just shouted the name of ${name}. Now my ears hurt.`)

    // As you can see, this inner function has access to the `name` variable defined in its parent scope.
  }  
}
```

That brings us to scope. Scope in JavaScript has a couple of numerators, such as 'global scope', 'local scope', 'block scope' and 'function scope'. These can be a bit confusing, so let's break it down. 

```js
const variableZero = 0 // global scope, accessible everywhere

functionOne(){
  console.log(variableZero) // returns 0

  const variableOne = `I'm variable one` 

  // local/block scope – only available to this function and its children
  // function scope — available within this function

  functionTwo(){
    console.log(variableOne) // returns "I'm variable one"
    const variableTwo = `I'm variable two` // also local/block scope – only available to this function and its children, not to its parent scope
  }
}
```

## Resources
- Mozilla Developer Network (MDN), Closures. (2020, May 30). Checked on June 18, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures/