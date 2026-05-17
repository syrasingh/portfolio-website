# Syra Singh — Portfolio (syrasingh.ca v2)

Static HTML portfolio. No build step. One `index.html` + 6 case study pages + 1 shared stylesheet.

**Purpose**: Recruiting for **Fall 2026 PM internships** — startup product/GTM + big tech PM. Tone is warm and personable, aesthetic is quietly considered (minimalist, editorial, near-white).

---

## File structure

```
index.html              ← single-page scroll: Hero · Story · Work · Projects · Gallery · Contact
case-study.css          ← shared styles for all case study pages
uat-triage.html         ← AltaML UAT Triage Agent (NEW case study)
continuous-discovery.html  ← Tangerine Continuous Discovery Playbook (NEW)
mova-xr.html            ← MoVA Realities XR MVP
rfo.html                ← Robert Ferguson Observatory site redesign
awear.html              ← Awear (concept project)
new-beginnings.html     ← New Beginnings journaling app
CLAUDE.md               ← this file
```

To preview locally: open `index.html` in a browser, or run `python3 -m http.server 8000` in the project root and visit `localhost:8000`.

---

## Design system

### Color tokens (CSS variables, defined in both `index.html` `<style>` and `case-study.css`)

```
--bg:        #FAFAF7   /* warm near-white background */
--ink:       #0F0F10   /* primary text */
--ink-2:     #2A2A2C   /* body text */
--muted:     #7A7A7C   /* secondary text */
--soft:      #B5B5B6   /* tertiary text */
--line:      #E5E2D8   /* borders, dividers */
--surface:   #F2F0EA   /* card backgrounds */
--surface-2: #ECE9DF
--accent:    #6B7A5A   /* MUTED SAGE — used sparingly: italic emphasis, hovers */
--accent-2:  #E8EAE0   /* sage-tinted highlight */
```

### Fonts (Google Fonts)

- **Display + italic accents**: `Instrument Serif` (also italic variant)
- **Body**: `Geist` (weights 300/400/500/600/700)
- **Mono / labels**: `Geist Mono`

### Aesthetic principles

- **Minimalist.** Heavy whitespace, no decorative borders, no gradients, no textures.
- **Italic serif for emphasis.** Use `<em>` inside headings for the accent words — they render in sage.
- **One accent color.** Sage (`--accent`). Use sparingly: italic words, link hovers, pull-quote rules, dot indicators. Never as a full background or button fill.
- **No orange. No purple gradients. No "warm earth-tone" palette.** This was tried and rejected.
- **Aesthetic references**: aksha.ca, jeniferjohn.ca, syrasingh.ca (current). Editorial, restrained, personal.

---

## Voice & tone

- Warm and personable. First-person. Conversational without being cute.
- Headlines: transformation framing ("From X to Y") — italic emphasis on the verb or outcome.
- Numbers wherever possible. Recruiters skim — make wins legible at a glance.
- Light humor in personal sections (gallery captions, hobbies, "now"). Never in case study Problem/Approach sections — those stay serious.
- Avoid: "passionate about," "synergy," "leveraging," and other PM-deck clichés. Avoid em-dashes used as a tic.

---

## Case study template

Every case study HTML follows this structure. When adding a new one, copy `uat-triage.html` as the starter — it's the most fully-developed.

```
1. Top nav (back · brand · contact)
2. Hero
   - Eyebrow: "Case Study · [Company] · [Year]"
   - H1: Transformation headline with one <em> word in sage
   - Sub: 1-sentence what + role
   - Tag pills (4–5)
   - Meta line: read time · company · role · year
3. Stat band (3 stats, sage-tinted surface section)
4. The problem
   - Eyebrow + H2
   - 2–3 paragraphs with numbers
5. Pull quote (italic serif, centered, sage rules)
6. Approach
   - 4 process steps in a horizontal grid
7. Key Decisions
   - 3–4 .decision cards
   - This is the highest-signal section for PM hiring
8. Impact
   - 3 outcome cards
9. Learnings
   - Bullet list of PORTABLE principles (not project-specific lessons)
10. Optional .todo callout (yellow-sage box for content Syra needs to add)
11. Footer CTA
```

The `<script>` block at the bottom is identical across all case studies (IntersectionObserver reveal).

---

## Current TODOs

Things deliberately left for Syra to fill in (search for `class="todo"` to find them):

- **uat-triage.html** — confidentiality check on AltaML specifics; consider adding an n8n flow screenshot
- **continuous-discovery.html** — sanitized one-pager summary of the actual playbook to embed
- **mova-xr.html** — more product-space specificity; consider adding a redacted PRD excerpt or architecture diagram
- **rfo.html** — none, but original Notion link is at the bottom for reference
- **awear.html** — add 1 user interview quote + screens from the original Canva deck
- **new-beginnings.html** — name the certified life-coaching framework used; add 1–2 app screens

Gallery photo captions in `index.html` are marked with `<!-- PHOTO PLACEHOLDER → swap in: ... -->` comments where the caption is guessed.

---

## Anti-patterns (do NOT)

- Do not introduce orange, rust, or warm-earth accent colors. Sage only.
- Do not use Inter, Roboto, Arial, or system-ui as the primary font — keep Instrument Serif + Geist.
- Do not add carousels, parallax effects, or particle backgrounds. The aesthetic is restraint.
- Do not surface a "blog" or "writing" section unless Syra explicitly adds posts. Empty sections look worse than absent ones.
- Do not auto-generate or rewrite Syra's voice — propose changes, let her approve.
- Do not break the single-page structure of `index.html` by splitting it into per-section files.
- Do not use emojis in body copy (gallery captions are the only place anything cute lives).

---

## Deploy

This is a static site. To host:

- **Easiest**: drop the project folder into [netlify.com/drop](https://app.netlify.com/drop) — live in 60 seconds.
- **GitHub Pages**: push to a repo, enable Pages on the `main` branch / root.
- **Vercel**: `vercel` from the project root. No config needed.

Update `https://drive.google.com/file/d/1qoxOWEC2VVNqLJO0qaXE9jaDTlwo9Sbn/view?usp=sharing` (the résumé link) if the PDF changes. It appears in: nav, hero CTAs, contact section.

---

## Common tasks

**Add a new case study**: copy `uat-triage.html` → rename → swap content → add a `<a class="project">` card in `index.html`'s `<section id="projects">`. 6 cards is the visual sweet spot; if you go to 7+, consider featuring 3 and putting the rest in a "more projects" subsection.

**Change Syra's "currently looking for" status**: search for `Fall 2026` in `index.html` and `uat-triage.html` (it appears in the hero pill and contact section).

**Update résumé link**: search for `1qoxOWEC2VVNqLJO0qaXE9jaDTlwo9Sbn` — replace all occurrences.

**Test mobile**: Chrome DevTools (Cmd+Opt+I → device toolbar). Breakpoints: 880px (hobbies), 820px (story), 760px (projects), 720px (work timeline + gallery), 600px.
