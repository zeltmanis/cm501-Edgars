# Prompt log

**Pair:** Edgars Zeltmanis (alone) **AI tool(s):** Claude Code (Claude). The spec was also drafted with Claude from my EPA 3 tokens. Each version was built by a fresh AI agent that got only the files named in the row, never my existing `project/` code.

| # | Version | What we asked (short, or "spec v1 pasted") | What came back | What we changed (by hand / new prompt / spec) | Cause: AI or our spec? |
|:-:|:-:|---|---|---|:-:|
| 1 | A | spec v1 pasted: "build version A only, work only from the spec, list every unclear place" | `css/index.html` (189 lines) + `css/style.css` (503 lines), all 8 components, plus a list of 32 places where the spec was unclear. At 640 px the nav wrapped onto two lines: the spec said "four nav links fit on one line" but lists five, and with 1rem pill padding they need about 42rem | spec: "five", nav pill padding 0.25rem 0.5rem; then the one padding value in `style.css` | spec |
| 2 | A | (same result, checked at 1280 px) | card grid showed 4 narrow columns; "Robotics" + "Read more" did not fit on one line, the tag wrapped above the button. The spec gave no gap and said "3 or 4 columns" | spec: card minimum 18rem, gap 1.5rem, "3 columns"; then the two values in `style.css` | spec |
| 3 | A | (same result, checked against section 6) | the AI could not follow three rules literally: "no transparency" but the shadow is `rgb(… / 0.08)`; "only these raw values" but borders need 1px/2px/3px/4px; "no `<div>`" but the table, notices and form + FAQ need a wrapper. It added tokens (`--border-width` …) and three `<div>`s and said so | spec: shadow named as the exception, border and size tokens listed, the three wrappers allowed. No code change | spec |
| 4 | B | spec v2 + version A's two files: "build version B, same structure and look, only `@theme` + one dark `@media` block, no other custom CSS" | `tailwind/index.html` (189 lines) + `src/input.css` (63 lines), `dist/output.css` 14 kB. Token names changed to Tailwind's namespaces (`--font-size-h1` → `--text-h1`, `--font-family` → `--font-sans`), six spacing tokens became one `--spacing: 0.25rem` | nothing: the spec says "the same tokens", and the values are the same. Noted as a spec gap (names not fixed) | spec |
| 5 | B | (same result, read the class lists) | global rules became long arbitrary variants: focus ring on `<body>` as `[&_:focus-visible]:outline-…`, table cells from the `<table>` as `[&_:is(th,td)]:…`; shadow as `shadow-(--shadow-card)` so the dark override still works; sibling rules (`input + label`) became `mt-4` on single elements | nothing, kept after I could explain each one (see `explain.md`) | AI choice, spec silent |
| 6 | B | (same result, checked) | validator 0 errors, axe-core 0 violations in light and dark, the same 24 Tab stops as A, the same page height as A at 320 / 640 / 1280 px | nothing | - |

No row has the cause "AI": the checks found no mistake that the AI made against a clear sentence. Every change came from a sentence that was wrong, missing or contradictory in the spec.

## Spec changes

| Spec section | Before | After | Why |
|---|---|---|---|
| 4 Layout, 40rem row | "the four nav links and the name fit on one line" | "the five nav links …" | counted wrong; the page has five links |
| 5.1 Navigation | pill padding 0.25rem 1rem | 0.25rem 0.5rem, 0.25rem gap | with 1rem the header is not on one line at 40rem (acceptance criterion 4 failed) |
| 4 Layout, card grid | `minmax(min(16rem, 100%), 1fr)`, no gap, "3 or 4 columns" | 18rem, 1.5rem gap, "3 columns" | in 4 columns the tag and the button did not fit on one line |
| 3 Tokens | "No transparency" | shadow named as the only exception | the spec contradicted itself |
| 3 Tokens | no border, focus or size tokens | `--border-width` 1px, `--border-width-error` 2px, `--border-width-notice` 4px, `--focus-width`, `--focus-offset`, `--target-min-height` | section 6 allowed no raw px value, but section 5 asked for 1px to 4px borders |
| 5.5 Form | hover = border in text colour | the invalid field keeps its error border on hover | hover would have hidden the error state |
| 5.5 Form | "Name (required)" | "(required)" / "(optional)" are visible label text; the hint is a `<p>` between label and field | two people could build it differently |
| 5.6 Notice | element not named | `<p role="note">`, info label in text colour | missing |
| 6 Constraints | "no `<div>` where a semantic element exists" | three layout wrappers allowed and named | impossible to follow literally |
| 5.6 Notice | two variants (info, warning) | third variant: error (double border, error colour) | change request 1, done by hand without AI |
| 3 Tokens | card radius 1.5rem | 1rem | change request 2, done by hand without AI: one token in `:root` (A) and in `@theme` (B) |

## Code we did not understand at first (and what we found out)

1. `minmax(min(18rem, 100%), 1fr)`: why `min()` inside `minmax()`? Without it a column is at least 18rem (288 px) wide, so on a 320 px screen with padding the grid would be wider than the page. `min(18rem, 100%)` lets the minimum shrink to the container width.
2. `[&_:focus-visible]:outline-focus` on `<body>` (version B): an arbitrary variant. `&` is the element with the class, `_` is a space, so it compiles to `body :focus-visible { outline-color: … }`: one rule for every focusable element instead of the same three classes on 24 elements.
