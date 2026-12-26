# SM2.md 1-7: OpenSSL 4.x にリンクされた nginx (Arch Linux のパッケージ)
# Archはローリングリリースなので、ビルド後のイメージはダイジェストで固定する。
# Archの公式イメージとOpenSSL 4.xのパッケージはx86_64のみ。arm64のマシンでもamd64でビルドする。
ARG PLATFORM=linux/amd64
FROM --platform=${PLATFORM} archlinux:base-20261220.0.641360
# --disable-sandbox: エミュレーション下(arm64のMac等)でpacmanのseccompが失敗するため
RUN pacman --disable-sandbox -Syu --noconfirm nginx openssl && pacman --disable-sandbox -Scc --noconfirm \
 && openssl version | grep -q '^OpenSSL 4\.' \
 && nginx -V 2>&1 | grep -q 'built with OpenSSL 4\.'

COPY nginx.conf /etc/nginx/nginx.conf
COPY html/ /usr/share/nginx/html/
# ACME検証パスの転送設定。k8sではConfigMapで上書きする。
RUN mkdir -p /etc/nginx/conf.d /etc/nginx/tls && : > /etc/nginx/conf.d/acme.conf

# 非root(Archのhttpユーザー)で動かす。443は使えないので8443で待ち受ける。
USER 33:33
EXPOSE 8443
CMD ["nginx", "-g", "daemon off;"]
