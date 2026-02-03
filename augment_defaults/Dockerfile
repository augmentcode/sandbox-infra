FROM ubuntu:22.04

USER root
WORKDIR /root

### APT: minimal packages to support adding repos.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked : \
 && export DEBIAN_FRONTEND=noninteractive \
 && apt-get update -y \
 && apt-get install -y \
        apt-transport-https \
        ca-certificates \
        curl \
        gnupg \
        software-properties-common \
 && apt-get clean

### APT: git
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked : \
 && add-apt-repository ppa:git-core/ppa -y

### APT: base packages
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked : \
 && export DEBIAN_FRONTEND=noninteractive \
 && apt-get update -y \
 && apt-get install -y \
        curl \
        dumb-init \
        git \
        git-lfs \
        iproute2 \
        jq \
        less \
        libtinfo5 \
        make \
        nano \
        openssh-server \
        ripgrep \
        rsync \
        sudo \
        tree \
        unzip \
        vim \
        wget \
        zstd \
  && apt-get clean

### Docker / Containerd
RUN : \
 && curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" >/etc/apt/sources.list.d/docker.list \
 && apt-get update -y \
 && apt-get install -y \
        docker-ce \
        docker-ce-cli \
        containerd.io \
        fuse-overlayfs \
        docker-compose \
 && apt-get clean

### Python (multiple versions)
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked : \
 && export DEBIAN_FRONTEND=noninteractive \
 && add-apt-repository ppa:deadsnakes/ppa -y \
 && apt-get update -y \
 && apt-get install -y \
        python3 \
        python3.10 python3.10-dev python3.10-gdbm \
        python3-pip \
        python3-pytest \
        python3.9  python3.9-dev  python3.9-gdbm \
        python3.11 python3.11-dev python3.11-gdbm \
        python3.12 python3.12-dev python3.12-gdbm \
 && apt-get clean \
 && pip install pytest \
 && ln -s python3 /usr/bin/python \
 && ln -s pytest-3 /usr/bin/pytest

### Bazelisk
RUN --mount=type=cache,target=/root/dl : \
 && BAZELISK_VERSION=v1.27.0 \
 && BAZELISK_256SUM=e1508323f347ad1465a887bc5d2bfb91cffc232d11e8e997b623227c6b32fb76 \
 && BAZELISK_DL=/root/dl/bazelisk-"$BAZELISK_VERSION" \
 && test -e "$BAZELISK_DL" || curl -fsSL https://github.com/bazelbuild/bazelisk/releases/download/"$BAZELISK_VERSION"/bazelisk-linux-amd64 -o "$BAZELISK_DL" \
 && printf "%s %s\n" "$BAZELISK_256SUM" "$BAZELISK_DL" | sha256sum -c \
 && install -oroot -groot -m0755 "$BAZELISK_DL" /usr/local/bin/bazel

### Go
RUN --mount=type=cache,target=/root/dl : \
 && _GO_VER=1.24.2 \
 && _GO_256SUM=68097bd680839cbc9d464a0edce4f7c333975e27a90246890e9f1078c7e702ad \
 && _GO_TGZ="go$_GO_VER.linux-amd64.tar.gz" \
 && _GO_DL="/root/dl/$_GO_TGZ" \
 && test -e "$_GO_DL" || curl -fsSL https://golang.org/dl/"$_GO_TGZ" -o "$_GO_DL" \
 && printf "%s %s\n" "$_GO_256SUM" "$_GO_DL" | sha256sum -c \
 && rm -fr /usr/local/go \
 && tar -C /usr/local -xzf "$_GO_DL" \
 && echo 'export PATH="/usr/local/go/bin:$PATH"' >> /etc/profile.d/50-go.sh

### Node.js, npm, pnpm
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked : \
 && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
 && apt-get install -y nodejs \
 && npm install -g pnpm@latest-9

### uv (fast Python package installer)
RUN curl -LsSf https://astral.sh/uv/install.sh | sh \
 && echo 'export PATH="$HOME/.local/bin:$PATH"' >> /etc/profile.d/60-uv.sh

WORKDIR /workspace

