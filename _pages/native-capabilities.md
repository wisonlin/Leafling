---
layout: seo
permalink: /native-capabilities/
title: "iPhone Native Capabilities"
seo_title: "iPhone Native Capabilities in Leafling — iOS JSON Bridge Guide"
h1: "How Leafling connects personal apps to native iPhone capabilities"
eyebrow: "Native iOS Bridge · 56 Modules"
description: "See how Leafling’s native iOS Bridge connects chat-built iPhone apps to Photos, Reminders, Calendar, Speech, OCR, Motion, and Face ID with your permission."
schema_type: Article
date_published: "2026-12-16"
date_modified: "2026-12-16"
---

Ordinary mobile web apps running in Safari are isolated from much of your iPhone. **Leafling** hosts your personal HTML, CSS, and JavaScript apps inside a native iOS runtime and exposes a structured **iOS Native SDK → JSON Bridge** (`window.AppFactory`) so the personal tools you create through chat can work with real device data and actions—strictly gated by iOS permissions and explicit confirmation.

## What native iOS capabilities are available?

As of **Leafling 1.5.8**, the host Bridge exposes **56 namespaces and 130 public methods** across data, media, productivity, sensors, and system sheets. Actual availability always depends on your device hardware and the permissions you grant.

| Category | Supported iOS Capabilities | Permission &amp; Confirmation Model |
| --- | --- | --- |
| **Photos &amp; Media** | Query permitted photos/videos, pick photos, render previews/video frames, save images back (add-only), on-device visual quality scoring | Respects iOS Limited or Full Photos access; saving uses add-only permission plus native confirmation |
| **Camera, OCR &amp; Documents** | Capture photos, scan multi-page documents with iOS Document Camera, recognize text on device with Apple Vision OCR, inspect/render/extract text from PDFs, generate file thumbnails | Camera and document capture start only after a user tap; OCR runs on device |
| **Reminders, Calendar &amp; Contacts** | Read reminders, create/complete/reschedule/delete reminders, read &amp; edit Calendar events, pick/add/edit Contacts via Apple system sheets | Every reminder write shows a native confirmation sheet with exact title, target list, and time; Contacts/Calendar edits go through Apple system editors |
| **Voice, Speech &amp; Audio** | Microphone recording, on-device Speech Recognition dictation, system Text-to-Speech (`AVSpeechSynthesizer`) with start/stop controls | Microphone and Speech permissions requested only after you tap an action |
| **Location &amp; Geocoding** | Current location snapshot, forward &amp; reverse geocoding | Location requested only on explicit user interaction |
| **Motion, Steps &amp; Device State** | Pedometer step history (up to 7 calendar days), accelerometer, gyroscope, fused device motion, battery state &amp; foreground updates, custom Haptics | Continuous subscriptions run only while the app page is visible in the foreground and stop automatically when you leave |
| **Security, Sharing &amp; Storage** | Face ID / Touch ID authentication result, local isolated key-value &amp; file storage, optional iCloud Key-Value sync, native Share Sheet, local notifications, foreground Bluetooth broadcast discovery | Biometric data never leaves iOS; imported `.leafling` apps start in Private Preview with sample data |

## Try every capability safely in Discover

You do not need to connect ChatGPT or grant sensitive permissions just to inspect how the Bridge works. Open the **Discover** tab in Leafling 1.5.8 to find **Native API Demos** (6 interactive capability packs plus a **Shared API Explorer**).

- Every demo starts in **Private Preview** using sample inputs and synthetic assets.
- To test real iPhone features, tap **Save to Apps**, open **App Info**, enable **Use Real Device Features**, and tap individual actions to see the real iOS prompt and JSON response.

## Clear boundaries: what “native” does and does not mean

- **Personal apps run inside Leafling:** Leafling is a host runtime for lightweight personal tools—not a compiler for standalone Swift/IPA binaries or a way to submit apps to the App Store.
- **No arbitrary access to other apps’ private data:** Your personal apps can only access Apple system frameworks you explicitly approve (Photos, Reminders, Calendar, Contacts, Motion, etc.).
- **AI still requires internet:** Local Bridge actions run on your device, while AI chat, generation, editing, and in-app AI calls require internet and your chosen ChatGPT account or OpenAI API key.
- **Zero background spying:** Hardware leases, motion subscriptions, and foreground Bluetooth discovery stop immediately when you leave the page or background Leafling.

## Ready to build around a real iPhone feature?

Pick a starting scenario or jump straight into the [First App Guide]({{ '/updates/native-personal-apps/' | relative_url }}):

- [Build personal iPhone photo apps →]({{ '/use-cases/photo-apps/' | relative_url }})
- [Build voice notes &amp; Apple Reminders apps →]({{ '/use-cases/voice-reminders/' | relative_url }})
- [Read the full Privacy Policy &amp; permission disclosures →]({{ '/privacypolicy/' | relative_url }})
