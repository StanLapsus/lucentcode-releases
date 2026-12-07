# LucentCode Privacy Policy

Last updated: 7 December 2026

LucentCode is a desktop app for Windows. This policy says what the app does with your data. The short version: **LucentCode has no account, no server of its own and no tracking. Your code, chats and keys stay on your computer, and leave it only when you send them to a model or service you chose.**

## 1. What we collect

Nothing. The makers of LucentCode do not receive your code, prompts, chats, files, API keys, usage numbers, crash reports or analytics. The app contains no telemetry and no advertising.

## 2. What is stored on your computer

LucentCode keeps its data in your Windows user profile (`%APPDATA%\LucentCode`) and, per project, in a `.north` folder inside the project:

- settings, your display name and avatar choice
- the model providers you connected and your model choices
- API keys, encrypted with Windows data protection (DPAPI) so only your Windows account can read them
- chats, tasks, checkpoints of files the agent edited, and a log of actions the agent took
- usage and cost figures, counted locally
- installed skills, permission rules, and a cached list of models
- the built-in browser's cookies and site data

You can delete all of it by removing those folders. Uninstalling the app leaves `%APPDATA%\LucentCode` in place so a reinstall keeps your setup; delete the folder to remove it.

## 3. What leaves your computer, and where it goes

LucentCode connects to the internet only for the purposes below. Each of these services has its own privacy policy and terms, which apply to what you send them.

| When | What is sent | To whom |
|---|---|---|
| You chat with the agent, use inline suggestions or in-editor edits | Your prompt and the context needed to answer it: parts of your files, file names, command output, images you attach | The model provider **you** connected (for example OpenAI, Anthropic, Google, OpenRouter, or your own endpoint), using **your** key |
| You use a local model (Ollama, LM Studio) | The same, but only to a program on your own computer | Nobody else |
| The model list is refreshed (at most about once a day) | A plain request, no personal data | models.dev |
| You browse or install skills | A plain request for public files | GitHub |
| The agent searches the web or opens a page | The search words or the page address | DuckDuckGo and the sites visited |
| You use the built-in browser | Whatever a normal browser sends | The sites you open |
| You add an MCP server or connect another coding agent (Codex, Claude Code, Cursor) | Whatever that tool needs for the task | That tool and its provider, under your own login with them |
| The app checks for updates | A plain request for the latest version and the download; no identifier | GitHub |

As with any internet request, these services see your IP address. Requests to OpenRouter include the app's name and website so OpenRouter can show which app made the request.

Before sending tool output to a model, LucentCode removes things that look like secrets (keys, tokens, passwords) where it can detect them. This is a safety net, not a guarantee: do not ask the agent to read files that hold secrets you would not send to your model provider.

## 4. Your choices

- Use only local models and nothing about your code leaves your computer.
- The spend policy, permission rules and restricted mode for untrusted folders limit what the agent may read, run and send.
- Automatic update checks can be turned off in Settings > About & updates.
- Inline suggestions can be turned off in Settings > Editor.

## 5. Children

LucentCode is a tool for software developers and is not directed at children under 13.

## 6. Security

Keys are encrypted at rest with Windows data protection and are sent only to the provider they belong to. Updates are downloaded over HTTPS and checked against a published checksum before they are installed. No software is free of bugs; if you find a security problem, please report it through the contact below.

## 7. Changes

If this policy changes, the new version is published at this address with a new date. If LucentCode ever adds accounts, paid plans or any data collection, this policy will be updated before that version is released, and the app will say so.

## 8. Contact

Questions about privacy: open an issue at https://github.com/StanLapsus/lucentcode-releases/issues