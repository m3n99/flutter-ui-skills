# Motion principles

## What motion is for

1. **Feedback**: the app heard you (press scale, ripple, button progress, toggle pop).
2. **Continuity**: where did this come from and go to (hero, container transform, list insert/remove, sheet slide).
3. **State change**: something loaded, failed, emptied, updated (cross-fades, counters, chart values).
4. **Focus**: draw the eye to what changed (a new row growing in, a shake on the invalid field).

If an animation does none of these, it's decoration: cut it or make it optional.

## Motion levels

One knob for the whole app, `AppThemeConfig.motion`, read by the shared pieces through `context.appMotion`:

| | none | soft (default) | expressive |
|---|---|---|---|
| Durations (`context.motion`) | 0 | × 1.0 | × 1.2 |
| Entrance rise | — | 4 % of the height | 12 % |
| Stagger | — | none (all at once) | 40 ms, first 8 |
| Grid insert scale | — | from 98 % | from 92 % |
| Press (`PressScale`, `AppCard`) | — | 0.98 | 0.96 |
| `PopOnChange` peak | — | 1.08 | 1.18 |
| `ShakeOnChange` swing | — | 4 px | 8 px |
| `SubmitButton` spinner / check | swap | scale in | overshoot (`AppCurves.pop`) |

- **none** keeps Material's own motion (ripples, page transitions, switches, sheets) and shows every shared piece in its end state. Choose it when the spec asks for a plain app, for kiosks and for data-entry tools used all day.
- **soft** suits most apps: motion explains changes without being noticed.
- **expressive** suits consumer, onboarding, celebration and dashboard-heavy apps. Container transforms and shared-axis transitions (`recipes.md`) belong here.
- Reduced motion beats every level: durations become zero.
- A project with its own motion helpers maps the same idea onto them: one setting, read in one place.

## Durations (tokens)

