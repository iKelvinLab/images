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
