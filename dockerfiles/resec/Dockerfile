# Build
FROM golang:1.27-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS builder

ENV VERSION=v1.5.2

WORKDIR /go/resec

RUN set -x \
  && git clone https://github.com/Aireuropa/resec . \
  && git checkout "tags/${VERSION}" \
  && env CGO_ENABLED=0 GOOS=linux go build -ldflags="-X 'main.Version=${VERSION}'" -a -installsuffix cgo -o build/resec .

# Run
FROM debian:13-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979

ARG BUILD_DATE
ARG VCS_REF

LABEL org.label-schema.build-date="$BUILD_DATE" \
  org.label-schema.name="resec" \
  org.label-schema.schema-version="1.0" \
  org.label-schema.url="https://github.com/Aireuropa/resec" \
  org.label-schema.usage="https://github.com/Aireuropa/resec" \
  org.label-schema.vcs-ref="$VCS_REF" \
  org.label-schema.vcs-url="https://github.com/bdossantos/dockerfiles" \
  org.label-schema.vendor="resec" \
  org.label-schema.version="$VERSION" \
  org.opencontainers.image.created="$BUILD_DATE" \
  org.opencontainers.image.documentation="https://github.com/Aireuropa/resec" \
  org.opencontainers.image.revision="$VCS_REF" \
  org.opencontainers.image.source="https://github.com/Aireuropa/resec" \
  org.opencontainers.image.title="resec" \
  org.opencontainers.image.url="https://github.com/bdossantos/dockerfiles" \
  org.opencontainers.image.vendor="resec" \
  org.opencontainers.image.version="$VERSION"

ENV DEBIAN_FRONTEND=noninteractive

RUN set -x \
  && apt-get update \
  && apt-get install -y --no-install-recommends \
    ca-certificates=20250419+deb13u1 \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

COPY --from=builder \
  /go/resec/build/resec \
  /usr/local/bin/resec

USER 65534:65534

ENTRYPOINT ["/usr/local/bin/resec"]
