# syntax=docker/dockerfile:1
ARG BASE_IMAGE="derskythe/github-runner-base:ubuntu-noble"
FROM ${BASE_IMAGE} AS base
# hadolint ignore=DL3007

ARG GH_RUNNER_VERSION="2.323.0"
ARG RUNNER_DIR="/actions-runner"
ARG CACHE_HOSTED_TOOLS_DIRECTORY="${RUNNER_DIR}/hostedtoolcache"
ARG CHOWN_USER="runner"
ARG TARGETARCH
ARG DISTRO
ARG DISTRO_VERSION

ENV RUNNER_DIR=${RUNNER_DIR} \
    CACHE_HOSTED_TOOLS_DIRECTORY=${CACHE_HOSTED_TOOLS_DIRECTORY}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

WORKDIR ${RUNNER_DIR}

COPY --chown=${CHOWN_USER} *.sh .

RUN chmod +x entrypoint.sh \
    && TARGET_ARCH=$(echo "${TARGETARCH}" | sed 's/amd/x/') \
    && wget -qO- "https://github.com/actions/runner/releases/download/v${GH_RUNNER_VERSION}/actions-runner-linux-$TARGET_ARCH-${GH_RUNNER_VERSION}.tar.gz" | tar xz \
    && ./bin/installdependencies.sh \
    && chown ${CHOWN_USER} . \
    && rm -Rf install_actions.sh ./externals/node20_alpine ./externals/node20 /var/lib/apt/lists/* /tmp/*

ENTRYPOINT ["./entrypoint.sh"]
CMD ["./bin/Runner.Listener", "run", "--startuptype", "service"]
#
