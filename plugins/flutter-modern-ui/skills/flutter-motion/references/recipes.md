# Motion recipes

Each recipe names the shared piece to use and shows the pattern. Durations are tokens and go through `context.motion(...)`.

## 1. Press feedback

Material ink (ripple, hover, focus) for everything tappable, plus a subtle scale on cards and tiles:

```dart
PressScale(child: InkWell(onTap: onTap, child: content)) // AppCard does this for you
```

`PressScale` listens to raw pointer events, so it never competes with the child's gestures, and releases when the pointer moves like a scroll. Buttons keep plain ink (no scale).

Haptics on touch only, on meaningful moments: `HapticFeedback.selectionClick()` for toggles and selection, `lightImpact()` for success. Never on every tap.

## 2. Desktop hover

- `AppCard`: border darkens to `outline` on hover; raised tiles swap to `palette.hoverShadow`.
- Custom hover lift:

```dart
MouseRegion(
  cursor: SystemMouseCursors.click,
  onEnter: (_) => setState(() => _hovered = true),
  onExit: (_) => setState(() => _hovered = false),
  child: AnimatedContainer(
    duration: context.motion(AppDurations.fast),
    curve: AppCurves.standard,
    transform: Matrix4.translationValues(0, _hovered ? -2 : 0, 0),
    decoration: BoxDecoration(
      borderRadius: AppRadius.cardAll,
      boxShadow: _hovered ? context.palette.hoverShadow : context.palette.softShadow,
    ),
    child: tile,
  ),
)
```

## 3. Entrance (first load, new sort)

```dart
Entrance(index: i, child: card) // fade + a short rise, once; how far and whether rows stagger come from the motion level
```

The numbers live in one place, `AppMotion` (`principles.md` › Motion levels): soft rises 4 % with no stagger, expressive 12 % with 40 ms between the first 8. Inside lists, `AnimatedItems` applies it automatically, only to items built in the first frame, so rows scrolled into view later don't animate. Don't replay it on refresh.

## 4. Lists: insert, remove, reorder

```dart
CustomScrollView(
  slivers: [
    SliverPadding(
      padding: AppSpace.screenH,
      sliver: AnimatedItems<Invoice>(
        items: visible,                    // after filters, search and pending deletes
        keyOf: (invoice) => invoice.id,    // unique, stable
        spacing: AppSpace.sm,              // animates with each item
        itemBuilder: (context, invoice) => InvoiceCard(invoice),
      ),
    ),
  ],
)
```

What it does: removals shrink and fade (neighbours slide up), inserts grow and fade in, kept items keep their State even when their index shifts (an expanded tile stays expanded), a changed order replays the staggered entrance. Grids (`gridDelegate:`) fade and scale instead.

Why not `AnimatedList`: it has no `findChildIndexCallback`, so after an insert at the top, item State (expanded tiles, text fields) shifts to the wrong rows. `AnimatedItems` is built on `SliverAnimatedList` / `SliverAnimatedGrid` with `findChildIndexCallback` and diffs by id.

Drag to reorder: `ReorderableListView.builder` with a `proxyDecorator` that lifts the dragged row:

```dart
proxyDecorator: (child, index, animation) => AnimatedBuilder(
  animation: animation,
  builder: (context, child) => Transform.scale(
    scale: 1 + 0.02 * Curves.easeOut.transform(animation.value),
    child: Material(elevation: 6 * animation.value, borderRadius: AppRadius.cardAll, child: child),
  ),
  child: child,
),
```

## 5. State switches (loading → content → empty → error)

```dart
StateSwitcher(
  child: switch (status) {
    Status.loading => const ListSkeleton(key: ValueKey('loading')),
    Status.failure => EmptyState.error(key: const ValueKey('error'), title: …, onRetry: …),
    _ => InvoiceList(key: const ValueKey('content'), items: items),
  },
)
```

Cross-fade with a 2 % upward settle, top-aligned so short and long states don't jump. The skeleton is wrapped in `ShowAfter` (150 ms) so fast loads never flash it.

## 6. Expand and collapse

