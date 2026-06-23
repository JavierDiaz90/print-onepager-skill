---
name: print-onepager
description: >-
  Create polished, A4 print-ready one-pagers, sell sheets, and infographics in a serious
  institutional "sand" style — warm paper, charcoal ink, serif headlines, mono labels,
  restrained indigo + green accents, a textured dark hero, boxed stats, and partner/backer
  trust lines — that fit EXACTLY on a single A4 page for PDF export. Use this skill whenever
  the user wants a one-pager, product one-pager, sell sheet, leave-behind, fact sheet,
  capabilities sheet, printable infographic, single-page PDF, or marketing/product sheet —
  especially for institutional, B2B, fintech, or crypto audiences — even if they don't say
  "sand style" or "A4" explicitly. Also use it when turning a product page or brief into a
  printable single-page document, or when an existing one-pager needs new sections,
  restyling, or fit fixes. Do NOT use it for multi-page documents, slide decks, or web
  landing pages (those scroll; one-pagers do not).
---

# Print One-Pager (Institutional "Sand" Style)

This skill builds a **single A4 page** (210 × 297 mm) that prints to a clean one-page PDF: a
product one-pager, sell sheet, fact sheet, or infographic. The look is deliberately
**institutional and serious** — warm "sand" paper, charcoal ink, serif headlines, monospace
labels, and one or two restrained accent colors. It is the opposite of a busy consumer
landing page.

The whole point is **everything fits on one page, edge to edge, with nothing cut off**. That
is a hard constraint, so this skill treats A4 fit as something you *measure*, not eyeball.

## The one idea that makes this work

The page is a fixed-size flexbox column. The hero and footer hold their natural height; the
**body in the middle absorbs the leftover space** so the footer always pins to the bottom:

```
.sheet  → width:210mm; height:297mm; overflow:hidden; display:flex; flex-direction:column;
  .hero → flex-shrink:0;                    (dark band, natural height)
  .body → flex:1 1 auto; justify-content:space-between;   (sections spread to fill)
  .foot → flex-shrink:0;                    (pinned to bottom)
```

Why `flex-shrink:0` on hero and footer matters: if you skip it, when content slightly
overflows, flexbox silently *squeezes the hero* — clipping the headline and pushing the
mockup out of the dark band — instead of letting you see the overflow. Lock them, and the
body becomes the single place that flexes.

`justify-content:space-between` on the body then distributes any slack as even gaps between
sections. Too much slack = big ugly gaps; overflow = content falls off the page. You tune
content size until the gaps are pleasant (~12–20px) and overflow is zero.

## Build workflow

1. **Copy the template.** Start from `assets/template.html` — it's a complete, working A4
   page with the design system already wired up. Save it as a new file in the user's project.
2. **Mock the content first, design second.** Fill in real copy section by section before
   fussing over polish. Pull components from `references/design-system.md` (mockup card, step
   row, 2×2 grid, stat boxes, proof bar, positioning banner, readiness grid, trust line,
   3-column cards). Keep the section count to ~3–5 in the body.
3. **Serve and verify fit** (see below). This is non-negotiable — a one-pager that overflows
   A4 is broken, and you cannot tell by looking at the live preview because the sheet has
   `overflow:hidden`.
4. **Iterate on fit** until overflow is 0, the footer is pinned, and gaps look even.
5. **Export to PDF** (see below) and tell the user the exact print settings.

## Verify fit (do this after every meaningful change)

Serve the file (`python -m http.server` or the preview server) and run this in the page
(`preview_eval` or devtools). It returns the three numbers that decide whether the page is
correct:

```js
(() => {
  const sheet = document.querySelector('.sheet');
  const sr = sheet.getBoundingClientRect();
  const foot = document.querySelector('.foot').getBoundingClientRect();
  const secs = [...document.querySelectorAll('.body > .sec')];
  const gaps = [];
  for (let i = 1; i < secs.length; i++)
    gaps.push(Math.round(secs[i].getBoundingClientRect().top - secs[i-1].getBoundingClientRect().bottom));
  // body slack = how much empty space space-between is distributing
  const body = document.querySelector('.body');
  const cs = getComputedStyle(body);
  const avail = body.getBoundingClientRect().height - parseFloat(cs.paddingTop) - parseFloat(cs.paddingBottom);
  const content = secs.reduce((a, s) => a + s.getBoundingClientRect().height, 0);
  return {
    overflow_px: sheet.scrollHeight - sheet.clientHeight,   // MUST be 0
    footer_pinned: Math.abs(foot.bottom - sr.bottom) < 2,   // MUST be true
    section_gaps: gaps,                                      // aim ~12–20px, even
    slack_px: Math.round(avail - content),                  // big slack → enlarge cards
  };
})()
```

