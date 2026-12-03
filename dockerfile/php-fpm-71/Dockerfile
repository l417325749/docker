# docker build --network host --build-arg PHP_BUILD_VERSION=7.1 --build-arg COMPOSER_VERSION=2.2.25 --build-arg XLSWRITER_VERSION=1.5.8 -t lpblpb/php-fpm:7.1 -f Dockerfile .
ARG PHP_BUILD_VERSION

FROM arm64v8/php:${PHP_BUILD_VERSION}-fpm-alpine

ARG COMPOSER_VERSION
ARG XLSWRITER_VERSION

LABEL maintainer="lpb <l417325749@126.com>" version="1.0" license="MIT"

ENV COMPOSER_VERSION=${COMPOSER_VERSION:-"2.2.25"} \
	XLSWRITER_VERSION=${XLSWRITER_VERSION:-"1.5.8"} \
    #  install and remove building packages
    PHPIZE_DEPS="autoconf dpkg-dev dpkg file g++ gcc libc-dev make pkgconf re2c pcre-dev pcre2-dev zlib-dev libtool automake libaio-dev openssl-dev curl-dev freetype-dev libjpeg-turbo-dev libpng-dev imagemagick-dev gettext-dev libxml2-dev librdkafka-dev libmcrypt-dev hiredis-dev libzip-dev libwebp-dev rabbitmq-c-dev c-ares-dev bzip2-dev"
##
# ---------- building ----------
##
RUN set -ex \
    && apk update \
    # for swoole extension linux-headers
    && apk add --no-cache libstdc++ openssl bash libpq imagemagick libxml2 librdkafka libmcrypt build-base libzip rabbitmq-c \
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
    # pecl/mcrypt requires PHP (version >= 7.2.0, version <= 8.4.0, excluded versions: 8.4.0)
    && docker-php-ext-install sysvmsg sysvsem sysvshm opcache pcntl sockets zip exif pdo_mysql shmop gettext soap bcmath mysqli bz2 mcrypt \
    # php extension:gd
    && docker-php-ext-install gd \
    # php extension:imagick
    && sh -c '/bin/echo -e "\n"| pecl install imagick' \
    && docker-php-ext-enable imagick \
    # php extension:igbinary
    && pecl install igbinary \
    && docker-php-ext-enable igbinary \
    # php extension:redis \
    && pecl install msgpack \
    && docker-php-ext-enable msgpack \
    && sh -c '/bin/echo -e "\nyes\nyes\nyes\nyes\nyes"| pecl install redis-4.3.0' \
    && docker-php-ext-enable redis \
    # php extension:rdkafka
    && sh -c '/bin/echo -e "\n"| pecl install rdkafka' \
    && docker-php-ext-enable rdkafka \
    # php extension:amqp \
    && sh -c '/bin/echo -e "\n"| pecl install amqp-1.11.0' \
    && docker-php-ext-enable amqp \
    # timezone
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo 'Asia/Shanghai' > /etc/timezone \
    && echo "date.timezone = Asia/Shanghai" > /usr/local/etc/php/conf.d/docker-php-ext-default.ini \
    #&& echo "memory_limit=1G" >> /usr/local/etc/php/conf.d/docker-php-ext-default.ini \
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
    # install composer v2
    && curl -SL https://github.com/composer/composer/releases/download/${COMPOSER_VERSION}/composer.phar -o /usr/local/bin/composer \
    && chmod u+x /usr/local/bin/composer \
    # install composer v1
    && curl -SL https://github.com/composer/composer/releases/download/1.10.27/composer.phar -o /usr/local/bin/composer1 \
    && chmod u+x /usr/local/bin/composer1 \
    # ---------- clear works ----------
    && apk del .build-deps git \
    && rm -rf /var/cache/apk/* /tmp/* \
    # php info
    && php -v \
    && php -m \
    && php --ri Zend\ OPcache \
    && composer -V \
    && composer1 -V \
    && echo -e "\033[42;37m Build Completed :).\033[0m\n"
