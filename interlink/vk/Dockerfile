FROM golang:1.26-alpine AS builder
ENV GOTOOLCHAIN=auto

ARG INTERLINK_REPO=https://github.com/interlink-hq/interLink.git
# Pinned commit, not a branch: upstream main moves fast enough to break our
# patches (context-line drift) or even break its own build/tests transiently.
# Bump deliberately - re-check both patches still apply before changing this.
ARG INTERLINK_REF=bf0440caf72502059bdf01a5fddfc1dbaac4bdfb

RUN apk add --no-cache git make bash

WORKDIR /src
RUN git init interLink && cd interLink && git remote add origin "${INTERLINK_REPO}" \
    && git fetch --depth 1 origin "${INTERLINK_REF}" && git checkout FETCH_HEAD

WORKDIR /src/interLink
COPY scope-informers-to-namespace.patch /tmp/scope-informers-to-namespace.patch
RUN git apply /tmp/scope-informers-to-namespace.patch
COPY scope-pods-to-namespace.patch /tmp/scope-pods-to-namespace.patch
RUN git apply /tmp/scope-pods-to-namespace.patch
RUN make all && test -f bin/vk

FROM alpine:3.19

RUN apk add --no-cache \
    ca-certificates \
    curl \
    bash

RUN mkdir -p \
    /app/bin \
    /app/config

COPY --from=builder /src/interLink/bin/vk /app/bin/vk
COPY start-vk.sh /start-vk.sh

RUN chmod +x /app/bin/vk /start-vk.sh

ENTRYPOINT ["/start-vk.sh"]
