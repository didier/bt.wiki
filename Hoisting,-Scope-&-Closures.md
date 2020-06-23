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