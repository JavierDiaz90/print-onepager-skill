# print-onepager

A Claude skill for building **A4 print-ready one-pagers, sell sheets, and infographics** in a
serious institutional "sand" style — warm paper, charcoal ink, serif headlines, mono labels,
restrained indigo + green accents, a textured dark hero, boxed stats, and partner/backer trust
lines — that fit **exactly on a single A4 page** for clean PDF export.

![Template preview — a complete A4 one-pager in the institutional sand style](assets/preview.png)

## What's in here

| File | Purpose |
|---|---|
| `SKILL.md` | The skill: when to use it, the verify-fit workflow, design system, content principles, export settings |
| `assets/template.html` | A complete, fits-A4-out-of-the-box starter — copy it and replace the content |
| `references/design-system.md` | Full color/type tokens + a copy-paste component library |
| `print-onepager.skill` | The packaged skill, ready to install |

## The core idea

The page is a fixed A4 flexbox column: the **hero and footer hold their height, the body in
the middle absorbs the slack** so the footer always pins to the bottom. A one-pager that
overflows A4 is broken — and you can't tell from the live preview (the sheet has
`overflow:hidden`), so the skill **measures fit programmatically** instead of eyeballing it.

## Install

**Claude Code / desktop:** install the packaged skill —

```bash
# from this repo
claude skill install print-onepager.skill
```

…or drop the `print-onepager/` folder into your skills directory. Once installed, just ask
Claude things like *"make an A4 one-pager for our product,"* *"turn this brief into a printable
sell sheet,"* or *"build a fact sheet PDF"* and the skill takes over.

## Use the template directly (no skill needed)

```bash
# preview it
cd print-onepager/assets && python -m http.server 8000
# open http://localhost:8000/template.html, copy it, edit, then:
# Print → Save as PDF → A4 → Margins: None → enable "Background graphics"
```

## Design system at a glance

- **Surfaces:** warm sand paper, off-white cards, hairline borders, small radii, no heavy shadows.
- **Type:** Source Serif 4 (headlines + stat numbers), Inter (body), JetBrains Mono (labels).
- **Accents (sparingly):** indigo `#3F49E1` for brand/labels/numbers, emerald `#1E8E55` for
  success states only. Everything else stays sand + charcoal.
- **Content for institutions:** prefer credible track-record stats and named partners over
  vanity counts; strip screen-only CTA buttons for print.

---

Built with [Claude Code](https://claude.com/claude-code).
