<p align="center">
  <img src="packages/replit_ui/assets/replit_ui_logo.svg" width="76" alt="Replit UI logo">
</p>

<h1 align="center">replit_ui</h1>

<p align="center">
  📚 <a href="https://replit.asimawdah.com/">Documentation</a>
  · 🧩 <a href="https://replit.asimawdah.com/playground">Playground</a>
  · 📦 <a href="https://pub.dev/packages/replit_ui">pub.dev</a>
</p>

<p align="center">
Flutter UI library and optional streaming SDK for AI chat interfaces.
</p>

![The replit_ui chat surface](packages/replit_ui/assets/chat_zero_light.png)

## Packages

This repository is a Dart pub workspace. `replit_ui` includes both the
model-neutral UI components and an optional streaming SDK.

| Package | What it is | Status |
|---|---|---|
| [`packages/replit_ui`](packages/replit_ui) | Chat UI components and optional streaming providers for Gemini, OpenAI-compatible APIs and Claude | [![pub package](https://img.shields.io/pub/v/replit_ui.svg)](https://pub.dev/packages/replit_ui) |

Also here: [`playground/`](playground), every component on a stage, hosted at [replit.asimawdah.com/playground](https://replit.asimawdah.com/playground); [`docs/`](docs), the site; [`contracts/`](contracts), the SDK wire contract.

## Development

```bash
flutter pub get                 # resolves the whole workspace
dart run melos run analyze
dart run melos run test
cd playground && flutter run -d chrome
```

Package docs: [replit_ui README](packages/replit_ui/README.md). Licensed under [MIT](LICENSE).
# replit_ui

---

## Support this project

If this project is useful to you, consider supporting its continued development:

<p align="center">
  <a href="https://asimawdah.gumroad.com/l/vdyijs"><img src="https://img.shields.io/badge/☕_One--time_support-$5%2B-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=000000" alt="One-time support — $5+" /></a>
  <a href="https://asimawdah.gumroad.com/l/qfngwe"><img src="https://img.shields.io/badge/♥_Monthly_support-$5%2B-EA4AAA?style=for-the-badge" alt="Monthly support — $5+" /></a>
</p>
