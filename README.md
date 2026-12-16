# Sticker Deck AI

One Android app for making sticker packs for **WhatsApp** and **Telegram** — by
hand, or generated from a single photo with AI.

This repository is the **release channel only**: signed APKs, checksums and
release notes. No source code.

## Install

1. Download the newest `StickerDeckAI-<version>.apk` from [Releases](../../releases/latest).
2. Open it on the phone and allow installing from this source when prompted.

Or let [Obtainium](https://github.com/ImranR98/Obtainium) do the work:

- Add app → `https://github.com/baderaldurai/stickerdeck-ai`
- Filter APKs by regex: `^StickerDeckAI-.*\.apk$`
- Enable background updates in Obtainium and grant it "install unknown apps"

Updates install over the existing app; no uninstall needed.

## Build facts

| | |
|---|---|
| Package | `com.stickerdeck.app` |
| Min / target SDK | 26 / 34 (Android 8.0+) |
| Size | ~1.3 MB, universal (arm64-v8a, armeabi-v7a, x86, x86_64) |
| Signature | APK Signature Scheme v2, `CN=Sticker Deck AI` |

## What it does

- **Manual packs:** import images, then crop, erase, restore, auto-erase a
  background, outline, feather and reorder each sticker.
- **AI packs:** send one photo or mascot to fal.ai, choose up to nine
  expressions, and get a sliced, background-free, outlined pack.
- **Regenerate** a single sticker later without redoing the batch; cancel a
  running generation.
- **WhatsApp:** one-tap add-pack sheet. **Telegram:** guided publishing to the
  official `@Stickers` bot, with a ZIP fallback.
- Packs live on the device. No account, no analytics.
