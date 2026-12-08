# Functions in JavaScript

Covers: ways of declaring a function, named vs anonymous functions, arrow vs regular functions, hoisting, functions with no return, default parameters, variable number of arguments, passing functions to other functions, and closures.

---

## 1. Different ways of declaring a function

### Function declaration
Starts with the `function` keyword and has a name.

```js
function add(a, b) {
  return a + b;
}

add(2, 3);   // 5
```

### Function expression
A function stored in a variable.

```js
const add = function (a, b) {
  return a + b;
};

add(2, 3);   // 5
```

### Arrow function
Shorter syntax, added in ES6.

```js
const add = (a, b) => {
  return a + b;
};

// one line, return is automatic (implicit return)
const add = (a, b) => a + b;

// one parameter, brackets are optional
const double = n => n * 2;

// no parameters, brackets are needed
const hello = () => "hello";

// returning an object, wrap it in ( )
const makeUser = name => ({ name: name });
```

### Function inside an object (method)

```js
const user = {
  name: "Pawan",
  greet() {
    return "Hi " + this.name;
  }
};

user.greet();   // "Hi Pawan"
```

### IIFE (Immediately Invoked Function Expression)
Runs right where it is written. Mostly seen in older code.

```js
(function () {
  console.log("runs immediately");
})();
```

### Quick comparison

| Type | Hoisted | Has own name | Example |
|---|---|---|---|
| Declaration | yes, fully | yes | `function add() {}` |
| Expression | no | optional | `const add = function() {}` |
| Arrow | no | no (takes the variable's name) | `const add = () => {}` |

---

## 2. Named vs anonymous functions

### Named function
Has a name after the `function` keyword.

```js
function sayHi() {
  console.log("hi");
}

const greet = function sayHello() {   // named function expression
  console.log("hello");
};
```

### Anonymous function
Has no name of its own.

```js
const greet = function () {
  console.log("hello");
};

setTimeout(function () {
  console.log("done");
}, 1000);

[1, 2, 3].map(n => n * 2);   // arrow functions are anonymous too
```

### Why the name matters
Named functions show up in the **stack trace** when an error happens. That makes debugging easier.

```js
const run = function () {
  throw new Error("oops");
};
// stack trace says: at run (file.js:2)   <- JS guesses the name from the variable
```

When you pass an anonymous function directly as an argument, the stack trace says `<anonymous>`, which tells you much less.

### Which one to use
- Name your functions when they are used in more than one place or are long.
- Anonymous is fine for short callbacks like `.map(n => n * 2)`.

---

## 3. Arrow functions vs regular functions

### 1. Syntax
Arrow functions are shorter.

```js
function square(n) { return n * n; }
const square = n => n * n;
```

### 2. `this`
A regular function gets its own `this`, which depends on **how it is called**. An arrow function has no `this` of its own. It uses the `this` from the place where it was written.

```js
const user = {
  name: "Pawan",

  regular: function () {
    console.log(this.name);   // "Pawan"
  },

  arrow: () => {
    console.log(this.name);   // undefined (this is not the user object)
  }
};

user.regular();
user.arrow();
```

Arrow functions are good inside methods, where you want to keep the outer `this`:

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(() => {
      this.seconds++;        // works, this is still the timer object
    }, 1000);
  }
};
```

With a regular function inside `setInterval`, `this` would not be the timer.

### 3. `arguments` object
Regular functions have `arguments`. Arrow functions do not (use rest parameters instead, see section 7).

```js
function show() {
  console.log(arguments);   // [1, 2, 3]
}
show(1, 2, 3);

const show2 = () => {
  console.log(arguments);   // ReferenceError (or outer arguments)
};
```

### 4. Hoisting
Declarations are hoisted. Arrow functions assigned to a variable are not.

```js
hello();                      // works
function hello() {}

hi();                         // ReferenceError
const hi = () => {};
```

### 5. Cannot be used as constructors

```js
function Person(name) { this.name = name; }
new Person("Pawan");          // works

const Person2 = name => { this.name = name; };
new Person2("Pawan");         // TypeError: Person2 is not a constructor
```
---

## 4. Function hoisting

JS reads the whole file first and moves some declarations to the top of their scope. This is called hoisting.

### Function declarations are hoisted completely
You can call them before the line where they are written.

```js
greet("Pawan");   // works

function greet(name) {
  console.log("Hi " + name);
}
```

### Function expressions are not
Only the variable is hoisted, not the function inside it.

```js
greet("Pawan");   // TypeError: greet is not a function

var greet = function (name) {
  console.log("Hi " + name);
};
```

With `var`, `greet` exists but is `undefined` at that point. So the error says "not a function".

With `let` or `const`, you get a `ReferenceError` because of the temporal dead zone.

```js
greet("Pawan");   // ReferenceError: Cannot access 'greet' before initialization

const greet = function (name) {};
```

### Arrow functions behave like function expressions

```js
sum(1, 2);   // ReferenceError

const sum = (a, b) => a + b;
```

### Practical advice
Define your functions before you call them. It reads top to bottom and you avoid hoisting surprises.

---

## 5. What happens when a function has no return statement

It returns `undefined`.

```js
function sayHi() {
  console.log("hi");
}

const result = sayHi();   // prints "hi"
console.log(result);      // undefined
```

### Common mistakes

**Forgetting return**

```js
function add(a, b) {
  a + b;          // calculated and thrown away
}

console.log(add(2, 3));   // undefined, not 5
```

**Return on its own line, with the value on the next line**
JS adds a semicolon after `return` automatically.

```js
function getUser() {
  return
  {
    name: "Pawan"
  };
}

