# Spec · Component page

**Pair:** Edgars Zeltmanis (alone, no pair) **Topic:** own project: personal site, new page "Work with me" · **Version:** 3 (changes after the first build are listed in `prompt-log.md`)

> Drafted at home with AI (Claude) from the design tokens of my EPA 3 style guide ("Mist"); the page itself is new and is built only from this spec.

## 1 · Purpose and audience (2–3 sentences)

The page "Work with me" is for people who may want to collaborate with me on AI, research or software: lecturers, classmates and possible project partners. They read it on a phone (from 320 px wide) or a laptop (up to 1920 px wide). It should feel calm and precise: light misty grey-blue background, near-black text and buttons, a lot of white space, no decoration.

## 2 · Structure (Sessions 3–4)

- `<html lang="en">`, `<meta charset="utf-8">`, viewport meta, `<title>Work with me · Edgars Zeltmanis</title>`, one `<meta name="description">`.
- First element in `<body>`: skip link "Skip to main content" → `#main`, visible only when it has keyboard focus.
- Landmarks in this order: `<header>` (site name + `<nav aria-label="Main">`), `<main id="main">`, `<footer>`.
- Heading hierarchy, no skipped level:
  - h1 "Let's build something with AI"
  - h2 "What I'm working on" → h3 per card: "Aura", "Robotics with pib", "Third semester at MUDT", "This website"
  - h2 "My modules this semester"
  - h2 "Good to know"
  - h2 "Write me a message"
  - h2 "Questions and answers"
  - footer: h2 "Contact", h2 "Availability"
- Elements: navigation = `<ul>` inside `<nav>`; cards = `<ul>` of `<li>` with one `<article>` each; modules = `<table>` with `<caption>`, `<th scope="col">` and `<th scope="row">`; FAQ = `<details>` / `<summary>`; availability = `<dl>`; contact data = `<address>`; dates = `<time datetime>`.
- Every `<section>` in `<main>` has `aria-labelledby` pointing to its h2.

## 3 · Design tokens (Session 6)

Ratios calculated with the WCAG formula. No transparency: every colour is a solid hex value.

| Token (by role) | Light | Dark | Contrast against (and ratio) |
|-----------------|-------|------|------------------------------|
| `--color-text` | `#111215` | `#e6eaee` | bg: 16.5 / 14.6 · surface: 18.1 / 12.3 |
| `--color-text-muted` | `#5d646e` | `#a2abb6` | bg: 5.3 / 7.6 · surface: 5.8 / 6.4 |
| `--color-bg` | `#eef1f3` | `#15191e` | page background |
| `--color-surface` | `#fafbfc` | `#222830` | cards, fields, table, notices, details |
| `--color-brand` | `#111215` | `#e6eaee` | primary button and current nav pill background |
| `--color-brand-hover` | `#33363c` | `#c3cbd3` | on-brand on it: 12.1 / 10.8 |
| `--color-on-brand` | `#ffffff` | `#15191e` | on brand: 18.7 / 14.6 |
| `--color-accent` | `#2b5876` | `#9cc7e4` | bg: 6.7 / 9.8 · surface: 7.3 / 8.3 (text links, tag text, info notice) |
| `--color-focus` | `#111215` | `#e6eaee` | bg: 16.5 / 14.6 · surface: 18.1 / 12.3 |
| `--color-error` | `#b3261e` | `#ffb4ab` | bg: 5.8 / 10.4 · surface: 6.3 / 8.7 |
| `--color-warning` | `#7a4b00` | `#f2c66d` | surface: 7.2 / 9.2 |
| `--color-border` | `#7b828c` | `#77818c` | bg: 3.4 / 4.5 · surface: 3.7 / 3.7 (field and secondary button border) |
| `--color-line` | `#dde3e8` | `#2b3239` | decorative lines and the disabled button background (muted text on it: 4.6 / 5.6) |

