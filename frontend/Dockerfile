# syntax=docker/dockerfile:1.7
# Base images are pinned by digest (reproducible builds); Dependabot proposes the updates.
# Build stage: install locked dependencies and produce the static bundle.
FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime stage: unprivileged nginx serving static files; API paths are proxied to the back end.
FROM nginxinc/nginx-unprivileged:stable-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03
# Pick up OS security fixes published after the base image was built (e.g. curl), then drop privileges.
USER root
# apk upgrade cannot move nginx: the base image pins its exact version. When the image lags behind a
# security release, take the newest patch of the same minor from nginx.org (signing key already in the image).
RUN apk upgrade --no-cache \
 && apk add --no-cache --upgrade \
      --repository "https://nginx.org/packages/alpine/v$(cut -d. -f1,2 /etc/alpine-release)/main" \
      'nginx~1.30' 'nginx-module-geoip~1.30' 'nginx-module-image-filter~1.30' \
      'nginx-module-njs~1.30' 'nginx-module-xslt~1.30'
USER 101
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY security-headers.conf /etc/nginx/security-headers.conf
COPY --chmod=0755 docker-entrypoint.d/40-runtime-config.sh /docker-entrypoint.d/40-runtime-config.sh
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=5 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
