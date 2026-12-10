FROM codeberg.org/forgejo-experimental/forgejo:17.0.3-rootless@sha256:e35dcbe7539384afe5e90c42bb2a59c03763cfd971c0e4c46691638fc9415bcd

LABEL maintainer="Michael Kriese <michael.kriese@visualon.de>" \
    name="forgejo"

USER root

COPY ./vo-root.crt /usr/local/share/ca-certificates/visualon-root.crt
RUN update-ca-certificates

USER 1000:1000
