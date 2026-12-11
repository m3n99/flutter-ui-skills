# Navigation: bars, tabs, menus and gestures

`ux.md` › Navigation decides the structure (flat, hub and spoke, list-detail). This file is about how that structure looks and moves: the bar, the tabs, the menus, the gestures. Navigation is where a generated app shows it is generated. Either it keeps the untouched default bar, or it stacks every trick in a showcase reel onto one screen. Pick the patterns the content asks for and build them so they never cost reach, safe area, RTL or accessibility.

**Solid by default.** A premium bar comes from structure: clear destinations, a good indicator, labels that read, the right height and padding, and consistent behaviour on every screen. Glass, blur, glow and gradients are never added to make navigation look premium. They appear only when the user asks for them (§ 4).

## 1. Rules that hold for every bar

- **Tabs navigate; they don't act.** A destination opens a place. "New invoice", "Scan" or "Log out" is an action: it belongs in a FAB, a toolbar or a menu, not in the bar. (Apple: `tab-bars › Best practices`. Material: the navigation bar is for destinations only.)
- **3–5 destinations, always visible, never disabled.** A destination with nothing in it shows its empty state. More than five: the rest live on a screen inside one of them, or in a rail on wider windows. M3 Expressive no longer recommends a drawer on phones.
- **Every destination has an icon and a short label**, and the label stays visible. Selected = filled icon + indicator + label weight. Unselected = outlined icon. Status is not shown by color alone (rule 6), and neither is selection.
- **The current place is always visible**: the selected destination, and a title or a back button on pushed routes.
- **Each destination keeps its own stack and scroll position** (`IndexedStack` or the router's stateful shell). Tapping the selected destination again scrolls to the top, then pops to its root.
- **Reach**: on phones, frequent destinations and the primary action live in the bottom half. Top bars hold the title, back and rare actions.
- **Safe area**: the bar sits on the system bar's edge with its own padding (`NavigationBar` does it). A custom or floating bar sits inside `SafeArea` plus at least 8 px (rule 12). The list behind it ends clear of it (`context.listEndPadding()`).
- **Big fonts**: labels don't wrap or truncate at 1.6. When they would, shorten the label. If a label really can't grow, clamp that one widget (`accessibility.md` › Text scaling) and don't clamp anything else.

## 2. Ten patterns, and when each one fits

These patterns show up in "navigation that doesn't feel generated" showcases. Each one helps only where the content calls for it. **Pick at most two or three per app, write them in DESIGN.md › Navigation, and use them the same way on every screen.** A screen that uses all of them reads as a demo.

| # | Pattern | Fits when | Build it with | It must | Don't |
|---|---|---|---|---|---|
| 1 | **Bar that shrinks or hides on scroll** | long reading or browsing (feeds, articles, galleries) where vertical space is the point | `NotificationListener<UserScrollNotification>`: on `ScrollDirection.reverse` (moving down the list) hide, on `forward` show; `AnimatedSlide` / `AnimatedSize` with `context.motion(AppDurations.medium)` | come back when scrolling the other way, at the end of the list, when focus or a screen reader moves into it, and on any tap near the edge; never hide while the keyboard is open | hide it on forms, settings, short screens or anything with a save bar; hide it under reduced motion with an animation (switch at once) |
| 2 | **Floating pill bar** | a brand with a soft, friendly or premium feel; few destinations (3–4) | `Scaffold(extendBody: true)` and the bar in `bottomNavigationBar`, wrapped in `SafeArea(top: false)` + horizontal `AppSpace.lg` + bottom `AppSpace.sm`; a `pill` radius surface; a shadow is allowed (a floating element, rule 4) | keep 48 px targets and visible labels; read at 4.5:1 over whatever scrolls under it: an opaque `surfaceContainer` with a hairline border (glass only when the user asked for it, § 4); let content end above it (`extendBody` puts its height into `MediaQuery.padding.bottom`, so `listEndPadding()` follows) | float it on Android when the rest of the app is plain Material; shrink targets to make the pill slimmer |
| 3 | **A button that grows into a menu** | one entry point for 2–6 related creates ("New…": invoice, customer, expense) | `MenuAnchor` / `PopupMenuButton` anchored to the button, or an expanding FAB whose items rise from it; the scrim fades in | open **from the button** (§ 3), move focus into the menu, close on Back, Esc, a tap outside or a choice; every item has an icon and a label | spread items around a circle (icons alone, unreachable for the thumb, unreadable at 1.6); use it for one action |
| 4 | **Swipe between tabs** | peer views of the **same** content (All / Unpaid / Paid; Day / Week / Month) | `TabBar` + `TabBarView` (follows the reading direction, and the indicator slides with the page) | keep the tab row as the visible twin of the swipe; keep each view's scroll position | swipe between **top-level destinations** (they aren't spatially related: `flutter-motion` › recipes 9); swipe across views that hold horizontal gestures (carousels, swipe actions, sliders, maps, charts you can scrub) |
| 5 | **Animated icons** | any bar: a small sign that the tap landed | `NavigationDestination(icon:, selectedIcon:)` with the outlined and filled forms (the indicator animates on its own); a custom bar: `AnimatedSwitcher` scale + fade, `AppDurations.fast` | play once per selection, under 250 ms, and not at all under reduced motion | loop, bounce on every rebuild, or animate unselected icons |
| 6 | **Search at the bottom** | search is the main way in (contacts, products, a catalogue, a ledger looked up by name) | the field as the last child of the body `Column` in `SafeArea(top: false)` + `AppSpace.sm`; results in the `Expanded` above it. With the default `resizeToAvoidBottomInset` the field rides on the keyboard. On iOS 26 the system puts search in its own tab at the trailing end; a Flutter bar can reserve the same slot | keep the field above the keyboard and clear of the home indicator; recent searches show when it's empty; one search field per screen | put a bottom search field on a screen that also has a bottom save bar or a FAB in the same corner |
| 7 | **Push-over drawer** | more than five sections, most of them rare (settings, archives, help) | `Scaffold.drawer` (opens from the start edge, so RTL is handled); to push the content aside, `AnimatedSlide` on the body by the drawer's width | keep a visible menu button as its twin; the frequent destinations stay in the bar | hide the main destinations in it; open it by edge swipe on pushed routes, where that swipe means Back on iOS (`drawerEnableOpenDragGesture: false` there) |
| 8 | **Hold for shortcuts** | experienced users and repeated jobs (duplicate, share, mark paid) | `onLongPress` (and `onSecondaryTap` on desktop) opening a `MenuAnchor` at the pressed item, with `HapticFeedback.selectionClick()` on touch | have a visible twin for every shortcut: a `⋯` menu on the row, or the action on the detail screen (`ux.md` › Gestures and platforms); a `Semantics(onLongPressHint:)` | put anything only there; use long-press for a destructive action without Undo |
| 9 | **Collapsing title** | top-level and long screens | `SliverAppBar.large` / `.medium` (`layout.md` › Screen anatomy) | keep the title within `maxLines` at text scale 1.6; move actions into the collapsed bar | invent a custom collapsing header when the sliver one does the job |
| 10 | **Swipe back from anywhere** | reading flows on iOS with no horizontal gestures in the content | the platform back gesture first: the Cupertino route's edge swipe on iOS, predictive back on Android (§ 5). A full-width back swipe is a custom gesture or a package: ask first | keep Back in the app bar as its twin; never trap back (only a `PopScope` that asks before discarding edits, `forms.md`) | add it to screens with carousels, swipe actions, sliders, maps or drawing; reimplement predictive back by hand |

