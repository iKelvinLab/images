# images
Used for building various images.

[![docker](https://github.com/iKelvinLab/images/actions/workflows/docker.yml/badge.svg)](https://github.com/iKelvinLab/images/actions/workflows/docker.yml)

## CI

GitHub Actions ([docker.yml](.github/workflows/docker.yml)) builds every top-level directory containing a `Dockerfile` and pushes to GHCR (`ghcr.io/ikelvinlab/<dir>`). Adding a new image directory requires no CI changes.

| Trigger | Behavior |
| --- | --- |
| Pull request | Multi-arch build, no push |
| Push to `main` | Build + push `<image>:latest` |
| Tag `<image>-v<ver>` (e.g. `helm-kubectl-v4.3.1-v1.37.2`, versions in image-name order: helm first, then kubectl) | Build only that image, push `<image>:v<ver>` |
| Manual dispatch | Build, push optional via input |

Builds are multi-arch (`linux/amd64` + `linux/arm64`) with GHA layer caching.

## helm-kubectl

Lightweight image (Alpine-based, ~133MB) shipping the `kubectl` and `helm` CLIs, running as non-root. Versions are overridable via build args; binaries are SHA-256 verified at build time and support `linux/amd64` + `linux/arm64`.

```bash
docker pull ghcr.io/ikelvinlab/helm-kubectl:latest   # or build locally:
docker build -t helm-kubectl:latest helm-kubectl
docker build --build-arg HELM_VERSION=v4.3.1 --build-arg KUBECTL_VERSION=v1.37.2 -t helm-kubectl:v4.3.1-v1.37.2 helm-kubectl

docker run --rm helm-kubectl kubectl version --client
docker run --rm -v ~/.kube:/home/kube/.kube helm-kubectl helm list
```

## claude-code

Claude Code CLI image (Alpine-based, ~383MB), installed via the official `install.sh` (auto-detects arch and musl/glibc, SHA-256 verified by the installer). Runs as non-root; ships `git` alongside the CLI. Version is overridable via build arg (`stable` / `latest` / a specific version).

```bash
docker pull ghcr.io/ikelvinlab/claude-code:latest   # or build locally:
docker build -t claude-code:latest claude-code
docker build --build-arg CLAUDE_CODE_VERSION=2.1.327 -t claude-code:v2.1.327 claude-code

docker run --rm claude-code --version
docker run --rm claude-code -p "总结这个仓库"
# Interactive, reusing host credentials, with the current dir as workspace:
docker run -it -v "$PWD":/workspace \
  -v ~/.claude:/home/claude/.claude \
  -v ~/.claude.json:/home/claude/.claude.json \
  claude-code
```

## codex

OpenAI Codex CLI image (Alpine-based, ~524MB), installed via the official `install.sh` (auto-detects arch, uses static musl builds, SHA-256 verified against the release's `codex-package_SHA256SUMS`). Runs as non-root; ships `git` alongside the CLI. Version is overridable via build arg (`latest` / a specific version).

Note: Codex stores its versioned binaries under `~/.codex/packages/`, so mount credentials as individual files — mounting the whole `~/.codex` directory would shadow the installed binaries.

```bash
docker pull ghcr.io/ikelvinlab/codex:latest   # or build locally:
docker build -t codex:latest codex
docker build --build-arg CODEX_VERSION=0.170.0 -t codex:v0.170.0 codex

docker run --rm codex --version
docker run --rm codex exec "总结这个仓库"
# Interactive, authenticating via API key:
docker run -it -v "$PWD":/workspace -e OPENAI_API_KEY codex
# Or reuse host ChatGPT login:
docker run -it -v "$PWD":/workspace \
  -v ~/.codex/auth.json:/home/codex/.codex/auth.json \
  -v ~/.codex/config.toml:/home/codex/.codex/config.toml \
  codex
```

## pi

[Pi](https://pi.dev) coding agent image (Node Alpine-based, ~320MB), installed from npm. Runs as non-root; ships `git`, `fd` and `ripgrep` alongside the CLI. Version is overridable via build arg (a specific version).

```bash
docker pull ghcr.io/ikelvinlab/pi:latest   # or build locally:
docker build -t pi:latest pi
docker build --build-arg PI_VERSION=1.10.0 -t pi:v1.10.0 pi

docker run --rm pi --version
docker run --rm -e ANTHROPIC_API_KEY pi -p "总结这个仓库"
# Interactive, with custom model providers and MCP servers:
docker run -it -v "$PWD":/workspace \
  -v ./models.json:/home/pi/.pi/agent/models.json:ro \
  -v ./mcp.json:/home/pi/.pi/agent/mcp.json:ro \
  pi
```
