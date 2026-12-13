## Description

- 哪些开发人员需要?
  - 没有vpn; vpn速度慢; 不方便访问外网;
  - 不熟悉docker构建基础镜像; 不熟悉扩展安装或扩展所需依赖; 不熟悉docker-compose使用或多容器组合配置;
  - PHP developers
- 支持的系统
  - 仅限mac arm架构(Apple芯片)
- 强烈建议本地开发不要使用线上测试环境配置, 而使用本地部署部分服务如下
  - nacos rabbitmq redis

## Installation

```shell
# 有vpn拉取镜像
docker pull mysql:8.4.13
# 没有vpn,国内镜像加速,拉取后可以,后面的镜像同理; 参考文档: https://github.com/DaoCloud/public-image-mirror
docker pull docker.m.daocloud.io/mysql:8.4.13
docker tag docker.m.daocloud.io/mysql:8.4.13 mysql:8.4.13
docker rmi docker.m.daocloud.io/mysql:8.4.13
# nacos 初始化
docker-compose up -d mysql84
docker cp ./conf/nacos/conf/mysql-schema.sql mysql84:/mysql-schema.sql
docker exec -it mysql84 /bin/bash -c 'mysql -uroot -proot </mysql-schema.sql'
```

```shell
# java多版本 - sdkman - https://sdkman.io/install
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
# golang多版本 - gvm - https://github.com/moovweb/gvm
bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)
source ~/.gvm/scripts/gvm
# node多版本 - nvm - https://nvm.uihtm.com/doc/download-nvm.html
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.zshrc
# python多版本 - uv - https://uv.oaix.tech
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.zshrc
```

## Usage

```shell
# 在.env设置宿主机目录与容器工作目录
# 或指定启动(常用/推荐)
docker-compose up -d mysql84 nacos php-cli-82 rabbitmq redis nginx
# 启动某个项目(可配置到编辑器的运行命令中)
docker exec -it php-cli-82 /bin/bash -c 'cd 项目在容器中的绝对路径 && php bin/hyperf.php start'
# 执行项目命令
docker exec -it php-cli-82 /bin/bash -c 'cd 项目在容器中的绝对路径 && php bin/hyperf.php 1:1'
# 进入项目目录,并停留在容器中项目目录(可配置到编辑器的运行命令中)
docker exec -it php-cli-82 /bin/bash -c 'cd 项目在容器中的绝对路径 && exec /bin/bash'
# kill一个运行中hyperf项目
docker exec -it php-cli-82 /bin/bash -c "ps -ef | grep 'RescueBaseService.Master' | grep -v grep | awk '{print $1}' | xargs -r kill -9"
```

## Support

| 星级       | 说明           |
| ---------- | :------------- |
| 🌟🌟🌟🌟🌟 | 必要的本地安装 |
| 🌟🌟🌟🌟   | 推荐的本地安装 |
| 🌟🌟🌟     | 可自行打包替换 |
| 🌟🌟       | 开拓性质       |
| 🌟         | 暂时没用       |
| ☆          | 不用           |