The same showcases add two motions worth keeping in any bar. **The indicator slides to the new item rather than jumping** (`NavigationBar` and `TabBar` do this already; a custom bar animates the indicator's position with `AnimatedAlign`). **The bar answers a press** (`PressScale` or the ripple). Both follow the motion level.

## 3. Things open from where they were tapped

A menu, a sheet or a card's detail that appears from nowhere breaks the link between cause and effect. Every overlay has an origin:

| What opens | From | How |
|---|---|---|
| Menu, popover, tooltip | the control that opened it | `MenuAnchor` / `PopupMenuButton` place it there; a custom surface scales from the anchor's corner: `ScaleTransition(alignment:)`, resolved for RTL |
| Bottom sheet, share sheet | the bottom edge | `showAppSheet` (the platform slide) |
| Detail of a card or row | the card itself | container transform: `OpenContainer` or a `Hero` with matching radius (`flutter-motion` › recipes 8) |
| Dialog about one control (confirm delete) | the center, or that control | fade + scale 0.96 → 1 from the center; a container transform from the button only at the expressive level |
| A result (saved, failed) | the button that caused it | `SubmitButton`'s spinner then check, inside the button; a message from its edge (`AppMessenger`) |
| Expanding a FAB | the FAB | the items rise from it, staggered 30–40 ms, nearest first |

Exits go back to the origin, about 20 % faster. `flutter-motion` › principles › Origin has the overlay table and the timing.

## 4. Glass on bars: only when the user asks

**Don't add glass, blur or a Liquid Glass imitation on your own initiative**, not even on iOS, for a media app, or because the system bars are glass. The default is a solid bar (`surfaceContainer`, a hairline `outlineVariant` border). Use this section only when the user asks for glass or DESIGN.md records that they did.

Apple's iOS 26 material, Liquid Glass, and the frosted bars that imitate it, belong to the **functional layer**: tab bars, toolbars, floating buttons, sheets and popovers that float over content. They never go on cards, list rows, backgrounds or anything else in the content layer. `directions.md` › Glass & Depth has the full rules. For a bar:

- `ClipRRect` + `BackdropFilter(ImageFilter.blur(sigmaX: 24, sigmaY: 24))`, a fill of `surface` at 0.7–0.8 alpha, a 1 px light border. Over bright photos or video, add a dark scrim of about 35 %.
- Labels stay monochrome. Color only the selected item or the one primary action.
- Under `MediaQuery.highContrastOf(context)` the fill is opaque. Flutter has no reduce-transparency signal, so treat high contrast as the cue. Under reduced motion, nothing morphs.
- At most two or three blurred surfaces on screen (cost), and never in a list item.
- On Android, prefer an opaque or barely translucent bar: glass is Apple's language, not Material's.

## 5. Platform state (checked December 2026; recheck before quoting)

**iOS 26 and later**
- The system tab bar floats above content in Liquid Glass. It can shrink to the current tab while scrolling (`tabBarMinimizeBehavior`), and it places search as a separate tab at the trailing end.
- Flutter draws its own widgets, so **Flutter's Cupertino widgets don't render Liquid Glass**. In September 2026 the Flutter team said it was working on an official implementation in `cupertino_ui`, but the published versions don't include it yet. Building with Xcode 26 doesn't change a Flutter app's look; system UI the app shows (the share sheet, the keyboard) will be glass.
- **The default is the app's own solid, branded bar.** A consistent design that follows these rules reads as intentional, and it needs no glass. Don't raise Liquid Glass as a to-do.
- Only if the user asks for the iOS 26 look:
  - approximate glass on the functional layer (§ 4);
  - or use a package that embeds the native iOS controls. This adds a dependency and platform views, so confirm first (Scope discipline), and keep a non-iOS fallback.
- **iPhone Duo** (Apple's dual-display iPhone): on the outer display and in landscape, the system moves toolbars and tab bars to the side. Bars drawn by Flutter stay where the code puts them. Lay out by available width, never by device model. Keep controls off the fold (`adaptive.md` › Tablets and foldables). Test a wide, short window in the matrix.

**Android 16 (API 36) and later**
- Apps that target API 36 can't opt out of edge-to-edge any more: everything draws under the status and navigation bars, so safe areas are mandatory (rule 12).
- Predictive back animations (back to home, across tasks and across activities) are on by default. `onBackPressed` isn't called and the Back key isn't dispatched. In Flutter, don't intercept Back: use `PopScope` only to ask before discarding edits, and leave the route transition to `PredictiveBackPageTransitionsBuilder` (the default on Android since Flutter 3.38).
- Orientation and resizability locks are ignored on large screens, so phone-only layouts appear on tablets and foldables. The width breakpoints in `adaptive.md` apply.

**Material 3 Expressive**
- The navigation bar is now the shorter "flexible" bar (64 dp, with labels beside the icons on medium widths).
- The navigation drawer is deprecated in favour of a rail that expands.
- A floating toolbar replaces the bottom app bar for the actions of the current page, and it can pair with a FAB.
- Flutter's `material_ui` doesn't ship these components yet. Community packages exist, but ask before adding one. Without them, a `NavigationBar` with `height: 64` and the rail in `AdaptiveShell` give the same structure.

## 6. Record it

DESIGN.md › Navigation: the structure (from `ux.md`), the bar (standard or floating; glass only if the user asked), the two or three patterns from § 2 and where they apply, and anything platform-specific. The reviewer checks screenshots against it.