| Token | ms | Use |
|---|---|---|
| `AppDurations.fast` | 150 | press, hover, toggles, color and border changes, small icon swaps |
| `AppDurations.medium` | 250 | state cross-fades, list insert/remove, expand/collapse, chips |
| `AppDurations.slow` | 350 | charts, progress bars, counters, larger layout changes |
| `AppDurations.page` | 450 | route transitions (Android's default since Flutter 3.38) |
| `AppDurations.stagger` | 40 per item, first 8 | staggered entrances |

Larger distance or area → longer duration, within the range. Exits are ~20 % faster than entrances.

Material 3 also exposes `Durations.short1` … `Durations.extralong4` (50–1000 ms); the tokens map onto that scale.

## Easing (tokens)

| Token | Curve | Use |
|---|---|---|
| `AppCurves.enter` | `Easing.emphasizedDecelerate` | elements arriving: entrances, inserts, sheets opening |
| `AppCurves.exit` | `Easing.emphasizedAccelerate` | elements leaving: removals, dismissals |
| `AppCurves.standard` | `Easing.standard` | small on-screen changes: progress, counters, color |
| `AppCurves.emphasized` | `Curves.easeInOutCubicEmphasized` | large moves that stay on screen: list item size, expanding panels |
| `AppCurves.pop` | `Curves.easeOutBack` | celebrations only (like, success, level-up) |

Linear only for continuous loops (shimmer, spinners).

## Choreography

- **One thing leads.** In a transition, the primary element moves first; secondary content follows by 30–60 ms.
- **Stagger lists** by 40 ms, first 8 items; the rest appear with the 8th. Never stagger 30 rows one by one.
- **Shared motion direction**: forward navigation moves toward the reading end (right in LTR, left in RTL); back reverses it.
- **Container transform** when a card opens into its detail: the card's shape grows into the page (`OpenContainer` or Hero with matching radius).
- **Fade-through** between unrelated views (tabs, top-level destinations): outgoing fades out, incoming fades in with a slight scale (0.92 → 1).
- **Shared axis** between related steps (wizard steps, list → filtered list): slide on one axis + fade.
- **Neighbours make room**: when an item is inserted or removed, siblings slide; nothing jumps.

## Origin: open from where it was tapped

Motion can say where a thing came from and what just happened. An overlay that appears from nowhere loses both. Every surface that opens has an origin, and it closes back toward it (about 20 % faster):

| Opens | Entrance | Flutter |
|---|---|---|
| Menu, popover | scales 0.9 → 1 and fades **from the anchor's corner** | `MenuAnchor` / `PopupMenuButton`; custom: `ScaleTransition(alignment:)` with the anchor's directional corner resolved for RTL |
| Bottom sheet, share sheet, picker | slides up from the bottom edge, scrim fades | `showAppSheet` (keep the platform's motion) |
| Card or row → its detail | the card grows into the page (container transform) | `OpenContainer` or a `Hero` with matching radius (recipes 8) |
| FAB → its menu or form | items rise from the FAB, nearest first, 30–40 ms apart; or the FAB grows into the form | expanding FAB; `OpenContainer` at the expressive level |
| Dialog | fade + scale 0.96 → 1 from the center | `showAdaptiveDialog`; a container transform from the button only at the expressive level |
| Message, toast | slides from its edge | `AppMessenger` |
| A result (saved, sent, failed) | inside the button that caused it: spinner → check, or a shake | `SubmitButton`, `ShakeOnChange` |
| Success worth celebrating | one small overshoot, once | `AppCurves.pop` (Playful / Bold only) |

- Moving highlights travel, they don't jump: a tab indicator or a selected segment slides to the new item (`TabBar` and `NavigationBar` do it; a custom one animates position with `AnimatedAlign`).
- A number that changes counts from its old value to the new one (`AnimatedNumber`). It never starts again from zero.
- Under reduced motion, everything still opens in the same place, with no movement.

## Quick rules (what makes the same pixels feel cheap or finished)

1. **Never linear** for things that start and stop: elements arriving decelerate (`AppCurves.enter`), elements leaving accelerate (`AppCurves.exit`). Linear is only for loops.
2. **Stagger lists** a few tens of milliseconds apart (40 ms, first 8) at the expressive level, rather than dropping every row at once.
3. **Presses answer**: scale to 0.98 (soft) or 0.96 (expressive), and spring back on release (`PressScale`).
4. **Keep it short**: 150–300 ms for interface changes; only routes and large layout changes reach 350–450 ms. A one-second animation on a button is a bug (hold to confirm is the exception: there the user is holding on purpose).
5. **Open from the origin** (above).
6. **Feedback during the gesture, not after**: a swipe shows its action before release, a hold fills while held, a field ticks off its rules as they are met. The user knows what will happen before committing (recipes § 18).

These are what the levels already do. Write them down when a user asks why the app feels cheap, then check the shared pieces are actually used.

## Continuity rules

- Animate from the current value, not from zero (counters, progress, charts, list positions).
- Keep identity: items matched by id keep their state across inserts, removes and reorders (`AnimatedItems`).
- Hidden content doesn't animate: hold values while `TickerMode` is off, play the change when shown.
- Don't replay entrances on rebuilds, refreshes or scroll.

## Interruption

The user is faster than the animation: they tap again, change their mind, scroll away. Motion has to survive that.

- **Retarget, don't restart.** A new target starts from where the animation is now: implicit animations (`AnimatedContainer`, `TweenAnimationBuilder`) do this; with a controller use `animateTo(target)` from the current value, never `forward(from: 0)` on a toggle. Ten fast taps on a favourite end in the right state, not ten replays.
- **Correctness never waits for an animation.** Set the new state first and let the animation show it. Don't commit, navigate, delete or save in an `AnimationStatus.completed` listener or a `whenComplete`: an interrupted or disposed animation never completes, and with reduced motion (duration zero) the order of events changes.
- **Input stays live.** No `IgnorePointer` / `AbsorbPointer` over a screen while it animates; a tap during a transition acts on what the user sees. The one exception is a control that would act twice (the in-flight submit), and that is a state, not an animation.
- **Dismissed means gone.** A dismissal that is interrupted halfway (the sheet dragged back up) returns to the open state; one that is let go past its threshold finishes. Never leave something half faded: below about 20 % opacity an element either finishes leaving or comes back.
- **Gestures track the finger.** While dragging (a sheet, a swipe action, a carousel), the element follows the pointer 1:1 with no easing; the release continues with the gesture's velocity (a spring or `animateWith` a simulation), not a fixed duration from zero.
- Test it: tap twice within one frame and once mid-animation, then check the final state (`testing.md` › Interruption).

## Accessibility

- Reduced motion (`MediaQuery.disableAnimationsOf(context)`; iOS "Reduce Motion", Android "Remove animations", Windows "Show animations" off): durations zero, no shimmer, no parallax, no entrance. `context.motion(d)` does this for every token.
- No flashing more than 3 times per second; no large flashes of saturated red.
- Motion never carries meaning alone; pair with text, icons or color.
- Don't move content the user is reading or about to tap (no auto-reflow under the pointer).

## Performance

- Prefer transitions driven by an `Animation` (`FadeTransition`, `ScaleTransition`, `SlideTransition`, `SizeTransition`) over rebuilding with `Opacity` / `Transform` each frame.
- Animate transform and opacity rather than layout (size, padding) when the effect is the same; when size must change, keep the subtree small (`AnimatedSize` around the changing part only).
- Pass static subtrees as `child` to `AnimatedBuilder` / transition widgets.
- `RepaintBoundary` around continuously animating regions (shimmer, charts, spinners).
- `BackdropFilter` and large shadow blurs are expensive: few on screen, never in long lists.
- Dispose every `AnimationController` and `CurvedAnimation`; use `SingleTickerProviderStateMixin` for one controller.
- Profile in profile mode on a real device (DevTools performance view); 120 Hz devices halve the frame budget.

## What not to animate

- Text content while it's being read (except counters).
- Every rebuild of a list row.
- Form validation on each keystroke.
- Things the user didn't cause and doesn't need to notice.
