
# Promise Chaining and Promise Methods in JavaScript

Covers Promise chaining, error handling, consuming multiple Promises, built-in Promise methods, and promisification.

## 1. Promise Chaining

Promise chaining means connecting multiple `.then()` methods to execute asynchronous operations one after another.

- Each `.then()` returns a new Promise.
- We can return a normal value from `.then()`.
- We can also return another Promise from `.then()`.
- The next `.then()` receives the resolved value from the previous Promise.

### Example: Basic Promise Chaining

```javascript
const promise = new Promise((resolve, reject) => {
    resolve(10);
});

promise
    .then((result) => {
        console.log(result);
        return result * 2;
    })
    .then((result) => {
        console.log(result);
        return result * 3;
    })
    .then((result) => {
        console.log(result);
    });
```

**Output:**

```text
10
20
60
```

**Explanation:**

1. The first `.then()` receives `10`.
2. It returns `20`.
3. The second `.then()` receives `20`.
4. It returns `60`.
5. The third `.then()` receives `60`.

### Returning a Promise from .then()

We can return another Promise from a `.then()` callback.

The next `.then()` waits for that Promise to settle successfully.

```javascript
const promise = Promise.resolve(10);

promise
    .then((result) => {
        return new Promise((resolve) => {
            setTimeout(() => {
                resolve(result * 2);
            }, 1000);
        });
    })
    .then((result) => {
        console.log(result);
    });
```

**Output after approximately 1 second:**

```text
20
```

**Important:** Returning a Promise allows the chain to wait for its result instead of creating deeply nested callbacks.

## 2. Error Handling in Promise Chains

We use `.catch()` to handle errors in a Promise chain.

### Example: Using .catch()

```javascript
Promise.resolve("Start")
    .then((result) => {
        console.log(result);
        throw new Error("Something went wrong");
    })
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
Start
Something went wrong
```

**Explanation:**

1. The first `.then()` executes successfully.
2. An error is thrown inside it.
3. The Promise returned by that `.then()` becomes rejected.
4. The next `.then()` is skipped because it has no rejection handler.
5. `.catch()` handles the error.

## 3. What Happens When an Error Is Thrown Inside .then()?

When an error is thrown inside a `.then()` callback, the Promise returned by that `.then()` becomes rejected.

### Case 1: When .catch() Is Present

```javascript
Promise.resolve(10)
    .then((result) => {
        console.log(result);
        throw new Error("Invalid operation");
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
10
Invalid operation
```

The error is handled by `.catch()`.

### Case 2: When .catch() Is Not Present

```javascript
Promise.resolve(10)
    .then((result) => {
        console.log(result);
        throw new Error("Invalid operation");
    })
    .then((result) => {
        console.log("Next then:", result);
    });
```

**Output:**

```text
10
```

The error is not handled by this chain.

- The next `.then()` is skipped because it does not provide a rejection handler.
- The chain remains rejected.
- If no rejection handler handles it, the runtime may report an unhandled Promise rejection.

**Important:** Always make sure Promise rejections are handled appropriately.

## 4. Why Should .catch() Be Placed Towards the End?

Placing `.catch()` towards the end of a Promise chain allows us to handle errors from multiple preceding operations in one place.

### Example

```javascript
Promise.resolve(10)
    .then((result) => {
        console.log("First:", result);
        return result * 2;
    })
    .then((result) => {
        console.log("Second:", result);
        throw new Error("Something went wrong");
    })
    .then((result) => {
        console.log("Third:", result);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output:**

```text
First: 10
Second: 20
Error: Something went wrong
```

**Benefits:**

- Handles errors from multiple operations in one place.
- Avoids repeating the same error-handling code.
- Makes the Promise chain easier to read.

**Important:** `.catch()` does not have to be placed only at the end. We can use it in the middle when we want to recover from an error and continue the chain.

### Example: Recovering from an Error

```javascript
Promise.reject(new Error("Something went wrong"))
    .catch((error) => {
        console.log(error.message);
        return "Default value";
    })
    .then((result) => {
        console.log(result);
    });
```

**Output:**

```text
Something went wrong
Default value
```

Here, `.catch()` handles the rejection and returns a value. The next `.then()` receives that value.

## 5. finally() in Promise Chaining

`.finally()` executes when a Promise settles, whether it is fulfilled or rejected.

It is generally used for cleanup operations.

```javascript
Promise.resolve("Data received")
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    })
    .finally(() => {
        console.log("Process completed");
    });
```

**Output:**

```text
Data received
Process completed
```

**Important points:**

- `.finally()` does not receive the fulfillment value or rejection reason as an argument.
- It normally preserves the previous fulfillment value or rejection reason.
- If `.finally()` throws an error or returns a rejected Promise, it can change the result of the chain.

## 6. Consuming Multiple Promises Using Promise Chaining

Sometimes we need to execute asynchronous operations one after another.

This is called sequential execution.

### Example

```javascript
function getUser() {
    return Promise.resolve({ id: 1, name: "Pawan" });
}

