[English](README.md) | [Русский](README.ru.md)

# Coding Agent Routing

Configuration examples for connecting coding agents to models and API providers. The current files focus on DeepSeek through OpenRouter, with examples for editor and terminal tools.

This is a starting point—not a universal installer or a guarantee of compatibility. Check each config against the documentation for your installed tool version and chosen API. A file being present does not mean every model, provider, or feature is supported in the same way.

For a guided, safety-focused walkthrough, see the [Quickstart](quickstart.md).

## Getting started

1. Choose your tool in the table and open the matching example in [`configs/`](configs/).
2. Check the file schema and settings against the documentation for your installed tool version. Replace placeholders locally, and verify the selected model, endpoint, fallback behavior, and context settings.
3. Set credentials using the method specified for that particular config. There is no single shared environment variable for every tool. Never commit real keys to Git.
4. Run a small test using non-private text. If the client reports the actual route, check it there; not every client provides this information. Compare actual usage in the provider dashboard.

Test requests may incur charges. Do not send private prompts or source code to a provider whose data-handling terms are not acceptable to you.

## Configuration examples

| Tool | File | Credentials and notes |
|---|---|---|
| Cline | [`configs/cline-provider.json`](configs/cline-provider.json) | The sample contains literal placeholders; replace them locally. It does not demonstrate reading `OPENROUTER_API_KEY` from the environment. |
| Kilo Code | [`configs/kilo-code-settings.json`](configs/kilo-code-settings.json) | The sample contains literal placeholders; replace them locally. Do not assume Cline and Kilo use the same authentication method. |
| OpenCode | [`configs/opencode.json`](configs/opencode.json) | Its schema differs from `opencode-v1.json`. The actual fields in both examples allow fallback, so neither is a strict pin to one provider. Uses `OPENROUTER_API_KEY`. |
| OpenCode (alternate schema) | [`configs/opencode-v1.json`](configs/opencode-v1.json) | Check the format against your installed OpenCode version. This example also allows fallback in its actual fields. |
| Codex CLI | [`configs/codex-config.toml`](configs/codex-config.toml) | Uses `OPENROUTER_API_KEY`. |
| Continue | [`configs/continue-config.yaml`](configs/continue-config.yaml) | Contains `apiKey: ${{ secrets.OPENROUTER_API_KEY }}`. Check whether your Continue version supports this notation and how it resolves the value; do not assume it automatically reads an environment variable. |
| Aider | [`configs/aider.conf.yml`](configs/aider.conf.yml) | The file comments show `OPENROUTER_API_KEY`; verify the credential lookup for your installed Aider version in the file and its documentation. |
| Claude Code | [`configs/claude-code.env`](configs/claude-code.env) | Shows route-specific `ANTHROPIC_*` and `CLAUDE_CODE_*` settings. Credential names differ across examples and helper scripts: the config shows `ANTHROPIC_AUTH_TOKEN`, `check-claude-model.ps1` also accepts `ANTHROPIC_API_KEY`, and `verify-model.ps1 -Provider direct` uses `OPENROUTER_API_KEY` if it is already set, falling back to `DEEPSEEK_API_KEY` only when it is not. Use the key for the intended route; do not substitute one provider's key for another. |
| VS Code MCP | [`configs/vscode-mcp.json`](configs/vscode-mcp.json) | MCP configuration example. The file notes a VS Code 1.102+ requirement; check the specific MCP server's requirements too. |
| VS Code settings | [`configs/vscode-settings.json`](configs/vscode-settings.json) | Example editor settings. |

Cline, Kilo Code, and Claude Code settings can differ across files. Do not copy values between examples blindly: check the model, endpoint, context, image support, and caching separately.

## Scripts: what they do when run

These scripts are separate utilities, not required setup steps. Read each script's code, parameters, credential type, and expected output before running it.

| Script | Behavior and cautions |
|---|---|
| [`or-price.sh`](scripts/or-price.sh) | Reads public OpenRouter pricing data; it needs no API key. The result is an estimate for the supplied profile, not an actual bill. The default model and workload are examples; prices and availability change. |
| [`check-env.ps1`](scripts/check-env.ps1) | Checks the environment and, when a key is present, calls the API. It prints up to the first 10 and last 4 characters of `OPENROUTER_API_KEY`, and up to the first 6 and last 4 of `DEEPSEEK_API_KEY`; a short key may be exposed in full. Do not run it in a terminal whose output is saved or visible to others. |
| [`verify-model.ps1`](scripts/verify-model.ps1) | Sends two test requests that may be billed. Do not use it to check cost: the OpenRouter calculation is 1,000,000 times too low, and direct mode may send an existing `OPENROUTER_API_KEY` to DeepSeek instead of using `DEEPSEEK_API_KEY`. Do not rely on its cost estimate until fixed. |
| [`check-route.ps1`](scripts/check-route.ps1) | Sends one paid test POST request and makes GET requests for key limits and account balance. It does not change account settings, but it uses the key and prints financial information; route parameters and estimates may be tied to a specific config. |
| [`check-claude-model.ps1`](scripts/check-claude-model.ps1) | Sends one test request that may be billed to check the model response on the Claude Code route. Verify the environment variables and endpoint before running it. |
| [`orcheck.ps1`](scripts/orcheck.ps1) | Uses GET requests only to read credits, spending, current-key details, and public model pricing. It does not change the account, but its output contains private financial information. |

### OpenRouter administration

[`or-keys.sh`](scripts/or-keys.sh) is an administrative utility, not part of ordinary setup. It requires a Management API key. Commands can create, enable, or disable keys and change presets; deleting a key is irreversible and does not ask for additional confirmation. Creating a key prints the full new key, and `list` without `jq` may print raw JSON. Do not run management commands without checking the source, arguments, and output; do not save a displayed key in logs or Git.

## Security and privacy

- Keep secrets outside the repository—in environment variables or a secrets manager. Different configs may expect different variables or literal placeholders.
- Check routing first with a non-personal test request. A client may not report the actual provider; the model name in a config does not prove which endpoint responded.
- Compare actual usage in the provider dashboard. Estimate scripts and local rate assumptions may lag behind current prices.
- Before running a script, check whether it can send a paid request, read account data, or change account state.

## Repository structure

- [`configs/`](configs/) — example tool configurations.
- [`scripts/`](scripts/) — helper checks and utilities.
- [`LICENSE`](LICENSE) — license terms.

## Contributing

Suggestions for new configurations and fixes are welcome. Include the tool and provider versions you verified; do not publish API keys, account data, personal spending information, or private project content.
