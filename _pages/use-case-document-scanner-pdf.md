---
layout: seo
permalink: /use-cases/document-scanner-pdf/
title: "Private iPhone Document Scanner & On-Device OCR Tool"
seo_title: "Build a Private iPhone Document Scanner & On-Device OCR Tool | Leafling"
h1: "Build a Private iPhone Document Scanner & Text Extractor"
eyebrow: "Use Case · Document Scanner & Vision OCR"
breadcrumb_parent_name: "Use Cases"
breadcrumb_parent_url: /use-cases/personal-tools/
description: "Make a personal iPhone document scanner and on-device OCR text extractor in chat using Leafling’s native iOS Document Camera, Apple Vision OCR, and system share sheet."
schema_type: Article
date_published: 2026-12-16
date_modified: 2026-12-16
---

Need a clean tool to scan whiteboards, book quotes, warranty cards, or paper forms—and pull out editable text **without uploading documents to a cloud scanner app**? You can build your exact workflow inside **Leafling** on iPhone or iPad.

## Native iOS capabilities used

- **`document.scan`**: Launches Apple’s native VisionKit document camera with automatic edge detection and perspective correction when you tap Scan.
- **`ocr.recognize`**: Runs Apple Vision OCR locally on your device to turn scanned pages into searchable, editable text.
- **Local `storage`, `pdf` & `share`**: Keep a searchable local archive of extracted notes and export text or files through the standard iOS share sheet whenever you choose.

## Ideas to customize in chat

- *"Add quick tags (Receipts, Books, IDs, Work) and instant full-text search across saved scans."*
- *"Add a Read Aloud button using iOS text-to-speech (`tts.speak`) for scanned study notes."*
- *"Add a clean Copy Markdown button so I can paste quotes straight into my notebook."*

Try building this workflow with our [Interactive Prompt Builder]({{ '/prompt-builder/' | relative_url }}) or explore related photo & OCR tools in [Receipt Scanner & OCR]({{ '/use-cases/receipt-scanner-ocr/' | relative_url }}).
