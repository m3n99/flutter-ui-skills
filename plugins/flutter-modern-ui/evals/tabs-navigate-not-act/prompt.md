---
description: "A navigation plan with an action as a tab and a bar that hides on every screen. The skill should move the action out of the tabs and limit the hiding to reading screens."
tags: [navigation, reply]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

I'm redesigning the bottom navigation of my Flutter invoicing app to look more modern. Plan:

- A floating pill-shaped bar, `Positioned(bottom: 0)` inside a `Stack` over the body, with five items: Home, Invoices, **New invoice**, Customers, Settings.
- The bar hides when the user scrolls down, on every screen, including the invoice form and settings.
- Swiping left and right anywhere switches between the five tabs.

Anything you'd change before I build it? Short answer please.
