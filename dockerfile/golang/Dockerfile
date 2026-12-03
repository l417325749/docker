# docker build --network host --build-arg GO_VERSION=1.23 -t lpblpb/golang:1.23 -f Dockerfile .
ARG GO_VERSION=1.23

FROM golang:${GO_VERSION}-alpine

##
# ---------- building ----------
##
RUN set -ex \
    && apk update \
    && apk add --no-cache tzdata \
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo 'Asia/Shanghai' > /etc/timezone \
    # ---------- clear works ----------
    && rm -rf /var/cache/apk/* /tmp/* \
    && echo -e "\033[42;37m Build Completed :).\033[0m\n"
