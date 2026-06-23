# Design system & component library

Read this alongside `assets/template.html`. The template already includes the tokens and the
most common components; this file is the full menu — copy snippets in as needed, and consult
the tables when you want to change a value deliberately rather than guess.

## Design tokens

### Surfaces (the "sand" palette)
| Token | Value | Use |
|---|---|---|
| `--paper` | `#f4f2ea` | the sheet background |
| `--paper-2` | `#ece8dd` | footer band |
| `--card` | `#fffefb` | card / box surfaces |
| `--ink` | `#1b1a15` | primary text (warm near-black) |
| `--ink-2` | `#2c2a23` | secondary text |
| `--grey-1` | `#eeeae0` | icon-square fill |
| `--grey-3` | `#d6d1c4` | hairline borders / dividers |
| `--grey-4` | `#8c887c` | faint marks |
| `--grey-5` | `#615d52` | muted/label text |
| `--hero-0` / `--hero-1` | `#13120d` / `#23211a` | hero gradient (warm charcoal) |

### Accents (two, used sparingly)
| Token | Value | Meaning — where it's allowed |
|---|---|---|
| `--accent` | `#3F49E1` (indigo) | **brand**: section eyebrows, step numbers, mockup card titles, primary actions |
| `--accent-soft` | `#AEB5F4` (periwinkle) | the accent on the **dark hero** (kicker, hero contour lines) |
| `--ok` | `#1E8E55` (emerald) | **success only**: status chips, positive results, checkmarks |
| `--ok-soft` | `rgba(30,142,85,0.12)` | success chip background |

Rule of thumb: if a teammate asks for "some color," reach for indigo on labels/numbers and
green on status — never large color fills. Most of the page stays sand + charcoal. To rebrand,
change `--accent` (and `--accent-soft`) to the org's brand color; leave the sand + green.

### Type
| Family | Role |
|---|---|
| Source Serif 4 | headlines (`h1`, `.sec-title`, `.posbanner .pt`) and big stat numbers — this is what reads "institutional" |
| Inter | body copy |
| JetBrains Mono | eyebrows, labels, numbers-as-labels, footer, urls |

## Components (copy-paste)

The template ships with: hero, mockup card, numbered steps, copy/stat split, positioning
banner, trust line, and footer. Below are the additional variants.

### Proof-stat bar (4 boxes, full width)
A row of credible numbers. Use real track-record stats, not vanity counts.
```html
<div class="sec">
  <div class="sec-h">In production</div>
  <div class="proofbar">
    <div class="pstat"><div class="v">$17B+</div><div class="l">Settled</div></div>
    <div class="pstat"><div class="v">100+</div><div class="l">Customers</div></div>
    <div class="pstat"><div class="v">5.5+</div><div class="l">Years operating</div></div>
    <div class="pstat"><div class="v">10+</div><div class="l">Audits</div></div>
  </div>
</div>
```
```css
.proofbar { display:grid; grid-template-columns:repeat(4,1fr); gap:11px; }
.pstat { background:var(--card); border:1px solid var(--grey-3); border-radius:6px; padding:17px 13px; text-align:center; }
.pstat .v { font-family:'Source Serif 4',serif; font-size:31px; font-weight:600; letter-spacing:-0.02em; color:var(--ink); line-height:1; }
.pstat .l { font-family:'JetBrains Mono',monospace; font-size:8.4px; letter-spacing:0.08em; text-transform:uppercase; color:var(--grey-5); margin-top:8px; }
```

### 2×2 feature grid (icon + title + desc)
```html
<div class="grid2">
  <div class="g2"><span class="g2ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></span>
    <div><div class="g2t">Feature title</div><p class="g2d">One or two lines of supporting detail.</p></div></div>
  <!-- repeat ×4 -->
</div>
```
```css
.grid2 { display:grid; grid-template-columns:repeat(2,1fr); gap:7px; }
.g2 { display:flex; gap:11px; background:var(--card); border:1px solid var(--grey-3); border-radius:5px; padding:11px 12px; }
.g2ic { width:30px; height:30px; border-radius:6px; background:var(--grey-1); border:1px solid var(--grey-3); display:flex; align-items:center; justify-content:center; color:var(--ink); flex-shrink:0; }
.g2ic svg { width:17px; height:17px; }
.g2t { font-size:10.5px; font-weight:700; margin:1px 0 3px; }
.g2d { font-size:8.5px; color:var(--grey-5); line-height:1.5; margin:0; }
```

