FROM ghcr.io/dragonflydb/dragonfly:v2.2.3@sha256:1f5c74618ca66f2ea4fe132ea3e4921ca704ac21b85f917cb5488924b948bafc

LABEL org.opencontainers.image.source="https://github.com/operinko-labs/lab-images" \
      org.opencontainers.image.description="Dragonfly with Ubuntu security updates applied"

# Upstream builds on ubuntu:22.04 and ships whatever package versions that
# base had at release time; apply the security updates published since.
RUN apt-get update \
    && apt-get -y upgrade --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*