- Size changes: `AnimatedSize(duration: context.motion(AppDurations.medium), curve: AppCurves.emphasized, child: …)` around the part that changes.
- `ExpansionTile(expansionAnimationStyle: AnimationStyle(duration: …, curve: …))`.
- Swapping two children of different height: `AnimatedSwitcher` inside `AnimatedSize` (smoother than `AnimatedCrossFade`, which clips).
- Chevron rotation: `AnimatedRotation(turns: expanded ? 0.5 : 0, duration: context.motion(AppDurations.fast))`.

## 7. Page transitions

- Set them once in the theme (`pageTransitionsTheme`, template): predictive back on Android (falls back to fade-forwards), Cupertino on iOS/macOS, fade-forwards on Windows/Linux. Never per route.
- Modal flows (create, edit): `MaterialPageRoute(fullscreenDialog: true)` (slides up, close ✕).
- Custom route, shared-axis style, direction-aware:

```dart
PageRouteBuilder<T>(
  transitionDuration: AppDurations.page,
  reverseTransitionDuration: AppDurations.medium,
  pageBuilder: (context, animation, secondaryAnimation) => page,
  transitionsBuilder: (context, animation, secondaryAnimation, child) {
    final reduce = MediaQuery.disableAnimationsOf(context);
    if (reduce) return child;
    final enter = CurvedAnimation(parent: animation, curve: AppCurves.enter, reverseCurve: AppCurves.exit);
    final dx = Directionality.of(context) == TextDirection.rtl ? -0.08 : 0.08;
    return FadeTransition(
      opacity: enter,
      child: SlideTransition(position: Tween(begin: Offset(dx, 0), end: Offset.zero).animate(enter), child: child),
    );
  },
)
```

- go_router: `CustomTransitionPage(child: page, transitionsBuilder: …)` with the same builder.
- With the official `animations` package: `SharedAxisTransition` (related steps), `FadeThroughTransition` (unrelated views, tabs), `PageTransitionSwitcher` for in-place switches.

## 8. Hero and container transform

Card → detail with continuity:

```dart
// list
Hero(tag: 'invoice-${invoice.id}', child: ClipRRect(borderRadius: AppRadius.cardAll, child: thumbnail))
// detail
Hero(tag: 'invoice-${invoice.id}', child: ClipRRect(borderRadius: AppRadius.cardAll, child: thumbnail))
```

- Same tag, visually identical child, same radius (clip both ends).
- Text in heroes: wrap in `Material(type: MaterialType.transparency)` or use `flightShuttleBuilder` to avoid a style jump mid-flight.
- Whole-card expansion: `OpenContainer` (`animations` package) with `closedShape: RoundedRectangleBorder(borderRadius: AppRadius.cardAll)`, `closedElevation: 0`, `closedColor` = card color, `openColor` = scaffold color, `transitionDuration: AppDurations.page`.

## 9. Tabs and top-level destinations

- `TabBarView` swipes by default; fine for peers.
- Bottom-nav destinations: `IndexedStack` (keeps state, pauses hidden tickers) with a fade-through on switch, or `PageTransitionSwitcher` + `FadeThroughTransition` from `animations` if state needn't be kept.
- Don't slide between top-level destinations: they aren't spatially related.

## 10. Buttons

- Save / submit: `SubmitButton`: spinner while the Future runs (or `busy:` from state), same width, presses ignored while busy; optional success check (`successFeedback: true`) for screens that stay open.
- Icon swaps (play/pause, copy → check): `AnimatedSwitcher` with a scale + fade transition and distinct keys; revert the "copied" check after ~1.5 s.
- Toggle-like buttons (favourite, follow): `PopOnChange(value: liked, child: Icon(…))` + `HapticFeedback.selectionClick()` on touch.

## 11. Numbers, progress and charts

- Counters: `AnimatedNumber(value:, format:)` tweens from the shown value with tabular figures; `fromZero: true` only for a playful first appearance.
- Progress: `AppProgressBar(value:)` tweens from the previous value; fills from the reading start.
- Charts:
  - fl_chart: pass `duration: context.motion(AppDurations.slow)` and `curve: AppCurves.standard`; it lerps between data sets, so bars and lines move from old to new values.
  - In a hidden tab, hold the last shown data while `TickerMode.valuesOf(context).enabled` is false and swap when it turns true (see `MiniBarChart`); otherwise the animation finishes off-screen and the user never sees the change.
  - First appearance: grow once from zero, or appear static. Pick one per app.

## 12. Sheets and dialogs

