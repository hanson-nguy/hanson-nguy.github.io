# Cyber Y2K Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restyle the Astro site into a dark, glitch Y2K look with hover-only glitch effects, and remove the home page Ticker.

**Architecture:** Keep every Tailwind token *name* in `src/styles/global.css` `@theme` (`paper`, `surface`, `ink`, `cobalt`, `azure`, …) and remap the values, so roughly 200 existing utility classes re-skin with no markup edits. New behavior (scanlines, chrome headings, glitch) lives as global CSS. Components are only touched where a class hard-codes a light-theme assumption (`text-white`, `bg-white`, ink-colored shadows) or needs `data-text` for the glitch.

**Tech Stack:** Astro 6, Tailwind CSS v4 (`@theme` tokens), Google Fonts.

**Spec:** `docs/superpowers/specs/2026-12-13-cyber-y2k-redesign-design.md`

## Global Constraints

- Token values: paper `#07070d`, surface `#10101c`, ink `#e8e8f0`, slate `#8a8aa3`, hairline `#26263a`, tint `#1a1a2e`, cobalt (magenta) `#ff2bd6`, cobalt-hover `#ff6be3`, azure/sky (cyan) `#00f0ff`
- Fonts: VT323 = logo and nav (`font-pixel`), Orbitron = `font-display` headings, Outfit = body, Fira Code = mono
- No motion unless the visitor hovers. All glitch animation is off under `prefers-reduced-motion: reduce`
- Body text contrast stays at WCAG AA (4.5:1) or higher on the paper and surface backgrounds
- No content, routing or data changes
- There is no test framework. "Tests" here are `npm run build` and `npm run check` passing, `grep` assertions, and a contrast script

## Review Focus

1. **Text on a magenta background:** the `text-white` buttons on `bg-cobalt` give white on `#ff2bd6`, about 3:1, which fails AA. They must switch to `text-paper`. Pinned in Task 3, Step 1.
2. **Transparent PNG/SVG diagrams in posts:** these vanish on a dark background. `.markdown img` and the card images must keep a white backing. Pinned in Task 3, Step 1.
3. **Reduced-motion visitors:** the glitch must not animate. Pinned in Task 2, Step 1.
4. **Glitch layers covering text or blocking clicks:** the pseudo-elements need `pointer-events: none` and must be hidden when not hovered. Pinned in Task 2, Step 3.
5. **Mobile menu:** it shares the nav links, so the glitch and the pixel font must not break its layout. Checked visually in Task 4.

---

### Task 1: Dark theme tokens, fonts, background, Ticker removal

**Files:**
- Modify: `src/styles/global.css` (the `@theme` block, the `body` background, the `.markdown` rules, and deleting the `@keyframes marquee`, `.marquee` and `.marquee-track` rules)
- Modify: `src/layouts/Layout.astro` (the Google Fonts `<link>`)
- Modify: `src/pages/index.astro` (remove the `Ticker` import on line 4 and `<Ticker />` on line 62)
- Delete: `src/components/Ticker.astro`

**Interfaces:**
- Produces: the token `--font-pixel` (Tailwind class `font-pixel`); `--font-display` set to Orbitron; `--radius-xl: 2px` and `--radius-lg: 2px` (squares off every card with no markup edits); the remapped color tokens from Global Constraints.

- [ ] **Step 1: Write the assertion script** `/tmp/claude-1000/s/393076593542/scratchpad/check-theme.sh`. It fails if any of the following is true: `grep -q '#07070d' src/styles/global.css` misses; `grep -q 'VT323' src/layouts/Layout.astro` misses; `grep -q 'Orbitron' src/layouts/Layout.astro` misses; `grep -rq 'Ticker\|marquee' src` hits; `test -e src/components/Ticker.astro` succeeds.
- [ ] **Step 2: Run it and confirm it fails** (the token check fails first).
- [ ] **Step 3: Make the token, font and background changes.**
  - Set the token values exactly as listed in Global Constraints. `azure` and `sky` are both `#00f0ff`.
  - Add `--font-pixel: "VT323", ui-monospace, monospace;`. Set `--font-display: "Orbitron", "Outfit", sans-serif;`.
  - Fonts link: `family=Outfit:wght@400;500;700;900&family=Orbitron:wght@600;800&family=VT323&family=Fira+Code:wght@400;500`. Drop Paytone One.
  - The body grid keeps its 48px geometry, with lines in `rgba(124, 58, 237, 0.12)`.
  - Add `body::after`: fixed, `inset: 0`, `pointer-events: none`, `z-index: 60`, a `repeating-linear-gradient(to bottom, rgba(255,255,255,0.025) 0 1px, transparent 1px 3px)` scanline.
  - `::selection` uses magenta with paper-colored text.
  - `.markdown pre` gets the border `1px solid var(--color-azure)`. `.markdown img` keeps `background-color: #ffffff`.
  - `.markdown code` gets `color: var(--color-azure)`.
- [ ] **Step 4: Remove the Ticker** (the import, the usage, the file and the marquee CSS).
- [ ] **Step 5: Run the check script, then `npm run build`.** Expected: the script exits 0, and the build ends with `Complete!` and no errors.
- [ ] **Step 6: Commit** with the message `feat: dark Y2K theme tokens, fonts, scanlines; remove ticker`.

### Task 2: Glitch utility and chrome headings

