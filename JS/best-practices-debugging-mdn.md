
# Best Practices, Debugging and MDN in JavaScript

Covers writing clean JavaScript code, debugging errors, and using MDN documentation effectively.

## 1. Code Indentation and Formatting

- Use consistent indentation to make code readable.
- Use 2 or 4 spaces consistently.
- Keep proper spacing around operators.
- Use blank lines to separate logical sections.

**Example:**

```javascript
// Good practice
function calculateTotal(price, quantity) {
    const total = price * quantity;
    return total;
}
```

## 2. Variable and Function Naming

- Use meaningful names that describe their purpose.
- Use `camelCase` for variables and functions.
- Use `UPPER_SNAKE_CASE` for constants whose values should not change.

**Example:**

```javascript
// Bad practice
let x = 100;
function calc(a, b) {
    return a + b;
}

// Good practice
let totalPrice = 100;

function calculateTotal(price, quantity) {
    return price * quantity;
}

const MAX_ATTEMPTS = 3;
```

## 3. Use const and let Instead of var

- Use `const` when a variable will not be reassigned.
- Use `let` when a variable needs to be reassigned.
- Avoid `var` because it is function-scoped and can cause unexpected behavior.

```javascript
const name = "Pawan";
let age = 25;

age = 26;
```

## 4. Avoid Global Variables

- Avoid declaring variables in the global scope unnecessarily.
- Global variables can be accessed and modified from different parts of the program.
- Prefer local variables inside functions or blocks.

```javascript
// Avoid
let total = 0;

function calculate() {
    total = 100;
}

// Better
function calculate() {
    let total = 100;
    return total;
}
```

## 5. Use Meaningful Loop Variable Names

- Use meaningful names to make loops easier to understand.
- For simple index-based loops, `i` is acceptable.
- For loops involving objects or meaningful values, use descriptive names.

```javascript
const students = ["Rahul", "Amit", "Pawan"];

// Less descriptive
for (let i = 0; i < students.length; i++) {
    console.log(students[i]);
}

// More descriptive
for (let studentIndex = 0; studentIndex < students.length; studentIndex++) {
    console.log(students[studentIndex]);
}
```

## 6. Avoid Magic Numbers

- Avoid using unexplained numbers directly in your code.
- Store such values in meaningful constants.

```javascript
// Bad practice
const finalPrice = 1000 + (1000 * 18) / 100;

// Good practice
const GST_RATE = 18;
const price = 1000;

const finalPrice = price + (price * GST_RATE) / 100;
```

## 7. Avoid Duplicate Code

- Avoid writing the same logic multiple times.
- Create reusable functions when the same operation is needed in different places.

```javascript
function calculateArea(length, width) {
    return length * width;
}

console.log(calculateArea(10, 5));
console.log(calculateArea(20, 8));
```

## 8. Use Strict Equality

- Prefer `===` instead of `==`.
- `===` checks both value and datatype.
- `==` may perform type conversion before comparison.

```javascript
console.log(10 == "10");  // true
console.log(10 === "10"); // false
```

## 9. Avoid Unnecessary Mutation

- Be careful when modifying arrays and objects.
- Use non-mutating methods when you want to preserve the original data.
- Use mutating methods only when modifying the original data is intended.

```javascript
const numbers = [1, 2, 3];

// Creates a new array
const updatedNumbers = [...numbers, 4];

console.log(numbers);        // [1, 2, 3]
console.log(updatedNumbers); // [1, 2, 3, 4]
```

## 10. Write Small and Focused Functions

- A function should ideally perform one specific task.
- Avoid writing very large functions that handle multiple unrelated operations.
- Use meaningful function names.

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

function displayTotal(total) {
    console.log(`Total: ${total}`);
}
```

## 11. Error Handling Best Practices

- Use `try...catch` when an operation may throw an error.
- Use meaningful error messages.
- Avoid empty catch blocks.
- Do not silently ignore errors.
- Use `finally` when cleanup operations are required.

```javascript
try {
    const result = JSON.parse('{"name": "Pawan"}');
    console.log(result);
} catch (error) {
    console.error("Unable to parse JSON:", error.message);
}
```

## 12. Debugging Strategies

Debugging means finding and fixing errors in a program.

### Common Debugging Techniques

**1. Read the Error Message**

- Read the error type and message carefully.
- Check the file name and line number mentioned in the error.

**2. Use console.log()**

- Print variable values to understand what is happening.
- Check whether variables contain the expected values.

```javascript
const price = 100;
const quantity = 5;

console.log("Price:", price);
console.log("Quantity:", quantity);
console.log("Total:", price * quantity);
```

**3. Use console.table()**

- Useful for displaying arrays of objects in a table format.

```javascript
const students = [
    { name: "Rahul", age: 22 },
    { name: "Amit", age: 24 }
];

console.table(students);
```

**4. Use debugger and Breakpoints**

- `debugger` pauses code execution when developer tools are open.
- Breakpoints allow you to pause execution at a specific line.
- Inspect variable values and follow the execution step by step.

```javascript
function calculateTotal(price, quantity) {
    debugger;

    const total = price * quantity;
    return total;
}

calculateTotal(100, 5);
```

**5. Check the Stack Trace**

- A stack trace shows the sequence of function calls that led to an error.
- It helps identify where the error originated.

### Important Debugging Tips

- Reproduce the error before trying to fix it.
- Check variable values and datatypes.
- Break a large problem into smaller parts.
- Fix the root cause instead of only hiding the error.
- Test the code again after making changes.

## 13. Using MDN Documentation

MDN (Mozilla Developer Network) is a popular documentation resource for learning JavaScript, HTML, CSS, and Web APIs.

Website: https://developer.mozilla.org/

### How to Search MDN

- Search using the exact JavaScript topic.
- Add `MDN` to your search query.
- Open the relevant documentation page.

**Example searches:**

```text
JavaScript Array map MDN
JavaScript String methods MDN
JavaScript Object methods MDN
JavaScript Promise MDN
```

### What to Check in MDN Documentation

When reading a method or feature, check:

1. **Description:** What does it do?
2. **Syntax:** How should it be used?
3. **Parameters:** What arguments does it accept?
4. **Return Value:** What does it return?
5. **Examples:** How is it used in practice?
6. **Browser Compatibility:** Which browsers support it?

### Example: Searching for Array.map()

Search for `Array.prototype.map() MDN`.

Check:
- What `map()` does.
- What callback parameters it accepts.
- What it returns.
- Whether it modifies the original array.
- Practical examples.

**Important:** Do not just copy examples from documentation. Understand the concept and try writing your own code.

## 14. Quick Best Practices Summary

- Use consistent indentation and formatting.
- Choose meaningful variable and function names.
- Prefer `const` and `let` over `var`.
- Avoid unnecessary global variables.
- Use descriptive loop variable names.
- Avoid unexplained magic numbers.
- Avoid duplicate code.
- Prefer strict equality (`===`).
- Be careful when modifying arrays and objects.
- Write small, reusable functions.
- Handle errors properly.
- Use debugging tools to find problems.
- Refer to MDN when learning JavaScript features.
