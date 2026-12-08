# Truthy, Falsy and Comparisons in JavaScript

Covers: truthy and falsy values, `==` vs `===`, `null` vs `undefined`, and why `value === undefined` is better than `!value`.

---

## 1. Truthy and Falsy

Truthy and Falsy values determine how non-boolean values evaluate in a boolean context (such as an if statement, ternary operator, or logical expression) through automatic type coercion

```js
if ("hello") {
  console.log("runs");   // "hello" is truthy
}

if (0) {
  console.log("never runs");   // 0 is falsy
}
```

### Falsy values
There are only 8. Learn these and you know everything else is truthy.

```js
false
0
-0
0n          // BigInt zero
""          // empty string
null
undefined
NaN
```

### Truthy values
Everything that is not in the list above. These ones surprise people:

```js
"0"          // truthy (it's a non-empty string)
"false"      // truthy
" "          // truthy (a space is not empty)
[]           // truthy (empty array)
{}           // truthy (empty object)
function(){} // truthy
-1           // truthy
```

### Checking the truthiness of a value

```js
Boolean(0);      // false
Boolean("hi");   // true
!!"hi";          // true  (double ! is a shortcut for Boolean())
!!0;             // false
```

### Where truthy/falsy is useful

```js
const name = "";
const display = name || "Guest";
console.log(display);   // "Guest"
```

```js
const user = { name: "Pawan" };
user && console.log(user.name);   // runs only if user is truthy
```

### Where it causes bugs

An empty array is truthy, so this check does not work:

```js
const items = [];

if (items) {
  console.log("has items");   // runs, even though the array is empty
}

// correct way
if (items.length > 0) {
  console.log("has items");
}
```

`0` is falsy, but sometimes `0` is a real value:

```js
const quantity = 0;

if (!quantity) {
  console.log("no quantity");   // runs, but 0 may be a valid input
}
```

---

## 2. == vs ===

| | `==` (loose) | `===` (strict) |
|---|---|---|
| Name | loose equality | strict equality |
| Converts types first | yes | no |
| Compares | value after conversion | value and type |

### ===
Checks value and type. If the types are different, the answer is `false`.

```js
5 === 5       // true
5 === "5"     // false (number vs string)
true === 1    // false
null === undefined   // false
```

### ==
Converts the types first, then compares. The conversion rules are messy.

```js
5 == "5"          // true
true == 1         // true
false == 0        // true
"" == 0           // true
"0" == false      // true
null == undefined // true
[] == false       // true
```

### Always use ===
Use `===` and `!==` every time. Then the code does what it looks like it does.

```js
// avoid
if (age == "18") {}

// use
if (age === 18) {}
```

### NaN is never equal to itself

```js
NaN === NaN    // false
NaN == NaN     // false

Number.isNaN(NaN);   // true, use this
```

### Objects and arrays compare by reference

```js
{} === {}          // false
[1, 2] === [1, 2]  // false

const a = { n: 1 };
const b = a;
a === b            // true (same reference)
```

---

## 3. null vs undefined

Both mean "no value", but they come from different places.

| | `undefined` | `null` |
|---|---|---|
| Who sets it | JS | You |
| Meaning | value was never assigned | empty on purpose |
| typeof | `"undefined"` | `"object"` (old bug) |
| Falsy | yes | yes |

### When you get undefined

```js
let x;
console.log(x);                 // variable declared, no value

const user = { name: "Pawan" };
console.log(user.age);          // property doesn't exist

function greet(name) {
  console.log(name);
}
greet();                        // argument not passed -> undefined

function noReturn() {}
console.log(noReturn());        // function with no return -> undefined

const arr = [1, 2];
console.log(arr[5]);            // index out of range
```

### When you use null

```js
let selectedUser = null;   // nothing selected yet

selectedUser = { name: "Pawan" };

selectedUser = null;       // cleared again
```

### Comparing them

```js
null == undefined    // true
null === undefined   // false

typeof null          // "object"
typeof undefined     // "undefined"
```

### Rule of thumb
- Let JS give you `undefined`. Don't assign it yourself.
- Use `null` when you want to say "there is no value here, on purpose".

---

## 4. Why `value === undefined` is better than `!value`

`!value` is `true` for **all 8 falsy values**, not just `undefined`. So it can't tell "missing" apart from "present but falsy".

### The problem

```js
function printAge(age) {
  if (!age) {
    console.log("age is missing");
    return;
  }
  console.log("age is", age);
}

printAge(25);   // age is 25
printAge();     // age is missing
printAge(0);    // age is missing  <- wrong, 0 is a real age
```

### The fix

```js
function printAge(age) {
  if (age === undefined) {
    console.log("age is missing");
    return;
  }
  console.log("age is", age);
}

printAge(25);   // age is 25
printAge();     // age is missing
printAge(0);    // age is 0
```
### When !value is fine
When you really want to treat every falsy value the same way, and you know all of them mean "nothing useful here".

```js
const name = "";
if (!name) {
  console.log("please enter a name");
}
```

## Quick summary

- Falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy, including `[]`, `{}` and `"0"`.
- Use `===` and `!==` always. `==` converts types and gives results that are hard to predict.
- `undefined` means JS found no value. `null` means you set it empty on purpose.
- `!value` also catches `0`, `""`, `false` and `NaN`. Use `value === undefined` when you only want to check for a missing value.
