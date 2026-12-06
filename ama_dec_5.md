

## 1. Difference between `some()` and `find()` methods

Both methods are used to check conditions in an array, but they return different values.

- **`some()`**: Returns `true` if at least one element satisfies the condition. Otherwise, returns `false`.
- **`find()`**: Returns the first element that satisfies the condition. If no element matches, it returns `undefined`.

```javascript
const numbers = [10, 20, 30, 40];

console.log(numbers.some(num => (num & 1) == 0));
// true

console.log(numbers.find(num => num > 25));
// 30
```

## 2. What is an array in JavaScript?

An array is a special type of object used to store multiple values in a single variable.

- Arrays are zero-indexed.
- They can store different data types.
- They are dynamic in size.

```javascript
const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]); // Apple
console.log(fruits.length); // 3
```

## 3. What happens if we don't return anything from a function?

If we don't explicitly return a value from a function, JavaScript returns `undefined` by default.

```javascript
function greet() {
    console.log("Hello");
}

const result = greet();

console.log(result);
// undefined
```

**Note:** A function without an explicit return statement returns `undefined`.

## 4. Why do we use `package.json`?

`package.json` is a configuration file used in Node.js projects to store project information and manage dependencies.

It contains:

- Project name and version.
- Dependencies and devDependencies.
- Scripts to run commands.
- Project configuration.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  }
}
```

## 5. What happens if we use `for...in` in an array?

The `for...in` loop iterates over the enumerable property keys of an object. When used with an array, it gives us the indexes as strings, not the actual values.

```javascript
const fruits = ["Apple", "Mango", "Banana"];

for (let index in fruits) {
    console.log(index);
}

// Output:
// 0
// 1
// 2
```

To access the values, use the index:

```javascript
for (let index in fruits) {
    console.log(fruits[index]);
}
```

## 6. What is the scope of a variable?

Scope defines where a variable can be accessed in a program.

JavaScript has three main types of scope:

- **Global Scope:** Variables declared outside functions and blocks can be accessed throughout their accessible scope.
- **Function Scope:** Variables declared with `var` inside a function can only be accessed within that function.
- **Block Scope:** Variables declared with `let` and `const` inside a block can only be accessed within that block.

```javascript
let name = "Pawan"; // Global scope

function greet() {
    var message = "Hello"; // Function scope

    if (true) {
        let age = 25; // Block scope
        console.log(age);
    }

    console.log(message);
}
```

## 7. What does `if ([])` return? True or false?

It evaluates to `true`.

In JavaScript, an empty array is a **truthy value**.

```javascript
if ([]) {
    console.log("True");
} else {
    console.log("False");
}

// Output: True
```

**Note:** Empty arrays `[]` and empty objects `{}` are truthy in JavaScript.

## 8. How to access an object property?

We can access object properties in two ways:

### 1. Dot notation (`.`)

Used when the property name is a valid identifier and is known in advance.

```javascript
const user = {
    name: "Pawan",
    age: 25
};

console.log(user.name); // Pawan
console.log(user.age);  // 25
```

### 2. Bracket notation (`[]`)

Used when:

- The property name contains spaces or special characters.
- The property name is stored in a variable (dynamic property access).
- The property name starts with a number.

```javascript
const user = {
    name: "Pawan",
    "first name": "Pawan Kumar",
    age: 25
};

console.log(user["name"]);       // Pawan
console.log(user["first name"]); // Pawan Kumar

const key = "age";

console.log(user[key]); // 25
```

### Difference between dot and bracket notation

```javascript
console.log(user.key);  // undefined
console.log(user[key]); // 25
```

- `user.key` searches for a property literally named `"key"`.
- `user[key]` uses the value stored in the variable `key`.

## 9. What is block scope?

Block scope means a variable can only be accessed inside the block `{}` where it is declared.

Variables declared using `let` and `const` follow block scope.

```javascript
if (true) {
    let age = 25;
    const name = "Pawan";

    console.log(age);  // 25
    console.log(name); // Pawan
}

console.log(age);  // ReferenceError
console.log(name); // ReferenceError
```

## 10. What is a Higher-Order Function?

A Higher-Order Function is a function that does at least one of the following:

1. Takes another function as an argument.
2. Returns another function.

Example:

```javascript
function greet(name) {
    return "Hello " + name;
}

function processUser(callback) {
    console.log(callback("Pawan"));
}

processUser(greet);

// Output: Hello Pawan
```

**Examples:** `map()`, `filter()`, `reduce()`, `forEach()`.

## 11. Difference between `setTimeout()` and `setInterval()`

| `setTimeout()` | `setInterval()` |
|---|---|
| Executes a function once after a delay. | Executes a function repeatedly after a fixed interval. |
| Runs only one time. | Keeps running until stopped. |

```javascript
// Executes only once after 2 seconds
setTimeout(() => {
    console.log("Hello");
}, 2000);

// Executes every 2 seconds
const intervalId = setInterval(() => {
    console.log("Hello");
}, 2000);

// Stop the interval
clearInterval(intervalId);
```

## 12. What is a switch statement?

A `switch` statement is used to execute different blocks of code based on the value of an expression.

It is an alternative to multiple `if...else if` statements when checking one expression against multiple possible values.

```javascript
const day = 2;

switch (day) {
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    default:
        console.log("Invalid day");
}

// Output: Tuesday
```

**Note:**

- `break` stops execution from continuing into the next case.
- `default` executes when no case matches.
- `switch` uses strict equality (`===`) for matching cases.

## 13. How to check if a key is present in an object?

We can use the `in` operator or `Object.hasOwn()` method.

### 1. Using `in` operator

Checks whether a property exists in the object or its prototype chain.

```javascript
const user = {
    name: "Pawan",
    age: 25
};

console.log("name" in user);  // true
console.log("email" in user); // false
```

### 2. Using `Object.hasOwn()`

Checks whether the property belongs directly to the object, not its prototype.

```javascript
console.log(Object.hasOwn(user, "name"));  // true
console.log(Object.hasOwn(user, "email")); // false
```

## 14. Difference between `for...in` and `for...of`

| `for...in` | `for...of` |
|---|---|
| Iterates over property keys. | Iterates over values. |
| Returns indexes for arrays. | Returns elements for arrays. |
| Used mainly for object properties. | Used with iterable values like arrays and strings. |

### Example with an array

```javascript
const fruits = ["Apple", "Mango", "Banana"];

// for...in
for (let index in fruits) {
    console.log(index);
}

// Output: 0, 1, 2

// for...of
for (let fruit of fruits) {
    console.log(fruit);
}

// Output:
// Apple
// Mango
// Banana
```

### Example with an object

```javascript
const user = {
    name: "Pawan",
    age: 25
};

for (let key in user) {
    console.log(key, user[key]);
}
```

**Note:** `for...of` cannot directly iterate over a normal object because objects are not iterable by default. We can use `Object.keys()`, `Object.values()` or `Object.entries()` to iterate over object properties.
