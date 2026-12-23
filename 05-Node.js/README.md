# Node.js

Node.js is a powerful, open-source JavaScript runtime environment that allows developers to run JavaScript outside the browser. It is widely used for building scalable backend applications, REST APIs, and real-time applications. With its event-driven, non-blocking architecture, Node.js helps developers build fast and efficient server-side applications.

Node.js created by Ryan Dahl in 2009. Now maintained by Node.js Foundation.

## Learning roadmap

1. Introduction to Node.js
   1- What is Node.js?
   2- History and evolution
   3- Key features of Node.js
   4- How Node.js works? (High Level)
   5- JavaScript in the browser vs Node.js
   6- Use cases of Node.js
   7- Advantages and Disadvantages
2. Nodejs architecture
   1- Architecture overview
   2- High level architecture
   3- components of Node.js architecture
   4- Event-driven architecture
   5- Non-Blocking I/O
   6- Single threaded vs Multi threaded
   7- Working flow of Node.js
3. Installation and Environment setup
   1- Prerequisites
   2- Download and Install Node.js
   3- Verify Installation
   4- Running a JS file
   5- Node.js REPL (Read-Evaluate-Print-Loop)
   6- Useful terminal commands
   7- Setting up a project folder
   8- Code editor setup (VS Code)
   9- Quick test
4. Modules in Node.js
   1. What are modules
   2- Types of modules in Node.js
   3- Core modules
   4- Local modules (user defined)
   5- Third party modules (external)
   6- require() function (commonJs)
   7- modules.exports and exports
   8- ES modules(import/export) [modern approach]
   9- CommonJs vs Es modules
   10- Key points
5. NPM (Node Package Manager)
   1. What is NPM
   2. Features of NPM
   3. package.json file
   4. Installing packages
   5. Dependencies vs DevDependencies
   6. package-lock.json
   7. Useful NPM commands
   8. NPM scripts
   9. NPM Registry
6. Build-in modules in Node.js
   1. What are build-in modules
   2. List of common built-in modules
   3. fs module (file system)
   4. Path module
   5. OS module
   6. HTTP modules
   7. events module (EventEmitter)
   8. Summary and important points   
7. Asynchronous programming in Node.js
   1. Synchronous vs Asynchronous
   2. Callbacks in Node.js
   3. Callback Hell
   4. Promises in Node.js
   5. async/await
   6. Error handling in Asynchronous code
   7. Multiple asynchronous operations- practical example
   8. Summary and key points
8. Event loop in Node.js
   1. What is event loop
   2. Why event loop is needed
   3. Components of event loop
   4. Event loop working flow
   5. Call stack
   6. Callback queue (Macrotask queue)
   7. Microtask queue
   8. Execution order example
   9. setTimeout vs setImmediate
   10. process.nextTick() vs Promise.then()
   11. Key points
9. File systems (fs) and streams in Node.js
    1. File system module (fs)
    2. Types of file operation
    3. Reading a file
    4. Writing to a file
    5. Appending to a file
    6. Deleting and renaming a file
    7. Working with directories
    8. Streams in Node.js
    9. Read and write using streams- example
    10. Key points
10. Creating HTTP servers in Node.js
    1. Introduction to HTTP in Node.js
    2. Basic HTTP servers
    3. Request and response object
    4. HTTP methods
    5. Reading URL and query parameters
    6. Sending different response types
    7. Simple API Server- Example
    8. Testing with browser and postman
    9. Key points
    

   - 
6. npm and package.json
   - What is npm?
   - What is package.json?
   - Installing packages
   - Dependencies and devDependencies
7. Node.js Modules
   - Built-in modules
   - Custom modules
   - CommonJS (require)
   - ES Modules (import)
8. Event Loop
   - Synchronous vs asynchronous
   - Callbacks
   - Promises
   - async/await
   - Event loop introduction
9. Localhost and Ports
   - What is localhost?
   - What is an IP address?
   - What is a port?
   - Creating a local server
10. Backend development
   - HTTP and HTTPS
   - Request and response
   - REST APIs
   - Express.js
   - CRUD operations
   - Database and authentication

## What is Node.js?

Node.js is a runtime that lets you run JavaScript outside the browser, mainly on servers. It's built on Chrome's **V8** engine. It isn't a language or a framework. It is used to build scalable, high performance server-side applications.

## What it's used for

- REST APIs and backends
- Real-time apps such as chat, live tracking and games
- Streaming data and files
- Command-line tools and build tools

## Why it's popular

- One language: you can use JavaScript for both frontend and backend.
- Non-blocking I/O: it doesn't sit idle waiting for a database or file, so it can handle many connections at once.
- npm: a huge library of ready-made packages saves development time.

