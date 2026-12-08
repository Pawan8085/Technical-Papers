# Array Methods in JavaScript

Covers: `pop`, `push`, `concat`, `slice`, `splice`, `join`, `flat`, `find`, `indexOf`, `includes`, `findIndex`, `forEach`, `filter`, `map`, `reduce`, `sort`, method chaining, and when to use forEach vs map, filter and reduce.

Every method below is marked **Mutable** (changes the original array) or **Immutable** (leaves the original alone and gives back something new).

---

## Quick reference

| Method | Returns | Mutable? |
|---|---|---|
| `push` | new length | **Mutable** |
| `pop` | removed element | **Mutable** |
| `concat` | new array | Immutable |
| `slice` | new array | Immutable |
| `splice` | array of removed items | **Mutable** |
| `join` | string | Immutable |
| `flat` | new array | Immutable |
| `find` | first matching element or `undefined` | Immutable |
| `indexOf` | index or `-1` | Immutable |
| `includes` | `true` / `false` | Immutable |
| `findIndex` | index or `-1` | Immutable |
| `forEach` | `undefined` | Immutable (unless you mutate inside the callback) |
| `filter` | new array | Immutable |
| `map` | new array | Immutable |
| `reduce` | a single value | Immutable |
| `sort` | the same array, sorted | **Mutable** |

---

## 1. Basics

### push
Adds one or more items to the **end**. Returns the new length.

**Mutable**

```js
const fruits = ["apple", "banana"];

const newLength = fruits.push("mango");

console.log(fruits);      // ["apple", "banana", "mango"]
console.log(newLength);   // 3

fruits.push("kiwi", "grape");   // add many at once
```

### pop
Removes the **last** item. Returns the removed item (or `undefined` if the array is empty).

**Mutable**

```js
const fruits = ["apple", "banana", "mango"];

const last = fruits.pop();

console.log(last);     // "mango"
console.log(fruits);   // ["apple", "banana"]

[].pop();              // undefined
```

### concat
Joins arrays (or values) and returns a **new** array.

**Immutable**

```js
const a = [1, 2];
const b = [3, 4];

const all = a.concat(b);
console.log(all);   // [1, 2, 3, 4]
console.log(a);     // [1, 2] (unchanged)

a.concat(b, [5, 6]);   // [1, 2, 3, 4, 5, 6]
a.concat(99);          // [1, 2, 99]
```

The spread operator does the same thing and is more common now:

```js
const all = [...a, ...b];
```

### slice
Takes a piece of an array and returns it as a **new** array. `slice(start, end)`. The `end` index is **not** included.

**Immutable**

```js
const nums = [10, 20, 30, 40, 50];

nums.slice(1, 3);    // [20, 30]  (index 1 and 2)
nums.slice(2);       // [30, 40, 50]  (from index 2 to the end)
nums.slice(-2);      // [40, 50]  (last 2)
nums.slice();        // [10, 20, 30, 40, 50]  (a copy)

console.log(nums);   // unchanged
```

### splice
Removes, replaces or inserts items **in place**. `splice(start, deleteCount, ...itemsToAdd)`. Returns an array of the removed items.

**Mutable**

```js
const nums = [1, 2, 3, 4, 5];

// remove
const removed = nums.splice(1, 2);   // from index 1, remove 2 items
console.log(removed);   // [2, 3]
console.log(nums);      // [1, 4, 5]
```

```js
// insert (delete 0 items)
const letters = ["a", "d"];
letters.splice(1, 0, "b", "c");
console.log(letters);   // ["a", "b", "c", "d"]
```

```js
// replace
const colors = ["red", "green", "blue"];
colors.splice(1, 1, "yellow");
console.log(colors);    // ["red", "yellow", "blue"]
```

### slice vs splice
Easy mix-up. Names are almost the same, behavior is not.

| | `slice` | `splice` |
|---|---|---|
| Changes original | no | yes |
| Returns | the selected part | the removed part |
| Second argument | end index (not included) | number of items to delete |

### join
Turns an array into a **string**, with a separator between items. Default separator is a comma.

**Immutable**