### 3-column capability cards
```css
.cards3 { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }
.c3 { background:var(--card); border:1px solid var(--grey-3); border-radius:6px; padding:14px; display:flex; flex-direction:column; }
.c3 .ic { width:38px; height:38px; border-radius:8px; background:rgba(63,73,225,0.08); border:1px solid rgba(63,73,225,0.26); color:var(--accent); display:flex; align-items:center; justify-content:center; margin-bottom:12px; }
.c3 .name { font-family:'Source Serif 4',serif; font-size:15px; font-weight:600; margin:0 0 6px; }
.c3 .more { margin-top:auto; font-family:'JetBrains Mono',monospace; font-size:8px; font-weight:600; color:var(--accent); padding-top:10px; border-top:1px solid var(--grey-3); }
```
Indigo-tinted icon squares (`rgba(63,73,225,0.08)` fill, `0.26` border) are good for product
cards where you *want* the brand to show; plain grey icon squares for everything else.

### "Readiness" grid (5 bullet phrases inside a bordered box)
Great for filling space with substance — a heading plus a 2-column list of bold-led points.
```html
<div class="posbanner">
  <p class="pt">A positioning headline.</p>
  <div class="rd-grid">
    <div class="rd-item"><span class="rd-dot"></span><span><strong>Bold lead.</strong> Short elaboration of the point.</span></div>
    <!-- ×5; the 5th sits alone bottom-left, which is fine -->
  </div>
</div>
```
```css
.posbanner .rd-grid { display:grid; grid-template-columns:1fr 1fr; gap:9px 26px; margin-top:14px; text-align:left; }
.posbanner .rd-item { display:flex; gap:9px; font-size:9px; line-height:1.45; color:var(--grey-5); }
.posbanner .rd-item .rd-dot { width:5px; height:5px; border-radius:1px; background:var(--accent); margin-top:5px; flex-shrink:0; }
.posbanner .rd-item strong { color:var(--ink); }
```

### Qualitative value boxes (instead of stat numbers)
Same `.rs-stats` boxes as the template, but with a short label + caption instead of a number —
use when you want the split layout but don't have (or want) numbers:
```html
<div class="rs-stats">
  <div class="stat"><div class="v">Curated</div><div class="l">Vetted sources</div></div>
  <div class="stat"><div class="v">Multi-chain</div><div class="l">Cross-chain ready</div></div>
  <div class="stat"><div class="v">One API</div><div class="l">Single integration</div></div>
</div>
```
Keep titles to ~1–2 words so they stay on one line in the small boxes.

### Audience strip
```html
<div class="sec"><div class="sec-h">Built for</div>
  <div class="audience"><span class="aud">Banks</span><span class="aud">Fintechs</span><span class="aud">Wallets</span><span class="aud">Brokers</span></div></div>
```
```css
.audience { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
.aud { font-family:'JetBrains Mono',monospace; font-size:9.5px; padding:9px 15px; background:var(--card); border:1px solid var(--grey-3); border-radius:6px; color:var(--ink-2); }
```

## Icons
Use simple inline SVGs at `viewBox="0 0 24 24" fill="none" stroke="currentColor"
stroke-width="1.8"` so they inherit color (ink in grey squares, indigo in tinted squares,
white on dark). Keep them line-style and consistent. For real brand/partner/token logos, drop
SVGs into `assets/` and reference them — don't approximate well-known logos with CSS.

## Layout math (defaults that fit)
- Sheet content width ≈ 186mm (210 − 12mm side padding ×2). Plan grids against that.
- Hero ≈ 290–310px tall (driven by the mockup card). Keep the mockup short enough to sit
  inside the hero band.
- Body holds **3–5 sections** comfortably. More than that and the type gets too small to read
  in print.
- Healthy section gaps are ~12–20px (see the fit check in SKILL.md). If gaps are big, enlarge
  cards; if it overflows, shrink them.

## When the page looks half-empty
This is the most common issue, and it has a satisfying fix: **make the cards bigger**, don't
just live with big gaps. Bump card padding, title/body font sizes, and icon sizes; or add a
section (readiness grid, audience strip, trust line). Re-run the fit check after each change.
