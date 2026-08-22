FROM postgres:18.6-alpine3.23@sha256:697c180dbf244d3ce4a8f4cbc0156cde840af055c1bf8b76aebe422a4822086f

# The upstream digest predates fixed Alpine packages reported by QA-105.
# Rebuilds intentionally fail closed if the pinned repository cannot supply
# current packages; the resulting image is scanned before use in CI.
RUN apk upgrade --no-cache