console.log(getUser());   // undefined
```

Fix: start the value on the same line as `return`.

```js
function getUser() {
  return {
    name: "Pawan"
  };
}
```

**Arrow function with curly braces needs return**

```js
const double = n => { n * 2 };     // returns undefined
const double = n => n * 2;         // returns the value
const double = n => { return n * 2; };   // also works
```

### Early return with no value
`return;` on its own stops the function and gives back `undefined`.

```js
function printAge(age) {
  if (age === undefined) {
    return;               // stop here
  }
  console.log(age);
}
```
---

## 6. Default parameters

Give a parameter a value to use when the caller doesn't pass one (or passes `undefined`).

```js
function greet(name = "Guest") {
  return "Hello " + name;
}

greet("Pawan");   // "Hello Pawan"
greet();          // "Hello Guest"
```

### Only `undefined` triggers the default

```js
greet(undefined);   // "Hello Guest"
greet(null);        // "Hello null"
greet("");          // "Hello "
greet(0);           // "Hello 0"
```

### Put the parameters with defaults last
So callers can skip them.

```js
function createOrder(item, quantity = 1) {}
createOrder("pen");
```

---

## 7. Variable number of arguments

### Rest parameters (`...`)
Collects the extra arguments into a real array. This is the modern way.

```js
function sum(...numbers) {
  let total = 0;
  for (const n of numbers) {
    total += n;
  }
  return total;
}

sum(1, 2, 3);        // 6
sum(1, 2, 3, 4, 5);  // 15
sum();               // 0
```

Rest must be the **last** parameter:

```js
function log(level, ...messages) {
  console.log(level, messages);
}

log("error", "disk full", "retry later");
// error [ 'disk full', 'retry later' ]
```

### The `arguments` object
Old way. Only in regular functions. It looks like an array but is not one.

```js
function sum() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }
  return total;
}

sum(1, 2, 3);   // 6
```

`arguments.map(...)` gives an error because it has no array methods. Use rest parameters instead.

### Passing an array as separate arguments (spread)

```js
const nums = [4, 5, 6];
sum(...nums);   // same as sum(4, 5, 6)

Math.max(...nums);   // 6
```

### Extra arguments are ignored, missing ones are `undefined`

```js
function add(a, b) {
  return a + b;
}

add(1, 2, 3);   // 3, the 3 is ignored
add(1);         // NaN, b is undefined
```

---

## 8. Passing functions to other functions (callbacks)

In JS, functions are values. You can store them in variables, pass them as arguments, and return them from other functions.

A function you pass to another function is called a **callback**. The other function decides when to call it.

```js
function runTwice(fn) {
  fn();
  fn();
}

function sayHi() {
  console.log("hi");
}

runTwice(sayHi);
// hi
// hi
```

Pass `sayHi`, not `sayHi()`. The brackets would call it right now and pass its result.

```js
runTwice(sayHi);     // passes the function
runTwice(sayHi());   // calls sayHi, then passes undefined, error
```

### Callback with arguments

```js
function calculate(a, b, operation) {
  return operation(a, b);
}

calculate(4, 2, (x, y) => x + y);   // 6
calculate(4, 2, (x, y) => x * y);   // 8
calculate(4, 2, (x, y) => x - y);   // 2
```

### Calling it on demand

```js
function doWhenReady(isReady, onReady, onWait) {
  if (isReady) {
    onReady();
  } else {
    onWait();
  }
}

doWhenReady(
  true,
  () => console.log("go"),
  () => console.log("wait")
);
```

### Returning a function from a function

```js
function multiplier(factor) {
  return function (n) {
    return n * factor;
  };
}

const double = multiplier(2);
const triple = multiplier(3);

double(5);   // 10
triple(5);   // 15
```

This is also an example of a closure, which comes next.

---

## 9. Closures

A closure is a function that **remembers the variables from the place where it was created**, even after that outer function has finished.

```js
function outer() {
  const message = "hello";

  function inner() {
    console.log(message);
  }

  return inner;
}

const fn = outer();   // outer is done running
fn();                 // "hello", inner still remembers message
```

`message` should have disappeared when `outer` finished. It didn't, because `inner` still uses it.

### Example 1: counter with private data

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter1 = createCounter();
counter1();   // 1
counter1();   // 2
counter1();   // 3

const counter2 = createCounter();
counter2();   // 1 (separate count)
```

Nobody outside can change `count` directly. They can only call the function. That is the main use of closures: keeping data private.

### Example 2: function factory

```js
function makeGreeter(greeting) {
  return function (name) {
    return greeting + ", " + name;
  };
}

const sayHello = makeGreeter("Hello");
const sayNamaste = makeGreeter("Namaste");

sayHello("Pawan");     // "Hello, Pawan"
sayNamaste("Pawan");   // "Namaste, Pawan"
```

### Example 3: closure in a loop

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 3, 3, 3  (all share one i)

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 0, 1, 2  (each loop has its own i)
```

### Where closures are used
- Private variables and counters
- Callbacks and event handlers that need to remember something
- Function factories like `multiplier(2)`
- Caching results (memoization)


---

## Quick summary

- Three main ways to write a function: declaration, expression, arrow.
- Only function declarations are fully hoisted. Expressions and arrows are not.
- A function with no `return` gives back `undefined`. A `return` followed by a newline also gives `undefined`.
- Arrow functions have no own `this`, no `arguments`, and can't be constructors.
- Default parameters only kick in for `undefined`.
- Use rest parameters (`...args`) for a variable number of arguments.
- Functions are values. You can pass them in and return them. Pass `fn`, not `fn()`.
- A closure is a function that remembers the variables around where it was created.
