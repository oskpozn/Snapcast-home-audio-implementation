# STAGE 1: Build spotifyd using Nightly Rust
FROM rustlang/rust:nightly-slim AS builder

RUN apt-get update && apt-get install -y \
    pkg-config \
    libssl-dev \
    libasound2-dev \
    libpulse-dev \
    libdbus-1-dev \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

RUN git clone https://github.com/Spotifyd/spotifyd.git . && \
    cargo build --release

# STAGE 2: Runtime image (Debian Trixie matches GLIBC 2.39)
FROM debian:trixie-slim

RUN apt-get update && apt-get install -y \
    libssl3 \
    libasound2t64 \
    libpulse0 \
    libdbus-1-3 \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /build/target/release/spotifyd /usr/local/bin/

RUN printf '#!/bin/sh\nrm -f /tmp/spotifyFifo\nmkfifo /tmp/spotifyFifo\nchmod 666 /tmp/spotifyFifo\necho "Starting spotifyd pipe..."\nexec spotifyd --no-daemon --backend pipe --device /tmp/spotifyFifo\n' > /entrypoint.sh && \
    chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