## When not to use it

Heavy CPU work, such as video encoding or large calculations, can block the main thread and delay other requests. Use worker threads for it, or a separate service.

## Why it's important to learn

- It's widely used for backend and full-stack jobs, for example in the MERN stack (MongoDB, Express, React, Node).
- Quick to build with: frameworks like Express make APIs simple.

## How Node.js Works

```mermaid
flowchart TD
    A[JavaScript Code] --> B[Node.js Runtime]
    B --> C["V8 Engine<br/>(Executes JS code)"]
    B --> D["libuv<br/>(Handles async I/O and event loop)"]
    D --> E["Operating System<br/>(Network, File System, etc)"]
    C --> E
```

## Key features of Node.js

1. JavaScript runtime- Run JS outside browser.
2. Open source- Free to use and large community.
3. Event driven- Handles multiple requests efficiently.
4. Non-blocking I/O- Performs I/O operations.
5. Single threaded- Uses event loop for concurrency.
6. Cross platform- Works on windows, macOS, Linux.
7. Rich ecosystem- Large number of packages(NPM)
   
## JavaScript in the browser vs Node.js

Both use the same JavaScript language. The difference is the environment, which gives different tools: the browser works with web pages, while Node.js works with computer or server.

|Browser JavaScript|Node.js|
|------------------|-------|
|Runs in the browser|Runs outside the browser|
|Can access the DOM|Has no browser DOM by default|
|Uses the window object|Uses Node.js APIs|
|Used for frontend development|Used for backend development|
|Can handle the UI|Can handle server operations|

## Advantages of Node.js
- **One language:** JavaScript can be used for both frontend and backend.
- **Fast execution:** The V8 engine compiles JavaScript into machine code.
- **Non-blocking I/O:** It can handle many connections efficiently.
- **Large package ecosystem:** npm saves development time.
- **Good for real-time apps:** It suits chat, live tracking and notifications.
- **Cross-platform:** It runs on Windows, macOS and Linux.

## Disadvantages of Node.js
- **Weak for CPU-heavy work on the main thread:** Long calculations block other requests. Worker threads can help.
- **Asynchronous code can be harder:** Nested callbacks become messy, though `async/await` makes code cleaner.
- **Package quality varies:** Some packages are poorly maintained or have security risks.
- **Unhandled errors can crash the app:** Errors need careful handling.
- **Dynamic typing:** Type mistakes may appear only while running. TypeScript helps catch them earlier.

| Good for | Less suitable for |
|---|---|
| REST APIs | Video encoding |
| Chat and real-time apps | Heavy image processing |
| Streaming | Large mathematical calculations |

## Nodejs Architecture

Node.js architecture uses a single-threaded, event-driven, non-blocking I/O model built on Google Chrome's V8 engine and the C/C++ library libuv. This design lets Node.js handle thousands of concurrent network connections using minimal memory and without creating a new operating system thread for every request

- Main Components

   | Component | Role |
   |---|---|
   | V8 | Runs JavaScript code |
   | Node.js APIs | Provide features such as `fs` and `http` |
   | libuv | Handles asynchronous I/O |
   | Thread pool | Runs tasks such as file operations in the background |
   | Event loop | Runs callbacks when tasks are ready |

## What is npm?
npm (Node Package Manager) is used to install and manage packages (reusable code). It is included with the Node.js installer.

## What is package.json?
`package.json` is the project's information file. It stores the name, version, scripts and required packages.

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

## dependencies vs devDependencies

| dependencies | devDependencies |
|---|---|
| Needed for the app to run | Needed only during development |
| Example: `express` | Example: `nodemon` |
| `npm install express` | `npm install -D nodemon` |

## Common npm Commands

| Command | Use |
|---|---|
| `npm init -y` | Create `package.json` |
| `npm install` | Install all listed packages |
| `npm install <name>` | Install a package |
| `npm install -D <name>` | Install a development package |
| `npm install -g <name>` | Install a package globally |
| `npm uninstall <name>` | Remove a package |
| `npm update` | Update packages within allowed versions |
| `npm list` | Show installed packages |
| `npm run <script>` | Run a script, e.g. `npm run dev` |

## Example

```bash
npm init -y
npm install express
npm install -D nodemon
```

**Code explanation:** The first command creates `package.json`. The next two install Express as a dependency and nodemon as a development dependency.

## package-lock.json and node_modules
- `package-lock.json` records the exact installed versions. Upload it to GitHub.
- `node_modules` contains the installed packages. Do not upload it; add it to `.gitignore`.

