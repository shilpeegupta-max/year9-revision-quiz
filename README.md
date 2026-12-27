# Year 9 Revision Quiz

Interactive multiple-choice revision quiz for the Year 9 January core exams
(English, Maths, Biology, Chemistry, Physics).

- One question at a time with instant feedback and a short explanation
- English levels are based on Roald Dahl's *Lamb to the Slaughter* (AQA Language Paper 1 skills)
- Avatar Studio: unlocks after clearing Level 2 in any subject; every further level unlocks new hair, hats, pets, backgrounds and subject badges
- Several question sets per subject; finishing a set unlocks the next
- Best scores are saved in the browser, so progress is kept per device
- Works on phones, tablets and laptops – no install needed

## Adding more questions

All questions live in the `QUESTION_BANK` block near the top of `index.html`.
Each subject is a list of sets; append a new `{name: "Set 3 – …", questions: [...]}`
object to a subject's list and it appears in the app automatically.

Question format:

```js
{t:"Topic", q:"Question text?", o:["Option A","Option B","Option C","Option D"], a:1, e:"Explanation shown after answering."}
```

`a` is the zero-based index of the correct option in `o`.
