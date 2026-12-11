# Viba — AI Relationship Analysis

Viba is an Android app that helps people understand their conversations. Upload up to two chat screenshots (or type the conversation manually) and Viba analyses the emotional tone and dynamics, then returns structured, actionable feedback.

**[Get it on Google Play](https://play.google.com/store/apps/details?id=com.armxhk8.viba)** · [Product page](https://axoralabs.com/viba) · [Privacy policy](https://axoralabs.com/viba/privacy)

> The app's source code is private. This repository documents the product, its architecture, and my role in building it.

## At a glance

| | |
|---|---|
| Released | 28 August 2025 |
| Downloads | 500+ |
| Current version | 1.0.7 (January 2026) |
| Platform | Android 7.0+ |
| Monetisation | In-app purchases (€1.99–€6.99) |
| Role | Solo developer — product, design, engineering, release |

## Features

- **Vibe Analysis** — AI analysis of chat screenshots or manually entered conversations
- **Structured results** — Relationship Health, Emotional Trends, Key Issues, advice, and a recommended message the user can copy
- **History tracking** — past analyses are saved so users can spot patterns over time
- **Dynamic feedback** — results stream in step by step while the analysis runs
- **Privacy controls** — data encrypted in transit, stored in Firebase, deletable by the user at any time

## Architecture

```
Flutter app (Dart)
  │
  ├── Firebase Auth            — user accounts
  ├── Cloud Firestore          — analyses, history, user data (security rules per user)
  ├── Firebase Storage         — uploaded chat screenshots (storage rules per user)
  ├── Cloud Functions          — server-side AI analysis pipeline
  └── Firebase Data Connect    — structured data layer
```

- **Client:** Flutter/Dart, single codebase targeting Android first
- **Backend:** Firebase — Firestore with per-user security rules and indexes, Cloud Functions for the analysis pipeline, Storage with access rules, Data Connect
- **AI pipeline:** screenshot/text input → server-side analysis → structured result sections rendered progressively in the app
- **Payments:** Google Play in-app purchases
- **Notifications:** added in v1.0.7


## Preview 

- <img width="108" height="240" alt="Screenshot_2026-12-11-13-17-47-64_b5a5c5cb02ca09c784c5d88160e2ec24" src="https://github.com/user-attachments/assets/2d9443d4-8851-46d2-86c2-712a3a9bb8dd" />

- <img width="108" height="240" alt="Screenshot_2026-12-11-13-17-40-53_b5a5c5cb02ca09c784c5d88160e2ec24" src="https://github.com/user-attachments/assets/1f62f112-ee1a-4cc2-928b-2c923e565b9e" />


## What I learned building it

- Shipping to the Play Store is its own project: store listing, privacy policy, data-safety declarations, and review cycles all take real time.
- Security rules are product logic, not an afterthought — with screenshots of private conversations, per-user Firestore and Storage rules had to be right from day one.
- Structured AI output (fixed result sections) is far more usable than a wall of generated text, and easier to render progressively.
- Maintaining a live app means small, steady releases: permission fixes, seasonal themes, notifications, bug fixes.

## Links

- [Google Play listing](https://play.google.com/store/apps/details?id=com.armxhk8.viba)
- [AXORA Labs](https://axoralabs.com)
- [Support](https://axoralabs.com/support.html)
