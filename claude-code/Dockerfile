# syntax=docker/dockerfile:1

# claude-code —— 通过官方安装脚本安装的 Claude Code CLI 镜像
#
# 构建:
#   docker build -t claude-code:latest .
#   docker build --build-arg CLAUDE_CODE_VERSION=2.1.327 -t claude-code:v2.1.327 .
#   docker buildx build --platform linux/amd64,linux/arm64 -t <registry>/claude-code:latest --push .
#
# 使用:
#   docker run --rm claude-code --version
#   docker run --rm claude-code -p "总结这个仓库"        # print 模式
#   docker run -it -v "$PWD":/workspace \
#     -v ~/.claude:/home/claude/.claude \
#     -v ~/.claude.json:/home/claude/.claude.json \
#     claude-code                                           # 交互模式,复用宿主机登录态

ARG ALPINE_VERSION=3.22

# ---------- 第一阶段:下载并安装 ----------
FROM alpine:${ALPINE_VERSION} AS installer

ARG CLAUDE_CODE_VERSION=2.1.327

# jq / zstd 非必需:脚本无 jq 时用 bash 正则解析 manifest,无 zstd 时下载未压缩二进制,
# 但带上后校验更稳、下载更快
RUN apk add --no-cache bash curl jq zstd; \
    addgroup -S claude; \
    adduser -S claude -G claude -h /home/claude -s /bin/bash

USER claude
WORKDIR /home/claude

# 官方安装脚本:自动探测 arch 与 musl/glibc,并按 manifest.json 做 SHA-256 校验;
# 版本参数可选 stable / latest / 具体版本号
RUN curl -fsSL https://claude.ai/install.sh | bash -s -- "${CLAUDE_CODE_VERSION}"

# 冒烟测试
RUN /home/claude/.local/bin/claude --version

# ---------- 第二阶段:运行镜像 ----------
FROM alpine:${ALPINE_VERSION}

LABEL org.opencontainers.image.title="claude-code" \
      org.opencontainers.image.description="Claude Code CLI installed via the official install.sh" \
      org.opencontainers.image.base.name="docker.io/library/alpine"

RUN apk add --no-cache ca-certificates bash git; \
    addgroup -S claude; \
    adduser -S claude -G claude -h /home/claude -s /bin/bash; \
    mkdir -p /workspace; \
    chown -R claude:claude /home/claude /workspace

COPY --from=installer --chown=claude:claude \
     /home/claude/.local /home/claude/.local

ENV PATH="/home/claude/.local/bin:${PATH}"

USER claude
WORKDIR /workspace

ENTRYPOINT ["claude"]
