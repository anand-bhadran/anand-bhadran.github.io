# Portfolio Website — Handoff & Architecture Guide

Personal portfolio site for **Anand Bhadran**, hosted on GitHub Pages (`https://github.com/anand-bhadran/anand-bhadran.github.io.git`, branch `main`) at **`https://anand.easynavapp.com`**.

---

## 1. Repository Structure

Single-page static site with **no build step, bundler, or npm dependencies**.

- `index.html` — Entire site (inline `<style>`, semantic HTML, inline vanilla ES5-compatible `<script>`).
- `CNAME` — Custom domain (`anand.easynavapp.com`).
- `.gitignore` — Ignores `.DS_Store` and the 5 large original image files in `assets/`.
- `assets/` — Tracked web-optimized assets:
  - `avatar.jpg` (800×800 light-mode portrait)
  - `avatar-dark.jpg` (800×800 moonlit low-light portrait for dark mode)
  - `anand-console-icon.png`, `yt-royal-cannons.jpg`, `travel.jpg`, `yoga.jpg`
- `HANDOFF.md` — This guide.

---

## 2. Key Implementation Details (`index.html`)

### Theme & Dark Mode
- Light mode (`:root`): warm parchment/stone palette (`--paper: #ece8df`, `--paper-2: #e2ddd2`, `--card: #f4f1ea`).
- Dark mode (`@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]`): slate-indigo palette (`--paper: #1d1c2b`, `--paper-2: #242336`, `--card: #2a293e`).
- Theme toggle (`.theme-btn`) persists choice in `localStorage` under `ab-theme`.
- Hero portrait swaps `.avatar-light` (`assets/avatar.jpg`) and `.avatar-dark` (`assets/avatar-dark.jpg`) based on theme. Both modes use a radial `mask-image` edge fade so the circle blends into the page background.

### Hero Orbit (`#top` / `.portrait`)
- `.orbit` and `.orbit-pill` do not rotate. Every 3 seconds JS picks a random pill and adds `.glare` for a faint gliding sheen (`@keyframes glare`).
- Pills are generated dynamically in JS from `.skills .sk` (the **Tools & Stack** cards, excluding `Core`).
- Each pill inherits its card's `--hue` pastel border (`applyPastelBorders('.sk', 48)`, same 48% mix as the orbit pills). Cards use three hue groups: Data* (except Database) = blue (`212`), CRM/GTM/Revenue = amber (`28`), AI/Programming/Database = violet (`275`). Clicking a pill smoothly scrolls to its matching Skills card (`scrollIntoView` + `.is-flash`).

Page order: Hero, Skills (`#skills`), Portfolio Showcase (`#work`), Experience (`#route`), Life (`#life`), Social (`#connect`). Top nav links follow this same order.

### Portfolio Showcase (`#work`)
- Driven by `SHOWCASE` and `PREVIEWS` (inline SVG illustrations) in `<script>`.
- Filter buttons are generated automatically from each item's `kind`.
- Current items: `Easy Nav` (`https://easynavapp.com`), `Easy Feed` (`https://feed.easynavapp.com`), `Sales Dashboards` (Tableau Public), and `Streamlit apps` (`Coming soon`).
- Intentionally only `Coming soon` badges are used (no `Live` / `In testing` pills).

### Skills (`#skills`)
- **Core strengths:** Standalone full-width `.sk.core-block` card above **What I work with**.
- **What I work with (`Tools & Stack`):** 10 cards in a 2-column grid (`1fr 1fr`, `align-items: start`; 1 column `<= 720px`).
- **Pill conventions:**
  - `SKILL_ICONS` JS map injects a `16×16` SVG icon into every `.chips span`. **When adding or renaming a skill pill, add/update its key in `SKILL_ICONS` too.**
  - `.sub` = subtle pill (faded muted text, no special color). Used for the 4 skills still being learned: `Informatica`, `REST API`, `Salesloft`, `DealHub`.
  - Card titles drive the orbit pills, so renaming or reordering a card updates the orbit too. Current card order: Data Analysis, Data Governance, Data sources, Data Visualisation, AI, Programming, Database, CRM, GTM Automation, Revenue Operations.

### Contact Modal & Email Delivery (`#contactModal`)
- All 3 `[data-open-contact]` triggers (top nav, hero CTA, Social `Email` tile) open `#contactModal`.
- Shows `anandb4141@yahoo.co.in` (assembled in JS as `EMAIL` to avoid raw HTML scraping) with a **Copy email id** button (`navigator.clipboard` + `execCommand` fallback).
- Required form fields: `Name`, `Your email` (validated), `Message`, plus a hidden `_honey` honeypot.
- Submits via `fetch` (`POST`, `Content-Type: text/plain;charset=utf-8` to avoid CORS preflight) to Anand's **Google Apps Script Web app** (`FORM_ENDPOINT`, deployed under `easynav.labs@gmail.com`), which emails `anandb4141@yahoo.co.in` via `MailApp.sendEmail` with `replyTo` set to the visitor's email.
- **Apps Script note:** If you ever update the Apps Script code in `script.google.com`, you must go to **Deploy → Manage deployments → Edit → Version: New version → Deploy** (with `Execute as: Me` and `Who has access: Anyone`) for changes to go live. Avoid editing in a multi-account Chrome session if `authuser=1` causes redirect quirks; test anonymous `POST` with `curl`.

---

## 3. Pending / Future Updates

1. **Streamlit links:** Social tile (`data-todo="streamlit"` in `#connect`) still points generically to `https://share.streamlit.io/`, and the `Streamlit apps` card in `SHOWCASE` is `Coming soon` without a `url`.
2. **Pills to learn:** `Informatica`, `REST API`, `Salesloft`, and `DealHub` use the subtle `.sub` style. Promote them to normal pills once learned.

---

## 4. Verification Commands

Run from repo root:

```bash
# 1. Local preview
python3 -m http.server 8000

# 2. Validate inline JS syntax and verify every skill pill has an icon in SKILL_ICONS
python3 -c "
import re, html as htmllib, subprocess, tempfile
src = open('index.html').read()
m = re.search(r'<script>(.*?)</script>', src, re.S)
with tempfile.NamedTemporaryFile('w', suffix='.js', delete=False) as f:
    f.write(m.group(1))
    path = f.name
assert subprocess.run(['node', '--check', path]).returncode == 0
skills_sec = re.search(r'<section id=\"skills\"[^>]*>(.*?)<div class=\"two\">', src, re.S).group(1)
chips = re.findall(r'<div class=\"chips\">(.*?)</div>', skills_sec)
pills = [htmllib.unescape(x.strip()) for c in chips for x in re.findall(r'<span[^>]*>(.*?)</span>', c)]
icons = set(re.findall(r\"'([^']+)': '<\", m.group(1)))
missing = [p for p in pills if p not in icons]
print('Pills:', len(pills), 'Missing icons:', missing)
assert not missing
"
```
