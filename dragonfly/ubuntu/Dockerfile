FROM ghcr.io/dragonflydb/dragonfly:v2.2.0@sha256:563b19c32763003629516770f6123fbd04b18eaa4946d24f51394a9239652dfa

LABEL org.opencontainers.image.source="https://github.com/operinko-labs/lab-images" \
      org.opencontainers.image.description="Dragonfly with Ubuntu security updates applied"

# Upstream builds on ubuntu:22.04 and ships whatever package versions that
# base had at release time; apply the security updates published since.
RUN apt-get update \
    && apt-get -y upgrade --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*
