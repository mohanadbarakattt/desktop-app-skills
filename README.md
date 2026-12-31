<h1 align="center">Desktop app skills</h1>

<p align="center"><b>Your AI plans, builds, tests and ships an app that works offline, and that other people's AI can use.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;I want an offline app that renames my photos.&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/desktop-app-skills
```

Then ask your AI:

> I want an offline app that renames my photos.

Free, [MIT](LICENSE), no account.

## Before and after

Made-up app. May we sell it with these parts?

| Before | After |
|---|---|
| Everything we used is free | React: MIT, keep the notice<br>FFmpeg, common Windows build: GPL, replace<br>Click sound: no licence shown, replace |

## What is inside

The hardest part is proved first. Then one project file, a safe door for AI, a licence check and an installer tested on a computer that has never seen it.

| Skill | Job |
|---|---|
| `plan-offline-app` | Decides what runs where, and proves the hard part first |
| `one-project-file` | Undo, crash safety and fast exports from one design |
| `let-ai-use-your-app` | Connects the app to Claude, ChatGPT and others, safely |
| `learn-from-choices` | Learns a person's habits, only with their approval |
| `check-licences` | Finds parts you may not ship in a paid app |
| `test-like-a-stranger` | Tests the real app, on a computer that has never seen it |
| `ship-an-installer` | Installer, signing, downloads and updates |

**Needs:** Nothing for planning. The examples use Electron and Windows, but the methods fit other tools.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/desktop-app-skills`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/desktop-app-skills
/plugin install desktop-app@desktop-app-skills
```

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- The licence check finds problems. It is not legal advice.
- Examples use Electron and Windows. The methods fit other tools.
- Signing needs a certificate that you buy.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/desktop-app-skills/issues) and say what you asked and what came back.


Like this? Tip $5 in crypto: https://nowpayments.io/payment/?iid=5335075414
