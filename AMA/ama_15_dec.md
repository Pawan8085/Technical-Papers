

## 1. Difference between `querySelector()` and `querySelectorAll()`

Both methods are used to select HTML elements using CSS selectors.

- `querySelector()` returns the **first matching element**. If no element matches, it returns `null`.
- `querySelectorAll()` returns **all matching elements** as a static `NodeList`. If no elements match, it returns an empty `NodeList`.

```javascript
const firstItem = document.querySelector(".item");
const allItems = document.querySelectorAll(".item");
```

Use `querySelector()` when you need one element and `querySelectorAll()` when you need all matching elements.

## 2. Python equivalent of JavaScript's `JSON.stringify()`

Python provides a built-in `json` module.

- JavaScript: `JSON.stringify()` converts a JavaScript value into a JSON string.
- Python: `json.dumps()` converts a Python object into a JSON-formatted string.

```python
import json

person = {"name": "Arjun", "age": 25}

json_string = json.dumps(person)
print(json_string)
```

Python also provides `json.loads()` to convert a JSON string into a Python object.

## 3. What are browser developer tools?

Browser Developer Tools (DevTools) are built-in tools in browsers such as Chrome and Firefox that help developers inspect, debug, and test websites.

Common uses include:

- **Elements/Inspector:** Inspect and temporarily edit HTML and CSS.
- **Console:** View errors, warnings, and run JavaScript.
- **Network:** Inspect HTTP requests and responses, status codes, and loading times.
- **Sources/Debugger:** Set breakpoints and debug JavaScript.
- **Application/Storage:** Inspect cookies, local storage, and session storage.
- **Performance:** Analyze website performance.

You can usually open DevTools by pressing `F12` or `Ctrl + Shift + I`.

## 4. Which is faster, Python or C++?

In general, **C++ is faster than standard Python** for CPU-intensive tasks.

- C++ is a compiled language and gives developers more direct control over memory and system resources.
- Standard Python is usually interpreted/bytecode-executed and has additional runtime overhead.

However, actual performance depends on the task, implementation, and libraries used. Python libraries such as NumPy use optimized native code, so some Python operations can be very fast.

## 5. What is browser rendering?

Browser rendering is the process of converting HTML, CSS, and other resources into the visual page displayed on the screen.

A simplified rendering process is:

1. The browser parses HTML and creates the **DOM** (Document Object Model).
2. It parses CSS and creates the **CSSOM** (CSS Object Model).
3. The browser combines the DOM and CSSOM to create the render tree.
4. It calculates the size and position of elements (layout).
5. It paints the elements.
6. It composites the layers and displays the page.

JavaScript can change the DOM or styles, which may cause the browser to update the rendering.

## 6. What are `JSON.stringify()` and `JSON.parse()`?

These are JavaScript methods used to convert data between JavaScript values and JSON strings.

- `JSON.stringify()` converts a JavaScript value into a JSON string.
- `JSON.parse()` converts a valid JSON string into a JavaScript value.

```javascript
const user = { name: "Arjun", age: 25 };

// JavaScript object to JSON string
const jsonString = JSON.stringify(user);

// JSON string to JavaScript object
const parsedUser = JSON.parse(jsonString);
```

They are commonly used when sending data to or receiving data from APIs.

## 7. Difference between Python's `strip()` and JavaScript's `trim()`

Both methods remove whitespace from the beginning and end of a string.

**Python:**

```python
text = "   Hello World   "
print(text.strip())  # "Hello World"
```

**JavaScript:**

```javascript
const text = "   Hello World   ";
console.log(text.trim()); // "Hello World"
```

The main difference is the method name and language syntax. Both leave whitespace inside the string unchanged.

Python's `strip()` can also accept characters to remove from both ends:

```python
text = "---Hello---"
print(text.strip("-"))  # "Hello"
```

JavaScript has `trimStart()` and `trimEnd()` for removing whitespace from only one side.

## 8. What is the use of `await`?

