# Session 7 · Specify it, build it with AI, explain it

You are the **client** and the **reviewer**. An AI tool writes the code. You decide what it must build, you check what it built, and you explain every line of the result.

## The task: one page with all components, twice

Build **one page** with the components below, in **two versions**:

- **`css/`** · plain CSS: tokens as custom properties in `:root`, Grid and Flexbox, media queries
- **`tailwind/`** · Tailwind CSS v4: the **same tokens** in `@theme`, otherwise only utility classes

**Topic:** the Campus Café (texts in `cafe-content.md`) **or** your own project. Own project = your topic and content, but a **new page built from your spec**: do not give the AI your existing code.

### Required components (translate them to your topic if you use your own project)

| # | Component | Must have |
|:-:|-----------|-----------|
| 1 | header with navigation | landmarks, `aria-current="page"`, works at 320 px |
| 2 | hero | `<h1>`, short text, primary + secondary button |
| 3 | card grid | `repeat(auto-fill, minmax(…))` or equivalent; cards with heading, meta, text, tag, button |
| 4 | price table | real `<table>` with `<caption>` and `<th scope>` |
| 5 | form | labels, one required field, **error state** (shown statically: `aria-invalid`, message, `aria-describedby`) |
| 6 | notice box | info **and** warning variant, not by colour only |
| 7 | accordion | `<details>` / `<summary>` (no JavaScript) |
| 8 | footer | address, opening hours (`<dl>` or table), links |

**States:** hover, `focus-visible` (visible in both modes), disabled (button), error (form field). **Dark mode** via `prefers-color-scheme`. **Two breakpoints** of your choice, with a reason. **No JavaScript.**

## Rules for today

1. **Spec first** (`spec.md`, from the template). No code before your spec has been reviewed by another pair.
2. **Paste the spec** into the AI tool. Do not describe the page from memory.
3. **Prompt log** (`prompt-log.md`): every prompt, what came back, what you changed, and whether the problem was the AI or a gap in your spec.
4. **Fix your spec, not only the code:** if the result is wrong because the spec was unclear, change the spec (and note it in the log).
5. **Explain or delete:** code you cannot explain does not stay in the page.
6. Version A (`css/`) first, then version B (`tailwind/`) **from the same spec and the same tokens**.

## Tailwind version

```bash
cd tailwind
npm install
npm run dev        # writes dist/output.css, keep it running
```

Put your tokens into `src/input.css` (`@theme`). The page is `tailwind/index.html` and links `dist/output.css`.

## Acceptance (check before you show it)

- [ ] W3C validator: 0 errors · axe DevTools: 0 violations (light **and** dark)
- [ ] keyboard only: every control reachable, focus always visible
- [ ] 320 px: no horizontal scrolling · both breakpoints as specified
- [ ] contrast ≥ 4.5 : 1 for text, ≥ 3 : 1 for focus ring and controls, in both modes
- [ ] everything your spec promises is there, nothing it forbids
