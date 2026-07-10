FROM debian:trixie-slim

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN rm -f /etc/apt/sources.list.d/* \
    && printf '%s\n' \
        'Types: deb' \
        'URIs: http://mirrors.ustc.edu.cn/debian' \
        'Suites: trixie trixie-updates' \
        'Components: main contrib non-free non-free-firmware' \
        'Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg' \
        > /etc/apt/sources.list.d/debian.sources \
    && apt-get update -y \
    && apt-get install -y --no-install-recommends --no-install-suggests \
        ca-certificates \
        openssh-client \
        sudo \
        curl \
        git \
        vim \
        unzip \
    && apt-get clean

ARG USER_UID=1000
ARG USER_GID=1000

RUN [ -n "${USER_UID}" ] && [ -n "${USER_GID}" ] || { USER_UID=1000; USER_GID=1000; }; \
    groupadd --gid ${USER_GID} developer \
    && useradd -m -s /bin/bash --uid ${USER_UID} --gid ${USER_GID} developer \
    && echo "developer ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/developer \
    && chmod 0440 /etc/sudoers.d/developer

USER developer
WORKDIR /home/developer

RUN mkdir -p /home/developer/.config && mkdir -p /home/developer/workspace

RUN sudo apt-get install -y --no-install-recommends --no-install-suggests extrepo \
    && sudo extrepo enable mise \
    && sudo apt-get update -y \
    && sudo apt-get install -y --no-install-recommends --no-install-suggests mise \
    && sudo apt-get clean \
    && echo 'eval "$(mise activate bash)"' >> ~/.bashrc

ENTRYPOINT ["sleep", "infinity"]
