FROM codeberg.org/forgejo-experimental/forgejo:17.0.4-rootless@sha256:c983feb402213102f5e07dc75df515722ec6f43dc4bef2416cee34d49a699cf7

LABEL maintainer="Michael Kriese <michael.kriese@visualon.de>" \
    name="forgejo"

USER root

COPY ./vo-root.crt /usr/local/share/ca-certificates/visualon-root.crt
RUN update-ca-certificates

USER 1000:1000
