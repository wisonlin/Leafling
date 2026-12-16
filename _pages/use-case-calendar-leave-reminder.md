---
layout: seo
permalink: /use-cases/calendar-leave-reminder/
title: "Custom Calendar & Pre-Departure Checklist App on iPhone"
seo_title: "Build a Custom Calendar Leave Reminder App on iPhone | Leafling"
h1: "Make a Custom Calendar & Leave Checklist App on iPhone"
eyebrow: "Use Case · Calendar & Local Alerts"
breadcrumb_parent_name: "Use Cases"
breadcrumb_parent_url: /use-cases/personal-tools/
description: "Create a personal iPhone leave-reminder dashboard that reads today’s Apple Calendar events on tap, pairs them with your checklist, and schedules local alerts inside Leafling."
schema_type: Article
date_published: 2026-12-16
date_modified: 2026-12-16
---

Standard calendar alerts tell you *when* a meeting starts—not what you need to grab before walking out the door. With **Leafling**, you can build a personal **Leave Reminder** tailored to your commute buffer, work badge, gym bag, or client kit.

## Native iOS capabilities used

- **`calendar.getEvents` & `calendar.addEvent`**: Read your upcoming appointments only after you tap and authorize iOS Calendar access; open Apple’s native system editor when creating a new event.
- **`notify.schedule` / `notify.getPending` / `notify.cancelAll`**: Schedule a local pre-departure reminder with clear native confirmation and inspect or cancel pending alerts created by your tool.
- **Local `storage`**: Remember your custom packing items (keys, badge, laptop charger, medication) across trips without any cloud account.

## Try the built-in example or customize it in chat

Leafling includes a ready-made **Leave Reminder** example in **Discover** that you can test free before signing in. Once saved, ask chat to tailor it to your routine:

- *"Add separate checklists for Office Days, Airport Runs, and Gym Sessions."*
- *"Show a 15-minute buffer countdown before my next calendar event."*
- *"Add a button to reset all checkboxes with haptic feedback."*

Customize this idea in the [Interactive Prompt Builder]({{ '/prompt-builder/' | relative_url }}) or browse more recipes in the [Prompt Gallery]({{ '/ideas/' | relative_url }}).
