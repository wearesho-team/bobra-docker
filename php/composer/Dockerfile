# Pinned by digest: composer:2.11.4 is rebuilt whenever a new PHP release comes
# out, and bobra/php-composer is tagged with the PHP version inside it (./sync
# reads it from the registry). The digest makes both reproducible, and Renovate
# opens a PR when the upstream image is rebuilt.
FROM composer:2.11.4@sha256:e9b7acaf51666397cca0df2e570b7e1bf01a3bb8154737244025b6e215baaa0e AS vendor

# Fixes for the base image's own packages that it does not ship yet.
RUN apk upgrade --no-cache

ENV COMPOSER_HOME=/usr/local/var/composer/
ENV COMPOSER_HTACCESS_PROTECT=0

WORKDIR /usr/src/app/

