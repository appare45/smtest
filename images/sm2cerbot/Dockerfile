# SM2.md 1-7: SM2cerBot (automatic issuance of ZoTrus SM2 certificates)
# The bundled Dockerfile copies a file name that does not match, so it is rewritten here.
FROM golang:1.27.5-alpine3.25 AS build
RUN apk add --no-cache git make
ARG SM2CERBOT_COMMIT=8a42507345b1f6f46be90508a3e6e9aa403d88ca
WORKDIR /src
# Fetch only the pinned commit with depth 1. Fall back to a normal fetch if the server refuses fetching by SHA.
RUN git init -q . \
 && git remote add origin https://gitcode.com/zotrus/sm2cerbot.git \
 && { git fetch --depth 1 origin "${SM2CERBOT_COMMIT}" \
      || { echo "shallow fetch failed: falling back to a normal fetch" >&2; git fetch origin; }; } \
 && git checkout -q "${SM2CERBOT_COMMIT}" \
 # Fix the hash of sacloud/packages-go v0.0.11, which differs from the official checksum database
 && sed -i 's|^\(github.com/sacloud/packages-go v0.0.11\) h1:.*|\1 h1:hrRWLmfPM9w7GBs6xb5/ue6pEMl8t1UuDKyR/KfteHo=|' go.sum \
 && make build

FROM alpine:3.25.1
RUN apk add --no-cache ca-certificates busybox-extras kubectl
COPY --from=build /src/dist/SM2cerBot /usr/local/bin/sm2cerbot
