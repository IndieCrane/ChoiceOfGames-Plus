# CoG Plus

[简体中文](README.md) · [Crane's Save File](https://indiecrane.github.io/)

An unofficial browser-based companion project for ChoiceScript games, maintained by 雨宫竹鹤 (IndiePixel).

**Current module: CoG AI Translator v0.2.1 Beta.** It translates the visible story and choices in Choice of Games / Hosted Games browser titles using an API key supplied by the player. It does not include game files, distributed translations, or access to locked game content.

## Features

- Context-aware AI translation of story paragraphs and choices, with original-text switching and optional automatic translation.
- DeepSeek, OpenAI, and custom OpenAI-compatible Chat Completions providers; provider-specific credentials.
- Custom terminology and translation preferences.
- Local, per-game translation cache, manual proofreading and original-text restoration, and manual cache export/import.
- Estimated daily cost limit and token/request statistics.
- Coexistence with [ChoiceScript Save Manager](https://greasyfork.org/en/scripts/567296-choicescript-save-manager) by cxcp. No built-in save editor.

## Installation

Download the v0.2.1-beta ZIP from [Releases](../../releases) and extract `CoG-AI-Translator.user.js`. Replace any older copy with the same filename, not a second copy.

**iPhone/iPad Safari (initial iPhone test passed):**

1. Install [Userscripts](https://apps.apple.com/app/userscripts/id1463298887) and select its scripts directory.
2. Copy the extracted userscript to that directory.
3. Enable Userscripts for choiceofgames.com in Safari, and open the extension's popup to verify the script is active.
4. Open a legitimately accessible game page such as [Tally Ho](https://www.choiceofgames.com/tally-ho/).

**Desktop Edge / Chrome and other browsers (not yet confirmed in a live test):** Install a userscript manager supporting GM storage and cross-origin requests, such as [Tampermonkey](https://www.tampermonkey.net/). Import the extracted script and enable any required userscript permissions.

The native Steam and mobile game clients are not supported. iPhone Edge compatibility is unconfirmed.

## Configuration

Click the floating 译 button, open the translation settings, select a trusted API provider, enter your own provider-specific key and supported model name, and explicitly enable sending visible game text. Save the settings. Use manual translation first, then enable automatic translation if the result is satisfactory. Close any browser page translation or older CoG Plus navigation userscript to avoid conflicts.

The default interface and target language are Simplified Chinese. English documentation describes the Chinese interface; this version does not offer an English UI or additional translation languages.

The tool provides DeepSeek and OpenAI presets and a custom HTTPS Chat Completions option. Model availability and pricing can change; verify them with the provider. The daily limit is an estimate, not an account-level spending cap. Manual retranslation can incur additional charges.

## Privacy and compatibility

The published source contains no personal API keys. Credentials are kept in userscript-manager private storage, not in the script or translation-cache export. With your permission, the current visible game text (which may contain in-game names) is sent directly to your selected API. The project runs no proxy, account service, telemetry, or remote cache storage. Browser-side storage is not invulnerable. Use a dedicated, revocable, low-budget key, and never share it in screenshots or issues.

The flexible cross-origin permission supports custom API hosts; use only a trusted direct HTTPS endpoint. Translation caches can contain copyrighted source and translated text: keep them for personal use. Do not publish them or upload private game saves to GitHub.

The maintainer has initially tested iPhone Safari with Userscripts, Tally Ho, DeepSeek and an independent save manager. Other games, desktop browsers and alternative providers need further testing. When reporting a problem, provide relevant environment details and reproducible steps, without credentials or private files.

## Roadmap

The AI translator is the first module. A stats editor and deeper save/navigation integration may be researched later; they are not part of this release. Keep the independent save manager if you need its current features.

This unofficial project is not affiliated with, endorsed by or sponsored by Choice of Games, Hosted Games, ChoiceScript, or third-party plugin authors. All respective game rights remain with their owners. Public availability does not by itself grant redistribution, modification or commercial-use rights.
