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

## 1. String
A String is used to store text or characters.

We can write strings using:

- Single quotes ' '
- Double quotes " "
- Backticks ` `
  
```js
let name = "John";
let city = 'Kochi';
let message = `Hello World`;

console.log(name);
console.log(city);
console.log(message);
```
Output:

```bash
John
Kochi
Hello World
```

## 2. Number

A Number is used to store numerical values.

JavaScript uses the same Number data type for integers and decimal numbers.

Example

```js
let age = 25;
let price = 99.50;
let temperature = -10;

console.log(age);
console.log(price);
console.log(temperature);
```

### Mathematical Operations

```js
let a = 10;
let b = 5;

console.log(a + b); // Addition: 15
console.log(a - b); // Subtraction: 5
console.log(a * b); // Multiplication: 50
console.log(a / b); // Division: 2
console.log(a % b); // Modulus: 0
```

### Special Number Values

```js
console.log(Infinity);
console.log(-Infinity);
console.log(NaN);
```

- Infinity: Represents infinity.

- NaN: Not a Number (invalid numeric result).

Real-world use: Age, price, marks, salary, calculations and quantities.

## 3. BigInt

BigInt is used to store very large integers that cannot be safely represented by the regular Number type.

The maximum safe integer in JavaScript is:

```js
9007199254740991
```

To create a BigInt, add n at the end of the number.

Example

```js
let normalNumber = 9007199254740991;

let bigNumber = 9007199254740991000n;

console.log(normalNumber);
console.log(bigNumber);
```

You can perform mathematical operations:

```js
let a = 10000000000000000n;
let b = 20000000000000000n;

console.log(a + b);
```

Output

```bash
30000000000000000n
```

Important: We cannot directly mix BigInt and Number in arithmetic operations.

```js
let a = 10n;
let b = 20;

// Error
console.log(a + b);
```

Real-world use: Large integer calculations, identifiers and large counters.

## 4. Boolean

Boolean has only two possible values:

- true
- false

It is mainly used for decision-making and conditions.

Example

```js
let isLoggedIn = true;
let isAdmin = false;

console.log(isLoggedIn);
console.log(isAdmin);
```

Using Boolean in Conditions

```js
let age = 20;

if (age >= 18) {
    console.log("You are eligible");
} else {
    console.log("You are not eligible");
}
```

Output

```bash
You are eligible
```

Real-world use: Login status, payment status, user permissions and checking conditions.

## 5. Undefined

Undefined means a variable has been declared but no value has been assigned to it.

Example

```js
let name;

console.log(name);
```

Output

```bash
undefined
```

Another example:

```js
let age = undefined;

console.log(age);
```
Output

```bash
Undefined in Objects
```

JavaScript returns undefined when accessing a property that does not exist.

```js
let student = {
    name: "John"
};

console.log(student.age);
```

Output

```bash
undefined
```

Real-world use: Checking whether a variable or property has been assigned a value.

## 6. Null

Null represents an intentional absence of a value.

In simple words, We use null when we want to indicate that a variable currently has no value.

Example

```js
let user = null;

console.log(user);
```

Output

```bash
null
```

### Updating Null

```bash
let user = null;

user = "John";

console.log(user);
```

Output

```bash
John
```

### Difference Between Undefined and Null

| Undefined | Null |
|---|---|
| Value is not assigned | Intentionally empty |
| Usually assigned by JavaScript | Usually assigned by developer |
| Represents a missing value | Represents an empty value |

### Important JavaScript Behavior

```js
console.log(typeof undefined);
// undefined

console.log(typeof null);
// object
```

Note: typeof null returns "object" because of a historical JavaScript behavior. However, null is a primitive data type.

## 7. Symbol

Symbol is used to create unique identifiers.

Even if two Symbols have the same description, they are always different.

Example

```js
let id1 = Symbol("id");
let id2 = Symbol("id");

console.log(id1 === id2);
```

Output

```bash
false
```

### Symbol in Objects

```bash
let user = {};

let id = Symbol("id");

user[id] = 101;

console.log(user[id]);
```

Output

```bash
101
```

Real-world use: Creating unique object property keys and avoiding accidental property name conflicts.

## 8. Object

An Object is used to store multiple values in key-value pairs.

Example

```js
let student = {
    name: "John",
    age: 21,
    city: "Kochi",
    isPassed: true
};

console.log(student);
```

Output

```bash
{
    name: "John",
    age: 21,
    city: "Kochi",
    isPassed: true
}
```

