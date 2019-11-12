> 集群管理支持节点扩容、缩容、Slots 迁移、BeMaster、BeSlave、Memory Purge、配置修改、导入新节点等功能。

点击 Manage 按钮，进入管理页面。集群管理分为 Cluster Manage 和 Node Manage

![](https://user-gold-cdn.xitu.io/2018/12/15/167b11b2e5479a19?w=1920&h=938&f=png&s=65134)

## Cluster Manage
页面功能介绍：  
* Info：查看当前节点的 info
* Config：查看当前节点的 config
* Move Slot：slot 迁移
* Batch Config：批量修改配置文件（会重写 redis.conf）
* Memory Purge：手动内存碎片整理（仅支持 redis4+）
* Forget Node：将当前节点移除集群
* Be Master：手动故障转移，相当于执行 `CLUSTER FAILOVER FORCE`
* Be Slave：将当前 slave 节点转移到其他 master 下
* Import Node：导入节点


![](https://user-gold-cdn.xitu.io/2018/12/15/167b125ad27df278?w=1920&h=938&f=png&s=46013)

### 1. Info 查看 redis info 

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1be8001df838?w=1920&h=938&f=png&s=108414)

### 2. Config 查看 redis config

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1bec3078f348?w=1920&h=938&f=png&s=107956)

### 3. Move Slot 手动分配 slot

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1bfad57784b0?w=1920&h=938&f=png&s=56688)

### 4. 更新配置文件

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1c25a45c3f1b?w=1920&h=938&f=png&s=59255)

### 5. Be Slave

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1c3941e7a4ee?w=1920&h=938&f=png&s=58294)

### 6. Import Node

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1c48a2f78409?w=1920&h=938&f=png&s=56859)

## Node Manage
> 注意：仅通过 Redis Manager 平台创建的集群才能使用 Node Manage 功能  

**Node List**
* Stop：停掉当前节点
* Start：启动当前节点
* Delete：删掉当前节点（物理删除）
* ReStart：重启当前结点

![](https://user-gold-cdn.xitu.io/2018/12/15/167b1493e143e257?w=1920&h=938&f=png&s=50181)

**Add Node**
> 填写信息同创建集群时相同

![](https://user-gold-cdn.xitu.io/2018/12/15/167b16e758e66d89?w=1920&h=938&f=png&s=64167)