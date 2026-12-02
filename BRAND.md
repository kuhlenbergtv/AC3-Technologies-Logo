# AC3 Technologies — Logo Brand Sheet (FINAL)

**Status: FINAL.** Adopted by Wallace, Dec 2, 2026. The mark went
through four rounds (spade pip → A-cut spade → diamond) and the
wordmark through a five-way lettering test; Wallace picked the
**diamond + A** mark and **V3 — serif caps** lettering, then asked for
the sharp corners at the top of the "3" to be softened — the top-left
first, then, on his correction, the top-right — both softened in this
final art (see "The 3" below).

**Fleet rollout** — replacing the AC3 header across the plug-ins with
this logo — is a **separate order**, not part of this finalization.

## The mark

A **diamond** — a square rotated 45° — with a deep-black face and a
chrome rim, and the letter **A in chrome centred in front of it**. The
diamond + A is the mark, and the **A stands for AC3**.

The A is the exact drawing that was cut out of the spade pip in the
earlier rounds, **filled with chrome** and set on the black diamond
face, so it reads identically on dark and light seats. A hairline
black keyline (#0A0C0F) rings the diamond outside the chrome rim so
the mark holds its edge on cream.

## The wordmark

"AC3" in **DejaVu Serif Bold caps** with "TECHNOLOGIES" in
letterspaced DejaVu Serif beneath, both filled with the silver
lettering gradient and a #101216 keyline. Serif on serif — the
sub-line echoes the caps' brackets, a heritage nameplate feel.

Tracking was re-solved for the longer word (TECHNOLOGIES, not
TECHNOLOGY) — glyphs untouched, no horizontal squeezing — so the
sub-line spans the same width as the line it replaced, evenly
distributed:

| Form | AC3 size | TECHNOLOGIES size | Letter-spacing |
|---|---|---|---|
| Header | 336 | 86 | 33 |
| Stacked | 289.16 | 80 | 19.45 |

## The 3 — top corners softened

Wallace, Dec 2, 2026: *"Sharp corner at the top of the 3."* In DejaVu
Serif Bold the "3" outline meets its top curve at a pointed vertex
(font coordinates (176, 1450), where the vertical left edge meets the
top stroke). For the final masters the "3" is **outlined to a path**
and that vertex is replaced with a **tangent-continuous quadratic
fillet, radius 60 font units** — a smooth radius matching the serif's
soft terminals. The glyph's weight, advance width and ink extents are
unchanged (verified: ink bounding box identical before/after).

Wallace then corrected the location, Dec 2, 2026: *"Top right corner
is what I meant."* The corner he meant is the **shoulder** of the
glyph — the on-curve point at font coordinates (1088.5, 1423.5) where
the flat top stroke runs into the descending curve of the upper bowl.
The tangents there are already aligned, but the curvature is
concentrated enough that the shoulder reads as a corner. It is
softened with the same treatment: the two quadratic segments meeting
at that point are cut back **60 font units of arc on each side** and
rejoined with a single **tangent-continuous quadratic fillet** whose
control point sits at the intersection of the two cut tangents. The
top-left fillet stays as shipped — he corrected the location, he did
not ask to revert the left. Verified by dense sampling of the outline
in both masters: the ink bounding box is **identical before and
after** (header: (951.58, 54.62)–(1140.42, 308.76); stacked:
(757.35, 542.39)–(919.86, 761.09)), and the advance width is
untouched — an outline edit changes no metrics.

Because a path does not take a text element's gradient the same way,
the "3" carries its own copy of the silver gradient
(`platT3`, userSpaceOnUse) whose extents were **measured from the
approved text rendering** (header: y −23…393; stacked: y 484.5…825.8)
so the chrome lands on the glyph exactly as it did as text — interior
shading matches the text original to ~1 unit on average. The only
other differences from the text original are anti-aliasing edge
effects (a path is not hinted like text) and the softened corner
itself. The final sheet shows a before/after zoom of the top-right
shoulder, labelled "3 — top-right corner softened".

## The three forms

| Form | Master | Use it for |
|---|---|---|
| Header lockup | `ac3-technologies-header.svg` | Plug-in header strips and wide, short seats. Diamond-A at left, AC3 over TECHNOLOGIES at right. |
| Stacked lockup | `ac3-technologies-stacked.svg` | Square-ish seats: splash screens, about boxes, browser tiles, documents. Diamond-A above the centred AC3 / TECHNOLOGIES wordmark. |
| The mark (diamond + A) | `ac3-technologies-mark.svg` | Small seats, icons, watermarks, anywhere the name already appears nearby. Verbatim copy of the approved mark master. |

## Colours (sampled from the SVG masters)

**Chrome — the rim and the A** (diagonal linear gradient, top-left →
bottom-right):

| Stop | Hex | Role |
|---|---|---|
| 0.00 | `#FFFFFF` | specular peak |
| 0.14 | `#EEF1F5` | highlight roll |
| 0.34 | `#AEB6C1` | upper mid |
| 0.50 | `#59616D` | lowlight band |
| 0.66 | `#D7DDE4` | lower sheen |
| 0.84 | `#8F97A2` | lower mid |
| 1.00 | `#454B54` | deep foot |

**Silver lettering** (vertical linear gradient):

| Stop | Hex |
|---|---|
| 0.00 | `#FBFDFE` |
| 0.42 | `#C9CED6` |
| 0.58 | `#828893` |
| 1.00 | `#DFE3E9` |

**Diamond face** (vertical linear gradient):

| Stop | Hex |
|---|---|
| 0.00 | `#1A1C21` |
| 0.55 | `#0D0E11` |
| 1.00 | `#060708` |

**Supporting values**

- Diamond outer keyline: `#0A0C0F`
- Lettering keyline: `#101216`
- Proof grounds used in this folder: near-black `#0B0C0E`, cream `#F4ECDC`

## Minimum sizes

- **Diamond + A mark:** verified at actual size on near-black and on
  cream — the A reads as a letter (legs, crossbar, counter) at **76 px
  and at 64 px**, and the chrome rim does not crowd it. Do not use the
  mark below 48 px.
- **Header lockup:** the 76 px render is the floor. At 76 px tall the
  serif "AC3" is fully legible and the diamond-A reads as a mark, but
  "TECHNOLOGIES" sits at the edge of legibility — its letterspaced
  serif caps resolve as a line of small caps rather than comfortable
  reading. For seats where the full name must be *read* at a glance,
  keep the header at 100 px tall or more; at 76 px use it where the
  name is supported by context (or use the mark alone).
- **Stacked lockup:** keep at 120 px wide or more.

## Clear space

Keep clear space of at least **25% of the diamond's diagonal** on all
sides. Nothing printed, no screen edge, no other logo inside that
zone.

## File inventory (this folder)

**Masters (SVG)**
- `ac3-technologies-header.svg` — header lockup, serif V3, softened 3
- `ac3-technologies-stacked.svg` — stacked lockup, serif V3, softened 3
- `ac3-technologies-mark.svg` — the diamond + A alone (verbatim copy
  of the approved mark master `ac3/ac3_a.svg`)

**Production PNGs (transparent)**
- `ac3-technologies-header-76.png` (271×76) · `-152.png` (543×152) ·
  `-304.png` (1086×304)
- `ac3-technologies-stacked-512.png` (512×418) · `-1024.png`
  (1024×836)
- `ac3-technologies-mark-64.png` · `-128.png` · `-256.png` ·
  `-512.png` · `-1024.png` (square)

**Proofs and sheet**
- `proofs/ac3-technologies-{header,stacked,mark}_on_dark.png` — on
  near-black `#0B0C0E`
- `proofs/ac3-technologies-{header,stacked,mark}_on_light.png` — on
  cream `#F4ECDC`
- `final_sheet.png` — the three final forms on near-black at
  production sizes, the header and mark at actual small size, and the
  before/after zoom of the 3's softened top-right corner

## Superseded

Everything before this folder is superseded: the spade rounds
(`refined/`, `mix_*`), the "Ace Technology" wording (`nospade/`), the
sans-serif AC3 wording (`ac3/`), the unsoftened serif lettering test
(`lettering/`), and the stale masters an earlier pass copied into
`final/` (removed — this set replaces them). The production set is
built only from the masters in this folder.
