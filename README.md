# Specificity-reinforcement-v01
This was a small project built to solidify my understanding of specificty.

CSS Specificity Lab

Why I Built This

I decided not to move on from CSS Specificity immediately after studying it.

Instead, I built a small experiment designed to force myself to predict which CSS rule would win before checking the browser.

The goal wasn't to practice writing HTML or CSS. I already know the basics.

The goal was to test whether I could actually apply specificity when multiple rules compete.

My learning process is:

«Learn → Understand the core → Quiz → Build → Predict → Test → Document → Move on»

The process is slower, but I believe it gives me a stronger foundation.

---

What I Studied

The main specificity system:

ID → CLASS / PSEUDO-CLASS / ATTRIBUTE → ELEMENT

Examples:

#hero          → (1,0,0)
.card          → (0,1,0)
p              → (0,0,1)
.card p        → (0,1,1)

I also studied several special pseudo-classes that initially made the topic much more confusing:

- ":where()"
- ":is()"
- ":not()"
- ":has()"
- CSS nesting
- Inline styles
- Specificity vs the wider CSS cascade

---

The Parts That Confused Me

The biggest difficulty was realizing that specificity isn't always calculated by simply counting everything I can see.

":where()"

This was straightforward once I understood the core:

«":where()" targets what is inside its brackets but contributes zero specificity.»

:where(.card p)

Specificity:

(0,0,0)

---

":is()"

My simplest definition:

«":is()" targets whatever matches what's in the brackets.»

The important specificity rule:

«":is()" uses the strongest complete argument inside its brackets.»

For example:

.card:is(#card, .menu, p)

Inside ":is()":

#card → (1,0,0)
.menu → (0,1,0)
p     → (0,0,1)

The strongest argument is:

(1,0,0)

Then ".card" contributes its own:

(0,1,0)

Final:

(1,1,0)

One important lesson was that comma-separated arguments are alternatives.

But:

:is(#card .menu p)

is one complete argument, so the entire selector chain is calculated:

#card .menu p → (1,1,1)

---

":not()"

My simplest definition:

«":not()" targets everything but excludes what's in its brackets.»

Example:

button:not(.disabled)

This targets buttons that aren't disabled.

For specificity, ":not()" behaves similarly to ":is()":

«It uses the strongest complete argument inside its brackets.»

---

":has()"

My simplest definition:

«":has()" targets an element if it has what's inside its brackets.»

Example:

.card:has(img)

This means:

«Target ".card" if it contains an image.»

Its specificity also follows the same basic rule as ":is()" and ":not()".

---

CSS Nesting

I learned that nesting does not magically remove specificity.

Example:

.card {
  & .description {
    font-size: 18px;
  }
}

This effectively represents:

.card .description

Specificity:

.card        → (0,1,0)
.description → (0,1,0)

Total        → (0,2,0)

When a parent selector list is involved, the strongest parent specificity participates, and the nested selector contributes its own specificity.

---

The Experiment

I created a small page containing:

- Cards
- Headings
- Paragraphs
- Primary buttons
- Secondary buttons
- Disabled buttons
- A card containing an image

Then I deliberately created competing CSS rules.

The important part was that I predicted the result before checking the browser.

---

Experiment 1 — Basic Specificity

p {
  color: blue;
}

.card p {
  color: red;
}

Prediction:

"red" wins.

Reason:

p       → (0,0,1)
.card p → (0,1,1)

The second selector is more specific.

Result:

Red wins.

---

Experiment 2 — ":is()"

.card :is(.primary, .secondary) {
  border: 3px solid green;
}

The strongest argument inside ":is()" is:

.primary → (0,1,0)
.secondary → (0,1,0)

Then ".card" contributes:

(0,1,0)

Final:

(0,2,0)

Result:

Primary and secondary buttons receive the green border.

---

Experiment 3 — ":not()"

.button:not(.disabled) {
  opacity: 1;
}

.button.disabled {
  opacity: 0.5;
}

Both have:

(0,2,0)

Therefore specificity is tied.

The later rule wins through order of appearance.

Result:

Disabled button gets "opacity: 0.5".

---

Experiment 4 — ":where()"

:where(.card p) {
  margin-bottom: 30px;
}

.card p {
  margin-bottom: 10px;
}

":where()" contributes zero specificity.

Therefore:

:where(.card p) → (0,0,0)
.card p         → (0,1,1)

Result:

10px wins.

---

Experiment 5 — ":has()"

.card:has(img) {
  border: 5px solid purple;
}

.card {
  border: 2px solid black;
}

Specificity:

.card:has(img) → (0,1,1)
.card          → (0,1,0)

Result:

The card containing the image gets the purple border.

---

Experiment 6 — CSS Nesting

.card {
  & h2 {
    color: orange;
  }

  & .description {
    font-size: 18px;
  }
}

The nested selectors become:

.card h2
.card .description

Specificities:

.card h2          → (0,1,1)
.card .description → (0,2,0)

There was no conflict between these rules, so both applied.

---

Experiment 7 — Final Specificity Battle

.card.featured p {
  color: green;
}

.card p {
  color: red;
}

Specificity:

.card.featured p → (0,2,1)
.card p          → (0,1,1)

Result:

Green wins.

---

What I Learned

The biggest lesson wasn't simply memorizing specificity numbers.

It was understanding how CSS thinks when rules conflict.

I initially thought:

«"Just count IDs, classes and elements."»

That works for normal selectors, but the newer pseudo-classes forced me to understand the rules more deeply.

My final mental model is:

:where() → zero specificity

:is()    → strongest complete argument

:not()   → strongest complete argument

:has()   → strongest complete argument

Nesting  → strongest parent + nested selector

And one particularly important distinction:

«Comma-separated selectors are alternatives. A selector chain inside one argument is calculated as a whole.»

---

What Frustrated Me

This topic was surprisingly frustrating.

":where()", ":is()", ":not()", and ":has()" initially looked almost identical, but their specificity behavior and selection behavior were different enough to make the topic confusing.

The biggest confusion was around ":is()".

I initially thought:

:is(#card .menu p)

would simply pick "#card" because it was the strongest individual selector.

I later understood that "#card .menu p" is one complete argument, so the entire chain contributes:

(1,1,1)

That distinction finally made the behavior click.

---

Summary 

I don't want to memorize specificity as random numbers.

I want to understand why the browser reaches a particular result.

The purpose of this experiment was therefore not to make a beautiful website.

It was to turn a theoretical CSS concept into something I could:

1. Predict
2. Test
3. Explain
4. Correct
5. Remember

This experiment is now complete.

Specificity: studied, tested, and documented.
