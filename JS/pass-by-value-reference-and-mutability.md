# Pass by Value, Pass by Reference and Mutability in JavaScript

Covers: pass by value, pass by reference, and mutable vs immutable methods.

---

## 1. The basic idea

When you assign a variable or pass it to a function, JS either copies the **value** or copies a **reference** (an address pointing to the value).

- **Primitives** (string, number, boolean, null, undefined, bigint, symbol) are copied by **value**.
- **Objects** (objects, arrays, functions, dates, maps, sets) are copied by **reference**.

---

## 2. Pass by value (primitives)

The variable gets its own copy. Changing one does not change the other.

```js
let a = 10;
let b = a;     // b gets a copy of 10

b = 20;

console.log(a);   // 10 (unchanged)
console.log(b);   // 20
```

### Passing to a function

The function gets a copy. The original stays the same.

```js
function addFive(num) {
  num = num + 5;
  console.log("inside:", num);   // 15
}

let age = 10;
addFive(age);
console.log("outside:", age);    // 10 (unchanged)
```

### Strings too

```js
let name = "Pawan";
let copy = name;

copy = "Kumar";

console.log(name);   // "Pawan"
console.log(copy);   // "Kumar"
```

---

## 3. Pass by reference (objects and arrays)

The variable holds an **address** to the object in memory. Copying the variable copies the address, so both variables point to the **same** object.

```js
let user1 = { name: "Pawan" };
let user2 = user1;     // copies the address, not the object

user2.name = "Kumar";

console.log(user1.name);   // "Kumar" (changed too!)
console.log(user2.name);   // "Kumar"
```

### Arrays work the same way

```js
let nums1 = [1, 2, 3];
let nums2 = nums1;

nums2.push(4);

console.log(nums1);   // [1, 2, 3, 4]
console.log(nums2);   // [1, 2, 3, 4]
```

### Passing to a function

The function gets the address. If it changes the object, the original changes.

```js
function birthday(person) {
  person.age = person.age + 1;
}

const user = { name: "Pawan", age: 25 };
birthday(user);

console.log(user.age);   // 26 (original changed)
```

### Reassigning inside the function does NOT change the original

This is the part that confuses most people. The function got a copy of the address. If you point the parameter to a new object, the original variable still points to the old one.

```js
function reset(person) {
  person = { name: "New" };   // parameter now points to a new object
}

const user = { name: "Pawan" };
reset(user);

console.log(user.name);   // "Pawan" (unchanged)
```

```js
function change(person) {
  person.name = "New";        // changes the object both point to
}

const user = { name: "Pawan" };
change(user);

console.log(user.name);   // "New"
```

### A note on the name
Technically JS is always **pass by value**. For objects, the value being copied is the reference. That's why changing the object's contents is visible outside, but reassigning the parameter is not. "Pass by reference" is the simple way to say it, and good enough for most uses.

---

## 4. Comparing

Primitives are compared by value. Objects are compared by reference.

```js
"hi" === "hi"        // true
10 === 10            // true

{} === {}            // false (two different objects)
[1, 2] === [1, 2]    // false (two different arrays)

const a = { n: 1 };
const b = a;
a === b              // true (same reference)
```

---

## 5. Making a real copy

To get a separate copy of an object or array, you have to copy it on purpose.

### Shallow copy
Copies the top level only. Nested objects are still shared.

```js
const original = { name: "Pawan", age: 25 };

// spread operator
const copy1 = { ...original };

// Object.assign
const copy2 = Object.assign({}, original);

copy1.name = "Kumar";
console.log(original.name);   // "Pawan" (safe)
```

For arrays:

```js
const nums = [1, 2, 3];

const copy1 = [...nums];
const copy2 = nums.slice();
const copy3 = Array.from(nums);

copy1.push(4);
console.log(nums);   // [1, 2, 3] (safe)
```

### The shallow copy problem
Nested objects are still shared.

```js
const user = {
  name: "Pawan",
  address: { city: "Delhi" }
};

const copy = { ...user };
copy.address.city = "Mumbai";

console.log(user.address.city);   // "Mumbai" (changed!)
```

### Deep copy
Copies everything, including nested objects.

```js
const deep = structuredClone(user);
deep.address.city = "Pune";

console.log(user.address.city);   // "Mumbai" (safe, unchanged)
```

Another way is `JSON.parse(JSON.stringify(obj))`, but it loses functions, `undefined`, `Date` objects (they become strings) and fails on circular references. Prefer `structuredClone`.

### Which copy to use

| Situation | Use |
|---|---|
| Flat object or array (no nested objects) | spread `{ ...obj }` / `[...arr]` |
| Nested objects or arrays | `structuredClone(obj)` |

---

## 6. const and mutability

`const` stops you from **reassigning** the variable. It does not stop you from **changing the inside** of an object.

```js
const user = { name: "Pawan" };

user.name = "Kumar";    // allowed
user = {};              // TypeError

const nums = [1, 2];
nums.push(3);           // allowed
nums = [4, 5];          // TypeError
```

### Object.freeze
Makes an object truly read-only (top level only).

