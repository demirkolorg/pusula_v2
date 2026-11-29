FROM golang:1.26.11-alpine3.23@sha256:23f198931d4bd83b4f5a613bd75656257ae8bf832dcbc2db80e1050b5219ca2a AS build

ENV CGO_ENABLED=0 \
    GOTOOLCHAIN=local \
    GOPROXY=https://proxy.golang.org \
    GOSUMDB=sum.golang.org

RUN go install -trimpath -tags kqueue \
      -ldflags "-s -w \
        -X github.com/minio/mc/cmd.Version=2025-08-13T08:35:41Z \
        -X github.com/minio/mc/cmd.CopyrightYear=2025 \
        -X github.com/minio/mc/cmd.ReleaseTag=RELEASE.2025-08-13T08-35-41Z \
        -X github.com/minio/mc/cmd.CommitID=7394ce0dd2a80935aded936b09fa12cbb3cb8096 \
        -X github.com/minio/mc/cmd.ShortCommitID=7394ce0dd2a8" \
      github.com/minio/mc@v0.0.0-20250813083541-7394ce0dd2a8 \
    && module_dir="$(go env GOMODCACHE)/github.com/minio/mc@v0.0.0-20250813083541-7394ce0dd2a8" \
    && mkdir -p /licenses \
    && cp "$module_dir/LICENSE" /licenses/ \
    && for file in NOTICE CREDITS; do \
         if [ -f "$module_dir/$file" ]; then cp "$module_dir/$file" /licenses/; fi; \
       done

FROM alpine:3.23.8@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2

LABEL org.opencontainers.image.source="https://github.com/minio/mc" \
      org.opencontainers.image.version="RELEASE.2025-08-13T08-35-41Z" \
      org.opencontainers.image.revision="7394ce0dd2a80935aded936b09fa12cbb3cb8096" \
      org.opencontainers.image.licenses="AGPL-3.0"

COPY --from=build /go/bin/mc /usr/bin/mc
COPY --from=build /licenses/ /licenses/

RUN mc --version

ENTRYPOINT ["mc"]
