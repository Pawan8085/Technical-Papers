
# JavaScript Promises – Fundamentals

Covers Promise creation, Promise states, and consuming Promises in JavaScript.

## 1. What is a Promise?

A Promise is an object that represents the eventual completion or failure of an asynchronous operation.

- It helps handle asynchronous operations.
- It can produce a result in the future.
- It avoids deeply nested callbacks.
- We can handle its result using `.then()`, `.catch()`, and `.finally()`.

### Example

```javascript
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Data received successfully");
    }, 2000);
});

console.log(promise);
```

The Promise is created immediately, but its result becomes available later.

## 2. Why Do We Need Promises?

Before Promises, callbacks were commonly used to handle asynchronous operations.

Callbacks could lead to:
- Callback hell.
- Difficult error handling.
- Inversion of control.

Promises provide a cleaner and more structured way to handle asynchronous operations.

## 3. Promise States

A Promise has three states:

### 1. Pending

- Initial state of a Promise.
- The asynchronous operation has not completed yet.
- It has not been fulfilled or rejected.

### 2. Fulfilled

- The asynchronous operation completed successfully.
- The Promise has a result value.
- The `resolve()` function is used to fulfill a Promise.

### 3. Rejected

- The asynchronous operation failed.
- The Promise has a rejection reason.
- The `reject()` function is used to reject a Promise.

### Promise State Flow

```text
             Pending
                |
        -----------------
        |               |
     resolve()       reject()
        |               |
        v               v
    Fulfilled        Rejected
```

**Important:**
- A Promise can move from pending to fulfilled or rejected.
- Once fulfilled or rejected, its state cannot change again.
- Fulfilled and rejected Promises are called settled Promises.

## 4. How to Create a Promise

We create a Promise using the `new Promise()` constructor.

### Syntax

```javascript
const promise = new Promise((resolve, reject) => {
    // Asynchronous operation

    resolve(value);

    // Or
    reject(error);
});
```

The Promise constructor accepts an executor function.

The executor function receives two arguments:

| Function | Purpose |
|---|---|
| `resolve()` | Fulfills the Promise with a value |
| `reject()` | Rejects the Promise with a reason |

### Example: Successful Promise

```javascript
const promise = new Promise((resolve, reject) => {
    const isSuccess = true;

    if (isSuccess) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});
```

### Example: Rejected Promise

```javascript
const promise = new Promise((resolve, reject) => {
    const isSuccess = false;

    if (isSuccess) {
        resolve("Success");
    } else {
        reject(new Error("Something went wrong"));
    }
});
```

**Important:**

- The executor function runs immediately when the Promise is created.
- `resolve()` and `reject()` settle the Promise.
- Calling either one does not immediately execute `.then()` or `.catch()` callbacks. Those callbacks are scheduled as microtasks.
- Only the first settlement takes effect.

## 5. How to Consume an Existing Promise

Consuming a Promise means handling the result produced by that Promise.

We commonly use:

- `.then()` to handle fulfillment.
- `.catch()` to handle rejection.
- `.finally()` to execute code after the Promise settles.

### 1. Using .then()

`.then()` handles the fulfilled value of a Promise.

```javascript
const promise = new Promise((resolve, reject) => {
    resolve("Data received");
});

promise.then((result) => {
    console.log(result);
});
```

**Output:**

```text
Data received
```

### 2. Using .catch()

`.catch()` handles the rejection reason of a Promise.

```javascript
const promise = new Promise((resolve, reject) => {
    reject(new Error("Something went wrong"));
});

promise.catch((error) => {
    console.log(error.message);
});
```

**Output:**

```text
Something went wrong
```

### 3. Using .finally()

`.finally()` executes after a Promise settles, whether it is fulfilled or rejected.

```javascript
const promise = new Promise((resolve, reject) => {
    resolve("Operation successful");
});

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    })
    .finally(() => {
        console.log("Operation completed");
    });
```

**Output:**

```text
Operation successful
Operation completed
```

## 6. Complete Example

```javascript
const checkPayment = new Promise((resolve, reject) => {
    const paymentSuccessful = true;

    setTimeout(() => {
        if (paymentSuccessful) {
            resolve("Payment successful");
        } else {
            reject(new Error("Payment failed"));
        }
    }, 2000);
});

checkPayment
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    })
    .finally(() => {
        console.log("Payment process completed");
    });
```

**Output when payment is successful:**

```text
Payment successful
Payment process completed
```

## 7. Important Points to Remember

- A Promise represents the eventual result of an asynchronous operation.
- A Promise has three states: pending, fulfilled, and rejected.
- A Promise is created using `new Promise()`.
- The executor function runs immediately.
- `resolve()` fulfills a Promise.
- `reject()` rejects a Promise.
- `.then()` handles fulfillment.
- `.catch()` handles rejection.
- `.finally()` executes after the Promise settles.
- A settled Promise cannot change its state again.
