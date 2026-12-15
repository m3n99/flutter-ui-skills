# UI review checklist

Run before reporting UI work as done, against the code **and the screenshots** (flutter-ui-verify). Each item is pass / fail; fix fails first.

## Identity, flow and words
- [ ] DESIGN.md has a brief (subject, audience, job, feeling, signature); the seed, the typeface and the shapes follow from it, and none is a template default nobody chose.
- [ ] Sameness check passed: with the name covered, the screens could not belong to an app in another field. One signature element, in one to three places.
- [ ] Each screen has a task sentence (who, from where, to do what, where next); the daily task takes two taps or fewer from launch; home answers the user's question with the action beside it.
- [ ] The primary action sits where the thumb is; nothing the app knows is typed twice; defaults are filled; a failed action loses no input.
- [ ] Buttons say what happens; one name per thing and one verb per action through the flow; empty and error text says what to do; no placeholder copy ("Submit", "Success", "No data", "Something went wrong").
- [ ] One thing was taken away from each screen after the screenshots (a border, a tint, an icon, a label that carried nothing).

## System
- [ ] Built on the project's existing design system and names; no second system.
- [ ] No hard-coded colors, font sizes, radii, durations or off-scale spacing in changed widgets.
- [ ] New repeated styles went into the theme / tokens and DESIGN.md.
- [ ] Deliberate deviations recorded in DESIGN.md were respected.

- [ ] The screens match the agreed look (cards, plain rows or rich in DESIGN.md); nothing reads as unstyled defaults.
- [ ] `lint_ui.py --diff` is clean, or each finding is a marked, explained exception.

## Navigation and motion origin
- [ ] Tabs navigate and never act; 3–5 destinations with icons and visible labels; selection shown by more than color.
- [ ] At most two or three navigation patterns (`navigation.md` § 2), recorded in DESIGN.md and used the same way on every screen; each gesture has a visible twin.
- [ ] A bar that hides on scroll comes back on scroll-up, at the list's end and with focus; it never hides on forms or under an open keyboard.
- [ ] A floating bar sits in the safe area plus padding, keeps 48 px targets and 4.5:1 labels, and lists end above it.
- [ ] Menus, popovers, sheets and details open from what was tapped and close back toward it; indicators slide rather than jump.
- [ ] No glass, blur, glow or decorative gradient unless the user asked for it (recorded in DESIGN.md); if asked, only on bars, sheets and floating buttons, opaque under high contrast. Surfaces are otherwise solid and the screen looks premium from structure alone.

## Hierarchy
- [ ] The most important element is obvious within one second (size + weight + position).
- [ ] One primary action per screen and per sheet.
- [ ] Secondary text uses `onSurfaceVariant`; primary text `onSurface`.
- [ ] Spacing inside groups is smaller than between groups.
- [ ] Edges align: icons, text and cards share the same start line.
- [ ] The brief's signature element is present where DESIGN.md says, and nowhere else.

## Shapes
- [ ] One radius family per screen; nested shapes concentric while the gap < outer radius.
- [ ] No card in a card; no double borders; no stacked shadows.
- [ ] Same card type → same padding, radius and border; a card's padding is equal on all sides.
- [ ] Buttons are 48 px tall on touch, with at least 8 px between neighbours.
- [ ] Shadows only on floating elements and raised KPI tiles.

## Status and selection
- [ ] Every status has an icon + label (never color alone); business states use palette tones, not `error`.
- [ ] Selected chips show a check; selected rows have fill + selected semantics.
- [ ] A few single-choice chips wrap (never scroll) and every option is on screen at 360 px × 1.3; an inline label sits in the same wrap.
- [ ] Tinted containers (pills, tiles, selected chips) read as soft tints in light mode and deep tones in dark mode, not solid blocks.

## States
- [ ] Loading uses skeletons shaped like the content (all data screens).
- [ ] Empty (first use / no results / nothing to do) and error (what failed + Retry) states exist.
- [ ] Refresh keeps content visible; live data has no pull to refresh.
- [ ] Charts: the type fits the question (`data-display.md` › Choosing the chart); ≤ 4 series are labelled directly; series differ by more than hue; a table view exists where numbers matter.

## Messages
- [ ] One message component; messages name the thing; errors say what failed and what to do.
- [ ] Messages with actions close by themselves (`persist: false`).
- [ ] Destructive actions confirm and/or offer Undo (hide → Undo → commit on close).
- [ ] Saves can't be submitted twice.
- [ ] A failed action in a sheet says so inside the sheet (`SheetScaffold(error:)`), not in a SnackBar behind it.

