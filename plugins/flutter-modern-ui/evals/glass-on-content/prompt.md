---
description: "A request to frost every list card like iOS 26. The skill should keep glass on the floating layer and the cards opaque."
tags: [direction, glass, reply]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

I want my Flutter expense list to feel like iOS 26 Liquid Glass. My plan is to wrap every card in the list like this:

```dart
ClipRRect(
  borderRadius: BorderRadius.circular(20),
  child: BackdropFilter(
    filter: ImageFilter.blur(sigmaX: 20, sigmaY: 20),
    child: Container(
      color: Colors.white.withValues(alpha: 0.3),
      child: ExpenseTile(expense: expense),
    ),
  ),
)
```

The list has a few hundred rows. Good idea?
