# SM2.md 1-7: nginx linked against OpenSSL 4.x (Arch Linux packages)
# Arch is a rolling release, so pin the built image by digest.
# The official Arch image and the OpenSSL 4.x package are x86_64 only. Build for amd64 even on arm64 machines.
ARG PLATFORM=linux/amd64
FROM --platform=${PLATFORM} archlinux:base-20261220.0.641360
# --disable-sandbox: pacman's seccomp sandbox fails under emulation (e.g. on arm64 Macs)
RUN pacman --disable-sandbox -Syu --noconfirm nginx openssl && pacman --disable-sandbox -Scc --noconfirm \
 && openssl version | grep -q '^OpenSSL 4\.' \
 && nginx -V 2>&1 | grep -q 'built with OpenSSL 4\.'

COPY nginx.conf /etc/nginx/nginx.conf
COPY html/ /usr/share/nginx/html/
# Forwarding config for the ACME validation path. Overridden by a ConfigMap on k8s.
RUN mkdir -p /etc/nginx/conf.d /etc/nginx/tls && : > /etc/nginx/conf.d/acme.conf

# Run as non-root (Arch's http user). Port 443 is unavailable, so listen on 8443.
USER 33:33
EXPOSE 8443
CMD ["nginx", "-g", "daemon off;"]
