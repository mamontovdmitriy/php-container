#FROM php:8.4-cli-alpine3.23 AS builder
#
#RUN apk add --no-cache libpq-dev \
#    && docker-php-ext-configure pgsql -with-pgsql=/usr/local/pgsql \
#    && docker-php-ext-install pdo_pgsql opcache
#
#ENV COMPOSER_ALLOW_SUPERUSER=1
#
#RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/bin --filename=composer --version=2.9.1 --quiet
#
#WORKDIR /app
#
#COPY ./composer.json ./composer.lock ./
#
#RUN composer install --no-dev --prefer-dist --no-progress --no-suggest --optimize-autoloader \
#    && rm -rf /root/.composer/cache

### FPM ###

FROM php:8.4-fpm-alpine3.23

RUN apk add --no-cache libpq-dev fcgi \
    && docker-php-ext-configure pgsql -with-pgsql=/usr/local/pgsql \
    && docker-php-ext-install pdo_pgsql opcache

RUN mv $PHP_INI_DIR/php.ini-production $PHP_INI_DIR/php.ini

WORKDIR /app

#COPY --from=builder /app ./
COPY ./ ./

#RUN chown www-data:www-data ./var -R
