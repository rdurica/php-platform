ARG FRANKENPHP_VERSION=1.14
ARG PHP_VERSION=8.6
FROM dunglas/frankenphp:${FRANKENPHP_VERSION}-php${PHP_VERSION}-alpine

ENV TERM=xterm-256color
ENV TZ=Europe/Prague
ENV SHELL=/bin/bash
ENV COMPOSER_HOME=/usr/local/share/composer
ENV PATH="${COMPOSER_HOME}/vendor/bin:${PATH}"

# Stable Xdebug does not support PHP 8.6 yet, and the PHP 8.6 base ships without PEAR/PECL,
# which install-php-extensions needs for remote modules. Without PECL, the Xdebug pre-release
# is built from the official tarball (checksum-verified) with phpize instead.
ARG XDEBUG_FALLBACK_VERSION=3.6.0alpha1
ARG XDEBUG_FALLBACK_SHA256=5f464dfbba2f2aec384f9a10cb42cbfb2b3c07274b70491c46080b707271fcde

# System deps + PHP extensions + timezone
# $PHPIZE_DEPS is a package list and must word-split; phpize must run in the source dir.
# hadolint ignore=SC2086,DL3003
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && apk add --no-cache \
        tzdata nodejs npm bash curl git openssh-client \
        linux-headers libpq-dev libzip-dev zlib-dev \
        libxml2-dev icu-dev freetype-dev \
        libjpeg-turbo-dev libpng-dev libwebp-dev \
    && install-php-extensions \
        pdo pdo_mysql mysqli pdo_pgsql pgsql \
        zip intl bcmath gd sockets \
    && if command -v pecl >/dev/null; then install-php-extensions xdebug; else \
        apk add --no-cache --virtual .xdebug-build-deps $PHPIZE_DEPS \
        && mkdir -p /tmp/xdebug \
        && curl -fsSL -o /tmp/xdebug.tgz "https://xdebug.org/files/xdebug-${XDEBUG_FALLBACK_VERSION}.tgz" \
        && echo "${XDEBUG_FALLBACK_SHA256}  /tmp/xdebug.tgz" | sha256sum -c - \
        && tar -xzf /tmp/xdebug.tgz -C /tmp/xdebug --strip-components=1 "xdebug-${XDEBUG_FALLBACK_VERSION}" \
        && cd /tmp/xdebug && phpize && ./configure && make -j"$(nproc)" && make install \
        && docker-php-ext-enable xdebug \
        && rm -rf /tmp/xdebug /tmp/xdebug.tgz \
        && apk del .xdebug-build-deps; \
    fi

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Symfony CLI + Laravel installer
RUN curl -sS https://get.symfony.com/cli/installer | bash -s -- --install-dir=/usr/local/bin \
    && mv /usr/local/bin/symfony* /usr/local/bin/symfony 2>/dev/null || true \
    && chmod +x /usr/local/bin/symfony \
    && mkdir -p "${COMPOSER_HOME}" \
    && composer global require laravel/installer \
    && chmod -R a+rX "${COMPOSER_HOME}" \
    && ln -sf "${COMPOSER_HOME}/vendor/bin/laravel" /usr/local/bin/laravel

# User setup + aliases
RUN adduser -D -u 1000 -s /bin/bash robbyte \
    && mkdir -p /app/src/node_modules \
    && chown -R robbyte:robbyte /app /data /config \
    && { \
        echo 'alias ll="ls -lah"'; \
        echo 'alias c="composer"'; \
        echo 'alias art="php artisan"'; \
        echo 'alias sf="php bin/console"'; \
        echo 'alias laravel="composer create-project laravel/laravel ."'; \
        echo 'alias nette="composer create-project nette/web-project ."'; \
        echo "PS1='\e[92m\u\e[0m@\e[94m\h\e[0m:\e[35m\w\e[0m# '"; \
    } >> /home/robbyte/.bashrc \
    && chown robbyte:robbyte /home/robbyte/.bashrc

# Default dev configs baked into image
COPY docker/dev/Caddyfile /etc/caddy/Caddyfile
COPY docker/dev/php.ini "$PHP_INI_DIR/conf.d/99-custom.ini"
COPY docker/dev/xdebug.ini "$PHP_INI_DIR/conf.d/xdebug.ini"
COPY --chmod=755 --chown=robbyte:robbyte docker/dev/entrypoint.sh /usr/local/bin/entrypoint.sh

WORKDIR /app/src
USER robbyte

EXPOSE 80 443

CMD ["/usr/local/bin/entrypoint.sh"]