Read the result like this:

- **`overflow_px > 0`** → content runs off the page. Trim: reduce card padding, font sizes,
  section margins, or the hero/body bottom padding. Start with whatever you added last.
- **`footer_pinned: false`** with `overflow_px: 0` → shouldn't happen if the skeleton is
  intact; check that hero/footer have `flex-shrink:0` and body has `flex:1`.
- **`slack_px` large (≳ 50px)** → the page looks empty with big gaps. **Enlarge content** to
  fill it: bump card padding, title/body font sizes, icon sizes, or add a section (a
  readiness grid or trust line). This is the most common "it looks half-empty" fix.
- **`section_gaps` uneven or huge** → usually a symptom of large slack; fixing slack fixes
  the gaps because `space-between` redistributes.

Also confirm any hero mockup card is **contained inside the hero band** (its bottom ≤ the
hero's bottom), since `overflow:hidden` on the hero will clip anything that spills.

When you change sizes to chase fit, change one or two things, re-measure, repeat. It
converges in 2–3 passes. Don't try to nail it in one shot.

> **Heads-up on the preview screenshot tool:** in some setups it times out. The numeric
> `preview_eval` check above is the source of truth — trust the measurements even when a
> screenshot won't render.

## The design system (short version)

Full tokens, rules, and copy-paste components are in **`references/design-system.md`** — read
it before building. The essentials:

- **Surfaces:** warm sand paper for the sheet, an off-white for cards, a slightly deeper sand
  for the footer band. Hairline borders, small radii (5–7px), no heavy shadows.
- **Type:** Source Serif 4 for headlines and big stat numbers; Inter for body; JetBrains Mono
  for eyebrows, labels, numbers-as-labels, and the footer. The serif is what makes it read
  "institutional" rather than "SaaS".
- **Hero:** a dark warm-charcoal band with a faint indigo glow on one side, subtle vertical
  contour lines, and a faded dot grid. It's the only dark element and the only place the
  brand accent glows.
- **Accents — use two, sparingly:**
  - **Indigo** = brand/navigation: section eyebrows, step numbers, card titles in mockups,
    the kicker (as soft periwinkle on the dark hero), and any primary action.
  - **Green** = success/validation only: status chips ("Live", "Passed", "Simulated") and
    positive results ("None detected", "Preserved"). Never decorative.
  - Everything else stays sand + charcoal. The restraint is the point — color is a signal,
    not a theme.

## Content principles for institutional audiences

These came from real BD feedback and matter for credibility:

- **Avoid vanity counts.** Big "300+ protocols / 27+ chains" numbers read as *shady* to
  serious institutions. Prefer **credible track-record stats** ($X settled, success rate,
  years operating, audits) or **qualitative value boxes** (e.g., "Curated · Vetted
  protocols"). Named, recognizable partners (Aave, Anchorage, etc.) are fine — those are
  credibility, not vanity.
- **Add real trust signals.** A "Integration partners · Backed by" line with recognizable
  names, and a footer "what's important to us" block (security, non-custodial, speed), do
  more than adjective-laden copy.
- **For print, strip screen-only chrome.** Remove hero CTA buttons (you can't click a PDF).
  Keep contact handles in the footer instead.

## Export to PDF

Tell the user to: **Print → Save as PDF → A4 → Margins: None → enable "Background graphics"**.
The template sets `@page { size:A4; margin:0 }` and `print-color-adjust: exact`, so it comes
out edge-to-edge on one page with the dark hero and colors intact.

Headless alternative:
`chrome --headless --print-to-pdf=out.pdf --no-margins http://localhost:8000/yourfile.html`

## Gotchas worth knowing

- **The Edit tool trims trailing spaces** in replacement strings. If you do find/replace like
  `" — "` → `", "`, the trailing space can vanish and you'll get `word,word`. Keep the needed
  space *inside* the replacement (e.g., replace `"X — Y"` with `"X, Y"`), not dangling at the
  end.
- **Two dark bands can be too much.** If the page already has a dark hero, make any
  mid-page positioning banner *light and bordered* rather than a second dark block.
- **One image, not twelve.** Logos/partner marks are best as real SVGs dropped into
  `assets/`; until you have them, tasteful text lockups read fine.
