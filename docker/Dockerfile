# syntax=docker/dockerfile:1.7

ARG APP_BASE_STAGE=php_base
ARG UID=1000
ARG GID=1000
ARG USERNAME=myuser
ARG GROUPNAME=myuser


# ==========================================
# 1. 共通：フロントエンドアセットビルド
# ==========================================
FROM node:22-bookworm-slim AS assets
WORKDIR /var/www/html
COPY ./src/package.json ./src/package-lock.json ./
RUN npm ci --include=dev
COPY ./src/resources/ ./resources/
COPY ./src/vite.config.js ./src/webpack.mix.js ./
RUN npm run build

# ==========================================
# 2. PHP 系統ステージ
# ==========================================
FROM php:8.3-fpm-bookworm AS php_base
ARG DEPLOY_ENV
ARG UID
ARG GID
ARG USERNAME
ARG GROUPNAME
WORKDIR /var/www/html
ENV TZ=Asia/Tokyo \
    LANG=ja_JP.UTF-8 \
    LC_ALL=ja_JP.UTF-8 \
    COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/composer
RUN apt-get update && \
    apt-get -y install --no-install-recommends \
      libicu-dev \
      libtidy-dev \
      libzip-dev \
      locales \
      procps \
      unzip \
      vim && \
    locale-gen ja_JP.UTF-8 && \
    localedef -f UTF-8 -i ja_JP ja_JP.UTF-8 && \
    docker-php-ext-install \
      bcmath \
      intl \
      pdo_mysql \
      tidy \
      zip && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
RUN composer config -g process-timeout 3600 && \
    composer config -g repos.packagist composer https://packagist.org
COPY ./docker/.vimrc /root
RUN groupadd -g ${GID} ${GROUPNAME} && \
    useradd -m -s /bin/bash -u ${UID} -g ${GID} ${USERNAME} && \
    mkdir -p /var/www/html /composer/cache && \
    chown -R ${USERNAME}:${GROUPNAME} /var/www/html /composer && \
    echo 'export LANG=C.UTF-8' >> /root/.bashrc && \
    sed -i 's/\r//' /root/.vimrc && \
    cp /root/.vimrc /home/${USERNAME}/.vimrc && \
    chown ${USERNAME}:${GROUPNAME} /home/${USERNAME}/.vimrc
COPY --chown=${USERNAME}:${GROUPNAME} ./docker/php/.env.${DEPLOY_ENV} ./.env
COPY --chown=${USERNAME}:${GROUPNAME} ./src/composer.json ./src/composer.lock ./
RUN sed -i 's/\r//' ./.env
USER ${USERNAME}
RUN composer install \
    --no-interaction \
    --prefer-dist \
    --no-scripts \
    --no-autoloader
USER root


FROM php_base AS local_base
ARG USERNAME
ARG GROUPNAME
RUN curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - && \
    apt-get -y install --no-install-recommends nodejs && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    npm install npm@latest -g
COPY --chown=${USERNAME}:${GROUPNAME} --from=assets /var/www/html/node_modules/ ./node_modules/


FROM ${APP_BASE_STAGE} AS php_app
ARG USERNAME
ARG GROUPNAME
COPY --chown=${USERNAME}:${GROUPNAME} ./src .
COPY --chown=${USERNAME}:${GROUPNAME} --from=assets /var/www/html/public/build/ ./public/build/
RUN rm -rf storage/logs/*.log && \
    chmod a+r /composer/*.json && \
    composer dump-autoload && \
    php artisan cache:clear && \
    php artisan debugbar:clear && \
    php artisan route:clear && \
    php artisan config:clear && \
    php artisan view:cache && \
    chown -R ${USERNAME}:${GROUPNAME} /var/www/html/
USER ${USERNAME}


# ==========================================
# 3. Nginx 系統ステージ
# ==========================================
FROM nginx:1.27-bookworm AS nginx_app
ARG DEFAULT_CONF_FILE_NAME=default.conf
ARG SERVER_NAME
ARG PHP_CONTAINER_NAME
ARG SSL_PORT=443
ENV TZ=Asia/Tokyo
WORKDIR /var/www/html/
RUN apt-get update && \
    apt-get install -y --no-install-recommends vim curl && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
COPY ./docker/nginx/${DEFAULT_CONF_FILE_NAME} /etc/nginx/conf.d/default.conf
COPY ./docker/nginx/nginx.conf /etc/nginx/nginx.conf
COPY --from=assets /var/www/html/public/build ./public/build
COPY ./docker/.vimrc /root
RUN sed -i 's/\r//' /root/.vimrc && \
    sed -i "s/___SERVER_NAME___/${SERVER_NAME}/g" /etc/nginx/conf.d/default.conf && \
    sed -i "s/___PHP_CONTAINER_NAME___/${PHP_CONTAINER_NAME}/g" /etc/nginx/conf.d/default.conf && \
    sed -i "s/___SSL_PORT___/${SSL_PORT}/g" /etc/nginx/conf.d/default.conf
EXPOSE 80
