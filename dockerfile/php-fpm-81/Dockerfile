# docker build --network host --build-arg PHP_BUILD_VERSION=8.1 --build-arg COMPOSER_VERSION=2.8.4 --build-arg XLSWRITER_VERSION=1.5.8 -t lpblpb/php-fpm:8.1 -f Dockerfile .
ARG PHP_BUILD_VERSION

FROM arm64v8/php:${PHP_BUILD_VERSION}-fpm-alpine

ARG COMPOSER_VERSION
ARG XLSWRITER_VERSION

LABEL maintainer="lpb <l417325749@126.com>" version="1.0" license="MIT"

ENV COMPOSER_VERSION=${COMPOSER_VERSION:-"2.8.4"} \
	XLSWRITER_VERSION=${XLSWRITER_VERSION:-"1.5.8"} \
    #  install and remove building packages
    PHPIZE_DEPS="autoconf dpkg-dev dpkg file g++ gcc libc-dev make pkgconf re2c pcre-dev pcre2-dev zlib-dev libtool automake libaio-dev openssl-dev curl-dev freetype-dev libjpeg-turbo-dev libpng-dev imagemagick-dev gettext-dev libxml2-dev librdkafka-dev libmcrypt-dev hiredis-dev libzip-dev libwebp-dev rabbitmq-c-dev php81-dev libpq-dev c-ares-dev"
##
# ---------- building ----------
##
RUN set -ex \
    && echo "http://dl-cdn.alpinelinux.org/alpine/edge/testing" >> /etc/apk/repositories \
    && apk update \
    # for swoole extension linux-headers
    && apk add --no-cache linux-headers libstdc++ openssl bash libpq imagemagick libxml2 librdkafka libmcrypt build-base libzip php-msgpack rabbitmq-c gettext libwebp libjpeg-turbo \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS \
    && apk add --no-cache \
    # Install base packages ('ca-certificates' will install 'nghttp2-libs')
    ca-certificates \
    git \
    curl \
    tar \
    xz \
    tzdata \
    busybox-extras \
    # php extension
    && docker-php-ext-install sysvmsg sysvsem sysvshm opcache pcntl sockets zip exif pdo_mysql pdo_pgsql shmop gettext soap bcmath mysqli bz2 \
    # php extension:gd
    && docker-php-ext-configure gd --with-jpeg --with-webp --with-freetype \
    && docker-php-ext-install gd \
    # php extension:mcrypt
    && sh -c '/bin/echo -e "\n"| pecl install mcrypt' \
    && docker-php-ext-enable mcrypt \
    # php extension:imagick
    && cd /tmp \
 	&& curl -SL "https://pecl.php.net/get/imagick-3.7.0.tgz" -o imagick.tgz \
    && mkdir -p imagick \
    && tar -xf imagick.tgz -C imagick --strip-components=1 \
    && ( \
        cd imagick \
        && sed -i 's/php_strtolower/zend_str_tolower/g' imagick.c \
        && phpize \
        && ./configure --with-imagick \
        && make && make install \
    ) \
    && docker-php-ext-enable imagick \
    # php extension:igbinary
    && pecl install igbinary \
    && docker-php-ext-enable igbinary \
    # php extension:redis \
    && pecl install msgpack \
    && docker-php-ext-enable msgpack \
    && sh -c '/bin/echo -e "\nyes\nyes\nyes\nyes\nyes"| pecl install redis' \
    && docker-php-ext-enable redis \
    # php extension:rdkafka
    && sh -c '/bin/echo -e "\n"| pecl install rdkafka' \
    && docker-php-ext-enable rdkafka \
    # php extension:amqp \
    && sh -c '/bin/echo -e "\n"| pecl install amqp' \
    && docker-php-ext-enable amqp \
    # timezone
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo 'Asia/Shanghai' > /etc/timezone \
    && echo "date.timezone = Asia/Shanghai" > /usr/local/etc/php/conf.d/docker-php-ext-default.ini \
    && echo "memory_limit=1G" >> /usr/local/etc/php/conf.d/docker-php-ext-default.ini \
    && echo "opcache.enable_cli = 'On'" >> /usr/local/etc/php/conf.d/docker-php-ext-opcache.ini \
    # php extension:xlswriter
    && cd /tmp \
 	&& curl -SL "https://pecl.php.net/get/xlswriter-${XLSWRITER_VERSION}.tgz" -o xlswriter.tgz \
    && mkdir -p xlswriter \
    && tar -xf xlswriter.tgz -C xlswriter --strip-components=1 \
    && ( \
        cd xlswriter \
        && phpize \
        && ./configure --enable-reader \
        && make && make install \
    ) \
    && docker-php-ext-enable xlswriter \
    # install composer
    && curl -SL https://github.com/composer/composer/releases/download/${COMPOSER_VERSION}/composer.phar -o /usr/local/bin/composer \
    && chmod u+x /usr/local/bin/composer \
    # ---------- clear works ----------
    && apk del .build-deps \
    && docker-php-source delete \
    && rm -rf /var/cache/apk/* /tmp/* \
    # php info
    && php -v \
    && php -m \
    && php --ri Zend\ OPcache \
    && composer -V \
    && echo -e "\033[42;37m Build Completed :).\033[0m\n"
