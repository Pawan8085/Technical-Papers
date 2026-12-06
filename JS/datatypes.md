# JavaScript Data Types Cheat Sheet

JS has **8 data types**. 7 are primitive, 1 is non-primitive (object).

| Type | Example | typeof |
|------|---------|--------|
| String | `"hello"` | `"string"` |
| Number | `42`, `3.14` | `"number"` |
| BigInt | `123n` | `"bigint"` |
| Boolean | `true`, `false` | `"boolean"` |
| Undefined | `undefined` | `"undefined"` |
| Null | `null` | `"object"` (a old bug) |
| Symbol | `Symbol("id")` | `"symbol"` |
| Object | `{}`, `[]`, `function(){}` | `"object"` / `"function"` |

---

## 1. Primitive types

Primitives hold a single value. They can't be changed once created, and they are copied by value.

### String
Text. Use single quotes, double quotes, or backticks.

```js
let name = "Pawan";
let city = 'Delhi';
let msg = `Hi ${name}`;   // template string

name.length;              // 5
name.toUpperCase();       // "PAWAN"
```

### Number
Whole numbers and decimals are both `number`. No separate int or float.

```js
let age = 25;
let price = 99.5;

10 / 3;        // 3.3333333333333335
0.1 + 0.2;     // 0.30000000000000004  (floating point issue)
```

Special values:

```js
Infinity       // 1 / 0
-Infinity
NaN            // "Not a Number", e.g. Number("abc")
```

Remember: `typeof NaN` is `"number"`. And `NaN === NaN` is `false`. Use `Number.isNaN(x)` to check.

### BigInt
For very large integers. Add `n` at the end.

```js
let big = 9007199254740993n;
```

You can't mix BigInt and Number directly: `5n + 1` gives an error.

### Boolean
Only `true` or `false`.

```js
let isLoggedIn = true;
```

### Undefined
A variable is declared but has no value yet. JS sets this by itself.

```js
let x;
console.log(x);   // undefined
```

### Null
You set this yourself to say "empty on purpose".

```js
let user = null;
```

### Symbol
A unique value. Rarely used in day to day work, mostly for unique object keys.

```js
let id1 = Symbol("id");
let id2 = Symbol("id");
id1 === id2;   // false
```

---

## 2. Non-primitive (Reference) types

### Object
Key-value pairs.

```js
let user = {
  name: "Pawan",
  age: 25
};

user.name;        // "Pawan"
user["age"];      // 25
```

Things that are also objects:

```js
let arr = [1, 2, 3];          // Array
let fn = function () {};      // Function
let d = new Date();           // Date
let m = new Map();            // Map
let s = new Set();            // Set
```

Check an array properly:

```js
Array.isArray(arr);   // true
typeof arr;           // "object"  (not helpful)
```

---

## 3. Primitive vs Reference

**Primitives** are copied by value:

```js
let a = 10;
let b = a;
b = 20;
console.log(a);   // 10 (unchanged)
```

**Objects** are copied by reference (both variables point to the same thing):

```js
let obj1 = { n: 1 };
let obj2 = obj1;
obj2.n = 99;
console.log(obj1.n);   // 99 (changed!)
```

To make a real copy:

```js
let copy = { ...obj1 };            // shallow copy
let deep = structuredClone(obj1);  // deep copy
```

Comparing objects:

```js
{} === {};        // false (different references)
[1] === [1];      // false
```

---

## 4. typeof quick reference

```js
typeof "hi"          // "string"
typeof 10            // "number"
typeof 10n           // "bigint"
typeof true          // "boolean"
typeof undefined     // "undefined"
typeof null          // "object"   <- known bug
typeof Symbol()      // "symbol"
typeof {}            // "object"
typeof []            // "object"
typeof function(){}  // "function"
```

---

## 5. Type conversion

### To String
```js
String(123);       // "123"
(123).toString();  // "123"
123 + "";          // "123"
```

### To Number
```js
Number("42");      // 42
Number("abc");     // NaN
Number("");        // 0
Number(true);      // 1
Number(null);      // 0
Number(undefined); // NaN
parseInt("42px");  // 42
parseFloat("3.5"); // 3.5
```

### To Boolean
```js
Boolean(1);        // true
Boolean("");       // false
```

### Automatic conversion (coercion)
JS converts types on its own sometimes. This causes weird results.

```js
"5" + 2     // "52"   (+ joins strings)
"5" - 2     // 3      (- forces number)
"5" * "2"   // 10
true + 1    // 2
[] + []     // ""
```

---

## 6. Truthy and Falsy

Falsy values (only these 8 become `false`):

```js
false
0
-0
0n
""
null
undefined
NaN
```

Everything else is truthy. Watch out for these, they are truthy:

```js
"0"        // truthy
"false"    // truthy
[]         // truthy
{}         // truthy
```

---

## 7. == vs ===

`==` converts types before comparing. `===` does not.

```js
5 == "5"     // true
5 === "5"    // false

null == undefined    // true
null === undefined   // false
```

Just use `===` always.

---

## 8. null vs undefined

| | undefined | null |
|---|-----------|------|
| Who sets it | JS | You |
| Meaning | no value assigned | empty on purpose |
| typeof | `"undefined"` | `"object"` |

---


