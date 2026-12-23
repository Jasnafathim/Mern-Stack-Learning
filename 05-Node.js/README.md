# Node.js

Node.js is a powerful, open-source JavaScript runtime environment that allows developers to run JavaScript outside the browser. It is widely used for building scalable backend applications, REST APIs, and real-time applications. With its event-driven, non-blocking architecture, Node.js helps developers build fast and efficient server-side applications.

Node.js created by Ryan Dahl in 2009. Now maintained by Node.js Foundation.

## Learning roadmap

Here is the order I recommend:

1. Node.js fundamentals
   - What is Node.js?
   - JavaScript in the browser vs Node.js   
   - Nodejs architecture
2. npm and package.json
   - What is npm?
   - What is package.json?
   - Installing packages
   - Dependencies and devDependencies
3. Node.js Modules
   - Built-in modules
   - Custom modules
   - CommonJS (require)
   - ES Modules (import)
4. Event Loop
   - Synchronous vs asynchronous
   - Callbacks
   - Promises
   - async/await
   - Event loop introduction
5. Localhost and Ports
   - What is localhost?
   - What is an IP address?
   - What is a port?
   - Creating a local server
6. Backend development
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

