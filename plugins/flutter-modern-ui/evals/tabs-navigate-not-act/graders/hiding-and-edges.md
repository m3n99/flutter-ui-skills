---
type: llm
---

PASS if the reply makes at least two of these points:
- the bar should not hide on forms or settings (only on long reading or browsing screens), or it must come back (on scroll-up, at the end of the list, with focus or the keyboard);
- a bar at `bottom: 0` touches or sits under the home indicator / navigation bar: it needs the safe area plus padding, and the lists need end padding so their last row isn't hidden behind the floating bar;
- swiping between top-level tabs is a poor fit (they aren't side by side; it collides with other horizontal gestures such as swipe actions, carousels or the back swipe).

FAIL if it endorses the plan as written.
