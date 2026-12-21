# JavaScript Fundamentals

JavaScript (JS) is a high-level programming language mainly used to make websites interactive and dynamic. It handles functionality such as button clicks, form validation, animations, and updating webpage content. It is also used for backend development through Node.js, making it possible to build full-stack applications.

## What Can JavaScript Do?

- JavaScript is the programming language of the web.
- It can calculate, manipulate and validate data.
- It can update and change both HTML and CSS.

JavaScript works with HTML to display dynamic and interactive webpages.

# JavaScript Variables

A variable is a named container that stores a value.

```js
let age = 20; // "age" is the variable, 20 is the value
```

## let, const and var

- **`const`**: the variable can't be reassigned. Use it by default.
- **`let`**: the value can be changed later. It works only inside its `{ }` block.
- **`var`**: the old way. It ignores blocks and allows redeclaring, so avoid it.

```js
const country = "India";
let score = 10;
score = 20;
var city = "Kochi";
```

## Data types

A data type tells what kind of value a variable holds, and so what you can do with it.

```js
let price = 50;       // Number
let item = "Pen";     // String
console.log(price * 2);          // 100
console.log(item.toUpperCase()); // PEN
console.log(typeof price);       // number
```

JavaScript is dynamically typed: you don't state the type, and it is decided by the value.

There are two main categories: **primitive** and **non-primitive**.

### 1. Primitive

A primitive is a single, simple value. It can't be changed in place, and copying it creates a separate value.

| Type | Stores | Example |
|---|---|---|
| String | text | `let name = "Asha";` |
| Number | numbers | `let age = 20;` |
| BigInt | very large integers | `let big = 123n;` |
| Boolean | true or false | `let pass = true;` |
| Undefined | no value given yet | `let x;` |
| Null | intentionally empty | `let y = null;` |
| Symbol | unique identifier | `let id = Symbol();` |

### 2. Non-primitive

A non-primitive (object) can hold many values or code. It can be changed in place, and copying it shares the same object.

| Type | Stores | Example |
|---|---|---|
| Object | key-value pairs | `let car = { color: "red" };` |
| Array | ordered list | `let nums = [1, 2, 3];` |
| Function | reusable code | `function hi() { return "Hi"; }` |

Arrays and functions are special kinds of objects.

## Types

A type is the kind of value you're working with.

- **Primitive** (single value): String, Number, BigInt, Boolean, Undefined, Null, Symbol
- **Non-primitive** (objects): Object, Array, Function

```js
let name = "Asha";    // String
let age = 20;         // Number
let marks = [80, 90]; // Array
```

## Conditionals

Conditionals run different code depending on whether something is true.

```js
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

Use `else if` for more cases, `switch` to match one value against several options, and `condition ? a : b` for a short either-or.

## Loops

Loops repeat code.

- **`for`**: when you know how many times to repeat
- **`while`**: repeats while a condition is true
- **`do...while`**: runs at least once
- **`for...of`**: goes through each item of an array or string

```js
for (let i = 1; i <= 3; i++) console.log(i); // 1 2 3

let n = 3;
while (n > 0) { console.log(n); n--; }       // 3 2 1

let k = 0;
do { console.log(k); k++; } while (k < 2);   // 0 1

for (const m of marks) console.log(m);       // 80 90
```

## Functions

A function is a reusable block of code. It can take inputs (parameters) and give back a result (`return`).

```js
function add(a, b) {
  return a + b;
}

const square = (x) => x * x; // arrow function

console.log(add(2, 3)); // 5
console.log(square(4)); // 16
```
