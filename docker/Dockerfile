FROM debian:12-slim AS novnc

ENV DEBIAN_FRONTEND=noninteractive

ARG NOVNC_VERSION=1.7.0
ARG NOVNC_SOURCE_SHA256=b1003a11b6e6e8d8f7f5e5586daae7f8ca651d8aee0aa155ff9ac841c48f52c6

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
 && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    curl -fsSLo /tmp/novnc.tar.gz "https://github.com/novnc/noVNC/archive/refs/tags/v${NOVNC_VERSION}.tar.gz"; \
    echo "${NOVNC_SOURCE_SHA256}  /tmp/novnc.tar.gz" | sha256sum -c -; \
    mkdir -p /opt; \
    tar -xzf /tmp/novnc.tar.gz -C /opt; \
    mv "/opt/noVNC-${NOVNC_VERSION}" /opt/noVNC

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

ARG JUICEBOX_VERSION=3.1.4
ARG JUICEBOX_JAR_SHA256=58afb164731151318ec7b55a843a861161cdbc904b3a4ab0ede352b631c716c0

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      dbus-x11 \
      fonts-dejavu-core \
      openbox \
      openjdk-17-jre \
      procps \
      python3-websockify \
      unzip \
      websockify \
      x11vnc \
      xauth \
      xvfb \
 && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    mkdir -p /opt/juicebox; \
    curl -fsSLo /opt/juicebox/juicebox.jar "https://github.com/aidenlab/JuiceboxGUI/releases/download/v${JUICEBOX_VERSION}/juicebox.jar"; \
    echo "${JUICEBOX_JAR_SHA256}  /opt/juicebox/juicebox.jar" | sha256sum -c -; \
    printf '%s\n' "${JUICEBOX_VERSION}" > /opt/juicebox/VERSION

COPY --from=novnc /opt/noVNC/ /opt/noVNC/
COPY docker/juicebox /usr/local/bin/juicebox
COPY docker/juicebox-gui /usr/local/bin/juicebox-gui

RUN set -eux; \
    chmod +x /usr/local/bin/juicebox /usr/local/bin/juicebox-gui; \
    command -v juicebox; \
    command -v juicebox-gui; \
    command -v java; \
    command -v Xvfb; \
    command -v x11vnc; \
    command -v websockify; \
    command -v openbox; \
    command -v curl; \
    command -v unzip; \
    juicebox --version | grep -Fx "Juicebox GUI ${JUICEBOX_VERSION}"; \
    juicebox --help | grep -F "direct Java launcher" >/dev/null; \
    juicebox-gui --help | grep -F "browser-accessible noVNC session" >/dev/null; \
    unzip -p /opt/juicebox/juicebox.jar META-INF/MANIFEST.MF | grep -F "Main-Class: juicebox.MainWindow" >/dev/null

WORKDIR /root

ENV JUICEBOX_JAR=/opt/juicebox/juicebox.jar
ENV JUICEBOX_JAVA_XMS=512m
ENV JUICEBOX_JAVA_XMX=2048m
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=juicebox
