# Task 1 - Section C Predictions

C1 = 101
C2 = 102
C3 = 1
C4 = true
C5 = false
## this

The read function returns undefined because arrow functions do not have their own this. It should be written as a short method so this refers to the broken object.

## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?
   G2 creates a separate copy using spread, while G3 refers to the same original object.

2. Why is F2 undefined, and how would you fix it?
   Arrow functions do not have their own this. I would use a normal object method instead.

3. When is ?? better than ||?
   ?? is better when 0 or false is a valid value and I only want a default for null or undefined.

4. Which error name did JSON.parse produce for single-quoted text?
   SyntaxError.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
   JSON.stringify converts an object into text, and JSON.parse converts that text back into an object.

   Sorting the original array changes its order, so we use [...records] to create a copy and protect the original data.

   ## Storage and security

1. Why did the hostile record not appear?
The hostile record did not appear because the website validates saved records when loading data. Invalid records are filtered out.

2. Which two defences protected you?
- Validating data on load prevents invalid records from being displayed.
- Using textContent displays user input as plain text instead of executing HTML.

3. Why is validating on the client alone never enough?
Client-side validation can be bypassed by users. The server must also validate data to protect the application.


## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | Function returned undefined | Missing return statement | Added return |
| 2 | Numbers sorted incorrectly | Default sort uses alphabetical order | Added numeric comparison |
| 3 | 50% was not passing | Used > instead of >= | Changed to >= |
| 4 | Total gave an incorrect result | Loop went one step too far | Changed <= to < |
| 5 | Average of empty array crashed | Reduce had no initial value | Added empty-array check and initial value |
| 6 | Wrong item was removed | Used assignment instead of comparison | Used !== |
| 7 | Cheap names were not returned | Used forEach instead of map | Changed to map |
| 8 | Original record was changed | Both variables shared the same object | Used object spread to make a copy |
| 9 | Invalid JSON crashed the function | JSON.parse threw an error | Added try/catch |
| 10 | Invalid course code was accepted | Regex had no start/end anchors | Added ^ and $ |
