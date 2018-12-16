## build redis machine 安装包

> 项目 `redis-manager/conf/public/package/` 目录下默认提供 redis3.0.6.tar 和 redis-4.0.10.tar 两个 redis tar 包，如果你想选择其他版本，请参考本文档。

以 redis-4.0.10.tar 为例，目录结构如下：

```
├── xxx/redis-4.0.10/  redis docker 目录
      └── Dockerfile    # Dockerfile
      └── redis-4.0.10/ # redis 相关目录
            └── redis.conf  # redis 配置文件
            └── src/        # redis 执行脚本目录
            └── start.sh    # redis 启动脚本
      └── redis-4.0.10.tar  # 将 redis 相关目录
```

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5c8199815412?w=453&h=126&f=png&s=6858)

**自定义 tar 包**
1. 根据你所要下载的 redis 版本来新建文件夹，将相关文件夹全部建好
2. 网上下载你所需要的 redis 版本，进行编译
2. 拷贝执行脚本：将编译后的 redis 中的脚本拷贝到 `redis-5.0.2/redis/src/` 目录下

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5d119acc8e30?w=552&h=245&f=png&s=13674)
 
3. 拷贝 redis.conf：你可以将默认提供的 tar 中的 redis.conf 拷贝到 `redis-5.0.2/conf/` 目录下。当然你也可以从你自己编译的 redis 中拷贝过来，但是你需要修改一下其中几项配置，`vim redis.conf dir` | `{dir}` | `port {port}`，这两个参数由外部传入。此外，由于是 machine 启动，redis 需要后台启动，请修改配置 `daemonize yes`

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5dd647f6599a?w=195&h=82&f=png&s=1910)

4. start.sh & stop.sh：从默认 tar 包中拷贝到 `redis-5.0.2/` 目录下。
5. 执行  `tar -cvf redis-5.0.2.tar redis-5.0.2/`，然后将 tar 包移动到 `redis-manager/conf/public/package/` 目录下，在 application.yml 文件中添加此 tar 包的名字。

## build redis docker 镜像
> 项目 `redis-manager/conf/public/package/docker/` 目录下有 Docker redis 样例，目录结构如下

```
├── xxx/redis-4.0.10/  redis docker 目录
      └── Dockerfile    # Dockerfile
      └── redis-4.0.10/ # redis 相关目录
            └── redis.conf  # redis 配置文件
            └── src/        # redis 执行脚本目录
            └── start.sh    # redis 启动脚本
      └── redis-4.0.10.tar  # 将 redis 相关目录
```

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5edb94e05eba?w=502&h=96&f=png&s=7009)

**自定义 docker 镜像**

1. 在有docker环境的 linux 机器上，切换用户为 **root** ，根据你所要下载的 redis 版本来新建文件夹, 将相关文件夹全部建好
2. 网上下载你所需要的 redis 版本，进行编译
3. 拷贝执行脚本：将编译后的 redis 中的脚本拷贝到 `redis-5.0.2/redis-5.0.2/src/` 目录下
4. 拷贝 redis.conf：你可以将样例中的 redis.conf 拷贝到 `redis-5.0.2/redis-5.0.2/` 目录下。你也可以从自己编译的 redis 中拷贝过来，请按照下图将 redis.conf 中的 port、bind、dir 配置修改如图中格式。此外，由于是 docker 启动，所以不设置 redis 后台启动，请修改配置 `daemonize no`  

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5f82d24437b5?w=223&h=84&f=png&s=1742)

5. 拷贝 start.sh 启动脚本：从样例中拷贝到 `redis-5.0.2/redis-5.0.2/` 目录下，然后修改 start.sh，`vim start.sh` 修改 `redis_path=/redis/redis-5.0.2/`

![](https://user-gold-cdn.xitu.io/2018/12/16/167b5fbda45db480?w=418&h=303&f=png&s=14147)

6. 拷贝 Dockerfile：从样例中拷贝到 `redis-5.0.2/` 目录下，然后修改 Dockerfile，`vim Dockerfile` 修改 `ADD redis-5.0.2.tar /redis/` `WORKDIR /redis/redis-5.0.2/`

![](https://user-gold-cdn.xitu.io/2018/12/16/167b6068656a49e7?w=403&h=134&f=png&s=6167)

7. 进入 `redis-5.0.2/` 目录，执行 `tar -cvf redis-5.0.2.tar redis-5.0.2/`，注意：不要与父级目录搞混淆
8. 此时，目录结构如下：

![](https://user-gold-cdn.xitu.io/2018/12/16/167b60e4c638f912?w=498&h=99&f=png&s=6371)

9. build docker 镜像：执行 `docker build -t redis-5.0.2:v1 ./`