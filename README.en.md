# ReplyKB · Chinese keyboard for Mac, Windows and Ubuntu

[中文](README.md) · [Official site](https://www.zhiyuanv.com/en/replykb.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [Download and setup](https://www.zhiyuanv.com/en/replykb.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao#downloads) · [SHA-256](SHA256SUMS)

**Type less. Say more.** Look for **少敲 AI 输入法** in your input source list. The interface is in Chinese.

- **Mac, macOS 14 or later** — The notarized universal installer supports Apple silicon and Intel. Use Pinyin, Wubi 86 or both. Optional Pro suggestions can complete a sentence or expand a few keywords. Use Tab to accept a suggestion, review it, then send it yourself.
- **Windows x64 preview** — Add Chinese (Simplified, China), install as an administrator, and choose the input method with Windows + Space. Requires 64-bit TSF-compatible desktop apps. The installer is unsigned. Check the SHA-256 before installation.
- **Ubuntu 24.04 x64 preview** — Choose the package matching your existing framework, IBus or Fcitx5. Sign out and back in after installation, then add the input method. Tested on X11 with GTK. Avoid loading another Rime add-on into the same Fcitx5 process.

The Windows and Ubuntu previews offer offline Pinyin and preset phrase shortcuts. Type `shoudao`, then press Tab for “收到了，谢谢。” (Got it, thanks). Space selects a regular Pinyin candidate and Esc cancels. These previews do not include cloud AI, screen recognition, personal memory or Wubi.

## Setup guides and troubleshooting

[Mac Wubi & Pinyin](https://www.zhiyuanv.com/en/replykb-mac-pinyin-wubi.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [Windows TSF setup](https://www.zhiyuanv.com/en/replykb-windows-pinyin.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [Ubuntu IBus vs. Fcitx5](https://www.zhiyuanv.com/en/replykb-ubuntu-chinese-input.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao)

For a new Mac installation, review the [publisher’s Homebrew cask](https://github.com/gifts1912/homebrew-tap/blob/main/Casks/replykb.rb) and run `brew install --cask gifts1912/tap/replykb`. Sign out and back in to add the input source. Keep using the DMG if you installed it manually.

## Price and privacy

Basic input is free. On Mac, cloud features may send the current draft, relevant text from the window and selected document excerpts to an AI provider. [Review pricing and privacy controls](https://www.zhiyuanv.com/en/replykb.html#pricing).

This is the official product and download directory for a proprietary app. It contains documentation only.