| 镜像               | 原始版本                                  | 需要程度   | 说明                                                                                                              |
| ------------------ | :---------------------------------------- | :--------- | :---------------------------------------------------------------------------------------------------------------- |
|                    | mysql:8.4.13                              | 🌟🌟🌟🌟🌟 | 配置了sql_mode和时区: ./conf/mysql84/etc/my.cnf                                                                   |
|                    | nacos/nacos-server:v2.4.3-slim            | 🌟🌟🌟🌟🌟 | 依赖mysql                                                                                                         |
|                    | redis:8-alpine                            | 🌟🌟🌟🌟🌟 |                                                                                                                   |
|                    | arm64v8/rabbitmq:4-alpine                 | 🌟🌟🌟🌟🌟 | 已配置延迟队列插件: ./conf/rabbitmq/rabbitmq_delayed_message_exchange-4.0.2.ez                                    |
|                    | arm64v8/nginx:1.27-alpine-slim            | 🌟🌟🌟🌟   |                                                                                                                   |
|                    | mongodb/mongodb-community-server:8.0-ubi8 | 🌟🌟🌟🌟   |                                                                                                                   |
| lpblpb/php-cli:8.5 | arm64v8/alpine:3.24.2                     | ☆          | 包含扩展: swoole(v6.2.7)/xlswriter/oci8/grpc<br/>安装grpc消耗大部分的docker build时间<br/>                        |
| lpblpb/php-cli:8.4 | arm64v8/alpine:3.21                       | ☆          | 包含扩展: swoole(v6.0.1)/xlswriter/oci8/grpc<br/>安装grpc消耗大部分的docker build时间<br/>且image从247M膨胀到697M |
| lpblpb/php-cli:8.3 | arm64v8/alpine:3.21                       | ☆          | 包含扩展: swoole(v5.1.6)/xlswriter                                                                                |
| lpblpb/php-cli:8.2 | arm64v8/alpine:3.21                       | 🌟🌟🌟     | 包含扩展: swoole(v5.1.6)/xlswriter/oci8/grpc<br/>安装grpc消耗大部分的docker build时间<br/>且image从210M膨胀到688M |
| lpblpb/php-cli:8.1 | arm64v8/alpine:3.19                       | ☆          | 包含扩展: swoole(v5.1.6)/xlswriter                                                                                |
| lpblpb/php-cli:8.0 | arm64v8/alpine:3.16                       | ☆          | 包含扩展: swoole(v5.1.6)/xlswriter                                                                                |
| lpblpb/php-cli:7.4 | arm64v8/alpine:3.15                       | ☆          | 包含扩展: swoole(v4.5.11)/xlswriter                                                                               |
| lpblpb/php-cli:7.3 | arm64v8/alpine:3.11                       | ☆          | 包含扩展: swoole(v4.5.9)/xlswriter                                                                                |
| lpblpb/php-fpm:8.5 | arm64v8/php:8.5-fpm-alpine                | ☆          | 包含扩展: xlswriter/imagick/redis/rdkafka/amqp                                                                    |
| lpblpb/php-fpm:8.4 | arm64v8/php:8.4-fpm-alpine                | ☆          | 包含扩展: xlswriter/imagick/redis/rdkafka/amqp                                                                    |
| lpblpb/php-fpm:8.3 | arm64v8/php:8.3-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:8.2 | arm64v8/php:8.2-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:8.1 | arm64v8/php:8.1-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:8.0 | arm64v8/php:8.0-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:7.4 | arm64v8/php:7.4-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:7.3 | arm64v8/php:7.3-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:7.2 | arm64v8/php:7.2-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:7.1 | arm64v8/php:7.1-fpm-alpine                | ☆          | 包含扩展: xlswriter/mcrypt/imagick/redis/rdkafka/amqp                                                             |
| lpblpb/php-fpm:5.6 | arm64v8/php:5.6-fpm-alpine                | ☆          | 包含扩展: mcrypt/imagick/redis                                                                                    |
| lpblpb/php-fpm:5.5 | php:5.5-fpm-alpine                        | ☆          | 包含扩展: mcrypt/imagick/redis                                                                                    |
|                    | arm64v8/elasticsearch:8.16.2              | 🌟🌟🌟     | 默认账号密码: elastic:elastic                                                                                     |
|                    | arm64v8/logstash:8.16.2                   | 🌟🌟       | 已配置日志redis上报es: conf/logstash/pipeline/logstash.conf                                                       |
|                    | arm64v8/kibana:8.16.2                     | 🌟🌟       | 已配置ES: ./conf/kibana/kibana.yml                                                                                |
|                    | elastic/filebeat:8.16.2                   | 🌟🌟       |                                                                                                                   |
|                    | openzipkin/zipkin:3                       | 🌟         |                                                                                                                   |
|                    | jenkins/jenkins:alpine-jdk21              | 🌟         |                                                                                                                   |
| gitlab             | //todo                                    | 🌟         |                                                                                                                   |
|                    | sonarqube:lts-community                   | ☆          |                                                                                                                   |
|                    | postgres:18.7-alpine3.25                  | ☆          |                                                                                                                   |
|                    | clickhouse/clickhouse-server:26.9-distroless                | ☆          |                                                                                                                   |
