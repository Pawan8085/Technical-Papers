
# Modules and Console in JavaScript

Covers importing and exporting modules using CommonJS and commonly used console methods for debugging.

## 1. What are Modules?

- Modules allow us to split code into separate files.
- Each file can contain variables, functions, or classes.
- Modules help organize code and make it reusable.

## 2. Exporting Modules

- `module.exports` is used to export values from a file.
- Other files can import and use those exported values.

**Example:**

`math.js`

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = { add, subtract };
```

## 3. Importing Modules

- `require()` is used to import values exported from another file.
- It returns the value of `module.exports`.

**Example:**

`app.js`

```javascript
const math = require("./math");

console.log(math.add(10, 20));
console.log(math.subtract(20, 10));
```

Output:

```text
30
10
```

## 4. Exporting a Single Value

We can export a single function, variable, or class directly.

**Example:**

`calculator.js`

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

`app.js`

```javascript
const add = require("./calculator");

console.log(add(10, 20));
```

## 5. module.exports vs exports

- `module.exports` is the actual object returned by `require()`.
- `exports` is initially a reference to `module.exports`.
- Adding properties using `exports` works because both initially refer to the same object.
- Reassigning `exports` does not change `module.exports`.

**Example:**

```javascript
exports.add = (a, b) => a + b;
```

This works because it adds a property to the shared export object.

But this does not work as expected:

```javascript
exports = {
    add: (a, b) => a + b
};
```

The reassignment changes only the local `exports` reference, not `module.exports`.

**Best practice:** Prefer `module.exports` when exporting a complete object or replacing the exported value.

## 6. Different Console Methods

JavaScript provides several console methods for displaying information and debugging.

| Method | Description |
|---|---|
| `console.log()` | Displays general information |
| `console.error()` | Displays error messages |
| `console.warn()` | Displays warning messages |
| `console.info()` | Displays informational messages |
| `console.table()` | Displays data in tabular format |
| `console.clear()` | Clears the console |
| `console.time()` | Starts a timer |
| `console.timeEnd()` | Stops a timer and displays elapsed time |
| `console.count()` | Counts how many times it is called with a particular label |
| `console.assert()` | Displays an assertion message if the condition is false |

## 7. Console Examples

### console.log()

```javascript
console.log("Hello JavaScript");
```

### console.error()

```javascript
console.error("Something went wrong");
```

### console.warn()

```javascript
console.warn("This is a warning");
```

### console.table()

```javascript
const employees = [
    { name: "Arvind", age: 25 },
    { name: "Rahul", age: 28 }
];

console.table(employees);
```

### console.time() and console.timeEnd()

Used to measure how long a block of code takes to execute.

```javascript
console.time("Execution Time");

for (let i = 0; i < 1000000; i++) {
    // Some operation
}

console.timeEnd("Execution Time");
```

### console.count()

```javascript
console.count("Function Called");
console.count("Function Called");
console.count("Function Called");
```

Output:

```text
Function Called: 1
Function Called: 2
Function Called: 3
```

### console.assert()

```javascript
const age = 15;

console.assert(age >= 18, "Age must be 18 or above");
```

Displays the assertion message because the condition is false.

## 8. Best Practices

- Keep related functionality in separate modules.
- Use meaningful file and variable names.
- Export only what other files need.
- Prefer `module.exports` for clarity when using CommonJS.
- Use `console.error()` for error messages.
- Use `console.table()` when inspecting arrays of objects.
- Remove unnecessary debugging logs before production.
