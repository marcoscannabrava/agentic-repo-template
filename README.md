# Agentic Repo Template (Codex)

This template wires a GitHub Action that listens for comments containing `@codex` and runs Codex in non-interactive mode to respond with a review or task output. It is designed to be safe by default with a sandboxed workspace and explicit permissions.

## What you get

- A GitHub Action that triggers on issue comments and PR review comments containing `@codex`.
- Codex runs in non-interactive mode with `--full-auto` and `workspace-write` sandboxing.
- The workflow fetches issue/PR context and posts a reply or PR review.

## Setup

1. Create a GitHub Actions secret named `OPENAI_API_KEY` with your OpenAI key.
2. Ensure Actions have permission to create comments and reviews (enabled by default in most repos).
3. Optional: set repository variables to tune Codex.

Recommended variables:

- `CODEX_MODEL` (optional) for model selection.

## Usage

Comment on an issue or PR with:

```
@codex please review this PR for correctness and edge cases
```

The workflow will:

- Build a prompt with the issue/PR context.
- Run Codex in non-interactive mode.
- Post a comment (issues) or a PR review (pull requests).

## Local run with codex-universal

Example:

```
# This script mounts the current directory similar to how it would get cloned in.
docker run --rm -it \
    -e CODEX_ENV_PYTHON_VERSION=3.12 \
    -e CODEX_ENV_NODE_VERSION=20 \
    -e CODEX_ENV_RUST_VERSION=1.87.0 \
    -e CODEX_ENV_GO_VERSION=1.23.8 \
    -e CODEX_ENV_SWIFT_VERSION=6.2 \
    -e CODEX_ENV_RUBY_VERSION=3.4.4 \
    -e CODEX_ENV_PHP_VERSION=8.4 \
    -v $(pwd):/workspace/$(basename $(pwd)) -w /workspace/$(basename $(pwd)) \
    ghcr.io/openai/codex-universal:latest
```

## Notes

- The Codex GitHub Action runs `codex exec` under the hood and accepts `codex-args` like `--full-auto` for non-interactive runs.
- Non-interactive mode supports `codex exec` with `--full-auto` and sandboxing controls.
- `CODEX_API_KEY` is supported for `codex exec` in CI; the workflow uses the GitHub Action input `openai-api-key` instead.

## Security

- The workflow only triggers when a comment contains `@codex`.
- The prompt builder treats issue/PR content as untrusted and prioritizes the explicit `@codex` instructions.
- Keep `safety-strategy: drop-sudo` unless you have a dedicated, isolated runner.
