# Variables and Scope in JavaScript

Covers: scopes, `let` / `var` / `const`, why we should not use `var`, and why global variables are bad.

---

## 1. Scope

Scope decides **where a variable can be used**. If you try to use a variable outside its scope, you get a `ReferenceError`.

JS has three kinds of scope:

### Global scope
Declared outside any function or block. Can be used anywhere in the file.

```js
const appName = "Shop";

function show() {
  console.log(appName);   // works
}
show();
```

### Function scope
Declared inside a function. Can only be used inside that function.

```js
function greet() {
  const msg = "Hello";
  console.log(msg);   // works
}
greet();
console.log(msg);     // ReferenceError: msg is not defined
```

### Block scope
A block is anything inside `{ }` such as `if`, `for`, `while`. `let` and `const` stay inside the block. `var` does not.

```js
if (true) {
  let a = 1;
  const b = 2;
  var c = 3;
}
console.log(a);   // ReferenceError
console.log(b);   // ReferenceError
console.log(c);   // 3  (var leaks out of the block)
```

### Scope chain
If JS can't find a variable in the current scope, it looks in the outer scope, then the next one, until global. It never looks inward.

```js
const x = "global";

function outer() {
  const y = "outer";

  function inner() {
    console.log(x);   // "global"
    console.log(y);   // "outer"
  }
  inner();
}
outer();
```

---

## 2. let, var, const

| | var | let | const |
|---|-----|-----|-------|
| Scope | function | block | block |
| Reassign | yes | yes | no |
| Redeclare in same scope | yes | no | no |
| Hoisted | yes, as `undefined` | yes, but can't use before its line (TDZ) | same as let |
| Must have value at declaration | no | no | yes |

### var
Old way. Function scoped.

```js
var count = 1;
var count = 2;   // allowed, no error
count = 3;       // allowed
```

### let
Use when the value will change.

```js
let score = 0;
score = 10;       // fine
let score = 5;    // SyntaxError, already declared
```

### const
Use when the value will not be reassigned. This is the default choice.

```js
const PI = 3.14;
PI = 3.15;        // TypeError: Assignment to constant variable

const name;       // SyntaxError, needs a value
```

### const does not freeze objects
`const` stops **reassignment**. It doesn't stop you from changing what's inside an object or array.

```js
const user = { name: "Pawan" };
user.name = "Kumar";     // allowed
user = {};               // TypeError

const nums = [1, 2];
nums.push(3);            // allowed
nums = [];               // TypeError
```

### Which one to use
1. Start with `const`.
2. If you need to reassign, change it to `let`.
3. Don't use `var`.

---

## 3. Hoisting and the TDZ

JS moves declarations to the top of their scope before running the code. This is called hoisting.

With `var`, the variable exists from the start but its value is `undefined` until the line runs.

```js
console.log(a);   // undefined (no error)
var a = 5;
```

With `let` and `const`, the variable is also hoisted but can't be touched before its line. That gap is called the **Temporal Dead Zone (TDZ)**.

```js
console.log(b);   // ReferenceError: Cannot access 'b' before initialization
let b = 5;
```

---

## 4. Why we must not use var

**1. It ignores block scope.** Variables leak out of `if` and `for`.

```js
for (var i = 0; i < 3; i++) {}
console.log(i);   // 3, still alive after the loop
```

**2. It can be redeclared with no warning.** You can overwrite a variable by accident.

```js
var total = 100;
// ... 200 lines later
var total = 0;    // no error, old value is gone
```

**3. Hoisting gives `undefined` instead of an error.** Bugs hide quietly.

```js
console.log(price);   // undefined, not an error
var price = 50;
```

**4. Classic loop bug with closures.**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// prints 3, 3, 3
```

With `let`, each loop gets its own `i`:

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// prints 0, 1, 2
```

`let` and `const` fix all of this, so there is no reason left to use `var`.

---

## 5. Why global variables are bad

A global variable is one declared at the top level, outside every function.

```js
let userCount = 0;

function addUser() {
  userCount++;
}
```

Problems:

**1. Anyone can change them.** Any function in any file can modify the value. When something goes wrong, you don't know who did it.

```js
let discount = 10;

function applyOffer() { discount = 50; }
function checkout() { console.log(discount); }  // 10 or 50? depends on what ran before
```

**2. Hard to debug.** The bug could be anywhere in the code.

**3. Name clashes.** Two files or libraries can use the same name and overwrite each other.

**4. Hard to test.** A function that depends on a global gives different results depending on what ran earlier. A function that only uses its parameters always gives the same result for the same input.

**5. Memory.** Globals stay alive for the whole run of the program. Local variables are cleaned up when the function ends.

**6. Hidden dependencies.** You can't tell what a function needs just by looking at its parameters.

### Better way: pass things in, return things out

```js
// bad
let total = 0;
function add(n) {
  total += n;
}

// good
function add(total, n) {
  return total + n;
}

let result = add(0, 5);
```

### When globals are okay
Constants that never change are fine at the top of a file.

```js
const MAX_RETRIES = 3;
const BASE_URL = "https://api.example.com";
```