- Type scale: one font family `system-ui, -apple-system, "Segoe UI", sans-serif`. Body 1rem, line-height 1.6. Small 0.875rem. h3 1.25rem. h2 `clamp(1.5rem, 1.2rem + 1.5vw, 2rem)`. h1 `clamp(2.25rem, 1.5rem + 4vw, 3.5rem)`. Headings: weight 500, line-height 1.2.
- Spacing scale (6 steps): 0.25rem, 0.5rem, 1rem, 1.5rem, 2rem, 3rem (`--space-1` … `--space-6`). No other margin, padding or gap values.
- Radius: pill 999px (buttons, nav links, tags), card 1rem (cards, notices, table wrapper, details), field 0.75rem (inputs, textarea). Shadow: one, on cards only (the only value with transparency): `0 0.75rem 2rem rgb(30 40 50 / 0.08)` light, `0 0.75rem 2rem rgb(0 0 0 / 0.4)` dark.
- Focus ring: 3px solid `--color-focus`, offset 3px, the same on every focusable element.
- Border and size tokens: `--border-width` 1px, `--border-width-error` 2px, `--border-width-notice` 4px, `--focus-width` 3px, `--focus-offset` 3px, `--target-min-height` 24px. Font weights (500, 600) and line heights (1.2, 1.6) are tokens too.
- Dark mode: only the colour and shadow tokens change, inside `@media (prefers-color-scheme: dark)`; plus `color-scheme: light dark` on `:root`.

## 4 · Layout per breakpoint (Session 5)

Mobile first: the base CSS is the 320 px layout, the breakpoints only add.

| Viewport | Header | Card grid | Other components |
|----------|--------|-----------|------------------|
| 320 px | site name above the navigation; nav links wrap onto more lines | 1 column | everything in one column; hero buttons stacked, full width; the two notices stacked; form and FAQ stacked; footer blocks stacked |
| ≥ 40rem (640 px: the five nav links and the name fit on one line, two 18rem cards fit side by side) | site name left, navigation right, on one line | 2 columns | hero buttons side by side, width from their text; the two notices side by side in 2 equal columns; footer blocks side by side in 3 columns |
| ≥ 64rem (1024 px: laptop, a single column would give lines longer than 75 characters) | as at 40rem | 3 columns | form (left) and FAQ (right) side by side in 2 equal columns |

- Content width: `<header>`, `<main>`, `<footer>` max 70rem, centred, 1rem padding left and right. Paragraphs max 65ch.
- Grid for the two-dimensional parts: card grid with `grid-template-columns: repeat(auto-fill, minmax(min(18rem, 100%), 1fr))` and a 1.5rem gap (number of columns follows the space, no media query; 18rem keeps tag and button on one line and gives at most 3 columns in 70rem), notices, form + FAQ, footer.
- Flexbox for the one-dimensional parts: header (name and nav), nav list, hero button row, tag + button row at the bottom of a card.
- Every card has the same height in its row and its button row sits at the bottom of the card.
- The table sits in a wrapper with `overflow-x: auto`, `tabindex="0"`, `role="region"` and `aria-labelledby` = the caption id, so a narrow screen scrolls the table, not the page.

## 5 · Components and their states

Link targets outside this page: Home `../../../../project/index.html`, Studies `../../../../project/studies.html`, AI Project `../../../../project/ai-project.html`, Contact `../../../../project/contact.html`.