**Files:**
- Modify: `src/styles/global.css` (add the `.glitch` and chrome heading rules at the end)
- Modify: `src/components/Header.astro` (the logo `<a>`, desktop nav links, mobile menu links)
- Modify: `src/components/ProjectCard.astro`, `src/components/PostCard.astro` (the title `<h2>`)

**Interfaces:**
- Consumes: the `font-pixel` and `font-display` tokens from Task 1.
- Produces: the CSS class `.glitch`, which requires the attribute `data-text` with the same string as the element's text.

- [ ] **Step 1: Add assertions to the check script.**
  - `grep -q 'prefers-reduced-motion' src/styles/global.css`
  - `grep -c 'class="[^"]*glitch\|.glitch' src/components/Header.astro` is at least 2
  - `grep -q 'data-text' src/components/ProjectCard.astro`
  - `grep -q 'data-text' src/components/PostCard.astro`
- [ ] **Step 2: Run it and confirm it fails.**
- [ ] **Step 3: Write the `.glitch` CSS.**
  - `.glitch` has `position: relative`.
  - `.glitch::before` and `.glitch::after` have `content: attr(data-text)`, `position: absolute`, `inset: 0`, `pointer-events: none` and `opacity: 0`.
  - On `.glitch:hover` and `.group:hover .glitch`, both pseudo-elements get `opacity: 0.8`. `::before` is magenta `#ff2bd6` with `animation: glitch-a 300ms steps(2) infinite`. `::after` is cyan `#00f0ff` with `glitch-b`.
  - Each keyframe set jumps `clip-path: inset(...)` slices and `translate(±2px, ±1px)` offsets, 4–5 stops each.
  - Inside `@media (prefers-reduced-motion: reduce)`, set `animation: none` on the pseudo-elements. They still show as a static offset (`translate(-2px,0)` / `translate(2px,0)`) so the hover state is visible without moving.
- [ ] **Step 4: Write the chrome heading CSS.**
  - `h1.font-display` gets `background: linear-gradient(180deg, #ffffff 0%, #c9c9d6 45%, #6b6b80 50%, #e8e8f0 100%)`, plus `-webkit-background-clip: text`, `color: transparent` and `letter-spacing: 0.02em`.
- [ ] **Step 5: Apply the glitch in the markup.**
  - Logo: add the classes `font-pixel glitch text-2xl` (replacing `font-display text-xl`) and `data-text="hanson.dev"`.
  - Nav links (desktop and mobile): add `font-pixel glitch text-lg` and `data-text={link.label}`.
  - Card titles: add `glitch` and `data-text={project.data.title}` / `data-text={post.data.title}`.
- [ ] **Step 6: Run the check script and `npm run build`.** Expected: both pass.
- [ ] **Step 7: Commit** with the message `feat: hover-only glitch effect and chrome headings`.

### Task 3: Fix light-theme assumptions in components

**Files:**
- Modify: `src/pages/index.astro:40`, `src/pages/404.astro:15`, `src/pages/projects/[slug].astro:67`, `src/pages/publications.astro:56` (`text-white` becomes `text-paper`)
- Modify: `src/components/ProjectCard.astro:23`, `src/components/PostCard.astro:18`, `src/components/FeatureRow.astro:23`, `src/pages/index.astro:57` (shadows)

- [ ] **Step 1: Add assertions to the check script.**
  - `! grep -rq 'text-white' src` (no white text left on magenta backgrounds)
  - `! grep -rq 'var(--color-ink)/0.08' src` (no light-colored shadows left)
  - `grep -rq 'bg-white object-cover' src/components` still hits (diagram backing is kept)
- [ ] **Step 2: Run it and confirm it fails.**
- [ ] **Step 3: Replace the classes.**
  - `text-white` becomes `text-paper`.
  - `shadow-[6px_6px_0_0_var(--color-ink)/0.08]` becomes `shadow-[4px_4px_0_0_var(--color-cobalt)/0.35]`.
  - `hover:shadow-[8px_8px_0_0_var(--color-ink)/0.12]` becomes `hover:shadow-[0_0_18px_0_var(--color-azure)/0.45]` (a neon glow on hover).
- [ ] **Step 4: Run a contrast check.** Write a small Node script in the scratchpad that computes the WCAG ratio and asserts: ink on paper ≥ 4.5, slate on paper ≥ 4.5, slate on surface ≥ 4.5, paper on cobalt ≥ 4.5, cyan on paper ≥ 4.5. If one fails, lighten that token until it passes and note the new value in the commit message.
- [ ] **Step 5: Run the check script and `npm run build`.** Expected: both pass.
- [ ] **Step 6: Commit** with the message `fix: dark-theme contrast for buttons and card shadows`.

### Task 4: Visual verification

- [ ] **Step 1: Run `npm run check`.** Expected: 0 errors.
- [ ] **Step 2: Run `npm run dev`** and screenshot `/`, `/projects`, `/publications`, `/blog/digital-oscilloscope` and the mobile menu at 390px width (use the `run` skill).
- [ ] **Step 3: Confirm visually:**
  - No ticker on the home page
  - Glitch appears only while hovering, on the logo, the nav and a card
  - Oscilloscope diagrams are readable on white
  - Mobile menu is not broken
- [ ] **Step 4: Fix any issue found and commit it** with the message `fix: visual polish after review`.
