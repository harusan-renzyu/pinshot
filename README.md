# Pinshot

Capture, number, hand to your AI. A macOS screenshot annotation tool.

![demo](assets/shot-demo.gif)

![library](assets/library.png)

## What it does

- **⌘⇧4 / ⌘⇧3 / ⌘⇧2** — region capture, fullscreen capture, OCR (copies text out of any region)
- **Numbered spots** — drag across the image and ①②③ drop in, each with a caption. ⇧⌘C copies image + numbered notes as a set, so "fix the part numbered 2" is a complete instruction for your AI
- **Numbering survives saving** — burn in ①, save, reopen later, and the next spot is ②. The metadata lives inside the PNG itself, so moving and renaming never breaks it
- **PiP captures** — shots float in at the bottom-right corner. Click to edit, drag straight into Slack or an AI chat, or let them fade — the file is already in your library
- **Library** — projects, rubber-band selection, ⌘Z undeletes from the Trash
- **Tooltips everywhere** — hover any toolbar button, numbered pin, library thumbnail, or project to see what it does (pins show their caption)
- **Multilingual** — English, Japanese, German, Simplified Chinese. Follows your system language, switchable from the menu
- **One permission only** — Screen Recording. Nothing else is ever requested, and everything stays on disk locally

## Install

1. Download the latest `PinshotInstaller.dmg` from [Releases](../../releases)
2. Open it and drag `Pinshot.app` into Applications — that's the whole install
3. On first launch, follow the guide and grant Screen Recording

No accounts, no sign-in. It lives in your menu bar.

> Beta builds are not yet notarized — you may need to right-click → Open the
> first time. This step disappears once notarized builds ship.

## Support

Pinshot is a free tool built by one person. If you'd like it to keep growing, donations help:

- **[Ko-fi](https://ko-fi.com/haru_san)** — buy me a coffee
- **[GitHub Sponsors](https://github.com/sponsors/harusan-renzyu)** — monthly support

## License

[MIT](LICENSE) — free for personal and commercial use. The source code is not yet public; opening it is under consideration.