1. **Header + navigation:** site name "Edgars Zeltmanis" (link to Home, weight 600, no underline). Nav links: Home · Studies · AI Project · Contact · Work with me. "Work with me" has `aria-current="page"` and `href="#main"`. Nav links are pills (padding 0.25rem 0.5rem, 0.25rem gap between them, min-height 24px). States: default = text colour, no background, no underline; hover = underline; current = brand background + on-brand text + weight 600 (not colour only: the weight differs too); focus-visible = focus ring.
2. **Hero:** h1, then the paragraph "I'm Edgars, a software engineering student at MUDT in Munich. I build Aura, a self-hosted AI assistant, and I like projects where AI, research and software meet." Two buttons, both `<a>`: primary "Write me a message" → `#message-heading`; secondary "See my projects" → `#projects-heading`. Primary = brand background, on-brand text. Secondary = surface background, text colour, 1px border in `--color-border`. Both: pill radius, weight 600, padding 0.5rem 1.5rem, no underline. Hover: primary → brand-hover background; secondary → border in text colour. Focus-visible: focus ring.
3. **Card grid + card:** four cards. Card = surface background, card radius, padding 1.5rem, shadow, 1px border in `--color-line`. Content top to bottom: h3, meta line (muted colour, small, with `<time>`), text, then a row with the tag left and the button right. Tag = pill, small text in accent colour, 1px border in accent colour, surface background.

   | h3 | Meta | Text | Tag | Button |
   |---|---|---|---|---|
   | Aura | `<time datetime="2026-11">November 2026</time>` | My self-hosted AI assistant has been running for more than three months on my own hardware. | AI | link "Read more" + visually hidden " about Aura" → `https://zeltmanis.com` |
   | Robotics with pib | `<time datetime="2026-10">October 2026</time>` | In a team we program movement routines for the humanoid robot pib. | Robotics | link "Read more" + visually hidden " about robotics with pib" → Studies page |
   | Third semester at MUDT | `<time datetime="2026-10">October 2026</time>` | Software engineering, frontend development and software security this winter. | Studies | link "Read more" + visually hidden " about my studies" → Studies page |
   | This website | `<time datetime="2026-12">December 2026</time>` | Built by hand with semantic HTML and CSS. A case study follows. | Frontend | `<button type="button" disabled>Coming soon</button>` |

   Card buttons look like the primary button. Disabled state: background `--color-line`, text `--color-text-muted`, `cursor: not-allowed`, no hover change, real `disabled` attribute (not focusable).
4. **Table** (the "price table" for my topic): `<caption>` "Modules in winter semester 2026/27" (left aligned, weight 600). Columns: Module, Code, What I build. Rows (module = row header): Frontend Web Development · SE-501 · this website | Software Vulnerabilities · CS-303 · a security assessment of a Python web app | Introduction to Digital Industrial Engineering · DI-301 · routines for the robot pib. Cells: padding 0.5rem 1rem, left aligned, 1px bottom line in `--color-line`; header cells weight 600; table background surface. State: row hover = background `--color-bg`.
5. **Form** "Write me a message": `<form action="#" method="post" novalidate>`. Fields, each a visible `<label>` above the field:
   - Name (required): `type="text"`, `autocomplete="name"`, `required`.
   - E-mail (required): `type="email"`, `autocomplete="email"`, `required`, hint below the label "I only use it to answer you." (`id="email-hint"`, muted, small). **Static error state:** `aria-invalid="true"`, `aria-describedby="email-hint email-error"`, value `edgars@`, error message below the field `<p id="email-error">` with the text "Error: Enter your e-mail address in the format name@example.com", in error colour, weight 600, with a "⚠" in front inside `<span aria-hidden="true">`; the field border is 2px solid `--color-error` (thicker, not colour only).
   - Message (optional): `<textarea>`, min-height 8rem.
   - Submit: `<button type="submit">Send message</button>`, primary button look.
   Field look: surface background, text colour, 1px border `--color-border`, field radius, padding 0.5rem 1rem, width 100 %. States: hover = border in text colour (the invalid field keeps its error border on hover); focus-visible = focus ring; error = as above. The words "(required)" and "(optional)" are visible label text. The hint is a `<p>` between the label and the field.
6. **Notice box** (three, under h2 "Good to know"): surface background, card radius, padding 1rem 1.5rem, 4px left border. Each is a `<p role="note">` and starts with a `<strong>` label, so the variant is not shown by colour only. The info label is in text colour.
   - Info: label "Info:", left border solid in accent colour, text "I usually answer within two working days."
   - Warning: label "Warning:", left border dashed in warning colour, label in warning colour, text "Replies are slower during exam weeks in February."
   - Error: label "Error:", left border double in error colour, label in error colour, text "The contact form is offline right now." `role="note"` on all three.
