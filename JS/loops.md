# Loops in JavaScript

Covers: `for` with numbers, `for..in`, `for..of`, `forEach` and `while`.

---

## 1. for loop (with numbers)

The classic loop. Use it when you know how many times to repeat, or when you need the index.

```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
// 0 1 2 3 4
```

It has three parts inside the brackets:

```js
for (initialization; condition; update) {
  // body
}
```

1. **Initialization** runs once at the start: `let i = 0`
2. **Condition** is checked before every round. If it is `false`, the loop stops: `i < 5`
3. **Update** runs after every round: `i++`

### Looping over an array with an index

```js
const fruits = ["apple", "banana", "mango"];

for (let i = 0; i < fruits.length; i++) {
  console.log(i, fruits[i]);
}
// 0 apple
// 1 banana
// 2 mango
```

### Counting backwards

```js
for (let i = 5; i > 0; i--) {
  console.log(i);
}
// 5 4 3 2 1
```

### Skipping numbers

```js
for (let i = 0; i <= 10; i += 2) {
  console.log(i);
}
// 0 2 4 6 8 10
```

### Use `let`, not `var`
With `var`, the counter is still alive after the loop and gets shared by closures.

### Common mistakes

```js
// off by one: <= goes one step too far
for (let i = 0; i <= fruits.length; i++) {
  console.log(fruits[i]);   // last round prints undefined
}

// infinite loop: condition is always true
for (let i = 0; i < 5; i--) {}
```

---

## 2. for..in

Loops over the **keys** (property names) of an object.

```js
const user = { name: "Pawan", age: 25, city: "Raipur" };

for (const key in user) {
  console.log(key, user[key]);
}
// name Pawan
// age 25
// city Raipur
```

### With arrays, don't use it
It gives indexes as **strings**, and it can also pick up extra properties added to the array.

```js
const colors = ["red", "green", "blue"];

for (const i in colors) {
  console.log(i, typeof i);
}
// 0 string
// 1 string
// 2 string
```

### It also goes through inherited properties

```js
const parent = { a: 1 };
const child = Object.create(parent);
child.b = 2;

for (const key in child) {
  console.log(key);
}
// b
// a   <- inherited from parent
```

To only get the object's own properties:

```js
for (const key in child) {
  if (Object.hasOwn(child, key)) {
    console.log(key);
  }
}
```

### Better option for objects
`Object.keys`, `Object.values` or `Object.entries` with `for..of`:

```js
for (const [key, value] of Object.entries(user)) {
  console.log(key, value);
}
```

**Use for..in for:** plain objects, when you need the keys.
**Don't use for..in for:** arrays.

---

## 3. for..of

Loops over the **values** of anything iterable: arrays, strings, Maps, Sets.

```js
const fruits = ["apple", "banana", "mango"];

for (const fruit of fruits) {
  console.log(fruit);
}
// apple
// banana
// mango
```

### Strings

```js
for (const char of "hello") {
  console.log(char);
}
// h e l l o
```

### Getting the index too

```js
for (const [index, fruit] of fruits.entries()) {
  console.log(index, fruit);
}
// 0 apple
// 1 banana
// 2 mango
```

### Maps and Sets

```js
const set = new Set([1, 2, 3]);
for (const n of set) {
  console.log(n);
}

const map = new Map([["a", 1], ["b", 2]]);
for (const [key, value] of map) {
  console.log(key, value);
}
```

### Plain objects don't work

```js
const user = { name: "Pawan" };

for (const x of user) {}   // TypeError: user is not iterable
```

Use `Object.entries(user)` 

### `break` and `continue` work

```js
for (const n of [1, 2, 3, 4, 5]) {
  if (n === 2) continue;   // skip this round
  if (n === 4) break;      // stop the loop
  console.log(n);
}
// 1 3
```

### Easy way to remember
- `for..in` gives **keys** (in = index/key).
- `for..of` gives **values**.

```js
const arr = ["a", "b"];

for (const x in arr) console.log(x);   // "0", "1"
for (const x of arr) console.log(x);   // "a", "b"
```

