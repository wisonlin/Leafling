---
layout: seo
permalink: /use-cases/private-notes-face-id/
title: "Face ID Locked Private Notes App on iPhone"
seo_title: "Build a Face ID Locked Private Notes App on iPhone | Leafling"
h1: "Make a Custom Face ID Locked Notes & Journal App on iPhone"
eyebrow: "Use Case · Face ID & Local Storage"
breadcrumb_parent_name: "Use Cases"
breadcrumb_parent_url: /use-cases/personal-tools/
description: "Build a personal Face ID or Touch ID protected notes, journal, or quick vault app on iPhone through chat—stored locally inside Leafling with no account lock-in."
schema_type: Article
date_published: 2026-12-16
date_modified: 2026-12-16
faq_items:
  - q: "How does Face ID locking work in a Leafling app?"
    a: "Generated apps can call Leafling’s native biometrics.authenticate bridge method to prompt iOS Face ID or Touch ID before revealing your notes on screen."
  - q: "Can I try a Face ID protected example before signing in?"
    a: "Yes. Leafling includes ready-made examples in Discover that demonstrate local storage and native device bridges so you can test the experience first."
  - q: "What happens if I share a note app template with a friend?"
    a: "Exporting a .leafling file shares the app layout and code one-to-one without exposing your personal stored entries, and the recipient opens it in Private Preview with sample data first."
---

Sometimes you want a tiny personal notebook—travel codes, medical reminders, private journal reflections, or gift ideas—with your exact tags, clean layout, and a **Face ID lock** on open, without subscribing to a heavy note platform.

## Native iOS capabilities used

- **`biometrics.authenticate`**: Triggers native iOS Face ID / Touch ID authentication before unlocking the screen.
- **Local per-app `storage`**: Keeps your notes on your iPhone in isolated per-app local storage rather than syncing them to an unfamiliar cloud service.
- **Optional `speech.recognize` & `haptics`**: Dictate quick thoughts hands-free and get crisp tactile feedback when locking or saving an entry.

## Starter prompt to try in Leafling

> "Build a minimal Face ID Secret Note app. Require Face ID authentication before revealing entries, let me add titled notes with custom color tags and instant search, add a quick Lock Now button in the header, and keep everything in local storage."

## Evolve it over time

- *"Add a pinned top note and word count for journal entries."*
- *"Add a button to dictate a note with iOS speech recognition."*
- *"Add a clean dark mode toggle that matches iOS."*

See more starter prompts in the [App Ideas Gallery]({{ '/ideas/' | relative_url }}) or learn how permissions work in [Native Capabilities]({{ '/native-capabilities/' | relative_url }}).
