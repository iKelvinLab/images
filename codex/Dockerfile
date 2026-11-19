# syntax=docker/dockerfile:1

# codex —— 通过官方安装脚本安装的 OpenAI Codex CLI 镜像
#
# 构建:
#   docker build -t codex:latest .
#   docker build --build-arg CODEX_VERSION=0.170.0 -t codex:v0.170.0 .
#   docker buildx build --platform linux/amd64,linux/arm64 -t <registry>/codex:latest --push .
#
# 使用:
#   docker run --rm codex --version
#   docker run --rm codex exec "总结这个仓库"
#   docker run -it -v "$PWD":/workspace \
#     -e OPENAI_API_KEY \
#     codex
#   # 或复用宿主机 ChatGPT 登录态(注意:二进制装在 ~/.codex/packages 下,
#   # 凭据必须按文件挂载,整个目录挂载会盖掉已安装的二进制):
#   docker run -it -v "$PWD":/workspace \
#     -v ~/.codex/auth.json:/home/codex/.codex/auth.json \
#     -v ~/.codex/config.toml:/home/codex/.codex/config.toml \
#     codex

ARG ALPINE_VERSION=3.22

# ---------- 第一阶段:下载并安装 ----------
FROM alpine:${ALPINE_VERSION} AS installer

ARG CODEX_VERSION=0.170.0

RUN apk add --no-cache curl; \
    addgroup -S codex; \
    adduser -S codex -G codex -h /home/codex -s /bin/sh

USER codex
WORKDIR /home/codex

# 官方安装脚本(POSIX sh):自动探测 arch,Linux 使用 musl 静态构建,
# 并按 release 的 codex-package_SHA256SUMS 做 SHA-256 校验;
# 版本可选 latest / 具体版本号(接受 0.170.0 / v0.170.0 / rust-v0.170.0)
# 安装位置:launcher 在 ~/.local/bin/codex,版本化二进制在 ~/.codex/packages/
RUN curl -fsSL https://github.com/openai/codex/releases/latest/download/install.sh \
      | env CODEX_RELEASE="${CODEX_VERSION}" CODEX_NON_INTERACTIVE=true sh

# 冒烟测试
RUN /home/codex/.local/bin/codex --version

# ---------- 第二阶段:运行镜像 ----------
FROM alpine:${ALPINE_VERSION}

LABEL org.opencontainers.image.title="codex" \
      org.opencontainers.image.description="OpenAI Codex CLI installed via the official install.sh" \
      org.opencontainers.image.base.name="docker.io/library/alpine"

RUN apk add --no-cache ca-certificates bash git; \
    addgroup -S codex; \
    adduser -S codex -G codex -h /home/codex -s /bin/bash; \
    mkdir -p /workspace; \
    chown -R codex:codex /home/codex /workspace

COPY --from=installer --chown=codex:codex \
     /home/codex/.local /home/codex/.local
COPY --from=installer --chown=codex:codex \
     /home/codex/.codex /home/codex/.codex

ENV PATH="/home/codex/.local/bin:${PATH}"

USER codex
WORKDIR /workspace

ENTRYPOINT ["codex"]