7. **Accordion:** three `<details>`, each surface background, card radius, 1px border `--color-line`, 0.5rem gap between them. `<summary>`: padding 1rem 1.5rem, weight 600, `cursor: pointer`; answer `<p>`: padding 0 1.5rem 1rem. States: summary hover = underline; focus-visible = focus ring; open = browser default marker turns. Content: "What is Aura?" → "A self-hosted AI assistant that runs on my own hardware. Details are on zeltmanis.com." (zeltmanis.com is a link) · "Are you open to collaboration?" → "Yes: AI, research and software projects." · "Where do you study?" → "Software Engineering at MUDT in Munich, in my third semester."
8. **Footer:** top border 1px `--color-line`, padding 2rem top and bottom, muted text. Three blocks: (1) h2 "Contact" + `<address>`: Edgars Zeltmanis, Munich, Germany, `mailto:edgars@zeltmanis.com`; (2) h2 "Availability" + `<dl>`: Monday to Friday → replies within two working days; Weekend → no replies; (3) `<nav aria-label="Footer">` with a `<ul>`: Home, zeltmanis.com (`https://zeltmanis.com`), starit.lv (`https://starit.lv`). Footer h2 look like h3 (1.25rem). Links: text colour, underlined; hover = accent colour.

Text links inside paragraphs: accent colour, underlined; hover = text colour.

## 6 · Constraints

- Version A: plain CSS, files `css/index.html` + `css/style.css`, all values from the tokens (custom properties in `:root`); the only raw values allowed outside `:root` are 0, 100 %, 1fr, the media query widths 40rem / 64rem, 65ch, 70rem, 18rem and 8rem.
- Version B: Tailwind v4, files `tailwind/index.html` + `tailwind/src/input.css`, the same tokens in `@theme`, no custom CSS except `@theme` and one `@media (prefers-color-scheme: dark)` block that overrides the colour variables (so the HTML needs no `dark:` classes and both versions swap the same tokens). Same HTML structure and texts as version A.
- No JavaScript, no external libraries, no external fonts, no images, no icon fonts (the "⚠" character is the only symbol).
- The AI must **not**: use `<div>` where a semantic element exists (allowed are exactly three layout wrappers: around the table, around the two notices, around form + FAQ); use `px` for font sizes or spacing; add components, texts or sections that are not in this spec; use `!important`; use ids or classes for styling where an element selector is enough (version A); add `aria-*` attributes that this spec does not name; add comments that only repeat the code.

## 7 · Acceptance criteria (checkable sentences)

1. W3C validator: 0 errors and 0 warnings for both `index.html` files; W3C CSS validator: 0 errors for `css/style.css`.
2. axe-core: 0 violations in light and in dark mode, for both versions.
3. Keyboard only: Tab reaches, in this order, skip link, site name, 5 nav links, 2 hero buttons, 3 card links, the table region, 3 form fields, the submit button, 3 summaries, the e-mail link, 3 footer links; the disabled button is skipped; every stop shows the 3px focus ring.
4. At 320 px wide there is no horizontal scrolling of the page; at 40rem the header is on one line and the notices are side by side; at 64rem the form and the FAQ are side by side.
5. Every text/background pair has the ratio from the token table (≥ 4.5 : 1), focus ring and field border ≥ 3 : 1, in both modes.
6. The e-mail field has `aria-invalid="true"` and `aria-describedby="email-hint email-error"`; the error text starts with "Error:" and the field border is 2px.
7. `css/style.css` contains no colour value outside `:root` (search for `#` and `rgb(`); `tailwind/src/input.css` contains only `@import`, `@theme` and the dark `@media` block.
8. Version A and version B look the same at 320, 640 and 1280 px in both modes (screenshots side by side).
9. The page contains no `<script>` and loads no file from another host.

## Spec review by pair __________ (sentences that are not checkable or not clear)

- no pair (worked alone); gaps found while building are in `prompt-log.md`
