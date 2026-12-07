# Development environment the Software Factory builds for the Works of this repository (not a production image). It meets the
# Environment contract (docs/environment-contract.md of software-factory-durable) and nothing more: this repository is documentation
# only (Markdown and Context Mapper files), with no runtime, dependencies or pinned tools to install.
# debian:trixie-slim is multi-arch, so the same file builds for linux/amd64 and linux/arm64.
FROM debian:trixie-slim

# The Environment contract: git, gh, the docker CLI and daemon, sshd, python3, bash and the CA bundle, all from Debian.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash ca-certificates docker-cli docker.io gh git openssh-server python3 \
 && rm -rf /var/lib/apt/lists/*
