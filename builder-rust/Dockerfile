ARG BUILDER_RUST_TAG
FROM docker.io/rust:${BUILDER_RUST_TAG}
ARG BUILDER_RUST_DIOXUS_CLI_VERSION
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
    make just ca-certificates curl jq python3 graphviz \
    build-essential pkg-config libssl-dev libasound2-dev libudev-dev \
    libx11-dev libxkbcommon-dev libwayland-dev libxi-dev libxrandr-dev \
    libxcursor-dev libgl1-mesa-dev clang cmake \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
RUN rustup component add rustfmt clippy \
    && rustup target add wasm32-unknown-unknown \
    && cargo install dioxus-cli --version ${BUILDER_RUST_DIOXUS_CLI_VERSION} --locked --root /usr/local \
    && rm -rf /usr/local/cargo/registry /usr/local/cargo/git
