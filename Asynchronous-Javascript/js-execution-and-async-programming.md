
# JavaScript Execution and Asynchronous Programming

Covers how JavaScript executes code, handles asynchronous operations, and manages the event loop.

## 1. How JavaScript Executes Code

JavaScript is a single-threaded programming language.

- Single-threaded means JavaScript executes one piece of JavaScript code at a time on its main thread.
- JavaScript uses an execution context to execute code.
- The call stack keeps track of function execution.

### Execution Context

An execution context is the environment in which JavaScript code is executed.

There are two important types:

**1. Global Execution Context (GEC)**

- Created when JavaScript code starts executing.
- Executes code that is not inside any function.
- The global execution context is created first.

**2. Function Execution Context (FEC)**

- Created whenever a function is called.
- Each function call gets its own execution context.
- Removed from the call stack when the function finishes execution.

### Example

```javascript
var name = "Pawan";

function greet() {
    var message = "Hello";
    console.log(message);
}

greet();
console.log(name);
```

**Execution flow:**

1. Global execution context is created.
2. `name` is initialized.
3. `greet()` is called.
4. A function execution context is created for `greet()`.
5. `message` is initialized and printed.
6. Function execution context is removed.
7. `name` is printed.

### Call Stack

- The call stack is a data structure that follows LIFO (Last In, First Out).
- It keeps track of which function is currently executing.
- When a function is called, its execution context is pushed onto the stack.
- When a function finishes, its execution context is popped from the stack.

```javascript
function first() {
    second();
    console.log("First");
}

function second() {
    console.log("Second");
}

first();
```

**Output:**

```text
Second
First
```

**Call stack flow:**

```text
1. Global execution context is pushed.
2. first() is called and pushed.
3. second() is called and pushed.
4. second() finishes and is popped.
5. first() finishes and is popped.
6. Global execution context remains.
```

## 2. Synchronous vs Asynchronous JavaScript

### Synchronous JavaScript

- Code executes one statement at a time.
- Each statement waits for the previous statement to finish.
- Execution happens in order.

```javascript
console.log("First");

console.log("Second");

console.log("Third");
```

**Output:**

```text
First
Second
Third
```

### Asynchronous JavaScript

- Some operations can start and complete later.
- JavaScript can continue executing other code while waiting for an asynchronous operation.
- The result is handled later through a callback, Promise, or another asynchronous mechanism.

```javascript
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");
```

**Output:**

```text
First
Third
Second
```

### Difference Between Synchronous and Asynchronous Code

| Synchronous | Asynchronous |
|---|---|
| Executes sequentially | Allows certain operations to complete later |
| Each statement waits for the previous one | Does not block the main thread while waiting for supported asynchronous operations |
| Can block further execution | Helps keep the application responsive |
| Example: normal calculations | Example: fetch, timers, file operations |

## 3. Ways to Perform Asynchronous Operations

JavaScript commonly uses the following approaches to handle asynchronous operations:

### 1. Callbacks

A callback is a function passed as an argument to another function.

```javascript
setTimeout(() => {
    console.log("Task completed");
}, 1000);
```

### 2. Promises

A Promise represents the eventual completion or failure of an asynchronous operation.

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.log(error));
```

### 3. Async/Await

`async` and `await` provide a cleaner way to write Promise-based asynchronous code.

```javascript
async function getUsers() {
    const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    const data = await response.json();

    console.log(data);
}

getUsers();
```

**Note:** Async/await is built on Promises. It does not create a separate asynchronous mechanism.

## 4. Web Browser APIs

Web Browser APIs are features provided by the browser that JavaScript can use to interact with the browser and perform operations.

JavaScript itself does not provide every browser feature. The browser provides APIs for operations such as timers, network requests, and DOM manipulation.

### Examples of Web APIs

| API | Purpose |
|---|---|
| setTimeout() | Executes a callback after a specified delay |
| setInterval() | Repeatedly executes a callback |
| fetch() | Makes network requests |
| DOM API | Interacts with HTML elements |
| localStorage | Stores data in the browser |

### Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer completed");
}, 2000);

console.log("End");
```

**What happens?**

1. JavaScript executes `console.log("Start")`.
2. It encounters `setTimeout()`.
3. The browser handles the timer.
4. JavaScript continues executing the remaining code.
5. After the timer finishes, its callback becomes eligible to run.
6. The event loop schedules the callback when the call stack is empty and the required queues are processed.

**Output:**

```text
Start
End
Timer completed
```

**Important:** The timer does not execute the callback directly on the call stack. The browser handles the timer, and the callback is scheduled for later execution.

## 5. Event Loop

The event loop is a mechanism that coordinates the call stack and asynchronous task queues.

It helps JavaScript execute asynchronous callbacks without blocking the main thread while waiting for operations to complete.

### Important Components

**1. Call Stack**

- Executes JavaScript functions.
- Follows LIFO (Last In, First Out).
- Only one task executes on the JavaScript main thread at a time.

**2. Web APIs**

- Provided by the browser.
- Handle operations such as timers and network requests.

**3. Callback Queue (Task Queue)**

- Stores callbacks from tasks such as timers and certain browser events.
- These callbacks wait until the call stack is available.

**4. Microtask Queue**

- Stores microtasks.
- Promise callbacks such as `.then()`, `.catch()`, and `.finally()` are scheduled as microtasks.
- Microtasks have priority over the regular task queue.

**5. Event Loop**

- Checks whether the call stack is empty.
- When the current JavaScript execution finishes, it processes pending microtasks before moving to the next task.
- It coordinates when queued callbacks can execute.

### Event Loop Execution Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("setTimeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

**Output:**

```text
Start
End
Promise
setTimeout
```

**Explanation:**

1. `Start` is printed.
2. `setTimeout()` schedules its callback as a task.
3. `Promise.resolve().then()` schedules its callback as a microtask.
4. `End` is printed.
5. Synchronous code finishes.
6. The event loop processes the microtask queue.
7. `Promise` is printed.
8. The event loop processes the timer task when it is ready.
9. `setTimeout` is printed.

### Microtask Queue vs Callback Queue

| Microtask Queue | Callback (Task) Queue |
|---|---|
| Stores microtasks | Stores regular tasks |
| Has higher priority | Processed after pending microtasks |
| Promise callbacks | Timer callbacks |
| queueMicrotask() callbacks | setTimeout() callbacks |

**Important:** After a task finishes, JavaScript processes all pending microtasks before moving to the next task. Microtasks added while processing the microtask queue are also processed before the next task.

## 6. Important Points to Remember

- JavaScript executes code using execution contexts.
- The call stack follows LIFO.
- JavaScript is single-threaded on its main execution thread.
- Synchronous code executes one statement at a time.
- Asynchronous operations allow JavaScript to continue while waiting for results.
- Browsers provide Web APIs for operations such as timers and network requests.
- The event loop coordinates the call stack and task queues.
- Promise callbacks are processed through the microtask queue.
- Microtasks are processed before the next regular task.
