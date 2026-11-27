---
name: design-to-hubspot
description: Turn a design (Figma link, PDF, screenshots or existing HTML) into this HubSpot theme: theme settings, then Header/Footer, then modules with editor fields. Use when the user asks to update the boilerplate from a design, build pages or modules from a Figma/PDF/HTML, or start a new client project from a design.
---

# Design → HubSpot

CLAUDE.md wins over everything here. Reference only: `Developer AI/PROJECT-BOOTSTRAP.md` (Phases 0–3). Never use its Slick/jQuery, GSAP, `!important`, `vendor.css` or `global.html`.

## 0. Inputs (ask once, in one message)
1. **Design source:** Figma link (a frame/page link with `node-id`), or PDF / screenshots in `Design/`, or existing HTML. Several are fine.
2. **HubSpot portal ID** (dev/sandbox only). Every `hs` command gets `--account=<portal id>`; never the account name, never the CLI default. Check the CLI is logged in to that portal first; stop if not. Never touch a live client portal without an explicit yes.
3. **Pages in scope** and the project name.

Source check: Figma connected and the link opens (one test call) → exact values. Otherwise PDF/screenshots/HTML → measured values; say so in one line and mark every number "measured, please confirm". Nothing to see → stop and ask. Never guess a design you cannot see.

## 1. Extract
Collect with counts (how often each is used): colors (text / background / border), type (family, size, weight, line height, letter spacing), spacing (padding, gaps), radii, button styles, form field styles, header/footer styles, and frame widths (which artboard is desktop / tablet / mobile).

## 2. Clean into tokens
- Whole px. Merge only fractional drift (15.8 → 16). Never merge two distinct whole values below 20px.
- Drop values used once (except the largest display size). Merge colors whose channels are all within 8; keep the more frequent.
- Fit them to OUR structure, not a new one:
  - Global colors: the 16 slots in CLAUDE.md (primary, text, secondary, white, page_bg, heading, dark, tints, muted, accent, primary_dark, highlight, border). Map each design color to a slot; list design colors with no slot.
  - Fonts: primary (Google) and secondary. If a font is not a Google font, flag it (Adobe kit link needs a code edit in `layouts/base.html`).
  - Sizes: H1–H6 and body for each tier (desktop / ≤1366.98 / ≤1200.98 / ≤991.98 / ≤767.98).
  - Spacing: content width, gutter, section padding S/M/L per tier, element spacing, grid gap, button gap, card and image radius.
  - Buttons: the 9 variants (text, background, border, radius, padding, hover). Forms and tables as in `theme/fields.json`.
  - Header and footer colors (Website header / footer settings).

## 3. Approval gate (do not skip)
Show one table: design value → theme setting → proposed value, plus the items that do not fit (extra colors, unusual breakpoints, a new font). Ask: "Confirm these and I'll update the theme settings." Change nothing before the yes.

## 4. Theme settings
Edit `theme/fields.json` defaults only (colors, fonts, sizes, spacing, buttons, forms, header, footer). No new CSS for values the settings already cover. Re-check the result against CLAUDE.md DESIGN TOKENS (contrast pairs: text 4.5:1, outline borders 3:1).

Then generate the project style guide sheet from the code (never by hand, so it always matches what is set):
`node tools/style-guide.js --project="<name>" --design="<Figma link or Design/ file>" --portal=<portal id> --out="docs/<name> - Style Guide.csv"`
Add `--comments="..."` for font substitutions and deviations from the design. Logins never go in the sheet (it says "In 1Password"). Re-run it after any later theme-settings change.

## 5. Header and Footer
Update the existing modules (`header`, `header-simple`, `footer`) to match the design through their fields and the Website header / footer settings. Only change module HTML/CSS where the design needs a structure the fields cannot give.

## 6. Modules, one design section at a time
1. List every section of every in-scope page. For each: reuse the **Base Module** if it fits, else a module from `library/` (see `library/README.md`), else build a new one.
2. **Show the field plan for approval before building a new module:** module name, layout options, extra fields (image position, card color, columns…). Every module keeps the Base Module groups (content, background, spacing, alignment, show/hide).
3. Install a library module by `library/README.md`. Build a new one by the README "Base Module clone checklist" (copy base-module, rename class, no module.js code, CSS in the one `main.css` section in page order with its media queries, only the five breakpoints).
4. Use the Utilities classes (`flex`, `grid`, `items-center`…) in the HTML instead of repeating declarations.
5. Anything reusable → also copy to `library/<name>/` and update the library index.

## 7. Pages
Build each in-scope page as a page template or a page using the modules, with content from the design (real text; never invented stats, quotes or logos). Images from the design go through the image fields (alt text, no size controls).

## 8. Upload and accuracy check
1. Upload from the repo root: `hs cms upload theme custom-boilerplate --account=<portal id>` (exclude any `undefined/` folder). HubSpot serves pre-rendered pages: republish pages after module HTML changes.
2. Screenshot each page at 1440, 1024, 768 and 390 (Playwright; headless Chromium, `executablePath` to the installed Chromium if the harness build is missing).
3. Compare each against its design frame / PDF page. Tolerance 4–5px (baseline C7). Check: layout, spacing, font size and weight, colors, image crops, button styles, alignment, no horizontal scroll, keyboard focus visible.
4. Fix the differences and repeat. Report what could not be matched and why.
5. Do not run `npm run qa` unless the user asks in that turn.

## 9. Handover
One short report: tokens applied, modules reused / new / added to the library, pages built, differences left, items needing a decision. Regenerate the style guide sheet (step 4) and attach its path. Commit only when asked.

## Never
- Touch the Luma project or its portal.
- Commit or print tokens, `.env` or credentials.
- Invent data, copy, client feedback or numbers.
- Delete or change portal content the user did not ask about.
