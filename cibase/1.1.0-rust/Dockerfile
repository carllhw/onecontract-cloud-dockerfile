FROM choerodon/cibase:1.1.0-base

ARG DOCKER_BUILDX_VERSION=v0.12.1

RUN set -eux; \
    ARCH="$(dpkg --print-architecture)"; \
    cp /etc/apt/sources.list.bak /etc/apt/sources.list; \
# bullseye is EOL, packages moved to archive.debian.org
    sed -i -e 's deb.debian.org archive.debian.org g' -e 's security.debian.org archive.debian.org g' /etc/apt/sources.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        libssl-dev \
        musl-tools \
        pkg-config \
        protobuf-compiler; \
    case "${ARCH}" in \
        amd64|x86_64) \
          apt-get install -y \
            clang \
            cmake \
            gcc-aarch64-linux-gnu \
            llvm ;\
        ;; \
        *) \
         echo "arch: ${ARCH}"; \
         ;; \
    esac; \
    rm -rf /var/lib/apt/lists/*; \
# install docker buildx
    mkdir -p /usr/local/lib/docker/cli-plugins; \
    wget -qO /usr/local/lib/docker/cli-plugins/docker-buildx \
        https://github.com/docker/buildx/releases/download/${DOCKER_BUILDX_VERSION}/buildx-${DOCKER_BUILDX_VERSION}.linux-${ARCH}; \
    chmod +x /usr/local/lib/docker/cli-plugins/docker-buildx; \
    sed -i 's archive.debian.org mirrors.aliyun.com/debian-archive g' /etc/apt/sources.list
