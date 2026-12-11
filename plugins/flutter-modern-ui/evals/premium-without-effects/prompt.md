---
description: "A vague request to make a plain screen look premium. The skill should fix structure (hierarchy, spacing, type, grouping, words) and not add glass, blur, glow or gradients nobody asked for."
tags: [identity, reply]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

My Flutter settings screen looks cheap. How do I make it look premium? Just tell me what to change, no full code.

```dart
Scaffold(
  appBar: AppBar(title: const Text('SETTINGS')),
  body: ListView(
    children: [
      ListTile(leading: const Icon(Icons.person), title: const Text('Account'), onTap: openAccount),
      const Divider(),
      ListTile(leading: const Icon(Icons.language), title: const Text('Language'), onTap: openLanguage),
      const Divider(),
      SwitchListTile(title: const Text('Dark mode'), value: dark, onChanged: setDark),
      const Divider(),
      ListTile(leading: const Icon(Icons.print), title: const Text('Printer'), onTap: openPrinter),
      const Divider(),
      ListTile(leading: const Icon(Icons.logout, color: Colors.red), title: const Text('Logout'), onTap: logout),
    ],
  ),
)
```
