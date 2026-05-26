# This would chang eto craterapp/crater-php once the PR is merged
# https://github.com/crater-invoice/crater/pull/922
FROM bahmni/crater-php:product

# BAH-4708: Apply alpine OS-package security patches available in the base
# image's package repositories (git, libexpat, libxml2*, sqlite-libs CVEs).
# Base image runs as crater-user; apk needs root.
USER root
RUN apk update && apk upgrade --no-cache
USER crater-user

COPY /database/seeders /var/www/database/seeders