function getOrders(userId) {
    return Promise.resolve(["Order 1", "Order 2"]);
}

function getPaymentDetails(orderId) {
    return Promise.resolve("Payment successful");
}

getUser()
    .then((user) => {
        console.log("User:", user);
        return getOrders(user.id);
    })
    .then((orders) => {
        console.log("Orders:", orders);
        return getPaymentDetails(orders[0]);
    })
    .then((payment) => {
        console.log("Payment:", payment);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
User: { id: 1, name: 'Pawan' }
Orders: [ 'Order 1', 'Order 2' ]
Payment: Payment successful
```

**Explanation:**

1. First, we get the user.
2. After getting the user, we fetch their orders.
3. After getting the orders, we fetch payment details.
4. Each operation waits for the previous operation.

**When to use:** Use Promise chaining when the next operation depends on the result of the previous operation.

## 7. Consuming Multiple Promises Using Promise.all()

`Promise.all()` accepts an array or other iterable of Promises and returns a single Promise.

- It fulfills when all input Promises fulfill.
- It returns results in the same order as the input Promises.
- It rejects as soon as one input Promise rejects.
- It is useful when multiple independent operations can run concurrently.

### Example

```javascript
const promise1 = Promise.resolve("User data");
const promise2 = Promise.resolve("Order data");
const promise3 = Promise.resolve("Payment data");

Promise.all([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
[ 'User data', 'Order data', 'Payment data' ]
```

### What Happens If One Promise Rejects?

```javascript
const promise1 = Promise.resolve("User data");
const promise2 = Promise.reject(new Error("Order failed"));
const promise3 = Promise.resolve("Payment data");

Promise.all([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
Order failed
```

**Important:**

- `Promise.all()` rejects if any input Promise rejects.
- It does not cancel the other operations.
- Other operations may continue running even after the returned Promise rejects.

### Promise Chaining vs Promise.all()

| Promise Chaining | Promise.all() |
|---|---|
| Executes dependent operations sequentially | Handles multiple operations concurrently |
| Each step can use the previous result | Each operation can run independently |
| Useful when one operation depends on another | Useful when operations do not depend on each other |

## 8. Promise.resolve()

`Promise.resolve()` creates a fulfilled Promise with the given value.

### Example

```javascript
const promise = Promise.resolve("Success");

promise.then((result) => {
    console.log(result);
});
```

**Output:**

```text
Success
```

**Important:** If the value passed to `Promise.resolve()` is itself a Promise or thenable, the returned Promise adopts its eventual state.

## 9. Promise.reject()

`Promise.reject()` creates an already rejected Promise with the given reason.

### Example

```javascript
const promise = Promise.reject(new Error("Something went wrong"));

promise.catch((error) => {
    console.log(error.message);
});
```

**Output:**

```text
Something went wrong
```

## 10. Promise.allSettled()

`Promise.allSettled()` waits until all input Promises have settled, regardless of whether they are fulfilled or rejected.

It returns an array containing the status and result or reason of each Promise.

### Example

```javascript
const promise1 = Promise.resolve("User data");
const promise2 = Promise.reject(new Error("Order failed"));
const promise3 = Promise.resolve("Payment data");

Promise.allSettled([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    });
```

**Output:**

```javascript
[
    { status: "fulfilled", value: "User data" },
    { status: "rejected", reason: Error("Order failed") },
    { status: "fulfilled", value: "Payment data" }
]
```

**Important:**

- It waits for every Promise to settle.
- It does not reject just because one of the input Promises rejects.
- It is useful when we need the result of every operation, including failures.

## 11. Promise.any()

`Promise.any()` fulfills as soon as the first input Promise fulfills.

- It ignores rejected Promises while waiting for a successful result.
- If all input Promises reject, it rejects with an `AggregateError`.

### Example

```javascript
const promise1 = Promise.reject("Failed 1");
const promise2 = Promise.resolve("Success 2");
const promise3 = Promise.resolve("Success 3");

Promise.any([promise1, promise2, promise3])
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });
```

**Output:**

```text
Success 2
```

### When All Promises Reject

```javascript
const promise1 = Promise.reject("Failed 1");
const promise2 = Promise.reject("Failed 2");

Promise.any([promise1, promise2])
    .catch((error) => {
        console.log(error instanceof AggregateError);
        console.log(error.errors);
    });
```

**Output:**

```text
true
[ 'Failed 1', 'Failed 2' ]
```

## 12. Promise.race()

`Promise.race()` settles as soon as the first input Promise settles.

It can either fulfill or reject depending on which Promise settles first.

### Example

```javascript
const promise1 = new Promise((resolve) => {
    setTimeout(() => {
        resolve("Promise 1 completed");
    }, 2000);
});

const promise2 = new Promise((resolve) => {
    setTimeout(() => {
        resolve("Promise 2 completed");
    }, 1000);
});

Promise.race([promise1, promise2])
    .then((result) => {
        console.log(result);
    });
```

**Output after approximately 1 second:**

```text
Promise 2 completed
```

**Important:** `Promise.race()` does not cancel the other Promises. They may continue executing after the race has settled.

## 13. Difference Between Promise.all(), allSettled(), any(), and race()

| Method | When does it settle? | Result |
|---|---|---|
| `Promise.all()` | All fulfill, or the first rejection occurs | Array of values, or rejection reason |
| `Promise.allSettled()` | All Promises settle | Array of fulfillment/rejection results |
| `Promise.any()` | First fulfillment, or all reject | First fulfilled value, or AggregateError |
| `Promise.race()` | First Promise settles | First fulfillment value or rejection reason |

### Quick Example to Remember

- `Promise.all()` → All must succeed.
- `Promise.allSettled()` → Wait for everyone.
- `Promise.any()` → First successful result.
- `Promise.race()` → First settled result, success or failure.

## 14. Promisification

Promisification means converting a callback-based asynchronous function into a Promise-based function.

It allows us to use `.then()`, `.catch()`, and `async/await` with callback-based operations.

### Example 1: Promisifying setTimeout()

`setTimeout()` uses a callback. We can wrap it inside a Promise.

```javascript
function delay(milliseconds) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Timer completed");
        }, milliseconds);
    });
}

