#docker或humpback安装方式
> docker humpback 安装需要按照固定的格式生成 image，然后推送到公司的 image 服务器上，具体步骤如下：

## 1 build image
参考 redis-manager/docs/redis-4.0.8-docker.tar 格式，注意启动命令要用 ip port的格式启动

## 2 配置 image 镜像支持
修改 redis-manager/src/main/resources/application.yml
cache.humpback.image  或 cache.docker.image列表
