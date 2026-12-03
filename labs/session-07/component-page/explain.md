# Explain · 5 decisions

Line · what it does · why. Line numbers are for the files in this folder.

| # | Place | What it does | Why (spec sentence) |
|:-:|---|---|---|
| 1 | `css/style.css` l. 261 · `grid-template-columns: repeat(auto-fill, minmax(min(18rem, 100%), 1fr))` | The browser makes as many card columns as fit: each at least 18rem wide, the rest of the space shared equally (`1fr`). `min(18rem, 100%)` lets a column get narrower than 18rem on a 320 px screen. Delete it: the cards are one column at every width. | Spec 4: "number of columns follows the space, no media query". It gives 1, 2 and 3 columns without a breakpoint. |
| 2 | `css/style.css` l. 268–270 and l. 294 · `main li { display: grid }` + `margin-block-start: auto` on the card footer | Grid on the `<li>` stretches the `<article>` to the height of the row; the card is a flex column, and the automatic top margin pushes the tag and button row to the bottom. Delete it: cards have different heights and the buttons sit at different heights. | Spec 4: "Every card has the same height in its row and its button row sits at the bottom of the card." |
| 3 | `css/style.css` l. 405 · `input[aria-invalid="true"]`, after the hover rule | The error look (2px border in the error colour) hangs on the ARIA attribute, not on a class. The rule comes after `input:hover` with the same specificity, so it wins on hover. Delete it: the screen reader still says "invalid", but sighted users see a normal field. | Spec 5.5: border 2px, "the invalid field keeps its error border on hover". One attribute drives what is announced and what is seen, so they cannot disagree. |
| 4 | `css/style.css` l. 50–68 and `tailwind/src/input.css` l. 46–63 · `@media (prefers-color-scheme: dark) { :root { … } }` | Dark mode changes only the values of the colour and shadow tokens. No component rule and no HTML class changes. Delete it: the page stays light when the system is dark. | Spec 3: "only the colour and shadow tokens change". In version B this is why the HTML has no `dark:` classes: the utilities read `var(--color-…)`, and the variable changes. |
| 5 | `css/index.html` l. 86 · `<div role="region" tabindex="0" aria-labelledby="modules-caption">` with `overflow-x: auto` (`style.css` l. 307) | The table sits in a box that scrolls sideways on a narrow screen, so the page itself never scrolls sideways. `tabindex="0"` makes the box reachable with Tab so keyboard users can scroll it with the arrow keys; `role` + label tell a screen reader what the box is. Delete `tabindex`: a keyboard user cannot reach the cut-off columns. | Spec 4: "a narrow screen scrolls the table, not the page"; acceptance criterion 3 lists "the table region" as a Tab stop. |

## CSS or Tailwind?

- **Easier to change:** a look that repeats (button, card) is one rule in version A; in version B the same class list is on every button, so one change means editing 4–5 places (until it becomes a component in EPA 5). A change to one single element is faster in B: add the class where you see the element.
- **Easier to explain:** A. A selector like `article footer` says what it styles; `[&_:is(th,td)]:border-b-(length:--border-width)` has to be decoded first.
- **Same in both:** the tokens. Changing `--color-accent` once changes every place in A and in B.
