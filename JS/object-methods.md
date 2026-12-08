# Object Methods in JavaScript

Covers the popular object methods and operations, with codeblocks and a note on mutable vs immutable.

---

## Objects are mutable

Unlike strings, objects can be changed after they are created. Some operations change the original object (**Mutable**). Others leave it alone and give back something new (**Immutable**).

---

## Quick reference

| Method / operation | Returns | Mutable? |
|---|---|---|
| `obj.key = value` | the value | **Mutable** |
| `delete obj.key` | `true` / `false` | **Mutable** |
| `Object.assign(target, src)` | the target | **Mutable** (changes `target`) |
| `Object.freeze(obj)` | the same object | **Mutable** (locks it) |
| `Object.seal(obj)` | the same object | **Mutable** (locks it) |
| `Object.keys(obj)` | array of keys | Immutable |
| `Object.values(obj)` | array of values | Immutable |
| `Object.entries(obj)` | array of `[key, value]` | Immutable |
| `Object.fromEntries(arr)` | new object | Immutable |
| `{ ...obj }` (spread) | new object | Immutable |
| `structuredClone(obj)` | new object (deep copy) | Immutable |
| `Object.hasOwn(obj, key)` | `true` / `false` | Immutable |
| `key in obj` | `true` / `false` | Immutable |

---

## 1. Object basics

```js
const user = {
  name: "Pawan",
  age: 25,
  "home city": "Delhi",   // keys with spaces need quotes
  greet() {               // a method
    return `Hi ${this.name}`;
  }
};
```

### Reading properties

```js
user.name;            // "Pawan"  (dot notation)
user["age"];          // 25       (bracket notation)
user["home city"];    // "Delhi"  (needed for keys with spaces)
user.email;           // undefined (property doesn't exist)

const key = "name";
user[key];            // "Pawan"  (bracket notation with a variable)
```

### Shorthand and computed keys

```js
const name = "Pawan";
const age = 25;

const a = { name, age };            // same as { name: name, age: age }

const field = "city";
const b = { [field]: "Delhi" };     // { city: "Delhi" }
```

---

## 2. Adding, updating, deleting

### Add or update

**Mutable**

```js
const user = { name: "Pawan" };

user.age = 25;          // add
user.name = "Kumar";    // update
user["city"] = "Delhi"; // add using brackets

console.log(user);   // { name: "Kumar", age: 25, city: "Delhi" }
```

`const` doesn't stop this. It only stops reassigning the variable.

### delete

**Mutable**

```js
const user = { name: "Pawan", age: 25 };

delete user.age;
console.log(user);   // { name: "Pawan" }

delete user.email;   // true, even if the property didn't exist
```

### Do it without changing the original (Immutable way)

```js
const user = { name: "Pawan", age: 25 };

// add or update
const updated = { ...user, age: 26, city: "Delhi" };

// remove
const { age, ...withoutAge } = user;

console.log(user);         // { name: "Pawan", age: 25 } (unchanged)
console.log(updated);      // { name: "Pawan", age: 26, city: "Delhi" }
console.log(withoutAge);   // { name: "Pawan" }
```

---

## 3. Object.keys, Object.values, Object.entries

All three return **arrays**, so you can use `map`, `filter` and `forEach` on them. They only include the object's own properties.

**Immutable**

```js
const user = { name: "Pawan", age: 25, city: "Delhi" };

Object.keys(user);     // ["name", "age", "city"]
Object.values(user);   // ["Pawan", 25, "Delhi"]
Object.entries(user);  // [["name", "Pawan"], ["age", 25], ["city", "Delhi"]]
```

### Looping with them

```js
Object.keys(user).forEach(key => {
  console.log(key, user[key]);
});

for (const [key, value] of Object.entries(user)) {
  console.log(`${key}: ${value}`);
}
```

### Count the properties

```js
Object.keys(user).length;   // 3
```

### Check for an empty object

```js
const empty = {};
Object.keys(empty).length === 0;   // true
```

