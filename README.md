# Leafling — AI App Builder for iPhone & iPad

[![Download on the App Store](https://img.shields.io/badge/App%20Store-Download%20Free-0071E3?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/us/app/leafling/id6762119069)
[![Website](https://img.shields.io/badge/Website-wisonlin.github.io%2FLeafling-E85D2F?style=for-the-badge)](https://wisonlin.github.io/Leafling/)
[![Prompt Gallery](https://img.shields.io/badge/12%20App%20Ideas-Prompt%20Gallery-111827?style=for-the-badge)](https://wisonlin.github.io/Leafling/ideas/)

![Leafling — Build personal iPhone apps in chat connected to native iOS features](assets/og-leafling.png)

**Build your own personal iPhone & iPad apps in chat—connected to your phone.**

Describe an idea in plain language, preview and run your personal app locally inside Leafling, and keep refining it through conversation. With your explicit tap and iOS permission, generated HTML/CSS/JS apps connect through Leafling's native **iOS SDK → JSON Bridge** (56 namespaces / 130 public methods in v1.5.8) to **Photos, Camera, Speech, Apple Reminders, Calendar, on-device Vision OCR, Document Scanner, Face ID, Location, and Pedometer**.

- **Try free before signing in**: Explore built-in examples (Photo Wall, Voice Note, Leave Reminder, Step Coach, and Native API Demos) right in Discover.
- **No subscription**: Free to download and save up to 3 created or imported apps. Optional **Leafling Pro ($1.99 one-time)** expands saved-app room (restorable via Apple Account). Bring your own ChatGPT account or OpenAI API key.
- **Local & privacy-first**: Chats, saved apps, and version history stay on your device. One-to-one `.leafling` shares always open in **Private Preview** with sample data first until real device features are turned on.

## Quick Links

- **App Store**: [Download Leafling for iPhone & iPad](https://apps.apple.com/us/app/leafling/id6762119069)
- **Interactive Prompt Gallery**: [12 Personal iPhone App Ideas You Can Build in Chat](https://wisonlin.github.io/Leafling/ideas/)
- **Capabilities & Comparisons**: [Native iOS Capabilities](https://wisonlin.github.io/Leafling/native-capabilities/) · [Vibe Coding on iPhone](https://wisonlin.github.io/Leafling/iphone-vibe-coding/) · [Leafling vs. Apple Shortcuts](https://wisonlin.github.io/Leafling/vs-apple-shortcuts/)
- **Use Cases**: [Photo Apps](https://wisonlin.github.io/Leafling/use-cases/photo-apps/) · [Voice & Reminders](https://wisonlin.github.io/Leafling/use-cases/voice-reminders/) · [Receipt Scanner & OCR](https://wisonlin.github.io/Leafling/use-cases/receipt-scanner-ocr/) · [Face ID Private Notes](https://wisonlin.github.io/Leafling/use-cases/private-notes-face-id/)
- **Languages**: [English](https://wisonlin.github.io/Leafling/) · [简体中文](https://wisonlin.github.io/Leafling/zh-hans/) · [繁體中文](https://wisonlin.github.io/Leafling/zh-hant/) · [日本語](https://wisonlin.github.io/Leafling/ja/) · [Español](https://wisonlin.github.io/Leafling/es/)
- **AI Search Reference**: [`llms.txt`](https://wisonlin.github.io/Leafling/llms.txt) · [`llms-full.txt`](https://wisonlin.github.io/Leafling/llms-full.txt)
- **Help & Policies**: [FAQ](https://wisonlin.github.io/Leafling/faq/) · [Support](https://wisonlin.github.io/Leafling/support/) · [Privacy Policy](https://wisonlin.github.io/Leafling/privacypolicy/) · [Changelog](https://wisonlin.github.io/Leafling/changelog/)

## Product Boundaries

This repository contains Leafling's public website and support pages, not the iOS app source code. Generated personal apps run locally inside Leafling; they are not standalone Swift/IPA binaries for App Store submission. AI creation and editing require an internet connection and your chosen ChatGPT account or OpenAI API key.

## Website Development

GitHub Pages publishes the root of `main` using Jekyll, with `url: https://wisonlin.github.io` and `baseurl: /Leafling`.

```sh
bundle install
bundle exec jekyll serve
```

Keep `sitemap.xml` aligned with public routes. The App Store link is rendered in static HTML. Optional website analytics respects the visitor's choice, DNT, GPC, and `analytics=off`.

The original website template is [Automatic App Landing Page by Emil Baehr](https://github.com/emilbaehr/automatic-app-landing-page), under the [MIT license](LICENSE). That attribution concerns the website template, not the Leafling iOS app.
