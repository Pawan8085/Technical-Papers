# Modern Syntax in JavaScript

Covers: template literals, destructuring and the spread operator.

---

## 1. Template literals

Strings written with backticks (`` ` ``) instead of quotes. They let you put variables inside the string and write over multiple lines.

### Inserting values with `${ }`

```js
const name = "Pawan";
const age = 25;

// old way
const msg1 = "My name is " + name + " and I am " + age + " years old.";

// template literal
const msg2 = `My name is ${name} and I am ${age} years old.`;
```

### Any expression works inside `${ }`

```js
const price = 100;
const qty = 3;

console.log(`Total: ${price * qty}`);                 // Total: 300
console.log(`Status: ${qty > 2 ? "bulk" : "single"}`); // Status: bulk
console.log(`Name: ${name.toUpperCase()}`);            // Name: PAWAN
console.log(`Sum: ${add(2, 3)}`);                      // calls a function
```

### Multi-line strings

```js
// old way
const text1 = "Line one\n" + "Line two\n" + "Line three";

// template literal
const text2 = `Line one
Line two
Line three`;
```

The spaces and new lines you type are kept exactly. So watch out for indentation inside the backticks.

```js
function show() {
  return `
    Hello
    World`;      // the 4 spaces before each line are part of the string
}
```

### Quotes inside don't need escaping

```js
const a = `He said "hi" and she said 'hello'`;
```

### Use cases

```js
// building a URL
const url = `https://api.example.com/users/${userId}/orders?page=${page}`;

// building HTML
const card = `
  <div class="card">
    <h2>${user.name}</h2>
    <p>${user.email}</p>
  </div>
`;

// error messages
throw new Error(`User ${id} not found`);
```

### Things to know
- Objects inside `${ }` become `[object Object]`. Use `JSON.stringify(obj)` if you want to see the content.
- `null` and `undefined` print as the words "null" and "undefined".

```js
const user = { name: "Pawan" };
console.log(`${user}`);                   // [object Object]
console.log(`${JSON.stringify(user)}`);   // {"name":"Pawan"}
```

---

## 2. Destructuring

A shortcut to pull values out of arrays or objects into separate variables.

### Object destructuring

Match by **property name**.

```js
const user = { name: "Pawan", age: 25, city: "Delhi" };

// old way
const name = user.name;
const age = user.age;

// destructuring
const { name, age } = user;

console.log(name);   // "Pawan"
console.log(age);    // 25
```

Order doesn't matter. Only the names do.

```js
const { city, name } = user;
```

### Rename while destructuring

```js
const { name: userName, age: userAge } = user;

console.log(userName);   // "Pawan"
console.log(name);       // ReferenceError, no variable called name
```

### Default values
Used when the property is `undefined`.

```js
const { name, country = "India" } = user;
console.log(country);   // "India"
```

A default only applies to `undefined`, not `null`.

```js
const { a = 5 } = { a: null };
console.log(a);   // null
```

### Rename and default together

```js
const { country: userCountry = "India" } = user;
```

### Nested objects

```js
const order = {
  id: 1,
  customer: { name: "Pawan", address: { city: "Delhi" } }
};

const { customer: { name, address: { city } } } = order;

console.log(name);   // "Pawan"
console.log(city);   // "Delhi"
```

Careful: if `customer` is missing, this throws an error. Don't go too deep.

### Rest in objects
Collects the remaining properties.

```js
const { name, ...others } = user;

console.log(name);     // "Pawan"
console.log(others);   // { age: 25, city: "Delhi" }
```

### Array destructuring

Match by **position**.

```js
const colors = ["red", "green", "blue"];

// old way
const first = colors[0];
const second = colors[1];

// destructuring
const [first, second] = colors;

console.log(first);    // "red"
console.log(second);   // "green"
```

### Skip items

```js
const [, , third] = colors;
console.log(third);   // "blue"
```

### Default values

```js
const [a, b, c, d = "yellow"] = colors;
console.log(d);   // "yellow"
```

### Rest in arrays

```js
const [first, ...rest] = [1, 2, 3, 4];

console.log(first);   // 1
console.log(rest);    // [2, 3, 4]
```

The rest element must be last.

### Swapping variables

```js
let x = 1;
let y = 2;

[x, y] = [y, x];

console.log(x, y);   // 2 1
```

### Destructuring in function parameters
Very common.

```js
// object
function greet({ name, age }) {
  return `${name} is ${age}`;
}
greet({ name: "Pawan", age: 25 });   // "Pawan is 25"

// with defaults
function createUser({ name, role = "user" } = {}) {
  return { name, role };
}
createUser({ name: "Pawan" });   // { name: "Pawan", role: "user" }
createUser();                     // { name: undefined, role: "user" }

// array
function sum([a, b]) {
  return a + b;
}
sum([2, 3]);   // 5
```

The `= {}` at the end stops an error if the function is called with no argument.

### Destructuring return values

```js
function getRange() {
  return [1, 10];
}
const [min, max] = getRange();
```

### In loops

```js
const users = [
  { name: "Pawan", age: 25 },
  { name: "Amit", age: 30 }
];

for (const { name, age } of users) {
  console.log(name, age);
}

for (const [key, value] of Object.entries({ a: 1, b: 2 })) {
  console.log(key, value);
}
```

### Common errors

```js
const { name } = null;        // TypeError: cannot destructure null
const { name } = undefined;   // TypeError

const [a] = undefined;        // TypeError
const [a] = {};               // TypeError: {} is not iterable
```

---

## 3. Spread operator (`...`)

Three dots **spread out** the items of an array or object.

The same three dots are also used for rest (collecting items). Easy way to tell them apart:
- **Spread:** on the right side or inside a call. It *expands*.
- **Rest:** in function parameters or on the left of destructuring. It *collects*.

### Spread with arrays

#### Copy an array

```js
const nums = [1, 2, 3];
const copy = [...nums];

copy.push(4);
console.log(nums);   // [1, 2, 3] (unchanged)
console.log(copy);   // [1, 2, 3, 4]
```

#### Join arrays

```js
const a = [1, 2];
const b = [3, 4];

const all = [...a, ...b];          // [1, 2, 3, 4]
const mixed = [0, ...a, 99, ...b]; // [0, 1, 2, 99, 3, 4]
```

#### Add an item without mutating

```js
const items = ["a", "b"];

const added = [...items, "c"];     // ["a", "b", "c"]
const prepended = ["z", ...items]; // ["z", "a", "b"]
```

#### Pass an array as separate arguments

```js
const nums = [5, 2, 9];

Math.max(...nums);   // 9, same as Math.max(5, 2, 9)

function add(a, b, c) {
  return a + b + c;
}
add(...[1, 2, 3]);   // 6
```

#### Turn a string or Set into an array

```js
[..."hello"];               // ["h", "e", "l", "l", "o"]
[...new Set([1, 1, 2, 3])]; // [1, 2, 3], removes duplicates
```

### Spread with objects

#### Copy an object

```js
const user = { name: "Pawan", age: 25 };
const copy = { ...user };
```

#### Merge objects

```js
const defaults = { theme: "light", lang: "en" };
const custom = { theme: "dark" };

const settings = { ...defaults, ...custom };
console.log(settings);   // { theme: "dark", lang: "en" }
```

Later ones win. `custom.theme` overwrites `defaults.theme`.

#### Update one property without mutating

```js
const user = { name: "Pawan", age: 25 };

const older = { ...user, age: 26 };

console.log(user);    // { name: "Pawan", age: 25 } (unchanged)
console.log(older);   // { name: "Pawan", age: 26 }
```

Order matters:

```js
{ ...user, age: 26 }   // age is 26
{ age: 26, ...user }   // age is 25, user overwrote it
```

#### Add a new property

```js
const withCity = { ...user, city: "Delhi" };
```

#### Remove a property (with rest)

```js
const { age, ...withoutAge } = user;
console.log(withoutAge);   // { name: "Pawan" }
```

### Spread only does a shallow copy
Nested objects are still shared.

```js
const user = { name: "Pawan", address: { city: "Delhi" } };
const copy = { ...user };

copy.address.city = "Mumbai";
console.log(user.address.city);   // "Mumbai" (changed!)
```

Use `structuredClone(user)` for a deep copy.

### Updating nested data

```js
const updated = {
  ...user,
  address: { ...user.address, city: "Mumbai" }
};
```

### Things to know
- Spreading an object into an array, or the other way around, gives an error or wrong results.

```js
const arr = [...{ a: 1 }];   // TypeError: not iterable
const obj = { ...[1, 2] };   // { 0: 1, 1: 2 }
```

- Spreading `null` or `undefined` in an object is fine and adds nothing: `{ ...null }` gives `{}`.

---

## Rest vs spread side by side

```js
// REST: collects into an array/object
function sum(...nums) {}                  // in parameters
const [first, ...others] = [1, 2, 3];     // in array destructuring
const { a, ...remaining } = { a: 1, b: 2 }; // in object destructuring

// SPREAD: expands out
const copy = [...nums];
const merged = { ...a, ...b };
Math.max(...nums);
```

---

## Quick summary

- Template literals: use backticks and `${ }` to put values in strings. Good for multi-line text and building messages.
- Object destructuring matches by name: `const { name, age } = user`. You can rename (`name: userName`) and set defaults (`age = 18`).
- Array destructuring matches by position: `const [first, second] = arr`.
- Destructuring `null` or `undefined` throws an error.
- Spread (`...`) expands an array or object. Use it to copy, merge and update without changing the original.
- Spread copies only one level deep. Use `structuredClone` for nested data.
- With spread, the **last** value wins when the same key appears twice.
- Rest (`...`) collects the leftovers into an array or object.
