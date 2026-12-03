## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | ... | ... |
| C2 | ... | ... |
| C3 | ... | ... |
| C4 | ... | ... |
| C5 | ... | ... |
| Order of D1 to D5 
D2: round 1
D3: round 2
D5: this runs first
D4: this runs later      
## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?
Answer:
G2 used spread (...) to create a separate copy of the original object, so changing the copy did not affect the original. G3 used assignment, so both variables referred to the same object.

2. Why is F2 undefined, and how would you fix it?
Answer:
F2 is undefined because arrow functions do not have their own this. We can fix it by using a normal method instead of an arrow function.

3. When is ?? better than || ?
Answer:
?? is better when we want to keep valid values like 0 or "" instead of replacing them with a default value. It only replaces null or undefined.

4. Which error name did JSON.parse produce for single-quoted text?
Answer:
It produced a SyntaxError because JSON requires double quotes instead of single quotes.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
Answer:
JSON.stringify() converts an object into a text string so it can be saved in localStorage. JSON.parse() converts that text back into a JavaScript object when we load it.

