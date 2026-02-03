FROM ubuntu:22.04

USER root
WORKDIR /root

# Note: E2B template builder does not support --mount=type=cache
# All RUN commands use standard Docker syntax

### APT: minimal packages to support adding repos
RUN export DEBIAN_FRONTEND=noninteractive \
 && apt-get update -y \
 && apt-get install -y \
        apt-transport-https \
        ca-certificates \
        curl \
        gnupg \
        software-properties-common \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

### APT: git PPA
RUN add-apt-repository ppa:git-core/ppa -y

### APT: base packages
RUN export DEBIAN_FRONTEND=noninteractive \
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
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

### Docker / Containerd
RUN curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" >/etc/apt/sources.list.d/docker.list \
 && apt-get update -y \
 && apt-get install -y \
        docker-ce \
        docker-ce-cli \
        containerd.io \
        fuse-overlayfs \
        docker-compose \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

### Python (multiple versions)
RUN export DEBIAN_FRONTEND=noninteractive \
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
 && rm -rf /var/lib/apt/lists/* \
 && pip install pytest \
 && ln -sf /usr/bin/python3 /usr/bin/python \
 && ln -sf /usr/bin/pytest-3 /usr/bin/pytest

### Bazelisk
RUN BAZELISK_VERSION=v1.27.0 \
 && curl -fsSL https://github.com/bazelbuild/bazelisk/releases/download/${BAZELISK_VERSION}/bazelisk-linux-amd64 -o /tmp/bazelisk \
 && echo "e1508323f347ad1465a887bc5d2bfb91cffc232d11e8e997b623227c6b32fb76 /tmp/bazelisk" | sha256sum -c \
 && install -o root -g root -m 0755 /tmp/bazelisk /usr/local/bin/bazel \
 && rm /tmp/bazelisk

### Go
RUN GO_VERSION=1.24.2 \
 && curl -fsSL https://golang.org/dl/go${GO_VERSION}.linux-amd64.tar.gz -o /tmp/go.tar.gz \
 && echo "68097bd680839cbc9d464a0edce4f7c333975e27a90246890e9f1078c7e702ad /tmp/go.tar.gz" | sha256sum -c \
 && rm -rf /usr/local/go \
 && tar -C /usr/local -xzf /tmp/go.tar.gz \
 && rm /tmp/go.tar.gz \
 && echo 'export PATH="/usr/local/go/bin:$PATH"' >> /etc/profile.d/50-go.sh

### Node.js, npm, pnpm
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
 && apt-get install -y nodejs \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/* \
 && npm install -g pnpm@latest-9

### uv (fast Python package installer)
RUN curl -LsSf https://astral.sh/uv/install.sh | sh \
 && echo 'export PATH="$HOME/.local/bin:$PATH"' >> /etc/profile.d/60-uv.sh

WORKDIR /workspace

