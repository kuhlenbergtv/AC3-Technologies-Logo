# AC3 Technologies — Logo Brand Sheet (FINAL)

**Status: FINAL.** Adopted by Wallace, Dec 2, 2026. The mark went
through four rounds (spade pip → A-cut spade → diamond) and the
wordmark through a five-way lettering test; Wallace picked the
**diamond + A** mark and **V3 — serif caps** lettering. The "3" in
this final art is the **stock DejaVu Serif Bold glyph with its sharp
top corners kept**, at Wallace's direction (see "The 3" below).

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

## The 3 — sharp top corners, as drawn

The "3" is the **stock DejaVu Serif Bold glyph**, rendered as plain
text in both masters — sharp top corners exactly as the font draws
them, kept at Wallace's direction (Dec 2, 2026).

The history, so nobody re-opens it: Wallace's note *"Sharp corner at
the top of the 3"* was first read as a defect report, and a softened
variant was built — the glyph outlined to a path, the top-left vertex
filleted, then, on his follow-up *"Top right corner is what I
meant"*, the top-right shoulder filleted as well. Wallace then
clarified the note had named a feature he wanted **kept**, not a
defect: *"I want a sharp top corner 3."* Both softenings were
reverted the same day; the masters went back to plain text rendering
of the glyph (no outline, no `platT3` gradient).

Verified after the revert: the header master is byte-identical to
the V3 lettering-test file (`lettering/lettering_v3.svg`) and its
render is **pixel-identical** to that test's render, the "3" region
included; in the stacked master the "3" ink bounding box matches the
outlined version's placement exactly, with differences confined to
the glyph's own corners and text-hinting edges. The final sheet
shows a single zoom of the "3", labelled "3 — sharp top corners, as
drawn".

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
- `ac3-technologies-header.svg` — header lockup, serif V3, stock 3
- `ac3-technologies-stacked.svg` — stacked lockup, serif V3, stock 3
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
  production sizes, the header and mark at actual small size, and a
  zoom of the 3 labelled "3 — sharp top corners, as drawn"

## Superseded

Everything before this folder is superseded as a set: the spade
rounds (`refined/`, `mix_*`), the "Ace Technology" wording
(`nospade/`), the sans-serif AC3 wording (`ac3/`), the serif
lettering test round (`lettering/` — though the final header master
is identical to its V3 file, the round itself is not the deliverable),
the briefly-shipped softened-3 variant (repo commits e3990bb and
ddc49e7 — reverted, do not resurrect), and the stale masters an
earlier pass copied into `final/` (removed — this set replaces
them). The production set is built only from the masters in this
folder.