- Keep the platform's default sheet and dialog motion. Tune with `showModalBottomSheet(sheetAnimationStyle: AnimationStyle(duration: AppDurations.medium, reverseDuration: AppDurations.fast))` if needed.
- Content that changes inside a sheet (step 1 → 2): `StateSwitcher`, and `AnimatedSize` so the sheet height follows.
- The keyboard: sheets lift their content by the inset (`SheetScaffold`), no extra animation needed.
- Custom dialog entrance (rarely needed): `showGeneralDialog` with `FadeTransition` + `ScaleTransition(0.96 → 1)` and `AppCurves.enter`.
- Menus and popovers open from their anchor, not the screen's center (`principles.md` › Origin): a custom one uses `ScaleTransition(alignment: anchorCorner.resolve(Directionality.of(context)), scale: Tween(begin: 0.9, end: 1.0).animate(…))` with a fade, `AppDurations.fast`, `AppCurves.enter`.

## 13. Skeleton → content

`ShowAfter(child: Shimmer(child: skeleton))` inside a `StateSwitcher`. The shimmer sweep follows the reading direction and stops under reduced motion. Skeleton shapes match the content, so the cross-fade has no jump.

## 14. Micro-interactions

- Failed submit / wrong PIN: `ShakeOnChange(trigger: failedAttempts, child: submitButton)` with the error text visible.
- Badge counts, cart totals, favourites: `PopOnChange(value: count, child: badge)`.
- Checkbox / switch: the built-in animations; don't replace them.
- Pull to refresh: `RefreshIndicator.adaptive` (platform spinner).
- Success moments (Playful / Bold only): a quick check draw or confetti, once, never on routine saves.

## 15. Scroll effects

- Collapsing titles: `SliverAppBar.large` / `.medium`.
- Hairline under the app bar once content scrolls beneath it:

```dart
NotificationListener<ScrollUpdateNotification>(
  onNotification: (n) {
    final scrolled = n.metrics.pixels > 0;
    if (scrolled != _scrolled) setState(() => _scrolled = scrolled);
    return false;
  },
  child: …,
)
// AppBar(bottom: PreferredSize(preferredSize: const Size.fromHeight(1),
//   child: AnimatedOpacity(opacity: _scrolled ? 1 : 0, duration: context.motion(AppDurations.fast), child: const Divider())))
```

- Parallax header image: `SliverAppBar(expandedHeight: 240, flexibleSpace: FlexibleSpaceBar(collapseMode: CollapseMode.parallax, background: image))`.
- Extended FAB that collapses while scrolling down: `FloatingActionButton.extended(isExtended: !_scrollingDown, …)` inside `AnimatedSize`.
- Bottom bar that steps aside while reading (only where DESIGN.md › Navigation chose it; never on forms; `navigation.md` § 2):

```dart
NotificationListener<UserScrollNotification>(
  onNotification: (n) {
    final atEnd = n.metrics.extentAfter == 0;
    final hide = n.direction == ScrollDirection.reverse && !atEnd;
    final show = n.direction == ScrollDirection.forward || atEnd;
    if (hide && _barVisible) setState(() => _barVisible = false);
    if (show && !_barVisible) setState(() => _barVisible = true);
    return false;
  },
  child: list,
)
// bottomNavigationBar: AnimatedSlide(
//   offset: _barVisible ? Offset.zero : const Offset(0, 1),
//   duration: context.motion(AppDurations.medium), curve: AppCurves.standard,
//   child: bar)
// with Scaffold(extendBody: true), so the content fills the space the bar leaves.
// Show it again when focus or a screen reader enters the bar, and while the keyboard is open.
```

- No scroll-jacking, no snapping that fights the user.

## 16. Gestures and physics

Drag to dismiss with a spring back:

```dart
late final AnimationController _drag = AnimationController.unbounded(vsync: this);

void _onDragUpdate(DragUpdateDetails d) => _drag.value = math.max(0, _drag.value + d.delta.dy);

void _onDragEnd(DragEndDetails d) {
  final velocity = d.primaryVelocity ?? 0;
  if (_drag.value > 120 || velocity > 800) {
    Navigator.of(context).pop();
    return;
  }
  _drag.animateWith(SpringSimulation(
    const SpringDescription(mass: 1, stiffness: 420, damping: 32),
    _drag.value,
    0,
    velocity,
  ));
}
// build: AnimatedBuilder(animation: _drag, builder: (_, child) => Transform.translate(offset: Offset(0, _drag.value), child: child), child: sheet)
```