```js
const words = ["Hello", "World"];

words.join();        // "Hello,World"
words.join(" ");     // "Hello World"
words.join("-");     // "Hello-World"
words.join("");      // "HelloWorld"
```

`null` and `undefined` become empty strings:

```js
[1, null, 3].join("-");   // "1--3"
```

Opposite of `split` on strings:

```js
"a-b-c".split("-");        // ["a", "b", "c"]
["a", "b", "c"].join("-"); // "a-b-c"
```

### flat
Flattens nested arrays into a **new** array. Default depth is 1.

**Immutable**

```js
const nested = [1, [2, 3], [4, [5, 6]]];

nested.flat();           // [1, 2, 3, 4, [5, 6]]  (one level)
nested.flat(2);          // [1, 2, 3, 4, 5, 6]
nested.flat(Infinity);   // flattens all levels
```

It also removes empty slots:

```js
[1, , 3].flat();   // [1, 3]
```

---

## 2. Finding

### find
Returns the **first element** that passes the test. Returns `undefined` if nothing matches.

**Immutable**

```js
const users = [
  { id: 1, name: "Pawan" },
  { id: 2, name: "Amit" },
  { id: 3, name: "Amit" }
];

users.find(u => u.id === 2);        // { id: 2, name: "Amit" }
users.find(u => u.name === "Amit"); // { id: 2, ... } (first match only)
users.find(u => u.id === 99);       // undefined
```

Always check for `undefined` before using the result:

```js
const user = users.find(u => u.id === 99);
if (user === undefined) {
  console.log("not found");
}
```

### indexOf
Returns the **index** of the first match, or `-1` if not found. Uses `===`.

**Immutable**

```js
const fruits = ["apple", "banana", "mango", "banana"];

fruits.indexOf("banana");      // 1
fruits.indexOf("banana", 2);   // 3  (start searching from index 2)
fruits.indexOf("kiwi");        // -1
```

Works for simple values only. It can't find objects by their content and can't find `NaN`.

```js
[{ a: 1 }].indexOf({ a: 1 });   // -1 (different object)
[NaN].indexOf(NaN);             // -1
```

### includes
Returns `true` or `false`. Best when you only need to know whether something is there.

**Immutable**

```js
const fruits = ["apple", "banana", "mango"];

fruits.includes("banana");   // true
fruits.includes("kiwi");     // false

[NaN].includes(NaN);         // true  (works, unlike indexOf)
```

Use this instead of the old `indexOf(x) !== -1`.

### findIndex
Like `find`, but returns the **index** instead of the element. Returns `-1` if nothing matches.

**Immutable**

```js
const users = [
  { id: 1, name: "Pawan" },
  { id: 2, name: "Amit" }
];

users.findIndex(u => u.id === 2);    // 1
users.findIndex(u => u.id === 99);   // -1
```

Useful when you need the position to change or remove that item:

```js
const i = users.findIndex(u => u.id === 2);
if (i !== -1) {
  users.splice(i, 1);   // remove it
}
```

### Which finder to use

| You want | Use |
|---|---|
| Is this value in the array? | `includes` |
| The position of a simple value | `indexOf` |
| The element matching a condition | `find` |
| The position of an element matching a condition | `findIndex` |
| All elements matching a condition | `filter` |

---

## 3. Higher order functions

A higher order function takes another function as an argument. These methods all take a callback, which gets `(element, index, array)`.

### forEach
Runs the callback once per element. **Returns nothing.**

