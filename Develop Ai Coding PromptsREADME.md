# Develop AI Coding Assistant Prompts

## What I Did
In this task, I created and tested structured AI prompts for **code generation**, **debugging**, and **unit testing** while following secure and reliable coding practices.

### 1. Code Generation Prompt
> Act as a senior Python developer. Write a function `calculate_average(scores: list[float]) -> float` that returns the average rounded to 2 decimal places.
> - Use only built-in Python features.
> - Raise a `ValueError` if the list is empty or contains non-numeric values.
> - Provide: (1) commented code, (2) a brief explanation, and (3) `unittest` unit tests covering normal inputs, empty lists, and invalid values.

### 2. Debugging Prompt
> Act as a JavaScript debugger. The function below returns `{ food: NaN }` instead of `{ food: 200 }` when given `[{ category: "food", amount: 120 }, { category: "food", amount: 80 }]`:
> ```javascript
> function sumByCategory(items) {
>   const totals = {};
>   for (const item of items) {
>     totals[item.category] += Number(item.amount);
>   }
>   return totals;
> }
> ```
> Explain why `NaN` occurs, provide the fixed code, and include basic test cases.

### 3. Unit Test Prompt
> Act as a QA engineer. Write `pytest` unit tests for a password validation function `is_strong_password(password: str) -> bool` covering minimum length (7 vs. 8 characters), missing uppercase/lowercase/digit/special characters, empty strings, and valid passwords without using real credentials.

---

## What I Learned
- **Clear specs give better code:** Mentioning the language, inputs, outputs, and edge cases helps AI generate accurate, clean code on the first try.
- **Always ask for tests and explanations:** Requesting unit tests alongside code makes it easy to verify logic instead of blindly trusting AI output.
- **Better debugging with exact errors:** Sharing minimal code with the exact error behavior helps pinpoint bugs quickly (like `undefined + number` resulting in `NaN`).
- **Keep prompts secure:** Never include API keys, passwords, or private secrets inside prompts, and always review and test AI-generated code before using it.
