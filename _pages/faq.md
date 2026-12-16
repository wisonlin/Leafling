---
layout: seo
permalink: /faq/
title: "Frequently Asked Questions"
seo_title: "Leafling FAQ — AI App Builder for iPhone & iPad"
h1: "Frequently asked questions about Leafling"
eyebrow: "FAQ · Product, AI, Privacy & Pricing"
description: "Answers to common questions about Leafling: how chat-based iPhone app building works, ChatGPT and OpenAI API connections, native iOS permissions, privacy, pricing, and limits."
faq_items:
  - q: "What is Leafling?"
    a: "Leafling is an iOS and iPadOS app that lets you create, run, and continuously improve personal web apps through natural-language chat—and connect them to native iPhone capabilities like Photos, Reminders, Speech, Calendar, OCR, and Motion with your permission."
  - q: "Do I need programming experience to use Leafling?"
    a: "No. You describe the personal tool you want in plain English (or Chinese), open the generated result inside Leafling, and ask for changes in chat. You can also view the underlying HTML, CSS, and JavaScript in the Code view if you like."
  - q: "Can I try Leafling before signing in to ChatGPT or adding an API key?"
    a: "Yes. You can browse Discover and try official ready-made examples (such as Photo Wall, Voice Note, Leave Reminder, Step Coach, Species Scout, English Coach, and Classroom Picker) as well as Native API Demos without connecting any AI account."
  - q: "How does AI connection work? Do I need both ChatGPT and an OpenAI API key?"
    a: "No—you only need one. In Settings → AI Connection, choose either Connect ChatGPT (using your existing ChatGPT account via OpenAI sign-in) or OpenAI API key (using your own API key and Model ID). AI chat, creation, and editing require internet and follow your chosen account’s access, usage limits, and billing."
  - q: "Does Leafling Pro include ChatGPT Plus or OpenAI API credits?"
    a: "No. Leafling Pro is a one-time $1.99 USD App Store purchase (restorable via your Apple Account) that expands how many created or imported apps you can save in Leafling. It is not an AI subscription and does not pay for ChatGPT usage or OpenAI API billing."
  - q: "How many apps can I save on the free plan?"
    a: "You can save up to 3 created or imported apps at a time for free. Trying official examples in Discover, chatting normally, keeping unsent drafts, and editing an existing app do not consume extra saved-app slots."
  - q: "Are apps made in Leafling standalone App Store apps?"
    a: "No. Generated personal apps are HTML, CSS, and JavaScript projects that run locally inside Leafling’s native Bridge runtime on your iPhone or iPad. Leafling is built for personal tools and experimentation, not compiling standalone Swift IPA packages or publishing to an app marketplace."
  - q: "How do Leafling apps access native iPhone features like Photos or Reminders?"
    a: "Leafling wraps 56 native iOS capability namespaces behind a structured JSON Bridge. Sensitive features such as Photos, Camera, Microphone, Speech Recognition, Location, Calendar, Reminders, Contacts, Motion, and Face ID are gated by iOS permissions and requested only when an app invokes them after you interact."
  - q: "Is my data kept private on my device?"
    a: "Conversations, drafts, saved app files, and version history are stored locally on your device. ChatGPT tokens and personal OpenAI API keys are stored in the iOS Keychain. When you send an AI request, your prompt, relevant project context, and explicitly approved task data are sent to OpenAI through your chosen connection. Optional app usage analytics are off by default."
  - q: "What happens if an AI edit breaks my working app?"
    a: "Leafling validates candidate edits before committing them and keeps local version history. If an edit fails or is canceled, your previous working version remains intact, and you can restore earlier saved versions anytime."
  - q: "How does .leafling app sharing work?"
    a: "You can export any personal app one-to-one as a .leafling file for free via the iOS Share Sheet. When another person imports a .leafling file, it opens safely in Private Preview with sample data and real device capabilities disabled until they explicitly turn them on."
  - q: "Does Leafling work on iPad and wide screens?"
    a: "Yes. Leafling runs on iPhone and iPad (iOS 17 / iPadOS 17 and later) and supports a two-pane side-by-side workspace across Chats, Apps, and Discover on wide screens."
---

<div class="faq-list">
{% for item in page.faq_items %}
  <details {% if forloop.index <= 3 %}open{% endif %}>
    <summary>{{ item.q }}</summary>
    <p>{{ item.a }}</p>
  </details>
{% endfor %}
</div>

## Still have a question?

Check our step-by-step [Support &amp; Troubleshooting page]({{ '/support/' | relative_url }}), review the [Privacy Policy]({{ '/privacypolicy/' | relative_url }}), or email us at [limwihing@gmail.com](mailto:limwihing@gmail.com) with your device model, iOS version, and Leafling version.