`if (empty)` doesn't work because `{}` is truthy.

### Sum the values

```js
const marks = { maths: 80, science: 90, english: 70 };

const total = Object.values(marks).reduce((acc, n) => acc + n, 0);
console.log(total);   // 240
```

### Find a key by its value

```js
const key = Object.keys(marks).find(k => marks[k] === 90);
console.log(key);   // "science"
```

---

## 4. Object.fromEntries

The opposite of `Object.entries`. Builds an object from `[key, value]` pairs.

**Immutable**

```js
const pairs = [["a", 1], ["b", 2]];

Object.fromEntries(pairs);   // { a: 1, b: 2 }
```

### Transform an object

Objects don't have `map` or `filter`. Go through `entries`, then back with `fromEntries`:

```js
const prices = { apple: 100, banana: 40, mango: 150 };

// double every price
const doubled = Object.fromEntries(
  Object.entries(prices).map(([name, price]) => [name, price * 2])
);
// { apple: 200, banana: 80, mango: 300 }

// keep only items above 50
const expensive = Object.fromEntries(
  Object.entries(prices).filter(([name, price]) => price > 50)
);
// { apple: 100, mango: 150 }
```

---

## 5. Object.assign

Copies properties from one or more source objects **into** the target object. The target is changed.

**Mutable** (changes the first argument)

```js
const target = { a: 1 };
const source = { b: 2, c: 3 };

Object.assign(target, source);

console.log(target);   // { a: 1, b: 2, c: 3 } (changed)
console.log(source);   // { b: 2, c: 3 }
```

### Make a copy or a merge without changing anything
Use an empty object as the target:

```js
const merged = Object.assign({}, obj1, obj2);
```

Later sources overwrite earlier ones with the same key.

### Spread is the modern way

```js
const merged = { ...obj1, ...obj2 };
```

Both only make shallow copies.

---

## 6. Copying objects

### Shallow copy

```js
const copy = { ...user };
const copy2 = Object.assign({}, user);
```

Nested objects are still shared:

```js
const user = { name: "Pawan", address: { city: "Delhi" } };
const copy = { ...user };

copy.address.city = "Mumbai";
console.log(user.address.city);   // "Mumbai" (changed!)
```

### Deep copy

**Immutable**

```js
const deep = structuredClone(user);

deep.address.city = "Pune";
console.log(user.address.city);   // "Mumbai" (safe)
```

`structuredClone` can't copy functions. If your object has methods, it throws an error.

---

## 7. Checking if a property exists

### in operator
Checks the object and its prototype chain.

```js
const user = { name: "Pawan", age: undefined };

"name" in user;      // true
"age" in user;       // true  (exists, even though the value is undefined)
"email" in user;     // false
"toString" in user;  // true  (inherited from Object)
```

### Object.hasOwn
Checks only the object's own properties. Use this one.

```js
Object.hasOwn(user, "name");       // true
Object.hasOwn(user, "toString");   // false
```

The older version is `user.hasOwnProperty("name")`. It works, but `Object.hasOwn` is safer and shorter.

### Checking the value

```js
user.email === undefined;   // true, but also true if email exists and is undefined
```

Use `in` or `hasOwn` when you need to know if the key really exists.

### Optional chaining (?.)
Avoids an error when something in the middle is `null` or `undefined`.

```js
const user = { name: "Pawan" };

user.address.city;      // TypeError: cannot read properties of undefined
user.address?.city;     // undefined (no error)
user.address?.city ?? "Unknown";   // "Unknown"

user.greet?.();         // calls greet only if it exists
user.hobbies?.[0];      // safe array access
```

---

## 8. Object.freeze and Object.seal

### Object.freeze
Locks the object. You can't add, remove or change properties.

