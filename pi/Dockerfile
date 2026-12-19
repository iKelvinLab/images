# syntax=docker/dockerfile:1

# pi —— 通过 npm 安装的 Pi 编码 Agent(@earendil-works/pi-coding-agent)镜像
#
# 构建:
#   docker build -t pi:latest .
#   docker build --build-arg PI_VERSION=1.10.0 -t pi:v1.10.0 .
#   docker buildx build --platform linux/amd64,linux/arm64 -t <registry>/pi:latest --push .
#
# 使用:
#   docker run --rm pi --version
#   docker run --rm -e ANTHROPIC_API_KEY pi -p "总结这个仓库"        # print 模式
#   # 自定义模型供应商与 MCP 服务器(按文件挂载):
#   docker run -it -v "$PWD":/workspace \
#     -v ./models.json:/home/pi/.pi/agent/models.json:ro \
#     -v ./mcp.json:/home/pi/.pi/agent/mcp.json:ro \
#     pi

ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine

LABEL org.opencontainers.image.title="pi" \
      org.opencontainers.image.description="Pi coding agent CLI installed from npm" \
      org.opencontainers.image.base.name="docker.io/library/node"

# 必须写明版本:Node 版本不满足要求时,npm 会改装旧版而不报错
ARG PI_VERSION=1.10.0

# fd / ripgrep 供 Pi 的搜索工具使用,缺少时 Pi 会在运行时下载
RUN apk add --no-cache ca-certificates bash git fd ripgrep && \
    npm install -g --ignore-scripts "@earendil-works/pi-coding-agent@${PI_VERSION}" && \
    npm cache clean --force && \
    addgroup -S pi && \
    adduser -S pi -G pi -h /home/pi -s /bin/bash && \
    mkdir -p /workspace /home/pi/.pi/agent && \
    chown -R pi:pi /home/pi /workspace

USER pi
WORKDIR /workspace

# 冒烟测试
RUN pi --version

ENTRYPOINT ["pi"]
