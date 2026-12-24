[English](quickstart.md) | [Русский](quickstart.ru.md)

# Quickstart: Safely configuring the examples

This repository contains examples, not an installer or a compatibility guarantee. Start with the tool list in the [README](README.md), then check the file format, authentication method, and setting support against the documentation for your exact tool version. A setting appearing in an example does not, by itself, prove that the client or selected model supports it.

## 1. Choose an example for your tool

Open only the files relevant to your task in [`configs/`](configs/). Check their source before copying settings:

- [`cline-provider.json`](configs/cline-provider.json) and [`kilo-code-settings.json`](configs/kilo-code-settings.json) contain literal key placeholders. Replace them locally and do not commit the filled-in files.
- [`opencode.json`](configs/opencode.json) and [`opencode-v1.json`](configs/opencode-v1.json) use different schemas. Choose the format documented for your installed OpenCode version. The actual fields in both files set `allow_fallbacks` to `true`, although comments in the files discuss hard-pinning or `false`; follow the actual config values and verify the route separately.
- [`codex-config.toml`](configs/codex-config.toml) refers to `OPENROUTER_API_KEY`.
- [`continue-config.yaml`](configs/continue-config.yaml) contains `apiKey: ${{ secrets.OPENROUTER_API_KEY }}`. Check the Continue documentation to confirm whether your version supports this notation and where it gets the value; do not assume it automatically substitutes an environment variable.
- [`aider.conf.yml`](configs/aider.conf.yml) contains model and API URL settings. Check the file and documentation for your installed Aider version to see how it obtains the key.
- [`claude-code.env`](configs/claude-code.env) contains commented alternatives for different API routes, not a ready-to-use, verified configuration. Do not mix an endpoint, model, and key from different variants.
- [`vscode-mcp.json`](configs/vscode-mcp.json) and [`vscode-settings.json`](configs/vscode-settings.json) are examples for separate VS Code and MCP settings, not general model-routing options.

Authentication differs between files and tools. Keep real keys out of Git; do not put secrets in public configs, messages, or logs. Do not copy a model, endpoint, context, image, caching, or fallback setting from one example to another without checking it.

## 2. Test the setup with a small request

After checking the documentation, fill in only the local values you need. Run a short test using non-personal text. The provider may charge for the test request. If the client reports the actual model or route, check it, then compare actual usage in the provider dashboard. A model name in the config does not prove which provider will answer, especially when fallback is allowed.

There is no required verification script in this repository. Read a script before running it and account for what it actually does:

- [`or-price.sh`](scripts/or-price.sh) fetches public pricing data without a key and estimates cost for the supplied profile. It is not an actual bill; prices and availability can change.
- [`check-claude-model.ps1`](scripts/check-claude-model.ps1), [`check-route.ps1`](scripts/check-route.ps1), and [`verify-model.ps1`](scripts/verify-model.ps1) send test API requests that may be billed. `check-route.ps1` also reads key-limit and balance data. `verify-model.ps1` has an incorrect cost calculation, and in direct-API mode it may send a key to the wrong provider; do not use its cost estimate.
- [`check-env.ps1`](scripts/check-env.ps1) prints key fragments—up to the first 10 and last 4 characters of `OPENROUTER_API_KEY`, and up to the first 6 and last 4 of `DEEPSEEK_API_KEY`. A short key may be exposed in full. Do not run it in a terminal whose output is saved or accessible to others.
- [`orcheck.ps1`](scripts/orcheck.ps1) reads balance, spending, and current-key details; its output contains financial information.
- [`or-keys.sh`](scripts/or-keys.sh) is an administrative tool for managing keys and presets, not an ordinary setup step. It requires a Management API key; commands can create, enable, disable, or delete keys and change presets. Creating a key may print the full key, and deletion is irreversible with no additional confirmation. Check its arguments and source before running any command.

Do not send private prompts or source code to a provider if its data-handling terms are not acceptable to you. Before a paid request, account-data read, or administrative command, make sure you understand its consequences.