**Mutable** (it changes the object's state to "frozen")

```js
const config = Object.freeze({ apiUrl: "https://example.com", retries: 3 });

config.retries = 5;       // ignored (error in strict mode)
config.newProp = "x";     // ignored
delete config.apiUrl;     // ignored

console.log(config);      // { apiUrl: "https://example.com", retries: 3 }
Object.isFrozen(config);  // true
```

Freeze is **shallow**. Nested objects can still be changed:

```js
const user = Object.freeze({ name: "Pawan", address: { city: "Delhi" } });

user.address.city = "Mumbai";   // works
```

### Object.seal
You can change existing values, but can't add or remove properties.

**Mutable**

```js
const user = Object.seal({ name: "Pawan" });

user.name = "Kumar";   // works
user.age = 25;         // ignored
delete user.name;      // ignored
```

### Comparison

| | Add | Delete | Change value |
|---|---|---|---|
| Normal object | yes | yes | yes |
| `Object.seal` | no | no | yes |
| `Object.freeze` | no | no | no |

---

## 9. Methods inside objects and `this`

```js
const user = {
  name: "Pawan",
  greet() {
    return `Hi ${this.name}`;
  }
};

user.greet();   // "Hi Pawan"
```

`this` is the object before the dot when the method is called. If you pull the method out, `this` is lost:

```js
const fn = user.greet;
fn();   // "Hi undefined"
```

Don't use arrow functions for object methods. See the functions file.

---

## 10. Common tasks

### Merge with defaults

```js
function createUser(options) {
  const defaults = { role: "user", active: true };
  return { ...defaults, ...options };
}

createUser({ role: "admin" });   // { role: "admin", active: true }
```

### Count how many times each item appears

```js
const fruits = ["apple", "banana", "apple"];

const count = {};
for (const fruit of fruits) {
  count[fruit] = (count[fruit] || 0) + 1;
}
console.log(count);   // { apple: 2, banana: 1 }
```

### Look up by id using an object

```js
const users = [
  { id: 1, name: "Pawan" },
  { id: 2, name: "Amit" }
];

const byId = Object.fromEntries(users.map(u => [u.id, u]));
byId[2];   // { id: 2, name: "Amit" }
```

### Convert to and from JSON

```js
const json = JSON.stringify(user);   // '{"name":"Pawan"}'
const obj = JSON.parse(json);        // { name: "Pawan" }
```

Functions and `undefined` values are dropped by `JSON.stringify`.

### Print an object properly

```js
console.log(user);                         // normal
console.table(users);                      // table view
console.log(JSON.stringify(user, null, 2)); // pretty printed
```

---

## 11. Common mistakes

**Comparing objects with ===**

```js
{ a: 1 } === { a: 1 };   // false (different references)
```

**Thinking const makes an object unchangeable**

```js
const user = { name: "Pawan" };
user.name = "Kumar";   // allowed
```

**Using `Object.assign(obj1, obj2)` and expecting `obj1` to stay the same**
It changes `obj1`. Use `Object.assign({}, obj1, obj2)` or spread.

**Looping a plain object with for..of**

```js
for (const x of { a: 1 }) {}   // TypeError: not iterable
for (const [k, v] of Object.entries({ a: 1 })) {}   // correct
```

**Reading a property of undefined**

```js
user.address.city;     // error if address is missing
user.address?.city;    // safe
```

**Expecting a shallow copy to be independent**
Nested objects are shared. Use `structuredClone` for a deep copy.

---

## Quick summary

- Objects are mutable. Assigning (`obj.key = x`), `delete`, `Object.assign(target, ...)`, `Object.freeze` and `Object.seal` change the original.
- `Object.keys`, `Object.values`, `Object.entries` return arrays and don't change the object.
- To `map` or `filter` an object, go `Object.entries` → array method → `Object.fromEntries`.
- Spread (`{ ...obj }`) makes a shallow copy and is the usual way to update without mutating.
- `structuredClone` makes a deep copy (but can't copy functions).
- Check if a key exists with `in` or `Object.hasOwn`, not by comparing with `undefined`.
- Use `?.` to read nested properties safely, and `??` for defaults.
- `Object.freeze` is shallow. `const` only stops reassignment.
- Objects are compared by reference, so `{} === {}` is `false`.
