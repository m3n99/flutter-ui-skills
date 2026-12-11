# Identity: a look that belongs to this app

Tokens make an app consistent. They don't make it *this* app. Left to defaults, every generated Flutter app lands in the same place: an indigo or purple seed, Inter or Roboto, everything in identical rounded cards, a greeting header over a 2 × 2 grid of KPI tiles. It is tidy and nobody could say what the app is about.

A direction (`directions.md`) is the chassis: density, depth, how round, how lively. The identity comes from a **brief** about this app's subject, written before any token is set. Skip this file only when the project already has a design system and a DESIGN.md with a brief: then you build inside that identity.

## 1. The brief: five lines before any token

| Line | Write | Not |
|---|---|---|
| **Subject** | what the app is, in its own world's words: "the order book where a neighbourhood bakery keeps tomorrow's pre-orders" | "a food app" |
| **Audience and setting** | who, where, for how long, in what light, with which hand: "the baker, before dawn, flour on the hands, glancing between trays" | "users" |
| **The job** | the one thing the app must make easy; it becomes the primary thing on the home screen | a feature list |
| **Feeling** | three words that rule something out: "warm, plain, unhurried" | "modern, clean, user-friendly" |
| **Signature** | one element from the subject's world that the app is remembered by (§ 2) | "nice cards" |

When the user hasn't said these, propose them yourself from what the project shows (name, data model, strings, store listing) and confirm in the intake round (`intake.md` › Direction): one short message, five lines, "is this right?". What the user fixes always wins: a brand color, a font, "make it look like app X".

## 2. Find the signature in the subject's world

Distinctive choices come from the subject's materials, tools, places and habits, not from a style gallery.

