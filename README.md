# Heardly

**Heardly** is a Mac menu bar app that turns speech into text on the computer itself: dictation into any app, live transcription of calls without a bot, and transcription of audio and video files. Recognition runs locally, audio never leaves the Mac.

Website: **[heardly.pro](https://heardly.pro/)** · Docs: [heardly.pro/docs](https://heardly.pro/docs/) · Use cases: [heardly.pro/use-cases](https://heardly.pro/use-cases/) · Comparisons: [heardly.pro/vs](https://heardly.pro/vs/)

**[⬇ Download Heardly.dmg](https://github.com/kekoborn/heardly-releases/releases/latest/download/Heardly.dmg)** (always the latest version, notarized by Apple)

> Not to be confused with similarly named products: heard.ly and the Heardly app in the App Store (book summaries), heardly.ie (AI call receptionist), heardly.io (social lead search), Heardle (music game). Heardly for Mac is only at [heardly.pro](https://heardly.pro/).

---

## What it does

- **Dictation into any app.** Hold a hotkey, speak, release, and the text appears at the cursor. Unlimited in the free version.
- **Live call transcription, no bot.** Heardly takes your microphone and the audio of the app the call runs in (Zoom, Google Meet, Teams, Telegram, Telemost, or anything that plays sound). Text appears in a separate window as people talk. Nobody joins the call. Lines are labeled "Me" (microphone) and "Computer" (app audio); Heardly does not tell several remote people apart by voice.
- **Audio and video files to text.** MP3, M4A, WAV, AIFF, MP4, MOV, with timestamps. Speaker separation for files is in Pro, with the `heardly -s` terminal command.
- **Local recognition.** The Parakeet model runs on your Mac (Neural Engine), after a one-time model download of about 600 MB. Russian and 24 other European languages, detected automatically.
- **Export.** TXT and SRT for free; DOCX, PDF, CSV, VTT, Markdown, HTML in Pro.
- **For terminal and AI chats (Pro).** A `heardly` command line tool (paid Pro only) and an optional MCP connection that lets ChatGPT or Claude see a live call (off by default).

## Requirements

- Mac with Apple Silicon (M1 or later)
- macOS 14 Sonoma or newer
- Intel Macs, Windows, iPhone and Android are not supported

## Install

1. Download [Heardly.dmg](https://github.com/kekoborn/heardly-releases/releases/latest/download/Heardly.dmg).
2. Open it and drag Heardly to Applications, then launch it.
3. The first launch takes longer while the app prepares the recognition model. Allow the microphone and, for calls, the "Screen & System Audio Recording" permission when macOS asks. See [permissions](https://heardly.pro/docs/permissions.html).

## Pricing

- 14 days with all Pro features, no card.
- Then a free version: unlimited dictation, 40 minutes of calls and 40 minutes of files per month, export to TXT and SRT.
- Pro removes the limits: 499 ₽ per month or 3,990 ₽ per year in Russia; $9.99 per month or $79.99 per year elsewhere. Each payment covers the chosen period; there is no auto-renewal.

Details: [Free, trial and Pro](https://heardly.pro/docs/pricing.html).

## Privacy

Audio is never sent to a server. The app goes online for the model download, the subscription check, updates and crash reports. Call text leaves the Mac only if you connect Heardly to ChatGPT or Claude yourself. Full list: [What leaves your Mac](https://heardly.pro/docs/privacy.html).

Recording a conversation can require the other people's consent under law or company rules. Heardly is not visible to the participants, so tell them yourself.

## Documentation

| | |
|---|---|
| [Quick start](https://heardly.pro/docs/quickstart.html) | first dictation in a minute |
| [Dictation](https://heardly.pro/docs/dictation.html) | hotkey, bar, replacements |
| [Calls without a bot](https://heardly.pro/docs/live.html) | Zoom, Meet, Telemost, Telegram, Teams |
| [Files](https://heardly.pro/docs/files.html) | audio and video to text |
| [Export](https://heardly.pro/docs/export.html) | formats |
| [heardly command](https://heardly.pro/docs/cli.html) | terminal (Pro) |
| [ChatGPT and Claude (MCP)](https://heardly.pro/docs/mcp.html) | live call in a chat |
| [Troubleshooting](https://heardly.pro/docs/support.html) | microphone, app audio, dictation |

Compared with other tools (from their official sites): [MacWhisper](https://heardly.pro/vs/macwhisper.html), [Superwhisper](https://heardly.pro/vs/superwhisper.html), [Wispr Flow](https://heardly.pro/vs/wispr-flow.html).

## Support

support@kekoborn.ru · [Support page](https://heardly.pro/docs/support.html)

## Releases

All versions are listed on the [Releases](https://github.com/kekoborn/heardly-releases/releases) page. This repository holds release builds only; the source code is not published here.

---

# Heardly (по-русски)

**Heardly** — приложение для Mac в строке меню: диктовка в любое приложение, живая расшифровка звонков без бота и расшифровка аудио- и видеофайлов. Распознавание идёт на самом компьютере, звук не уходит в интернет.

Сайт: **[heardly.pro](https://heardly.pro/)** · [Документация](https://heardly.pro/docs/) · [Сценарии](https://heardly.pro/use-cases/) · [Сравнения](https://heardly.pro/vs/)

**[⬇ Скачать Heardly.dmg](https://github.com/kekoborn/heardly-releases/releases/latest/download/Heardly.dmg)**

- Нужен Mac на Apple Silicon (M1 и новее) с macOS 14 или новее.
- Русский и ещё 24 европейских языка, язык определяется сам.
- 14 дней все функции Pro без карты, потом бесплатная версия: диктовка без лимита, по 40 минут в месяц на звонки и на файлы. Pro: 499 ₽ в месяц или 3 990 ₽ в год в России, $9.99 в месяц или $79.99 в год в остальных странах; платёж за период разовый, автопродления нет.
- Перед записью звонка предупредите собеседников: Heardly им не виден, а согласие на запись может требоваться по закону или правилам компании.
- Поддержка: support@kekoborn.ru.

Не путать с heard.ly и приложением Heardly в App Store (книжные саммари), heardly.ie (ИИ-ресепшн), heardly.io (поиск клиентов в соцсетях) и Heardle (музыкальная игра). Heardly для Mac — только на сайте — [heardly.pro](https://heardly.pro/).
