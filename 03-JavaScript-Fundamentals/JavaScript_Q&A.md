
# JavaScript Interview Questions & Answers

## Questions

| No. | Question |
|---|---|
| <a id="q1"></a>1 | [What are the Key Features of JavaScript?](#a1) |
| <a id="q2"></a>2 | [Where is JavaScript Used?](#a2) |
| <a id="q3"></a>3 | [Why use JavaScript?](#a3) |
| <a id="q4"></a>4 | [What is the difference between `==` and `===`?](#a4) |
| <a id="q5"></a>5 | [What is `typeof` used for?](#a5) |
| <a id="q6"></a>6 | [What does `5 + '2'` give?](#a6) |
| <a id="q7"></a>7 | [When do we use `if-else if-else`?](#a7) |
| <a id="q8"></a>8 | [Why use `switch` instead of `if-else`?](#a8) |
| <a id="q9"></a>9 | [What is the ternary operator?](#a9) |
| <a id="q10"></a>10 | [Difference between `for` and `while`?](#a10) |
| <a id="q11"></a>11 | [What does `break` do?](#a11) |
| <a id="q12"></a>12 | [What does `continue` do?](#a12) |
| <a id="q13"></a>13 | [Does `do...while` run at least once?](#a13) |
| <a id="q14"></a>14 | [What is a function?](#a14) |
| <a id="q15"></a>15 | [Difference between parameters and arguments?](#a15) |
| <a id="q16"></a>16 | [What happens if a function has no `return`?](#a16) |
| <a id="q17"></a>17 | [What is an arrow function?](#a17) |
| <a id="q18"></a>18 | [What is a rest parameter?](#a18) |
| <a id="q19"></a>19 | [What is the index of the first element in an array?](#a19) |
| <a id="q20"></a>20 | [`push()` vs `pop()`?](#a20) |
| <a id="q21"></a>21 | [`map()` vs `forEach()`?](#a21) |
| <a id="q22"></a>22 | [What does `filter()` do?](#a22) |
| <a id="q23"></a>23 | [What does `reduce()` do?](#a23) |
| <a id="q24"></a>24 | [How to access an object property?](#a24) |
| <a id="q25"></a>25 | [When to use bracket notation?](#a25) |
| <a id="q26"></a>26 | [What does `this` mean in an object method?](#a26) |
| <a id="q27"></a>27 | [`JSON.stringify()` vs `JSON.parse()`?](#a27) |
| <a id="q28"></a>28 | [How to select an element by id?](#a28) |
| <a id="q29"></a>29 | [`textContent` vs `innerHTML`?](#a29) |
| <a id="q30"></a>30 | [How to add a click event?](#a30) |
| <a id="q31"></a>31 | [What does `preventDefault()` do?](#a31) |
| <a id="q32"></a>32 | [What is a Promise?](#a32) |
| <a id="q33"></a>33 | [`async/await` vs `.then()`?](#a33) |

---

## Answers

<a id="a1"></a>
**Q1. What are the Key Features of JavaScript?**

- Lightweight and easy to learn.
- Interpreted (no need to compile).
- Dynamic typing (variable type can change).
- Object-based and prototype-based.
- Event-driven and asynchronous.
- Cross-platform (runs on all major browsers).
- Supports functional, procedural and object-oriented programming styles.

[⬆️ Back to Q1](#q1)

<a id="a2"></a>
**Q2. Where is JavaScript Used?**

- Frontend web development (UI interactions).
- Backend development (Node.js).
- Mobile app development (React Native).
- Desktop applications (Electron).
- Game development (Web games).
- Browser extensions.
- AI/ML in web (TensorFlow.js).

[⬆️ Back to Q2](#q2)

<a id="a3"></a>
**Q3. Why use JavaScript?**

- Makes web pages interactive.
- Can update content without reloading.
- Can handle user interactions (click, input, etc.).
- Widely supported in all modern browsers.
- Used in frontend, backend (Node.js), mobile apps, desktop apps, etc.
- Large community and lots of libraries and frameworks.

[⬆️ Back to Q3](#q3)

<a id="a4"></a>
**Q4. What is the difference between `==` and `===`?**

A: `==` checks only value with type conversion, `===` checks value + type. Ex: `5 == '5'` is true, `5 === '5'` is false.

[⬆️ Back to Q4](#q4)

<a id="a5"></a>
**Q5. What is `typeof` used for?**

A: It returns the data type of a value. Ex: `typeof 5` gives `"number"`.

[⬆️ Back to Q5](#q5)

<a id="a6"></a>
**Q6. What does `5 + '2'` give?**

A: `'52'` because `+` with a string does concatenation.

[⬆️ Back to Q6](#q6)


<a id="a7"></a>
**Q7. When do we use `if-else if-else`?**

A: When there are multiple conditions to check one by one.

[⬆️ Back to Q7](#q7)

<a id="a8"></a>
**Q8. Why use `switch` instead of `if-else`?**

A: When comparing one value against many fixed values, `switch` is cleaner.

[⬆️ Back to Q8](#q8)

<a id="a9"></a>
**Q9. What is the ternary operator?**

A: Short form of if-else. Ex: `age >= 18 ? "Adult" : "Minor"`.

[⬆️ Back to Q9](#q9)

<a id="a10"></a>
**Q10. Difference between `for` and `while`?**

A: Use `for` when you know the number of iterations, `while` when you don't.

[⬆️ Back to Q10](#q10)

<a id="a11"></a>
**Q11. What does `break` do?**

A: Exits the loop completely.

[⬆️ Back to Q11](#q11)

<a id="a12"></a>
**Q12. What does `continue` do?**

A: Skips the current iteration and goes to the next one.

[⬆️ Back to Q12](#q12)

<a id="a13"></a>
**Q13. Does `do...while` run at least once?**

A: Yes, the condition is checked after the first run.

[⬆️ Back to Q13](#q13)

<a id="a14"></a>
**Q14. What is a function?**

A: A reusable block of code that performs a specific task.

[⬆️ Back to Q14](#q14)

<a id="a15"></a>
**Q15. Difference between parameters and arguments?**

A: Parameters are placeholders in definition, arguments are actual values passed during call.

[⬆️ Back to Q15](#q15)

<a id="a16"></a>
**Q16. What happens if a function has no `return`?**

A: It returns `undefined`.

[⬆️ Back to Q16](#q16)

<a id="a17"></a>
**Q17. What is an arrow function?**

A: Shorter ES6 syntax using `=>`, Ex: `const square = n => n * n`.

[⬆️ Back to Q17](#q17)

<a id="a18"></a>
**Q18. What is a rest parameter?**

A: `...nums` collects all arguments into an array.

[⬆️ Back to Q18](#q18)

<a id="a19"></a>
**Q19. What is the index of the first element in an array?**

A: `0`.

[⬆️ Back to Q19](#q19)

<a id="a20"></a>
**Q20. `push()` vs `pop()`?**

A: `push()` adds at end, `pop()` removes from end.

[⬆️ Back to Q20](#q20)

<a id="a21"></a>
**Q21. `map()` vs `forEach()`?**

A: `map()` returns a new array, `forEach()` just runs code for each element.

[⬆️ Back to Q21](#q21)

<a id="a22"></a>
**Q22. What does `filter()` do?**

A: Returns a new array with elements that pass a condition.

[⬆️ Back to Q22](#q22)

<a id="a23"></a>
**Q23. What does `reduce()` do?**

A: Reduces array to a single value, like a sum.

[⬆️ Back to Q23](#q23)

<a id="a24"></a>
**Q24. How to access an object property?**

A: Using dot notation `obj.name` or bracket notation `obj["name"]`.

[⬆️ Back to Q24](#q24)

<a id="a25"></a>
**Q25. When to use bracket notation?**

A: When key has spaces or is stored in a variable.

[⬆️ Back to Q25](#q25)

<a id="a26"></a>
**Q26. What does `this` mean in an object method?**

A: It refers to the current object.

[⬆️ Back to Q26](#q26)

<a id="a27"></a>
**Q27. `JSON.stringify()` vs `JSON.parse()`?**

A: `stringify` converts object to string, `parse` converts string back to object.

[⬆️ Back to Q27](#q27)

<a id="a28"></a>
**Q28. How to select an element by id?**

A: `document.getElementById("id")`.

[⬆️ Back to Q28](#q28)

<a id="a29"></a>
**Q29. `textContent` vs `innerHTML`?**

A: `textContent` changes only text, `innerHTML` can add HTML tags.

[⬆️ Back to Q29](#q29)

<a id="a30"></a>
**Q30. How to add a click event?**

A: `element.addEventListener("click", () => { ... })`.

[⬆️ Back to Q30](#q30)

<a id="a31"></a>
**Q31. What does `preventDefault()` do?**

A: Stops the default action, like page reload on form submit.

[⬆️ Back to Q31](#q31)

<a id="a32"></a>
**Q32. What is a Promise?**

A: An object representing future success or failure of an async task. States: pending, fulfilled, rejected.

[⬆️ Back to Q32](#q32)

<a id="a33"></a>
**Q33. `async/await` vs `.then()`?**

A: Both handle promises. `async/await` looks like normal synchronous code and is easier to read.

[⬆️ Back to Q33](#q33)
