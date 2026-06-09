# syntax=docker.1ms.run/docker/dockerfile:1.7

FROM docker.1ms.run/ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone 

# change mirror
RUN apt-get update && apt-get install -y ca-certificates && update-ca-certificates
RUN  rm -f /etc/apt/sources.list.d/ubuntu.sources
ARG TARGETARCH
COPY sources.list /tmp/sources.list
COPY sources.list_x64 /tmp/sources.list_x64
RUN if [ "$TARGETARCH" = "arm64" ] || [ "$TARGETARCH" = "arm" ]; then \
    cp /tmp/sources.list /etc/apt/sources.list; \
    else \
    cp /tmp/sources.list_x64 /etc/apt/sources.list; \
    fi \
    && rm -f /tmp/sources.list /tmp/sources.list_x64 \
    && apt-get update

# Install development tools
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    bash  curl git tar unzip zip python3 python3-pip python3-venv \
    sudo procps rsync tree vim tmux

# Install Node.js and AI tools
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs \
    && npm install -g @github/copilot @anthropic-ai/claude-code @openai/codex

# Install dependencies
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    build-essential \
    nodejs \
    ruby-full 

# Set the working directory
WORKDIR /usr/src/app

# Copy Gemfile into the container (necessary for `bundle install`)
COPY ../Gemfile ./



# Install bundler and dependencies
RUN gem install connection_pool:2.5.0
RUN gem install bundler:2.3.26
RUN bundle install
