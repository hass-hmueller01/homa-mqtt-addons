# https://developers.home-assistant.io/docs/add-ons/configuration#add-on-dockerfile
ARG BUILD_ARCH=amd64
ARG BUILD_FROM=ghcr.io/home-assistant/${BUILD_ARCH}-base-python:latest
FROM ${BUILD_FROM}

ENV LOG_TIMESTAMP="%Y-%m-%d %T"

RUN echo "alias l='ls --color=auto -alF'" >> /root/.bashrc

# Install dependencies
RUN \
    apk update && \
    apk upgrade && \
    apk add --no-cache git && \
    pip install --no-cache-dir --root-user-action ignore \
        paho-mqtt pyserial && \
    cd /root && \
    git clone https://github.com/hmueller01/resol-vbus-python.git && \
    apk del --rdepends git && \
    rm -rf /var/cache/apk/*

# Copy root filesystem
COPY rootfs /

ENTRYPOINT ["/init"]