delay(2000)
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output after approximately 2 seconds:**

```text
Timer completed
```

### Example 2: Promisifying fs.readFile()

Node.js provides callback-based file operations through the `fs` module.

We can convert `fs.readFile()` into a Promise-based function.

```javascript
const fs = require("fs");

function readFilePromise(filePath) {
    return new Promise((resolve, reject) => {
        fs.readFile(filePath, "utf8", (error, data) => {
            if (error) {
                reject(error);
            } else {
                resolve(data);
            }
        });
    });
}

readFilePromise("sample.txt")
    .then((data) => {
        console.log(data);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Explanation:**

1. We create a new Promise.
2. We call `fs.readFile()` inside the Promise executor.
3. If an error occurs, we call `reject(error)`.
4. If the file is read successfully, we call `resolve(data)`.
5. We consume the Promise using `.then()` and `.catch()`.

### Using Node.js util.promisify()

Node.js also provides a built-in `promisify()` utility to convert error-first callback functions into Promise-based functions.

```javascript
const fs = require("fs");
const { promisify } = require("util");

const readFilePromise = promisify(fs.readFile);

readFilePromise("sample.txt", "utf8")
    .then((data) => {
        console.log(data);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Important:** Node.js also provides `fs.promises.readFile()`, so we do not need to manually promisify `fs.readFile()` in normal modern Node.js applications.

```javascript
const fs = require("fs");

fs.promises.readFile("sample.txt", "utf8")
    .then((data) => {
        console.log(data);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

## 15. Why Is Error Handling Important in Promises?

Error handling is important because asynchronous operations can fail for many reasons.

Examples:
- Network connection failure.
- File not found.
- Invalid API response.
- Database connection failure.
- Invalid input.

Without proper error handling:
- Errors may go unnoticed.
- The application may produce unexpected behavior.
- Unhandled Promise rejections may be reported by the runtime.

### Best Practices

- Use `.catch()` to handle Promise rejections.
- Use meaningful error messages.
- Handle errors at an appropriate level.
- Do not silently ignore errors.
- Use `finally()` for cleanup operations.
- Do not assume that a Promise will always fulfill.

## 16. Quick Revision

| Concept | Meaning |
|---|---|
| Promise chaining | Connecting multiple `.then()` methods |
| `.then()` | Handles fulfillment |
| `.catch()` | Handles rejection |
| `.finally()` | Executes after settlement |
| `Promise.resolve()` | Creates a fulfilled Promise |
| `Promise.reject()` | Creates a rejected Promise |
| `Promise.all()` | Fulfills when all input Promises fulfill |
| `Promise.allSettled()` | Waits for all input Promises to settle |
| `Promise.any()` | Fulfills with the first successful result |
| `Promise.race()` | Settles with the first settled result |
| Promisification | Converts callback-based functions into Promise-based functions |

## 17. Important Points to Remember

- Every `.then()`, `.catch()`, and `.finally()` returns a new Promise.
- An error thrown inside `.then()` rejects the Promise returned by that `.then()`.
- `.catch()` can handle errors from earlier operations in the chain.
- A `.catch()` can recover from an error by returning a value.
- `Promise.all()` rejects when any input Promise rejects.
- `Promise.allSettled()` waits for all input Promises.
- `Promise.any()` returns the first fulfilled result.
- `Promise.race()` returns the result of the first settled Promise.
- Promisification converts callback-based functions into Promise-based functions.
