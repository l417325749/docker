# docker build --network host --build-arg ALPINE_VERSION=3.11 -t lpblpb/php-cli:7.3 -f Dockerfile .
ARG ALPINE_VERSION=3.11

FROM arm64v8/alpine:$ALPINE_VERSION

ARG APP_ENV=local
ARG SWOOLE_VERSION=4.5.9
ARG XLSWRITER_VERSION=1.5.2
ARG TIMEZONE=Asia/Shanghai

LABEL maintainer="lpb <l417325749@126.com>" version="1.0" license="MIT"

##
# ---------- env settings ----------
##
ENV ALPINE_VERSION=${ALPINE_VERSION:-"3.11"} \
    APP_ENV=${APP_ENV:-"local"} \
    XLSWRITER_VERSION=${XLSWRITER_VERSION:-"1.5.2"} \
    TIMEZONE=${TIMEZONE:-"Asia/Shanghai"} \
    SWOOLE_VERSION=${SWOOLE_VERSION:-"4.5.9"} \
    #  install and remove building packages
    PHPIZE_DEPS="autoconf dpkg-dev dpkg file g++ gcc libc-dev make php7-dev php7-pear pkgconf re2c pcre-dev pcre2-dev zlib-dev libtool automake"

##
# ---------- building ----------
##
RUN set -ex \
    && apk update \
    && apk add --no-cache libstdc++ openssl git bash \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS libaio-dev openssl-dev \
    && apk add --no-cache \
    # Install base packages ('ca-certificates' will install 'nghttp2-libs')
    ca-certificates \
    curl \
    wget \
    tar \
    xz \
    libressl \
    tzdata \
    pcre \
    php7 \
    php7-bcmath \
    php7-curl \
    php7-ctype \
    php7-dom \
    php7-gd \
    php7-iconv \
    php7-json \
    php7-mbstring \
    php7-mysqlnd \
    php7-openssl \
    php7-pdo \
    php7-pdo_mysql \
    php7-pdo_sqlite \
    php7-phar \
    php7-posix \
    php7-redis \
    php7-sockets \
    php7-sodium \
    php7-sysvshm \
    php7-sysvmsg \
    php7-sysvsem \
    php7-zip \
    php7-zlib \
    php7-xml \
    php7-xmlreader \
    php7-pcntl \
    php7-tokenizer \
    && ln -sf /usr/bin/php7 /usr/bin/php \
    # composer
    && curl -s https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin/ --filename=composer \
    # download
    && cd /tmp \
    && wget "https://github.com/swoole/swoole-src/archive/v${SWOOLE_VERSION}.tar.gz" -O swoole.tar.gz \
    && wget "https://pecl.php.net/get/xlswriter-${XLSWRITER_VERSION}.tgz" -O xlswriter.tgz \
    && ls -alh \
    && ln -s /usr/bin/phpize7 /usr/local/bin/phpize \
    && ln -s /usr/bin/php-config7 /usr/local/bin/php-config \
    # php extension:swoole
    && cd /tmp \
    && mkdir -p swoole \
    && tar -xf swoole.tar.gz -C swoole --strip-components=1 \
    && ( \
        cd swoole \
        && phpize \
        && ./configure --enable-mysqlnd --enable-openssl --enable-http2 \
        && make -s -j$(nproc) && make install \
    ) \
    && echo "extension=swoole.so" > /etc/php7/conf.d/swoole.ini \
    && echo "swoole.use_shortname = 'Off'" >> /etc/php7/conf.d/swoole.ini \
    # php extension:xlswriter
    && cd /tmp \
    && mkdir -p xlswriter \
    && tar -xf xlswriter.tgz -C xlswriter --strip-components=1 \
    && ( \
        cd xlswriter \
        && phpize \
        && ./configure --enable-reader \
        && make && make install \
    ) \
    && echo "extension=xlswriter.so" > /etc/php7/conf.d/xlswriter.ini \
    #  ---------- some config ----------
    && cd /etc/php7 \
    # - config PHP
    && { \
        echo "upload_max_filesize=100M"; \
        echo "post_max_size=108M"; \
        echo "memory_limit=2G"; \
        echo "date.timezone=${TIMEZONE}"; \
    } | tee conf.d/99-overrides.ini \
    # - config timezone
    && ln -sf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime \
    && echo "${TIMEZONE}" > /etc/timezone \
    # ---------- clear works ----------
    && apk del --purge *-dev \
    && rm -rf /var/cache/apk/* /tmp/* /usr/share/man /usr/share/php7 /usr/local/bin/php* \
    && php -v \
    && php -m \
    && echo -e "\033[42;37m Build Completed :).\033[0m\n"

#COPY . /opt/www

WORKDIR /opt/www

#RUN composer install --no-dev -o

#EXPOSE 9501

#ENTRYPOINT ["php", "/opt/www/bin/hyperf.php", "start"]
