# Cyber Y2K Redesign — Short Design

## Intent
Restyle the site from light/academic to a dark, glitch Y2K "cybercore" look. Content is unchanged.

## Goals
- Dark background, neon accents, Y2K/glitch personality
- Glitch effects that only play on hover, so long-form pages (publications, blog) stay readable
- Remove the scrolling Ticker banner from the home page

## Non-goals / anti-goals
- No content, routing, or data changes
- No glitch or flicker that runs on its own: motion only happens on hover
- Body text must keep strong contrast (WCAG AA) against the dark background

## Approaches considered
1. **Static look with a glitch on hover** (picked): dark palette, scanlines, chrome headings, RGB-split glitch on hover. Readable, and the site still has personality.
2. Animated glitch everywhere: the most "cyber," but it hurts readability and is hard on people sensitive to motion.
3. Recolor only: quick, but reads as dark mode rather than Y2K.

The user picked 1.

## Design (builder's calls, user can correct)
- **Palette** (`src/styles/global.css` `@theme` tokens, keep token names so components barely change):
  - paper `#07070d` (near-black), surface `#10101c`, ink `#e8e8f0`, slate `#8a8aa3`, hairline `#26263a`, tint `#1a1a2e`
  - primary accent (replaces cobalt) hot magenta `#ff2bd6`, hover `#ff6be3`
  - secondary accent (replaces azure/sky) cyan `#00f0ff`
- **Background:** keep the 48px grid lines, but in dim purple, plus a fixed, very faint horizontal scanline overlay (`body::after`, pointer-events none).
- **Fonts:** **VT323** (pixel) for the logo and nav, **Orbitron** (techno) for headings; body stays Outfit; mono stays Fira Code.
- **Headings:** a chrome look (silver gradient text) for page titles.
- **Glitch:** a `.glitch` utility using `data-text` pseudo-elements, with magenta/cyan offset layers that jitter on `:hover` only. Applied to the logo, nav links, and card titles. Disabled under `prefers-reduced-motion`.
- **Cards and badges:** dark surface, 1px neon border that glows on hover, square-ish corners (Y2K bevel feel).
- **Markdown:** code blocks on surface with a cyan border, links in magenta, images on a white backing so the existing diagrams stay legible.
- **Ticker:** remove `<Ticker />` from `src/pages/index.astro`, delete `Ticker.astro` and the marquee CSS.

## Left to the builder
- Exact spacing and glow strength per component
- Whether the 404 page gets an extra glitch treatment
