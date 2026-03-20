# opencode + everything-claude-code + Ollama Starter

This repository is a minimal starter for building AI-assisted workflows with:

- `opencode` configuration
- `everything-claude-code` via the `ecc-universal` plugin
- a local LLM served by Ollama

The default model is configured as `qwen3.5:9b` through Ollama's OpenAI-compatible API.

## What is included

- `opencode.json`: opencode configuration, provider setup, models, and default model
- `package.json`: dependency on `ecc-universal`
- `README.md`: setup and usage guide

## Prerequisites

- Node.js 18+
- npm
- Ollama installed locally
- opencode CLI installed on your machine

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Start Ollama (if not already running):

```bash
ollama serve
```

3. Pull the models used by this config:

```bash
ollama pull qwen3.5:9b
ollama pull mistral-nemo:12b
```

4. Start your opencode session from this folder (example):

```bash
opencode
```

If `opencode` is not installed yet, install it first using your preferred method from the official opencode docs.

## Configuration Details

The file `opencode.json` is configured with:

- `plugin`: `ecc-universal`
- provider: `ollama`
- provider `baseURL`: `http://localhost:11434/v1`
- enabled models:
	- `mistral-nemo:12b`
	- `qwen3.5:9b`
- default model: `ollama/qwen3.5:9b`

`ecc-universal` comes from the `everything-claude-code` ecosystem and provides a broad set of reusable Claude Code-style agents, skills, hooks, commands, and rules.

## Switching Models

To change the default model, edit this value in `opencode.json`:

```json
"model": "ollama/qwen3.5:9b"
```

For example, to use Mistral Nemo by default:

```json
"model": "ollama/mistral-nemo:12b"
```

Make sure the selected model exists in both:

- the `provider.ollama.models` section
- your local Ollama installation (`ollama pull <model>`)

## Troubleshooting

- Connection errors to Ollama:
	- Verify Ollama is running with `ollama serve`
	- Confirm `baseURL` is `http://localhost:11434/v1`
- Model not found:
	- Run `ollama list`
	- Pull missing models with `ollama pull <model-name>`
- Plugin issues:
	- Reinstall dependencies with `npm install`
	- Confirm `ecc-universal` is present in `node_modules`

## Project Structure

```text
.
|- opencode.json
|- package.json
`- README.md
```

## Next Steps

- Add your own model definitions under `provider.ollama.models`
- Add project-specific instructions, agents, or skills for your workflow
- Commit this starter and reuse it for new local-first AI projects
- Clone it, delete .git directory and use it in your repo