| Look at | It gives you |
|---|---|
| Materials and documents (a ledger page, a receipt, a prescription, a boarding pass) | rules and columns, a stamp, a perforated edge, a ticket notch, how totals are set |
| Tools and objects (a scoreboard, a stopwatch, a kitchen scale, a siren light) | numerals, dials, rings, stripes, a status light |
| Places (a pitch, a clinic, a market stall, a workshop) | color pairs, floor markings, signage |
| How its people write (amounts, dates, names, abbreviations; in Arabic: Naskh for reading, Kufi for signs, Ruq'ah for handwriting) | type choice, number style, what a "row" looks like |
| The brand, if there is one (logo, shopfront, packaging) | the seed color, a shape, a word. The logo's shape is a ready signature: its corner becomes the card radius, its curve the selection indicator, its outline the empty-state motif |

Signatures that are cheap to build in Flutter and carry meaning:

| App | Signature | Built with |
|---|---|---|
| Bakery pre-orders | each order as a slip: the quantity big at the start, the name and pickup time under it, a dashed tear line between slips | `displaySmall` with `FontFeature.tabularFigures`, a dashed line from one `CustomPainter` |
| Word puzzle game | letter tiles (square, thick bottom edge, big glyph) for answers and the score, and a crossword grid on the empty state | one `ShapeBorder`, `displayMedium` |
| News reader | serif headlines at display size with the section's color as a 4 px rule on the start edge | `BorderDirectional(start:)`, a serif family |
| Ambulance trip log | each trip as a route line (dot, line, dot) from pickup to drop-off, with the time in large numerals | a 20-line `CustomPainter` |
| Habit tracker | the week as seven rings that fill | `CircularProgressIndicator` with tokens |
| Recipe app | the ingredient list as a tear-off shopping slip with check boxes | a notched `ShapeBorder` |

One signature, in one to three places (the home hero, the record card, the empty state). Everywhere else stays quiet, which is what makes the signature visible. Build it once as a shared widget, from tokens, and record where it may appear.

## 3. Decide five things from the brief

**Color.** Seed from the brand or the subject (crust brown, pitch green, saffron, harbour blue), never the template's placeholder. With no brand color, the subject and the feeling words are the search terms for real palettes (Color Hunt, Coolors, Figma, Realtime Colors, Adobe Color); `color.md` says how to find, check, show and apply them. Name the palette, four to six colors with a job each: ink, paper, accent, and the status tones. The neutrals carry more of the mood than the accent: tint the surfaces toward the seed (`tonalSpot` does it lightly; `SurfaceStyle.eyeComfort` gives warm paper; `schemeOverride` sets exact surfaces). One accent does the pointing; a second color appears only if the content has two real categories. Decide which mode is home: an app used at night in a vehicle is dark-first. Then the contrast and soft-container tests.

**Type.** The typeface is most of the personality, and the cheapest change. Choose for the script first, then the feeling:

| Feeling | Latin | Arabic |
|---|---|---|
| Neutral, technical, clear figures | IBM Plex Sans, Source Sans 3 | IBM Plex Sans Arabic, Almarai |
| Friendly, rounded | Nunito Sans, Figtree, Rubik | Tajawal (no ₪: add a fallback), Rubik, Baloo Bhaijaan 2 |
| Geometric, confident | Manrope, Outfit, Plus Jakarta Sans, Sora | Readex Pro, Cairo |
| Characterful | Space Grotesk, Bricolage Grotesque, Instrument Sans | Noto Kufi Arabic (headlines), Changa |
| Reading | Newsreader, Literata, Source Serif 4, Fraunces (display) | Noto Naskh Arabic, Amiri (display) |

Inter and Roboto are fine choices when chosen; they are tells when they're just what was there. One family is enough; a second only when clearly different (serif display over sans body). Decide how big the one big thing is: a display size three or four times the body gives a screen a focal point that weight alone doesn't. When numbers are the content (money, scores, times), pick the family by its figures and use tabular figures. Bundle the font files (runtime font fetching flashes and fails offline), set `AppThemeConfig(fontFamily:, fontFamilyFallback:)`, and run `check_glyphs.py`.

**Shape.** Radius is temperament: 4–8 precise, 12–16 neutral, 20–28 friendly, pills playful. Set `AppRadius.card` / `.control` once. Not everything is a card: a ledger or a reading app carries structure with rules, columns and whitespace; cards are for things that are objects (a record, a tile).

**Rhythm.** Screen padding, row height and section gaps are tokens too. Give each screen one dense area and one open one; equal weight everywhere is what "flat hierarchy" looks like.

**Icons and pictures.** One icon family in one style (`Icons.*_rounded` or `*_outlined` throughout, or the project's icon package), sized by tokens. Empty states get a simple motif from the subject (the signature works well) drawn with a `CustomPainter` or one SVG, not stock blobs. Photos get fixed aspect ratios and one treatment.

## 4. The sameness check

Write the plan in six lines: palette (named), typeface, radius and card style, the home screen's primary thing, the signature, the motion level. Then ask of each line: **if this were a different app in another field, would the line still fit?** A line that would fit any app was a default, not a decision: redo it from the brief and say what changed.

Defaults that show up whatever the subject (fine when the brief calls for them, tells when it doesn't):

1. `ColorScheme.fromSeed(Colors.deepPurple)`, the Material baseline purple, or an indigo seed with no brand behind it.
2. Roboto or Inter because nothing was chosen; every title the same size and weight.
3. Every piece of content in the same rounded card with the same padding.
4. A 2 × 2 grid of KPI tiles, each with an icon in a tinted circle, on top of every home screen.
5. "Good morning, {name} 👋" with an avatar and a bell, in an app with no account and no notifications.
6. A gradient hero card with a big white number.
7. An icon in a tinted circle in front of every list row, though all rows are the same kind.
8. ALL-CAPS tracked labels over every section; "See all" on every section; emoji standing in for icons.
9. App bar actions, a FAB and bottom navigation all present because they exist, not because the flows need them.
10. Placeholder words: "Welcome back!", "Something went wrong", "No data".
11. One of the looks generated interfaces keep landing on: warm cream with a high-contrast serif and a terracotta accent; near-black with a single acid-green or vermilion accent; a broadsheet of hairline rules, zero radius and dense columns. Each is fine when the subject asks for it, and a tell when it arrived with no reason.
12. A big number over a small label with a gradient accent behind it, as the hero of every screen.
13. 01 / 02 / 03 markers, eyebrows and dividers on content that isn't a sequence: structure that says nothing true about the content.

## 5. Spend boldness in one place

**Premium is structure, not effects.** What makes a screen feel expensive is a clear hierarchy, one type scale used with restraint, a consistent spacing rhythm, aligned edges, calm solid surfaces, real data and words that say what happens. Glass, blur, glow, gradients and heavy shadows hide weak structure rather than fix it: don't reach for them unless the user asks. When a screen looks cheap, fix the structure first (`anti-patterns.md`), then judge it again.

The signature and the screen's primary thing get the design budget. Everything around them is disciplined: neutral surfaces, one accent, standard components, the tokens. After the screenshots are rendered, take one thing away from each screen: a border, a tint, an icon, a label that carries no information. Screens improve more often by removal than by addition.

### The home screen pass

The home screen is where generated apps look most alike. Before calling it done, run it through these six:

1. **Cut what is only decoration**: background blobs, illustrations unrelated to the data, a tinted circle behind every icon, gradients that carry nothing.
2. **The app's name and mark at the top**, small (`titleMedium` and the mark at 24–32 px), in the place a greeting usually takes. Show the mark once: it doesn't repeat on cards or in empty states.
3. **One brand color, only where the eye should go**: the primary action, the selected state, the hero number. Everything else stays neutral.
4. **The main number is the hero**: display size, tabular figures, its label and what changed since last time, on a quiet surface. No gradient card behind it (item 6 above).
5. **Reuse the mark's shape in the screen**: card corners, the selection indicator or the empty-state motif take the logo's geometry. The brand shows up without a second logo.
6. **Solid surfaces, no effects for effect's sake**: depth comes from tonal layers, size, weight and spacing. No glass, blur, glow, gradient or heavy shadow added to look premium; those come only when the user asks.

Then the sameness check (§ 4) on the result: with the name covered, could it be another app's home?

## 6. Record it

DESIGN.md › *Brief* holds the five lines, the named palette, the typeface, and the signature with the places it appears. Every later session reads it first; the reviewer checks screenshots against it ("could this be any app?").

## Worked example

> **Subject:** the order book where a neighbourhood bakery keeps tomorrow's pre-orders. **Audience:** the baker, Arabic, a phone propped by the oven, quick looks between trays. **Job:** see what to bake tonight and for whom. **Feeling:** warm, plain, unhurried. **Signature:** the order slip.

- **Color:** crust brown `#8A4B24` as the seed (`fidelity`), cream surfaces (`eyeComfort`), sage green for collected, berry red for unpaid, flour grey for details. No second accent.
- **Type:** IBM Plex Sans Arabic for its figures; quantities in tabular figures; the one big number on the home screen is tonight's total of loaves in `displaySmall`.
- **Shape:** card radius 12, controls 8 (`AppRadius.md` / `sm`, one step under the template's 16 / 12), paper-like rather than bubbly. One card per pickup time; inside it, orders are slips, not cards.
- **Home:** tonight's bake list (what, how many, for which pickup) with "Mark baked" on each row, not a KPI grid.
- **Signature:** every order is a slip: the quantity big at the start, the name and pickup time under it, a dashed tear line between slips. Used on the bake list and the order card only.
- **Sameness check:** the first draft had an indigo seed, a KPI grid and a greeting header. All three would fit any app, so the seed became crust brown, the grid became tonight's bake list, and the greeting went.