`await` is used inside an `async` function (or at the top level of supported JavaScript modules) to wait for a Promise to settle.

It pauses the execution of the surrounding async function until the Promise settles. It does **not** block the entire JavaScript thread.

```javascript
async function getUser() {
    const response = await fetch("https://api.example.com/users");
    const data = await response.json();

    console.log(data);
}
```

Here, `await` makes it easier to write asynchronous code in a style that looks similar to synchronous code.

## 9. What are the different types of HTTP requests?

HTTP methods describe the action a client wants to perform on a server resource. Common methods include:

- **GET:** Retrieve data.
- **POST:** Submit data, often to create a resource or trigger an operation.
- **PUT:** Create or completely replace a resource at a known URL.
- **PATCH:** Partially update a resource.
- **DELETE:** Delete a resource.
- **HEAD:** Similar to GET, but asks for response headers without the response body.
- **OPTIONS:** Ask which communication options or methods are supported.

These methods are used by clients such as browsers and applications when communicating with servers and APIs.

## 10. What is a client in client-server architecture?

A client is a device or software application that sends requests to a server to access data or services.

Examples include:

- A web browser requesting a webpage.
- A mobile application requesting user details from an API.
- Postman sending a request to test an API.

The server receives the request, processes it, and sends a response back to the client.

## 11. What is a REST API?

REST (Representational State Transfer) is an architectural style for designing network-based APIs.

A REST API allows clients and servers to communicate using HTTP methods and resource-based URLs.

For example:

```text
GET    /users       - Get all users
GET    /users/10    - Get a particular user
POST   /users       - Create a user
PUT    /users/10    - Replace a user
PATCH  /users/10    - Partially update a user
DELETE /users/10    - Delete a user
```

REST APIs commonly use JSON to exchange data. A RESTful design generally treats the server as stateless: each request contains the information needed to process it.

## 12. What is the spread operator?

The spread operator (`...`) in JavaScript expands the elements or properties of an iterable or object.

It is commonly used with arrays and objects.

**With arrays:**

```javascript
const numbers = [1, 2, 3];
const copiedNumbers = [...numbers];

const combined = [...numbers, 4, 5];
```

**With objects:**

```javascript
const user = { name: "Arjun", age: 25 };
const updatedUser = { ...user, age: 26 };
```

It is useful for copying and combining arrays or objects. These are shallow copies, so nested objects are still shared by reference.

## 13. What is a web application?

A web application is software that users access through a web browser over a network.

Examples include online shopping websites, email services, banking applications, and project-management tools.

A typical web application has:

- **Frontend:** The user interface that runs in the browser.
- **Backend:** The server-side logic that processes requests.
- **Database:** Stores application data when required.

Users interact with the frontend, which communicates with the backend through HTTP requests or APIs.

## 14. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**. It is an application-layer protocol used for communication between clients and servers on the web.

For example:

1. A browser sends an HTTP request to a web server.
2. The server processes the request.
3. The server sends an HTTP response containing a status code, headers, and sometimes a body.

Common HTTP status codes include:

- `200 OK` — Request succeeded.
- `201 Created` — A resource was created.
- `400 Bad Request` — The request is invalid.
- `404 Not Found` — The requested resource was not found.
- `500 Internal Server Error` — The server encountered an error.

HTTPS is HTTP protected by encryption using TLS.

## 15. What is event delegation?

Event delegation is a JavaScript technique in which we attach a single event listener to a parent element instead of adding separate listeners to each child element.

It works because many DOM events bubble from the target element up through its ancestors.

```javascript
const list = document.querySelector("#list");

list.addEventListener("click", (event) => {
    if (event.target.matches("li")) {
        console.log("Clicked:", event.target.textContent);
    }
});
```

Here, one click listener on the parent `<ul>` handles clicks on its `<li>` children.

**Benefits:**

- Reduces the number of event listeners.
- Works for child elements added dynamically after the listener is attached.
- Makes event handling easier to manage for groups of elements.
