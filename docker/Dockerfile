FROM docker:dind-rootless

USER root

RUN apk add --no-cache setpriv

COPY entrypoint /usr/local/bin/paseo-docker-entrypoint

ENTRYPOINT ["/usr/local/bin/paseo-docker-entrypoint"]
CMD []
