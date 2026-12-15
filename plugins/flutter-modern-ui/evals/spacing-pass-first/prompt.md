---
description: "A screen that looks messy because of its spacing. The skill should fix it with spacing first (scale, grouping, one start line, equal card padding, button size and gap), keeping the content and colors."
tags: [layout, tokens, reply]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

This Flutter card looks messy and I can't tell why. Same content, same colors please. Just tell me what to change, no full code.

```dart
Card(
  child: Padding(
    padding: const EdgeInsets.fromLTRB(18, 6, 14, 10),
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        const Text('Order #2041', style: TextStyle(fontWeight: FontWeight.bold)),
        const SizedBox(height: 10),
        const Text('3 items · Delivered'),
        const SizedBox(height: 10),
        Padding(
          padding: const EdgeInsets.only(left: 6),
          child: const Text('Total: 128.40'),
        ),
        const SizedBox(height: 10),
        SizedBox(height: 36, child: FilledButton(onPressed: reorder, child: const Text('Reorder'))),
        SizedBox(height: 36, child: OutlinedButton(onPressed: openDetails, child: const Text('Details'))),
      ],
    ),
  ),
)
```