### Accessing Object Properties

```js
console.log(student.name);
console.log(student.age);
console.log(student.city);
```

Output

```bash
John
21
Kochi
```

### Updating Object Properties

```js
student.age = 22;

console.log(student.age);
```

Output

```bash
22
```

Real-world use: User profiles, employee details, product information and database records.

## 9. Array

- An Array is a special type of object used to store multiple values in an ordered collection.
- Arrays are created using square brackets [].
- Array indexing starts from 0.
- Arrays can store different data types.
- Arrays are mutable (we can modify their values).

Example

```bash
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits);
```
Output

```bash
["Apple", "Banana", "Mango"]
```

### Accessing Array Elements

Array indexing starts from 0. We can access array elements using their index.

```js
console.log(fruits[0]); // Apple
console.log(fruits[1]); // Banana
console.log(fruits[2]); // Mango
```

- Adding Elements

Adds an element at the end.

```js
fruits.push("Orange");

console.log(fruits);
```

- Removing the Last Element

```js
fruits.pop();

console.log(fruits);
```

- Finding Array Length

```js
console.log(fruits.length);
```

- Checking Whether a Value Is an Array
  
```js
console.log(Array.isArray(fruits));
```
Output

```bash
true
```
- Adds an element at the beginning

```js
fruits.unshift("Apple");

console.log(fruits);
```

Output

```bash
["Apple", "Banana", "Mango"]
```

- Removes the first element

```js
fruits.shift();

console.log(fruits);
```

Output

```bash
["Banana", "Mango"]
```

- Checks whether an element exists

```js
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.includes("Apple"));
```

Output

```bash
true
```

- Returns the index of an element

```js
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.indexOf("Banana"));
```

Output

```bash
1
```

- Returns a portion of an array without modifying the original array

```js
let numbers = [10, 20, 30, 40, 50];

console.log(numbers.slice(1, 4));
```

Output

```bash
[20, 30, 40]
```

- Adds, removes or replaces elements in the original array

```js
let fruits = ["Apple", "Banana", "Mango"];

fruits.splice(1, 1, "Orange");

console.log(fruits);
```

Output

```bash
["Apple", "Orange", "Mango"]
```

- Converts array elements into a string

```js
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.join(", "));
```

Output

```bash
Apple, Banana, Mango
```

Real-world use: Shopping cart items, student lists, product lists and collections of data.

10. Function

A Function is a reusable block of code that performs a particular task.

We write code inside a function and execute it by calling the function.

- Function Declaration

```js
function greet() {
    console.log("Hello World");
}

greet();
```

Output

```bash
Hello World
```

- Function with Parameters

```js
function add(a, b) {
    console.log(a + b);
}

add(10, 20);
```

Output

```bash
30
```

- Function with Return

```js
function multiply(a, b) {
    return a * b;
}

let result = multiply(5, 4);

console.log(result);
```

Output

```bash
20
```

### Arrow Function

```js
const greet = () => {
    console.log("Hello");
};

greet();
```

Real-world use: Login functions, calculations, form validation, API calls and reusable operations.

11. typeof Operator

JavaScript provides the typeof operator to identify the type of a value.

Example

```js
console.log(typeof "Hello");       // string
console.log(typeof 100);           // number
console.log(typeof 100n);          // bigint
console.log(typeof true);          // boolean
console.log(typeof undefined);     // undefined
console.log(typeof null);           // object
console.log(typeof Symbol());      // symbol

console.log(typeof {});             // object
console.log(typeof []);             // object
console.log(typeof function(){});   // function
```

### Important Points

typeof null returns "object".

typeof [] returns "object".

typeof function() {} returns "function".

To check whether a value is an array, use:

```js
let fruits = ["Apple", "Mango"];

console.log(Array.isArray(fruits));
```

Output

```bash
true
```

## JavaScript Data Types – Quick Revision

| Data Type | Example | Purpose |
|---|---|---|
| String | `"Hello"` | Store text |
| Number | `100` | Store numbers |
| BigInt | `100n` | Store large integers |
| Boolean | `true` | Store true/false |
| Undefined | `undefined` | Unassigned value |
| Null | `null` | Intentional empty value |
| Symbol | `Symbol("id")` | Unique identifier |
| Object | `{ name: "John" }` | Store key-value data |
| Array | `[10, 20, 30]` | Store collections |
| Function | `function greet() {}` | Reusable code |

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