**Immutable** (the method itself doesn't change the array)

```js
const nums = [1, 2, 3];

nums.forEach((n, i) => {
  console.log(i, n);
});
// 0 1
// 1 2
// 2 3

const result = nums.forEach(n => n * 2);
console.log(result);   // undefined
```

Can't be stopped with `break`. See the loops file.

### filter
Keeps only the elements that pass the test. Returns a **new** array (can be empty).

**Immutable**

```js
const nums = [1, 2, 3, 4, 5, 6];

const evens = nums.filter(n => n % 2 === 0);
console.log(evens);   // [2, 4, 6]
console.log(nums);    // unchanged

nums.filter(n => n > 100);   // []  (empty array, not undefined)
```

On objects:

```js
const users = [
  { name: "Pawan", age: 25 },
  { name: "Amit", age: 17 },
  { name: "Ravi", age: 30 }
];

const adults = users.filter(u => u.age >= 18);
// [{ name: "Pawan", ... }, { name: "Ravi", ... }]
```

Remove an item by value:

```js
const withoutThree = nums.filter(n => n !== 3);
```

### map
Transforms every element and returns a **new** array of the **same length**.

**Immutable**

```js
const nums = [1, 2, 3];

const doubled = nums.map(n => n * 2);
console.log(doubled);   // [2, 4, 6]
console.log(nums);      // [1, 2, 3] (unchanged)
```

Pick one field out of objects:

```js
const users = [
  { name: "Pawan", age: 25 },
  { name: "Amit", age: 30 }
];

const names = users.map(u => u.name);
console.log(names);   // ["Pawan", "Amit"]
```

Build new objects without changing the old ones:

```js
const withTax = items.map(item => ({ ...item, price: item.price * 1.18 }));
```

Common mistake: forgetting to return.

```js
const bad = nums.map(n => { n * 2 });   // [undefined, undefined, undefined]
const good = nums.map(n => n * 2);      // [2, 4, 6]
```

### reduce
Goes through the array and boils it down to **one value**. `reduce((accumulator, current) => ..., startValue)`.

**Immutable**

```js
const nums = [1, 2, 3, 4];

const sum = nums.reduce((acc, n) => acc + n, 0);
console.log(sum);   // 10
```

Step by step:

| Round | acc | n | returns |
|---|---|---|---|
| 1 | 0 (start) | 1 | 1 |
| 2 | 1 | 2 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 6 | 4 | 10 |

More examples:

```js
// max value
const max = nums.reduce((acc, n) => (n > acc ? n : acc), nums[0]);

// total price
const total = cart.reduce((acc, item) => acc + item.price * item.qty, 0);

// count how many times each item appears
const fruits = ["apple", "banana", "apple", "mango", "apple"];

const count = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});
console.log(count);   // { apple: 3, banana: 1, mango: 1 }

// group by
const people = [
  { name: "A", city: "Delhi" },
  { name: "B", city: "Pune" },
  { name: "C", city: "Delhi" }
];

const byCity = people.reduce((acc, p) => {
  (acc[p.city] = acc[p.city] || []).push(p.name);
  return acc;
}, {});
console.log(byCity);   // { Delhi: ["A", "C"], Pune: ["B"] }
```

Always give a start value. Without one, an empty array throws an error:

```js
[].reduce((acc, n) => acc + n);      // TypeError
[].reduce((acc, n) => acc + n, 0);   // 0
```

Don't forget to `return` the accumulator in every round.

### sort
Sorts the array **in place** and returns the same array.

**Mutable**

```js
const fruits = ["mango", "apple", "banana"];

fruits.sort();
console.log(fruits);   // ["apple", "banana", "mango"]
```

#### The big trap: default sort treats everything as strings

```js
const nums = [10, 9, 1, 100, 25];

nums.sort();
console.log(nums);   // [1, 10, 100, 25, 9]  (wrong, sorted as text)
```

#### Numbers need a compare function

```js
nums.sort((a, b) => a - b);   // ascending:  [1, 9, 10, 25, 100]
nums.sort((a, b) => b - a);   // descending: [100, 25, 10, 9, 1]
```

How the compare function works:
- Return a **negative** number: `a` goes before `b`
- Return a **positive** number: `b` goes before `a`
- Return **0**: keep as is

#### Sorting objects

```js
const users = [
  { name: "Pawan", age: 25 },
  { name: "Amit", age: 30 },
  { name: "Ravi", age: 20 }
];

users.sort((a, b) => a.age - b.age);   // by age, youngest first

users.sort((a, b) => a.name.localeCompare(b.name));   // by name, A to Z
```

Use `localeCompare` for strings. Using `-` on strings gives `NaN`.

#### Sort without changing the original

```js
const sorted = [...nums].sort((a, b) => a - b);   // copy first
const sorted2 = nums.slice().sort((a, b) => a - b);
const sorted3 = nums.toSorted((a, b) => a - b);   // newer, returns a new array
```

---

## 4. Advanced: Method chaining

`map`, `filter`, `slice`, `concat` and others return arrays. That means you can call another array method directly on the result.

```js
const result = array
  .filter(...)
  .map(...)
  .reduce(...);
```

Each step takes the output of the previous one.

### Example 1

```js
const nums = [1, 2, 3, 4, 5, 6];

const result = nums
  .filter(n => n % 2 === 0)   // [2, 4, 6]
  .map(n => n * 10)           // [20, 40, 60]
  .reduce((acc, n) => acc + n, 0);   // 120

console.log(result);   // 120
```

### Example 2: real data

```js
const orders = [
  { id: 1, status: "paid", amount: 500 },
  { id: 2, status: "pending", amount: 300 },
  { id: 3, status: "paid", amount: 700 },
  { id: 4, status: "cancelled", amount: 200 }
];

// total of paid orders
const totalPaid = orders
  .filter(o => o.status === "paid")
  .map(o => o.amount)
  .reduce((acc, amt) => acc + amt, 0);

console.log(totalPaid);   // 1200
```

### Example 3: names of adults, sorted

```js
const names = users
  .filter(u => u.age >= 18)
  .sort((a, b) => a.age - b.age)
  .map(u => u.name);
```

### Rules for chaining

- Put `filter` **before** `map` when you can. That way `map` has less to process.
- Chain only methods that return arrays (or the last one can return anything).
- `forEach` returns `undefined`, so it can only be at the **end** of a chain.
- `sort` mutates. In the middle of a chain, make sure it is sorting a new array (which it is after `filter` or `map`).
- Break a long chain into lines, one method per line.
- If a chain gets hard to read, split it into named steps:

```js
const paidOrders = orders.filter(o => o.status === "paid");
const amounts = paidOrders.map(o => o.amount);
const totalPaid = amounts.reduce((acc, amt) => acc + amt, 0);
```

---

## 5. When to use forEach vs map, filter, reduce

| You want | Use |
|---|---|
| Do something for each item (print, save, send, update outside data) | `forEach` |
| Turn each item into something else (same length list) | `map` |
| Keep only some items | `filter` |
| Combine all items into one value (sum, count, object) | `reduce` |
| Get the first item that matches | `find` |
| Check if any/all items match | `some` / `every` |

### forEach: for side effects

```js
users.forEach(u => console.log(u.name));
users.forEach(u => sendEmail(u.email));
```

### map: for a new array

```js
const names = users.map(u => u.name);
```

### Don't use map just to loop
If you ignore the returned array, use `forEach` (or `for..of`).

```js
// wrong, creates an array that nobody uses
users.map(u => console.log(u.name));

// right
users.forEach(u => console.log(u.name));
```

### Don't use forEach to build an array

```js
// works, but clumsy
const names = [];
users.forEach(u => names.push(u.name));

// better
const names = users.map(u => u.name);
```

### Don't use forEach when you need to stop early
Use `for..of`, `find`, `some` or `every`.

```js
users.find(u => u.id === 5);   // stops at the first match
users.some(u => u.age > 60);   // true as soon as one matches
```

### Short rule
- If you want a **result**, use `map`, `filter` or `reduce`.
- If you want an **action**, use `forEach`.

---

## Quick summary

- **Mutate the original:** `push`, `pop`, `splice`, `sort` (also `shift`, `unshift`, `reverse`, `fill`).
- **Don't mutate (return something new):** `concat`, `slice`, `join`, `flat`, `map`, `filter`, `reduce`, `find`, `findIndex`, `indexOf`, `includes`.
- `slice` copies a part. `splice` cuts or inserts in place.
- `find` gives the element, `findIndex` the position, `includes` a yes/no. Check for `undefined` or `-1` before using the result.
- `map` gives the same number of items, `filter` gives fewer or equal, `reduce` gives one value.
- `sort` with no compare function sorts as text. Use `(a, b) => a - b` for numbers, and copy the array first if you don't want to change the original.
- Chain `filter` first, then `map`, then `reduce`. One method per line.
- `forEach` is for actions, `map`/`filter`/`reduce` are for results.
