# docker build --network host --build-arg PHP_BUILD_VERSION=83 --build-arg ALPINE_VERSION=3.21 --build-arg SW_VERSION=v5.1.6 --build-arg COMPOSER_VERSION=2.8.4 --build-arg XLSWRITER_VERSION=1.5.8 -t lpblpb/php-cli:8.3 -f Dockerfile .
ARG ALPINE_VERSION=3.21

FROM arm64v8/alpine:$ALPINE_VERSION

ARG SW_VERSION
ARG COMPOSER_VERSION
ARG PHP_BUILD_VERSION
ARG XLSWRITER_VERSION

LABEL maintainer="lpb <l417325749@126.com>" version="1.0" license="MIT"

ENV SW_VERSION=${SW_VERSION:-"v5.1.6"} \
    COMPOSER_VERSION=${COMPOSER_VERSION:-"2.8.4"} \
	XLSWRITER_VERSION=${XLSWRITER_VERSION:-"1.5.8"} \
	COMPOSER_ALLOW_SUPERUSER=1 \
    #  install and remove building packages
    PHPIZE_DEPS="autoconf dpkg-dev dpkg file g++ gcc libc-dev make php${PHP_BUILD_VERSION}-dev php${PHP_BUILD_VERSION}-pear pkgconf re2c pcre-dev pcre2-dev zlib-dev libtool automake libaio-dev openssl-dev curl-dev libpq-dev yaml-dev"
##
# ---------- building ----------
##
RUN set -ex \
    && apk update \
    # for swoole extension libaio linux-headers
    && apk add --no-cache libstdc++ openssl bash libpq yaml \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS \
    && apk add --no-cache \
    # Install base packages ('ca-certificates' will install 'nghttp2-libs')
    ca-certificates \
    git \
    curl \
    wget \
    tar \
    xz \
    tzdata \
    pcre \
    php${PHP_BUILD_VERSION} \
    php${PHP_BUILD_VERSION}-gmp \
    php${PHP_BUILD_VERSION}-bcmath \
    php${PHP_BUILD_VERSION}-curl \
    php${PHP_BUILD_VERSION}-ctype \
    php${PHP_BUILD_VERSION}-dom \
    php${PHP_BUILD_VERSION}-fileinfo \
    php${PHP_BUILD_VERSION}-gd \
    php${PHP_BUILD_VERSION}-iconv \
    php${PHP_BUILD_VERSION}-mbstring \
    php${PHP_BUILD_VERSION}-mysqlnd \
    php${PHP_BUILD_VERSION}-openssl \
    php${PHP_BUILD_VERSION}-pdo \
    php${PHP_BUILD_VERSION}-pdo_pgsql \
    php${PHP_BUILD_VERSION}-pdo_mysql \
    php${PHP_BUILD_VERSION}-pdo_sqlite \
    php${PHP_BUILD_VERSION}-phar \
    php${PHP_BUILD_VERSION}-posix \
    php${PHP_BUILD_VERSION}-redis \
    php${PHP_BUILD_VERSION}-sockets \
    php${PHP_BUILD_VERSION}-sodium \
    php${PHP_BUILD_VERSION}-sysvshm \
    php${PHP_BUILD_VERSION}-sysvmsg \
    php${PHP_BUILD_VERSION}-sysvsem \
    php${PHP_BUILD_VERSION}-simplexml \
    php${PHP_BUILD_VERSION}-tokenizer \
    php${PHP_BUILD_VERSION}-zip \
    php${PHP_BUILD_VERSION}-zlib \
    php${PHP_BUILD_VERSION}-xml \
    php${PHP_BUILD_VERSION}-xmlreader \
    php${PHP_BUILD_VERSION}-xmlwriter \
    php${PHP_BUILD_VERSION}-xsl \
    php${PHP_BUILD_VERSION}-pcntl \
    php${PHP_BUILD_VERSION}-opcache \
	php${PHP_BUILD_VERSION}-pecl-imagick \
    busybox-extras \
    && ln -sf /usr/bin/php${PHP_BUILD_VERSION} /usr/bin/php \
    && ln -s /usr/bin/pear${PHP_BUILD_VERSION} /usr/local/bin/pear \
    && ln -s /usr/bin/pecl${PHP_BUILD_VERSION} /usr/local/bin/pecl \
    && ln -s /usr/bin/phpize${PHP_BUILD_VERSION} /usr/local/bin/phpize \
    && ln -s /usr/bin/php-config${PHP_BUILD_VERSION} /usr/local/bin/php-config \
    && echo "date.timezone = Asia/Shanghai" >> /etc/php${PHP_BUILD_VERSION}/conf.d/00_default.ini \
    && echo "memory_limit=1G" >> /etc/php${PHP_BUILD_VERSION}/conf.d/00_default.ini \
    && echo "opcache.enable_cli = 'On'" >> /etc/php${PHP_BUILD_VERSION}/conf.d/00_opcache.ini \
    # timezone
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo 'Asia/Shanghai' > /etc/timezone \
    # php extension:swoole
    && cd /tmp \
    && curl -SL "https://github.com/swoole/swoole-src/archive/${SW_VERSION}.tar.gz" -o swoole.tar.gz \
    && mkdir -p swoole \
    && tar -xf swoole.tar.gz -C swoole --strip-components=1 \
    && ( \
        cd swoole \
        && phpize \
        && ./configure --enable-openssl --enable-swoole-curl --enable-cares \
        && make && make install \
    ) \
    && echo "extension=swoole.so" > /etc/php${PHP_BUILD_VERSION}/conf.d/50_swoole.ini \
    && echo "swoole.use_shortname = 'Off'" >> /etc/php${PHP_BUILD_VERSION}/conf.d/50_swoole.ini \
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
    && echo "extension=xlswriter.so" > /etc/php${PHP_BUILD_VERSION}/conf.d/50_xlswriter.ini \
    # php extension:yaml
    && cd /tmp \
 	&& pecl install yaml-2.2.4 \
    && echo "extension=yaml.so" > /etc/php${PHP_BUILD_VERSION}/conf.d/50_yaml.ini \
    # php extension:mongodb
    && pecl install mongodb-1.20.1 \
    && echo "extension=mongodb.so" >> /etc/php${PHP_BUILD_VERSION}/conf.d/50_mongodb.ini \
    # install composer
    && curl -SL https://github.com/composer/composer/releases/download/${COMPOSER_VERSION}/composer.phar -o /usr/local/bin/composer \
    && chmod u+x /usr/local/bin/composer \
    # ---------- clear works ----------
    && apk del .build-deps \
    && rm -rf /var/cache/apk/* /tmp/* /usr/local/bin/php* \
    # php info
    && php -v \
    && php -m \
    && php --ri swoole \
    && php --ri Zend\ OPcache \
    && composer -V \
    && echo -e "\033[42;37m Build Completed :).\033[0m\n" \
