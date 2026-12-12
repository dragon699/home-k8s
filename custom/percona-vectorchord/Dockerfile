# syntax=docker/dockerfile:1
FROM alpine:3.25 AS extension
RUN apk add --no-cache unzip
ADD --checksum=sha256:73fb60bf8b0e2c1bb4df700fa5400d3f2819482e0b7dbdc7e2e88212efff1819 https://github.com/supervc-stack/VectorChord/releases/download/0.5.3/postgresql-18-vchord_0.5.3_x86_64-linux-gnu.zip /tmp/vchord.zip
RUN unzip /tmp/vchord.zip -d /extension

FROM percona/percona-distribution-postgresql-with-postgis:19.0.1-3@sha256:e00f1849c493f2e0454a3890349b6f487d20fc74f89d6f0b14b83d5f4e70aa2e
COPY --from=extension /extension/pkglibdir/ /usr/pgsql-18/lib/
COPY --from=extension /extension/sharedir/extension/ /usr/pgsql-18/share/extension/