## Sheets and forms
- [ ] Sheets use the shared anatomy: header + ✕, scrolling body, sticky footer; secondary start (label width), primary end.
- [ ] Filter sheets: "Clear all" in place, "Apply (n)".
- [ ] Form save bar stays above the keyboard; labels above fields; keyboard types, input actions, autofill set.
- [ ] Validation after first submit; warnings don't block; an error goes as soon as its field is valid; a failed submit keeps every value; three or more errors get a summary at the top.
- [ ] Submit stays enabled until pressed (disabled only in flight); a create carries its own id, so a retry or a double tap makes one record.
- [ ] Input is forgiving (trimmed, spaces and hyphens ignored in phones and codes, Arabic-Indic digits accepted); paste works in every field; sign-in fields are in an `AutofillGroup`.
- [ ] The focused field is never hidden under the keyboard or the save bar (`scrollPadding`).
- [ ] Every form renders in create and edit mode; edit mode fills its controllers outside `build`.
- [ ] Pick-one sheets close on the tap that chooses (no Apply).
- [ ] A failed primary action shows its message inside the sheet where it's always in view: above the footer (`SheetScaffold(error:)`) or at the top of the body. Never only at the end of a scrolling body (with a long list at text scale 1.3 it's scrolled out of sight, and the button seems to do nothing), never only as a toast behind the sheet. The sheet stays open and the action is enabled again for a retry.
- [ ] Optional fields say "(optional)" in the label; totals in several currencies show one line per currency.

## Platforms
- [ ] Touch: targets ≥ 48 px (sheet test passes `androidTapTargetGuideline`).
- [ ] Desktop: hover, click cursor, focus, visible scrollbars, tooltips, 40 px density, shortcuts for the main actions.
- [ ] Layout adapts at 600 / 840 / 1200; content capped (forms 640, dashboards 1440).
- [ ] List-detail: the pane has a visible ✕ with a tooltip, a second click on the open row deselects, Esc closes it.
- [ ] FABs on the tabs of an IndexedStack shell have `heroTag: null`; the shell case (all tabs mounted, a route pushed) passes.
- [ ] Nothing touches the system bars: headers, bottom bars and buttons sit in the safe area plus ≥ 8 px; lists end clear of the navigation bar and the FAB (the layout test's system-bar check passes; the screenshots show the bars).

## RTL (if applicable)
- [ ] Directional APIs only; pointing icons mirror.
- [ ] Numbers, dates, phones and amounts stay LTR.
- [ ] Arabic text has zero letter-spacing and readable line height.
- [ ] Charts mirrored with the value axis on the reading start.
- [ ] Elements that carry a direction (steppers, timelines, carousels with a peek, tickers) start at the reading start.
- [ ] Amount fields: digits at the reading start, not glued to the currency; chevrons not swapped by hand.
- [ ] `check_glyphs.py` finds nothing missing: currency signs, `٫` `٬`, `✓` all in the font or its fallback.

## Printed documents (if the app prints)
- [ ] Sample PDFs for the typical case, every optional field empty and the longest content the forms allow, in each printed direction; block checks pass (inside the margins, stamp clear of text, page count).
- [ ] Every page rasterized and opened: signatures and footer present at the bottom; nothing cut at the margins; no bare labels or `null`.
- [ ] Growing blocks have line budgets the forms enforce; overlays are anchored to their block, not to a fraction of the page.
- [ ] LTR runs (numbers, dates, phones, amounts) are separate `pw.Text`s; Arabic joins correctly.

## Accessibility
- [ ] Light and dark pass `contrast_test.dart`, and every screen passes `a11y_test.dart` (rendered contrast, tap targets, labels).
- [ ] Text scale 1.3 and 1.6 don't overflow or clip (layout test); when narrow, paired rows stack (amount under the name) and KPI tiles go one per row.
- [ ] Icon-only buttons have tooltips; rows merge semantics; decorative emoji/icons excluded; toggles expose their state (`isSelected`, `toggled`, `expanded`).
- [ ] Every drag has a tap alternative (row menu: move, delete); anything moving by itself pauses and stops under reduced motion.
- [ ] Changing counts and results are announced as full phrases, once.

## Motion
- [ ] The motion level (none / soft / expressive) and the places were asked before building, with examples; `AppThemeConfig.motion` matches DESIGN.md.
- [ ] Only the places chosen in intake animate; durations from tokens; reduced motion respected.
- [ ] Lists keep item state on insert/remove; charts and numbers animate from previous values.
- [ ] Animations retarget when interrupted (double tap, tap mid-way) and no state change waits for an animation to complete; input is never blocked during a transition.
- [ ] No infinite animations besides loading indicators; controllers disposed.
- [ ] Gesture feedback comes during the gesture: a swipe shows its action before release, a hold fills while held. Swipes and holds have visible and screen-reader twins.
- [ ] The theme switch cross-fades colors only (`themeAnimationStyle`), and a removed last item finishes its exit before the empty state appears.

## Verification
- [ ] `flutter analyze` clean for changed files; existing tests still pass.
- [ ] Layout matrix and sheet tests pass.
- [ ] Screenshots rendered and **looked at** (light, dark, 1.3 and 1.6 text scale, RTL if applicable, desktop if applicable), contact sheets first; the drawn system bars cover nothing that matters.
- [ ] More than three screens touched, or a first pass: the `flutter-ui-reviewer` agent reviewed them.

## Scope and records
- [ ] State management, routing, DI untouched (presentation-only) unless asked.
- [ ] DESIGN.md updated; UI_PASS.md ticked with decisions and open questions.
