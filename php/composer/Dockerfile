# Pinned by digest: composer:2.11.4 is rebuilt whenever a new PHP release comes
# out, and bobra/php-composer is tagged with the PHP version inside it (./sync
# reads it from the registry). The digest makes both reproducible, and Renovate
# opens a PR when the upstream image is rebuilt.
FROM composer:2.11.4@sha256:d301f89c4b4af25be5c735b80cac42e3caaa06c638006b10fa81ab39c4d92646 AS vendor

# Fixes for the base image's own packages that it does not ship yet.
RUN apk upgrade --no-cache

ENV COMPOSER_HOME=/usr/local/var/composer/
ENV COMPOSER_HTACCESS_PROTECT=0

WORKDIR /usr/src/app/

