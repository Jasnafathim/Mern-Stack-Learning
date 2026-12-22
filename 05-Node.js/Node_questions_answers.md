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
| `npm cache clean --force` | Clears npm cache |
