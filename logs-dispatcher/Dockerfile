FROM fluent/fluentd:v1.19.4-2.3

LABEL org.opencontainers.image.authors="The Lagoon Authors" maintainer="The Lagoon Authors"
LABEL org.opencontainers.image.source="https://github.com/uselagoon/lagoon-service-images" repository="https://github.com/uselagoon/lagoon-service-images"

USER root

COPY Gemfile Gemfile.lock /

RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential libssl-dev \
    && BUNDLE_FROZEN=true BUNDLE_SYSTEM=true bundle install \
    && gem list \
    && apt-get purge -y --auto-remove build-essential libssl-dev \
    && apt-get install -y --no-install-recommends curl jq \
    && rm -rf /var/lib/apt/lists/*

COPY fluent.conf /fluentd/etc/
COPY entrypoint.sh /bin/

USER fluent

# environment variables that must be defined to point to the k8s api
# these are set by default when running in k8s
ENV KUBERNETES_SERVICE_HOST KUBERNETES_SERVICE_PORT
