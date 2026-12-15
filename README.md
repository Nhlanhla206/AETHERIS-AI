# Aetheris AI

Aetheris AI is a Windows desktop AI assistant that can use a live browser session, plan actions with an AI model, and carry out tasks with visible step-by-step progress.

This README is focused on installing and running the prebuilt app from the `dist/` folder.

> **Development status:** Aetheris AI is under ongoing development, with current work focused on improving agent planning and execution reliability.

## Install (from `dist/`)

The packaged Windows build is already included in this project:

```text
dist/
  Aetheris-AI-0.1.0-Setup.exe    # Recommended installer
  Aetheris-AI-0.1.0-Setup.zip    # Zipped package
  win-unpacked/                  # Unpacked app folder
```

### Recommended: run the installer

1. Open the `dist` folder.
2. Run `Aetheris-AI-0.1.0-Setup.exe`.
3. Complete the setup wizard.
4. Launch **Aetheris AI** from the desktop/start menu shortcut.

### Alternative: unpacked build

If you prefer not to install, you can run:

```text
dist/win-unpacked/Aetheris AI.exe
```

## System requirements

- Windows 10/11
- Internet connection (for cloud providers, if used)
- Optional: [LM Studio](https://lmstudio.ai/) for local/offline AI

## First-time setup

1. Open Aetheris AI.
2. Go to **Settings**.
3. Choose an AI mode:
   - **Automatic** – uses available providers with fallback.
   - **Online** – uses cloud/gateway providers.
   - **Offline** – uses a local OpenAI-compatible model server (LM Studio).
4. Configure a provider:
   - **Local (LM Studio):** start LM Studio’s local server (`http://127.0.0.1:1234/v1`), load a chat model, then click **Detect models** / refresh providers in Aetheris.
   - **NVIDIA / FreeLLM:** add your endpoint/key in Settings if you use those providers.

> For local mode, the model field can be left blank. Aetheris auto-detects available chat models from `/v1/models`.

## Basic usage

1. Open the **Workspace**.
2. Enter a command (for example, a web search or navigation task).
3. Aetheris will open/control the agent browser, plan the next step, and show progress in the timeline.
4. Review prompts when confirmation is required (depending on your HITL/safety settings).

## Useful settings

- **Deterministic browser fast paths** (Automation): OFF by default. When OFF, the live model plans browser steps from real page context.
- **Human-in-the-loop / Ask before risky actions**: controls when Aetheris asks for confirmation.
- **Local AI server URL/model**: point to LM Studio or another OpenAI-compatible local runtime.

## Troubleshooting

- **Local AI shows unavailable:** make sure LM Studio is running and its local server is started on port `1234`.
- **No model detected:** load a chat model in LM Studio, then refresh providers in Settings.
- **Cloud provider errors:** check your API key/base URL and internet connection.
- **App can’t automate a page:** refresh the page/task and check the Diagnostics page for logs.

## Notes

- Aetheris can perform real browser/desktop actions. Use confirmation settings for sensitive tasks.
- The `dist/` build is the easiest way to use the app without setting up a development environment.
