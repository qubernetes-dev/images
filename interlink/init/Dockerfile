FROM golang:1.26-alpine AS builder
ENV GOTOOLCHAIN=auto

ARG INTERLINK_SLURM_PLUGIN_REPO=https://github.com/interlink-hq/interlink-slurm-plugin.git
# Pinned commit, not a branch: see vk/Dockerfile for why. Bump deliberately -
# re-check exitcode-regex.patch still applies before changing this.
ARG INTERLINK_SLURM_PLUGIN_REF=7c5ed3f2fa328324425c31cee9f5d33ee965625c

RUN apk add --no-cache git make bash

WORKDIR /src

RUN git init interlink-slurm-plugin && cd interlink-slurm-plugin && git remote add origin "${INTERLINK_SLURM_PLUGIN_REPO}" \
    && git fetch --depth 1 origin "${INTERLINK_SLURM_PLUGIN_REF}" && git checkout FETCH_HEAD

WORKDIR /src/interlink-slurm-plugin

RUN make all && test -f bin/slurm-sd

FROM alpine:3.19

RUN apk add --no-cache \
    python3 \
    openssh-client \
    curl \
    ca-certificates

RUN mkdir -p \
    /opt/interlink/binaries/x86_64 \
    /opt/interlink/scripts \
    /opt/interlink/config \
    /runtime

COPY --from=builder /src/interlink-slurm-plugin/bin/slurm-sd /opt/interlink/binaries/x86_64/slurm-sd

COPY init.py /init.py
COPY port.sh /opt/interlink/scripts/port.sh

RUN chmod +x \
    /init.py \
    /opt/interlink/scripts/port.sh \
    /opt/interlink/binaries/x86_64/slurm-sd

ENTRYPOINT ["python3", "/init.py"]