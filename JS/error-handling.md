
# Error Handling in JavaScript

Covers error handling using try...catch, throwing errors, Error objects, and debugging with stack traces.

## 1. try...catch

- `try` contains code that might throw an error.
- `catch` executes when an error occurs inside the `try` block.

```javascript
try {
    const result = JSON.parse("{ invalid json }");
    console.log(result);
} catch (error) {
    console.log("Something went wrong!");
}
```

**Important points:**
- If no error occurs, the `catch` block is skipped.
- If an error occurs, JavaScript stops executing the remaining statements inside the `try` block and moves to `catch`.
- The `catch` block receives the error object.

## 2. finally

- The `finally` block executes whether an error occurs or not.
- It is generally used for cleanup operations.

```javascript
try {
    console.log("Executing try block");
} catch (error) {
    console.log("Handling error");
} finally {
    console.log("Finally block executed");
}
```

## 3. Throwing Errors

- JavaScript allows us to manually throw errors using the `throw` keyword.
- It is useful when a particular condition is not satisfied.

```javascript
function withdraw(balance, amount) {
    if (amount > balance) {
        throw new Error("Insufficient balance");
    }

    return balance - amount;
}

try {
    console.log(withdraw(1000, 1500));
} catch (error) {
    console.log(error.message);
}
```

## 4. throw new Error() vs throw "message"

Both can throw values, but `throw new Error()` is preferred.

### throw new Error()

- Creates an Error object.
- Provides an error message and stack trace.
- Makes debugging easier.

```javascript
throw new Error("Something went wrong");
```

### throw "message"

- Throws a string instead of an Error object.
- Does not provide a proper Error stack trace.

```javascript
throw "Something went wrong";
```

**Difference:**

| throw new Error() | throw "message" |
|---|---|
| Throws an Error object | Throws a string |
| Provides a stack trace | No Error stack trace |
| Better for debugging | Not recommended |
| Preferred approach | Avoid using it |

## 5. Importance of the catch Block

- Handles errors gracefully.
- Prevents errors from propagating unexpectedly.
- Helps display meaningful error messages.
- Allows us to log errors for debugging.

```javascript
try {
    JSON.parse("{ invalid json }");
} catch (error) {
    console.log(error.message);
}
```

## 6. Error Object Properties

JavaScript provides an Error object when an error is thrown.

| Property | Description |
|---|---|
| `error.name` | Name or type of the error |
| `error.message` | Description of the error |
| `error.stack` | Stack trace showing where the error occurred |

```javascript
try {
    JSON.parse("{ invalid json }");
} catch (error) {
    console.log(error.name);
    console.log(error.message);
    console.log(error.stack);
}
```

## 7. Common Types of Errors

| Error | Description |
|---|---|
| `SyntaxError` | Occurs when code has invalid syntax |
| `ReferenceError` | Occurs when accessing an undeclared variable |
| `TypeError` | Occurs when an operation is performed on an incompatible value |
| `RangeError` | Occurs when a value is outside the allowed range |

## 8. Reading Error Messages and Stack Traces

- An error message explains what went wrong.
- A stack trace shows the sequence of function calls that led to the error.
- It helps identify the file and line number where the error occurred.

```javascript
function first() {
    second();
}

function second() {
    third();
}

function third() {
    throw new Error("Something went wrong");
}

first();
```

**Debugging tips:**

1. Read the error message carefully.
2. Check the file name and line number.
3. Look at the stack trace.
4. Identify where the error originated.
5. Fix the root cause instead of just hiding the error.

## 9. Best Practices

- Use `try...catch` when an operation might fail.
- Prefer `throw new Error()` over throwing strings.
- Use meaningful error messages.
- Avoid empty `catch` blocks.
- Don't catch errors just to ignore them.
- Use `finally` for cleanup operations.
- Read stack traces to identify the actual source of errors.
- Don't expose sensitive internal error details to users.

**Note:** Synchronous `try...catch` does not automatically catch errors from asynchronous callbacks or rejected Promises. Use `.catch()` or `async/await` with `try...catch` for asynchronous error handling.
