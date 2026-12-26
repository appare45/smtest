# SM2.md 1-7: SM2cerBot (ZoTrusのSM2証明書の自動取得)
# 付属のDockerfileはコピー元のファイル名が合わないため、ここで作り直している。
FROM golang:1.27.5-alpine3.25 AS build
RUN apk add --no-cache git make
ARG SM2CERBOT_COMMIT=8a42507345b1f6f46be90508a3e6e9aa403d88ca
WORKDIR /src
# 固定したコミットだけをdepth 1で取得する。サーバーがSHA指定のfetchを許さない場合は通常のcloneに戻す。
RUN git init -q . \
 && git remote add origin https://gitcode.com/zotrus/sm2cerbot.git \
 && { git fetch --depth 1 origin "${SM2CERBOT_COMMIT}" \
      || { echo "shallow fetch失敗: 通常のfetchに切り替え" >&2; git fetch origin; }; } \
 && git checkout -q "${SM2CERBOT_COMMIT}" \
 # sacloud/packages-go v0.0.11 のハッシュが公式チェックサムDBと違うので直す
 && sed -i 's|^\(github.com/sacloud/packages-go v0.0.11\) h1:.*|\1 h1:hrRWLmfPM9w7GBs6xb5/ue6pEMl8t1UuDKyR/KfteHo=|' go.sum \
 && make build

FROM alpine:3.25.1
RUN apk add --no-cache ca-certificates busybox-extras kubectl
COPY --from=build /src/dist/SM2cerBot /usr/local/bin/sm2cerbot