---

## 4. forEach

An array method. It runs a function once for every element.

```js
const fruits = ["apple", "banana", "mango"];

fruits.forEach(function (fruit) {
  console.log(fruit);
});

// with arrow function
fruits.forEach(fruit => console.log(fruit));
```

The callback gets three arguments: the element, the index, and the whole array.

```js
fruits.forEach((fruit, index, array) => {
  console.log(index, fruit, array.length);
});
```

### Things to know

**It returns `undefined`.** You can't chain it or save the result.

```js
const result = [1, 2, 3].forEach(n => n * 2);
console.log(result);   // undefined
```

**You can't use `break` or `continue`.** The only way to stop early is to throw an error, which is not a good idea. Use a `for` or `for..of` loop when you need to stop early.

```js
[1, 2, 3].forEach(n => {
  if (n === 2) return;   // only skips this callback, doesn't stop the loop
  console.log(n);
});
// 1 3
```

**It doesn't wait for `async` code.**

```js
[1, 2, 3].forEach(async n => {
  await somethingAsync(n);   // forEach doesn't wait for these
});
```

Use `for..of` with `await` when order or waiting matters.

**It only works on arrays** (also Maps, Sets, NodeLists). Not on plain objects.

**Use forEach when:** you want to do something for each item (print, save, update something outside), and you don't need a new array back.

---

## 5. while loop

Repeats **as long as** the condition is true. Use it when you don't know in advance how many times to repeat.

```js
let count = 0;

while (count < 3) {
  console.log(count);
  count++;
}
// 0 1 2
```

The condition is checked **before** each round. If it starts as `false`, the body never runs.

```js
let n = 10;
while (n < 5) {
  console.log("never runs");
}
```

### Don't forget to change the condition
Otherwise it runs forever.

```js
let i = 0;
while (i < 3) {
  console.log(i);
  // forgot i++  -> infinite loop
}
```

### Example: stop when a condition is met

```js
let balance = 100;
let months = 0;

while (balance > 0) {
  balance -= 30;
  months++;
}
console.log(months);   // 4
```

### do..while
Same as while, but the body runs **at least once** because the condition is checked after.

```js
let x = 10;

do {
  console.log(x);   // runs once even though x < 5 is false
  x++;
} while (x < 5);
```

### break and continue

```js
let i = 0;

while (true) {
  i++;
  if (i === 2) continue;   // skip the rest of this round
  if (i > 4) break;        // exit the loop
  console.log(i);
}
// 1 3 4
```

---

## 6. Which loop to use

| Situation | Use |
|---|---|
| Need the index, or a set number of repeats | `for` |
| Go through values of an array or string | `for..of` |
| Go through keys of an object | `for..in` (or `Object.entries` + `for..of`) |
| Do something for every array item, no early stop | `forEach` |
| Repeat until a condition is met, unknown count | `while` |
| Run at least once, then check | `do..while` |
| Need a new array from the old one | `map` / `filter` (covered in the array methods file) |

### Comparison on the same array

```js
const nums = [10, 20, 30];

for (let i = 0; i < nums.length; i++) console.log(nums[i]);
for (const n of nums) console.log(n);
nums.forEach(n => console.log(n));
```

All three print the same thing. Pick based on what you need: the index, an early exit, or the shortest code.

### break, continue and return

| Keyword | `for` / `for..of` / `while` | `forEach` |
|---|---|---|
| `break` | stops the loop | not allowed |
| `continue` | skips to next round | not allowed |
| `return` | exits the whole function | only exits the current callback |

---

## Quick summary

- `for` is for counting and when you need the index.
- `for..in` gives keys. Use it for objects, not arrays.
- `for..of` gives values. Works on arrays, strings, Maps and Sets, but not plain objects.
- `forEach` runs a function per element. It returns nothing and can't be stopped with `break`.
- `while` repeats until its condition becomes false. Make sure something inside changes the condition.
- Use `let` or `const` for loop variables, never `var`.