```js
const user = Object.freeze({ name: "Pawan", address: { city: "Delhi" } });

user.name = "Kumar";           // silently ignored (error in strict mode)
console.log(user.name);        // "Pawan"

user.address.city = "Mumbai";  // works, freeze is shallow
console.log(user.address.city);   // "Mumbai"
```

---

## 7. Mutable vs immutable

- **Mutable** means it can be changed after it is created.
- **Immutable** means it can never be changed. You can only make a new one.

### Primitives are immutable

You can't change a string in place. Methods give you a **new** string.

```js
let word = "hello";

word[0] = "J";
console.log(word);              // "hello" (nothing happened)

word.toUpperCase();
console.log(word);              // "hello" (original untouched)

word = word.toUpperCase();      // you have to save the new value
console.log(word);              // "HELLO"
```

Numbers and booleans work the same way. When you do `x = x + 1`, you get a new number and store it in `x`.

### Objects and arrays are mutable

```js
const arr = [1, 2, 3];
arr[0] = 99;
arr.push(4);

console.log(arr);   // [99, 2, 3, 4]
```

### Mutable methods vs immutable methods

Some methods change the original (mutate it). Others leave it alone and return something new.

#### Arrays

| Mutates the original | Returns new, original unchanged |
|---|---|
| `push`, `pop` | `slice` |
| `shift`, `unshift` | `concat` |
| `splice` | `map`, `filter` |
| `sort`, `reverse` | `join` |
| `fill` | `flat`, `flatMap` |
|  | `find`, `findIndex`, `indexOf`, `includes` |
|  | `reduce` |
|  | `toSorted`, `toReversed`, `toSpliced`, `with` (newer) |

```js
const nums = [3, 1, 2];

nums.sort();               // mutates
console.log(nums);         // [1, 2, 3]

const doubled = nums.map(n => n * 2);   // new array
console.log(nums);         // [1, 2, 3] (unchanged)
console.log(doubled);      // [2, 4, 6]
```

#### Strings
Every string method is immutable. They all return a new string.

```js
const s = "  Hello  ";

s.trim();        // "Hello" (new string)
s.toUpperCase(); // "  HELLO  "
s.replace("H", "J");

console.log(s);  // "  Hello  " (still the same)
```

#### Objects

| Mutates the original | Returns new, original unchanged |
|---|---|
| `Object.assign(target, src)` (changes target) | `Object.keys`, `Object.values`, `Object.entries` |
| `delete obj.key` | `{ ...obj }` (spread) |
| `Object.freeze(obj)` (locks it) | `Object.fromEntries` |
|  | `structuredClone` |

```js
const user = { name: "Pawan", age: 25 };

delete user.age;         // mutates
console.log(user);       // { name: "Pawan" }

const copy = { ...user, city: "Delhi" };   // new object
console.log(user);       // { name: "Pawan" } (unchanged)
console.log(copy);       // { name: "Pawan", city: "Delhi" }
```

The array, string and object method files go through each method in detail.

### Sort is a common trap
`sort` mutates, so if you sort an array that you got from somewhere else, you change their data too.

```js
const original = [3, 1, 2];
const sorted = original.sort();

console.log(original);            // [1, 2, 3] (changed!)
console.log(sorted === original); // true (same array)

// safe way
const sortedCopy = [...original].sort();
```

---

## 8. Why immutability matters

**1. No surprise changes.** When a function changes the object you gave it, you may not notice.

```js
function addTax(order) {
  order.total = order.total * 1.18;   // changes the caller's object
  return order;
}
```

Better: return a new object.

```js
function addTax(order) {
  return { ...order, total: order.total * 1.18 };
}

const order = { total: 100 };
const taxed = addTax(order);

console.log(order.total);   // 100 (safe)
console.log(taxed.total);   // 118
```

**2. Easier debugging.** If data never changes after it is created, there is one place to look instead of many.

**3. Easier to track changes.** Frameworks like React compare old and new references to decide if something changed. If you mutate in place, the reference is the same and the change may not show up.

```js
// bad: mutates, React may not notice
state.items.push(newItem);

// good: new array
const newState = { ...state, items: [...state.items, newItem] };
```

**4. Safer to share.** You can pass data around freely without worrying that someone changes it.

### When mutation is fine
- Inside a function, on a variable that nobody else can see.
- When you copied the data first.
- When performance matters and you're working with a very large array.

---

## 9. Quick checks

```js
// Are these the same object?
a === b

// Did my function change the original?
const before = JSON.stringify(obj);
myFunction(obj);
const after = JSON.stringify(obj);
console.log(before === after);

// Shallow copy
const copy = { ...obj };
const arrCopy = [...arr];

// Deep copy
const deepCopy = structuredClone(obj);
```

---

## Quick summary

- Primitives are copied by value. Changing the copy does not touch the original.
- Objects and arrays are copied by reference. Both variables point to the same thing, so a change through one shows up in the other.
- Inside a function, changing an object's properties affects the original. Reassigning the parameter does not.
- `{ ...obj }` and `[...arr]` make shallow copies. Use `structuredClone` for nested data.
- `const` stops reassignment, not mutation. `Object.freeze` stops top level changes.
- Strings and other primitives are immutable. Arrays and objects are mutable.
- Mutating array methods: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`. Prefer non-mutating ones like `map`, `filter`, `slice`, `concat` when you can.
