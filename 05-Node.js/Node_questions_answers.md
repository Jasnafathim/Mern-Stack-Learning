# Node.js Question and Answer

| # | Question |
|---|----------|
| 1 | <a id="q1"></a>[What is Node.js?](#a1) |
| 2 | <a id="q2"></a>[What is the main difference between JavaScript in the browser and in Node.js?](#a2) |
| 3 | <a id="q3"></a>[Is Node.js a programming language?](#a3) |
| 4 | <a id="q4"></a>[Which JavaScript engine does Node.js use?](#a4) |
| 5 | <a id="q5"></a>[What is npm?](#a5) |
| 6 | <a id="q6"></a>[What is package.json?](#a6) |
| 7 | <a id="q7"></a>[What is the difference between dependencies and devDependencies?](#a7) |
| 8 | <a id="q8"></a>[What is the difference between npm install and npm install package-name?](#a8) |
| 9 | <a id="q9"></a>[What is package-lock.json?](#a9) |
| 10 | <a id="q10"></a>[Important npm Commands](#a10) |
| 11 | <a id="q11"></a>[What is a Callback?](#a11) |
| 12 | <a id="q12"></a>[What is Callback Hell?](#a12) |
| 13 | <a id="q13"></a>[What is a Promise? What are its states?](#a13) |
| 14 | <a id="q14"></a>[async/await vs Promise.then()?](#a14) |
| 15 | <a id="q15"></a>[How to handle error in async code?](#a15) |
| 16 | <a id="q16"></a>[How to run multiple async tasks in parallel?](#a16) |
| 17 | <a id="q17"></a>[What is Event Loop? Why needed?](#a17) |
| 18 | <a id="q18"></a>[What is the output of this code?](#a18) |
| 19 | <a id="q19"></a>[Difference between Microtask and Macrotask Queue?](#a19) |
| 20 | <a id="q20"></a>[setTimeout vs setImmediate vs process.nextTick()?](#a20) |
| 21 | <a id="q21"></a>[How to read/write file async and sync?](#a21) |
| 22 | <a id="q22"></a>[Difference between fs.readFile and fs.readFileSync?](#a22) |
| 23 | <a id="q23"></a>[How to append, delete, rename, create folder?](#a23) |
| 24 | <a id="q24"></a>[What are Streams? Why use them?](#a24) |
| 25 | <a id="q25"></a>[How to create HTTP server in Node.js?](#a25) |
| 26 | <a id="q26"></a>[What is req and res? How to handle routes?](#a26) |
| 27 | <a id="q27"></a>[HTTP Methods - GET, POST, PUT, DELETE?](#a27) |
| 28 | <a id="q28"></a>[How to parse query parameters?](#a28) |
| 29 | <a id="q29"></a>[How to send JSON response?](#a29) |
| 30 | <a id="q30"></a>[What is Synchronous vs Asynchronous in Node.js?](#a10) |
---

### <a id="a1"></a>1. What is Node.js?
Node.js is an open-source, cross-platform JavaScript runtime environment that allows JavaScript to run outside the browser.

[⬆ Back to question](#q1)

---

### <a id="a2"></a>2. What is the main difference between JavaScript in the browser and in Node.js?
The language is the same, but the environment differs. The browser is used to control web pages, while Node.js is used for servers, files and scripts.

[⬆ Back to question](#q2)

---

### <a id="a3"></a>3. Is Node.js a programming language?
No. Node.js is a JavaScript runtime environment, not a programming language.

[⬆ Back to question](#q3)

---

### <a id="a4"></a>4. Which JavaScript engine does Node.js use?
Node.js uses the V8 JavaScript engine developed by Google.

[⬆ Back to question](#q4)

### <a id="a5"></a>5. What is npm?
npm stands for Node Package Manager. It is used to install, manage and share packages (libraries) in Node.js projects.

[⬆ Back to question](#q5)

---

### <a id="a6"></a>6. What is package.json?
package.json is a configuration file that contains project information, scripts, dependencies and other details about a Node.js application.

[⬆ Back to question](#q6)

---

### <a id="a7"></a>7. What is the difference between dependencies and devDependencies?
- **dependencies:** Packages required for the application to run in production.
- **devDependencies:** Packages required only during development, such as testing tools and development utilities.

Example:

```bash
npm install express
npm install nodemon --save-dev
```

[⬆ Back to question](#q7)

---

### <a id="a8"></a>8. What is the difference between npm install and npm install package-name?
- `npm install` installs all packages listed in package.json.
- `npm install express` installs the Express package and adds it to dependencies.

[⬆ Back to question](#q8)

---

### <a id="a9"></a>9. What is package-lock.json?
package-lock.json records the exact versions of installed packages and their dependencies. It helps maintain consistent installations across environments.

[⬆ Back to question](#q9)

---

## <a id="a10"></a>10.Important npm Commands

| Command | Purpose |
|---------|---------|
| `npm init` | Creates package.json |
| `npm init -y` | Creates package.json with default values |
| `npm install` | Installs project dependencies |
| `npm install express` | Installs Express |
| `npm install nodemon -D` | Installs Nodemon as a devDependency |
| `npm uninstall express` | Removes Express |
| `npm update` | Updates installed packages |
| `npm list` | Displays installed packages |
| `npm list -g` | Displays globally installed packages |
| `npm start` | Runs the start script |
| `npm run dev` | Runs the dev script |
| `npm -v` | Checks npm version |

### <a id="a11"></a>11. What is a Callback?
A callback is a function passed as an argument that is executed after a task completes. Node follows the error-first pattern `(err, result)`.

```javascript
fs.readFile("file.txt", "utf8", (err, data) => {
  if (err) return console.log("Error", err);
  console.log(data);
});
```

[⬆ Back to question](#q11)

---

### <a id="a12"></a>12. What is Callback Hell?
Nesting many callbacks inside callbacks makes code unreadable. It is also called the Pyramid of Doom.

```javascript
fs.readFile("file1.txt", "utf8", (err, data1) => {
  fs.readFile("file2.txt", "utf8", (err, data2) => {
    fs.readFile("file3.txt", "utf8", (err, data3) => {
      console.log(data1, data2, data3);
    });
  });
});
```

[⬆ Back to question](#q12)

---

### <a id="a13"></a>13. What is a Promise? What are its states?
A Promise is an object representing a future value. It has 3 states: `Pending`, `Fulfilled (Resolved)` and `Rejected`. Use `.then()`, `.catch()` and `.finally()` to handle it.

```javascript
const fs = require("fs");
fs.promises.readFile("file.txt", "utf8")
  .then(data => console.log(data))
  .catch(err => console.log("Error", err))
  .finally(() => console.log("Done"));
```

[⬆ Back to question](#q13)

---

### <a id="a14"></a>14. async/await vs Promise.then()?
async/await makes async code look like sync code, which is easier to read. Use `try-catch` for error handling.

```javascript
const fs = require("fs").promises;

async function readFile() {
  try {
    const data = await fs.readFile("file.txt", "utf8");
    console.log(data);
  } catch (err) {
    console.log("Error", err);
  }
}
readFile();
```

[⬆ Back to question](#q14)

---

### <a id="a15"></a>15. How to handle error in async code?
- **Callback:** check the `err` first parameter.
- **Promise:** use `.catch()`.
- **async/await:** use `try-catch`.

```javascript
try {
  const data = await fs.readFile("file.txt", "utf8");
  console.log(data);
} catch (err) {
  console.error("Error reading file", err.message);
}
```

[⬆ Back to question](#q15)

---

### <a id="a16"></a>16. How to run multiple async tasks in parallel?
Use `Promise.all()`. All tasks run together, which is faster than awaiting them one by one.

```javascript
const [data1, data2] = await Promise.all([
  fs.readFile("file1.txt", "utf8"),
  fs.readFile("file2.txt", "utf8")
]);
```

[⬆ Back to question](#q16)

---

### <a id="a17"></a>17. What is Event Loop? Why needed?
JavaScript is single-threaded and has only one call stack. The Event Loop offloads slow I/O to Web APIs and runs the callback later, when the stack is empty. This enables non-blocking I/O.

[⬆ Back to question](#q17)

---

### <a id="a18"></a>18. What is the output of this code?

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```

**Answer:** `1, 4, 3, 2`

**Explanation:** 1 and 4 are synchronous. 3 is a Microtask (Promise) and runs first. 2 is a Macrotask (setTimeout) and runs last.

[⬆ Back to question](#q18)

---

### <a id="a19"></a>19. Difference between Microtask and Macrotask Queue?
Microtasks have higher priority. Promises and `process.nextTick()` are microtasks. `setTimeout` and I/O callbacks are macrotasks. All microtasks run before the next macrotask.

[⬆ Back to question](#q19)

---

### <a id="a20"></a>20. setTimeout vs setImmediate vs process.nextTick()?
- `process.nextTick()` runs before all microtasks.
- `setImmediate()` runs after I/O events in the macrotask queue.
- `setTimeout(0)` runs after the minimum delay in the macrotask queue.

| Method | Queue | Priority |
|--------|-------|----------|
| `process.nextTick()` | Microtask | Highest |
| `Promise.then()` | Microtask | High |
| `setTimeout()` | Macrotask | Low |
| `setImmediate()` | Macrotask | After I/O |

[⬆ Back to question](#q20)

---

### <a id="a21"></a>21. How to read/write file async and sync?

Async read:

```javascript
fs.readFile("file.txt", "utf8", (err, data) => {
  if (err) console.log(err);
  else console.log(data);
});
```

Sync write:

```javascript
fs.writeFileSync("file.txt", "Hello from Node.js!");
console.log("Written");
```

[⬆ Back to question](#q21)

---

### <a id="a22"></a>22. Difference between fs.readFile and fs.readFileSync?
`readFile` is non-blocking and async. `readFileSync` blocks the thread until it is done. Always prefer async in a server.

[⬆ Back to question](#q22)

---

### <a id="a23"></a>23. How to append, delete, rename, create folder?

```javascript
fs.appendFile("file.txt", "\nNew line", err => console.log(err));
fs.unlink("file.txt", err => console.log("Deleted"));
fs.rename("old.txt", "new.txt", err => console.log("Renamed"));
fs.mkdir("myfolder", err => console.log("Created"));
fs.readdir("myfolder", (err, files) => console.log(files));
```

[⬆ Back to question](#q23)

---

### <a id="a24"></a>24. What are Streams? Why use them?
Streams read and write data in chunks instead of loading the whole file into memory. They are good for large files like video and logs. There are 4 types: Readable, Writable, Duplex and Transform.

```javascript
const readStream = fs.createReadStream("input.txt", "utf8");
const writeStream = fs.createWriteStream("output.txt");

readStream.on("data", chunk => writeStream.write(chunk));
readStream.on("end", () => console.log("Copied"));
```

[⬆ Back to question](#q24)

---

### <a id="a25"></a>25. How to create HTTP server in Node.js?

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Hello from Node.js Server!");
});

server.listen(3000, () => console.log("Running on http://localhost:3000"));
```

[⬆ Back to question](#q25)

---

### <a id="a26"></a>26. What is req and res? How to handle routes?
`req` holds the request details (url, method, headers). `res` is used to send the response. Check `req.url` for routing.

```javascript
if (req.url === "/") res.end("<h1>Home</h1>");
else if (req.url === "/about") res.end("<h1>About</h1>");
else { res.writeHead(404); res.end("Not Found"); }
```

[⬆ Back to question](#q26)

---

### <a id="a27"></a>27. HTTP Methods - GET, POST, PUT, DELETE?
- **GET:** retrieve data
- **POST:** send data
- **PUT:** update the full resource
- **PATCH:** partial update
- **DELETE:** delete data

```javascript
console.log(req.method); // GET, POST, etc.
```

[⬆ Back to question](#q27)

---

### <a id="a28"></a>28. How to parse query parameters?

```javascript
const url = require("url");
const parsedUrl = url.parse(req.url, true);

console.log(parsedUrl.pathname); // /api
console.log(parsedUrl.query);    // { name: "Ayush", age: "21" }
```

[⬆ Back to question](#q28)

---

### <a id="a29"></a>29. How to send JSON response?

```javascript
res.writeHead(200, { "Content-Type": "application/json" });
res.end(JSON.stringify({ message: "Hello", name: "Ayush" }));
```

[⬆ Back to question](#q29)

---

### <a id="a30"></a>30. What is Synchronous vs Asynchronous in Node.js?
Synchronous code blocks execution line by line. `fs.readFileSync()` waits until the file is read. Asynchronous code does not block and runs in the background. `fs.readFile()` lets the next line run immediately.

```javascript
// Synchronous
console.log("Start");
const data = fs.readFileSync("file.txt", "utf8"); // blocks
console.log(data);
console.log("End");
// Output: Start -> data -> End

// Asynchronous
console.log("Start");
fs.readFile("file.txt", "utf8", (err, data) => console.log(data)); // non-blocking
console.log("End");
// Output: Start -> End -> data
```

[⬆ Back to question](#q30)

---


| `npm cache clean --force` | Clears npm cache |
