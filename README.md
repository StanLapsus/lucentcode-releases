# LucentCode downloads

Installers for LucentCode, an agentic development environment for Windows. Get the newest version from the [latest release](https://github.com/StanLapsus/lucentcode-releases/releases/latest). Installed copies update themselves from here.

- [Privacy policy](PRIVACY.md)
- Found a problem? [Open an issue](https://github.com/StanLapsus/lucentcode-releases/issues).

The installer is not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.

## What LucentCode does

LucentCode is a coding app where you describe what you want and an AI agent does the work in your project: it reads the code, makes the edits, runs commands and checks the result. You stay in charge of what it is allowed to do, and you bring the AI model yourself.

![The home screen: type what you want built](screenshots/home.png)

### You tell it what to build

Open a project folder and type a request, such as "Add a theme switcher to the settings page". The agent makes a plan, reads the files it needs and starts working. You can watch every step, stop it, or send it a message while it works.

### It asks before it changes anything risky

Before the agent edits a file or runs a command in a folder you have not trusted, it shows you exactly what it wants to do and why it is asking. You can allow it once, allow it for the whole task, or reject it. Every edit is saved as a checkpoint first, so it can be undone.

![The agent asking for approval before an edit](screenshots/approval.png)

### It tells you what it actually checked

When the agent finishes, it reports what it changed and whether the result was verified by your project's tests and checks. If nothing could be checked, it says "Not verified" instead of claiming success. Its edits wait for you to **Keep** or **Undo**.

![The finished task with its report and the review bar](screenshots/done.png)

### It also works inside the editor

LucentCode has a full code editor, file explorer, search, git and terminal. Select some code, press **Ctrl+I** and say what should change: the edit appears right in the file, with removed lines in red and new lines in green, and you accept or discard it. It can also suggest code as you type.

![An AI edit shown inside the file, with Accept and Discard](screenshots/editor-edit.png)

### Skills make the agent better at specific jobs

The Skill Shop lists hand-picked playbooks for work like debugging, code review, testing and design. Install one with a click, and LucentCode suggests it when your request fits.

![The Skill Shop](screenshots/skills.png)

### You choose the model

LucentCode does not come with its own AI. You connect the one you want: an API key from a provider such as OpenAI, Anthropic, Google or OpenRouter, or a model running on your own computer through Ollama or LM Studio. You can switch models at any time, and set a spending limit.

## Your data stays with you

There is no LucentCode account and no tracking. Your code, chats and keys stay on your computer, and are sent only to the model provider you connected. Details are in the [privacy policy](PRIVACY.md).

## What you need

- Windows 10 or 11 (64-bit)
- An API key for a model provider, or a local model (Ollama or LM Studio)

## Install

1. Download `LucentCode-Setup-x.y.z.exe` from the [latest release](https://github.com/StanLapsus/lucentcode-releases/releases/latest).
2. Run it. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.
3. Open LucentCode and follow the short setup: pick a model, then open a project folder.

This is an early version. Expect rough edges, and please [report what you find](https://github.com/StanLapsus/lucentcode-releases/issues).