`SpringSimulation` comes from `package:flutter/physics.dart`. Physics-based motion should respect reduced motion too (jump to the end).

## 17. Celebrations (opt-in)

Playful apps only, and only for real achievements: `confetti` package or a Lottie animation once (`repeat: false`), skipped under reduced motion, never blocking input, never on routine actions.

## 18. Interaction patterns (pick the ones the app needs)

Frontend showcases often list about a dozen micro-interactions that make a product feel finished without redesigning it. Most are already covered above. The rest are below, each with where it fits and what it must keep. Like the navigation patterns (`../../flutter-modern-ui/references/navigation.md` § 2), they are chosen and not collected: an app uses the few its tasks call for, they are listed in DESIGN.md › Motion, and each one follows the intake answer (a place the user didn't pick doesn't move). Under reduced motion, each one jumps to its end state.

| Pattern | Covered by |
|---|---|
| Skeleton → content | § 13 |
| Animated empty state | § 18.7 (below) and § 5 |
| Particle burst | § 18.6 (expressive only) and § 17 |
| Elastic overscroll | § 18.3 (keep the platform's) |
| Theme switch, connected steps, live input feedback, swipe actions, hold to confirm, selection toolbar, multi-selection stacking | § 18.1–18.8 |

### 18.1 Theme switch

Colors cross-fade; nothing else moves. `MaterialApp` already lerps between themes, so the theme switch only has to be given the motion tokens:

```dart
MaterialApp(
  theme: light,
  darkTheme: dark,
  themeMode: mode,
  themeAnimationStyle: reduceMotion
      ? AnimationStyle.noAnimation
      : AnimationStyle(duration: AppDurations.slow, curve: AppCurves.standard),
)
// reduceMotion: WidgetsBinding.instance.platformDispatcher.accessibilityFeatures.disableAnimations
// (MediaQuery isn't available above MaterialApp).
```

- The switch shows the choice right away; the screen follows in ~350 ms. Never reload the route or replay entrances.
- A circular reveal from the toggle is a heavy effect: build it only when the user asks for it, never as the default.

### 18.2 Connected progress (steps)

For flows of 3–5 steps (checkout, onboarding, a wizard). Each step has a dot and a label, and the line between two dots fills as you move forward, from the current value and in the reading direction:

```dart
Row(children: [
  for (var i = 0; i < steps.length; i++) ...[
    _StepDot(index: i, state: i < current ? StepState.complete : i == current ? StepState.editing : StepState.indexed),
    if (i < steps.length - 1)
      Expanded(
        child: TweenAnimationBuilder<double>(
          tween: Tween(end: i < current ? 1 : 0), // tweens from the shown value
          duration: context.motion(AppDurations.slow),
          curve: AppCurves.standard,
          builder: (context, t, _) => LinearProgressIndicator(value: t, minHeight: 2),
        ),
      ),
  ],
])
```

- A completed dot shows a check as well as color; the current step's label is named for screen readers ("Step 2 of 4, Address").
- `LinearProgressIndicator` follows the reading direction, so RTL needs nothing extra. Going back un-fills the line.
- Under big fonts or on narrow screens, show only the current step's label ("Step 2 of 4 · Address") rather than squeezing every label.

### 18.3 Elastic overscroll

Keep the platform's overscroll: Material 3 stretches on Android, iOS bounces, and desktop clamps. That is already what the user expects.

- Don't set `BouncingScrollPhysics` app-wide; on Android it feels foreign.
- Don't build a custom rubber band. Pulling past the top means refresh only where there is something to refresh (`RefreshIndicator.adaptive`).

### 18.4 Live input feedback

The field answers while the user types with **progress**, never with blame:

- Rules that tick off as they are met (a password's rules, a code's length), the character count near a limit (`maxLength` with `buildCounter` that appears in the last 20 %), the derived result as helper text (`../../flutter-modern-ui/references/forms.md` › Validation).
- Errors still follow the forms rule: on submit, then live after the first submit. Never red on the first character.
- A rule that turns met animates its icon (`AnimatedSwitcher`, scale + fade, `AppDurations.fast`) and is announced once.

### 18.5 Swipe to act, hold to confirm

**Swipe actions** (rows with one or two frequent actions: archive, mark paid, delete):

- The background under the row shows the action's icon and label. The icon grows from 80 % to 100 % as the drag nears the threshold, with one `HapticFeedback.selectionClick()` when it is crossed, so the user knows before letting go. A drag released short springs back (§ 16).
- `DismissDirection.startToEnd` / `endToStart` follow the reading direction, so put the action on the side its meaning calls for in both LTR and RTL.
- A destructive swipe goes through Undo (`../../flutter-modern-ui/references/messages.md`). Several actions per row: `flutter_slidable`. Every swipe has a visible twin in the row's menu.

**Hold to confirm** (a final action with no Undo, where a dialog would be read and ignored: close the day, send the batch):

```dart
// Raw pointer events, so the fill starts on touch (onLongPressStart would wait ~500 ms first).
Listener(
  onPointerDown: (_) => _hold.forward(),
  onPointerUp: (_) { if (!_hold.isCompleted) _hold.reverse(); },
  onPointerCancel: (_) { if (!_hold.isCompleted) _hold.reverse(); },
  child: AnimatedBuilder(
    animation: _hold,
    builder: (context, child) => Stack(alignment: Alignment.center, children: [
      Positioned.fill(child: FractionallySizedBox(
        alignment: AlignmentDirectional.centerStart,
        widthFactor: _hold.value,
        child: ColoredBox(color: scheme.primary.withValues(alpha: 0.24)),
      )),
      child!,
    ]),
    child: Text(l10n.holdToCloseDay), // "Hold to close the day"
  ),
)
// _hold: AnimationController(duration: const Duration(milliseconds: 1200)); on completed →
// HapticFeedback.heavyImpact(), run the action, then show the result. A drag that starts a scroll
// cancels the pointer, so the fill empties.
```

- The hold length (≈1–1.5 s) is the one deliberate exception to the 500 ms rule: it is the confirmation itself. Releasing early empties the fill smoothly.
- The label says the action and that it needs a hold. Screen readers and keyboards can't hold: give it `Semantics(onTap:)` that opens a confirm dialog, and do the same for Enter and Space.
- Never use it for routine actions, or for actions that can be undone; Undo is better.

### 18.6 Particle burst (expressive only)

A small burst of 8–12 dots from an icon when it turns on (a favourite, a goal reached). Use it only where the app is Playful or Bold and the user picked it. The default is `PopOnChange`.

- One shot, ~450 ms. It is a `CustomPainter` in an `IgnorePointer` + `RepaintBoundary` over the icon, colored from the scheme (primary / tertiary). It never repeats on rebuild and never plays when turning off.
- Never on routine saves, lists or anything that happens many times a minute. Not under reduced motion.

### 18.7 Empty state and selection

**Empty state that arrives**: when the last item is removed, the data, the snackbar and Undo change at once. The view lets the row finish its exit (`AnimatedItems`, `AppDurations.medium`) and then `StateSwitcher` cross-fades to the empty state. Undo brings the row back with its insert animation. A list that jumps to "Nothing here" mid-exit looks broken.

**Selection-aware toolbar**:

- Text: add the app's actions to the platform's selection toolbar, don't draw a new one: `contextMenuBuilder: (context, state) => AdaptiveTextSelectionToolbar.buttonItems(anchors: state.contextMenuAnchors, buttonItems: [...state.contextMenuButtonItems, ContextMenuButtonItem(label: l10n.addNote, onPressed: …)])` on `TextField`, `SelectableText` or `SelectionArea`.
- Items: a long-press (or a visible "Select" action) enters selection mode. The app bar cross-fades to a contextual bar ("3 selected", with the count tweening via `AnimatedNumber`), and the actions that apply to the selection slide up from the bottom in place of the navigation bar, inside the safe area plus padding. Back, Esc or ✕ leaves selection mode; "Select all" is in the bar. Each selected row shows a check, not only a tint.

### 18.8 Multi-selection stacking

Only where several selected items can be dragged somewhere (into a folder, onto a column): the drag feedback is the touched item with up to two more stacked behind it (offset 4–6 px, slightly rotated) and a count badge. `LongPressDraggable(feedback: …)` / `Draggable` with `feedbackOffset`. On drop, the stack flies to the target. On cancel, it returns to where it came from. Moving them must also be possible from the contextual bar ("Move to…").
