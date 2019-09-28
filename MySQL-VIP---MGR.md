**MGR：** 即 MySQL Group Replication ，组复制。是官方在 5.7.17 版本 开始支持的一种新的复制方式。我称它为第四代复制。  

就直接提出最核心的问题吧，给我一个用 mgr 的理由，我为啥要用？
##### 先对比一下之前的几种复制方法：
1. 第一代复制 (现在叫传统复制) 

传统复制存在了很长一段时间，由于历史原因，截止到目前，传统复制依然是使用最多的复制方案。  

传统复制基于 master_log_file 和 master_log_pos，即 salver 重放 master 的 binlog 时，要先确定从哪个二进制文件，文件的哪个位置开始，进行后面的 binlog 解析。  

对于 一主多从的 DB 架构，当 master crash 时，为保证业务数据可靠，要把 slave-1 提升为 master, 而其他 slave 改为从 slave1 新的 master 复制数据。这会有一个问题， slave-N 并不确定要从新的 master 哪个 log_file,log_pos 开始进行binlog日志解析, 才正好是上次解析终止时的位置，很容易导致主备数据不一致。

传统复制进行 faliover 存在缺陷，于是 MHA,MMM 等第三方 MySQL HA 方案得到了认可。
#
2. 第二代复制 (半同步复制)

半同步复制是 5.5 版本开始支持的，目的是提高数据的可靠性。传统复是异步复制类型，master 发送 binlog 后，并不确认 slave 是否接收成功，如果 slave 没有接收成功，master 进行 事务 commit 操作，会导致主备数据不一致。  

本同步复制介于同步和异步复制之间，master 发送 binlog 后，要等待 slave 响应接收成功的数据包，才会进行 commit 动作。

半同步复制适用的场景是对数据安全性要求特别高的金融系统，或者是跨机房数据复制。
#
3. 第三代复制 （gtid 复制） 

gtid : 即 global transaction identifiers, 全局事务唯一标识。5.6 版本开始支持，5.7 进行重要bug修复。gtid 复制不是基于 log_file,log_postion 进行复制，而是通过 事务的唯一标识。在一组复制架构中，事务标识是全局唯一的，相比传统复制的 binlog 格式,gtid 复制会在 binlog 文件中自动为每一个事务添加 gtid 标识。salve 重放日志时，会对比哪些 GTID 是自己执行过的，哪些是未执行过的，而不用更关心日志位点。  

一主多从架构中，master 进行 failover 时，因为 gtid 不要关心 log_file,log_postion, 所以其他 slave 可以无损的切换到 新的 master 进行数据复制。
开启 gtid 复制，基本主备数据不一致的情况很难在发生了。

另外 5.7 版本开始支持真正意义上的 并行复制，和无损半同步复制。5.6 之前的复制都是 单线程复制，即 sql_thread 是单线程，主库大量更新数据，或者存在较大的事务提交时，sql_thread 的单线程 重放binlog 的能力可能会过载，容易导致主备复制延迟。5.7 版本引入了 slave-parallel-workers 这个参数，调整 sql_thread 的线程数，很大程度提高了备库复制的效率。

可以发现 mysql 5.7 版本 开启 gtid + 并行复制，有效的解决了 主备数据不一致、主备复制延迟、master faliover 丢数据的问题。
感觉 从 5.7 版本开始，mysql 才真正是开始变得成熟的 sql 数据库。
#
4. 第四代复制 (mgr 复制)

mgr: mysql group replication, 即组复制，5.7 版本开始支持（还是 5.7 版本，可见5.7 是一个重大更新版本），8.0 版本进行了优化。 组复制主要是解决 db failover 和 db 搞扩展的问题，，支持单主和多主模式，组复制结构至少需要三个 db 节点。 

在之前版本中，master faliover 都是借助 第三方工具实现的，官方并没有这样组件支持。mgr 组复制，是官方开始支持的 master 自动 failover 的功能，通过安装插件的形式实现。组复制最多支持 9个节点，新节点的加入会自动从其他节点同步数据， ，并且支持多节点写数据（历史性更新）。多点写数据存在的难点是如何保证数据的最终一致性，mgr 引入了 paxos 一致性协议，最大程度的保证数据最终一致，虽然目前 mgr 多写还不适合在生产环境使用。

mgr 组复制实际上也是 binlog 重放，支持 gtid  并行复制，引入 paxos 协议增强了数据的最终一致性。
```
总结：
1. 传统复制和 gtid 复制都是属于异步复制，异步复制技术足够成熟，并发性支持的最好。
2. 半同步和 5.7 增强半同步复制，牺牲了一些对并发的性能支持来保证数据的安全性，一致性。
3. mgr 事务的提交通过组内大多数节点协商通过（paxos 协议）保证数据一致性，和 db 自动 faliover 保证数据库的高可用，是一个里程碑式的更新，
也可能是官方未来最想推广和支持的复制方案。

# mgr 这种官方支持的，db 高可用，高扩展，高可靠性的解决方案，是时候在生产中尝试了。
（mgr 目前从业务层 failover 支持的还不够好，需要一些额外的操作，所以文章标题是 vip + mgr）
```
#
##### vip + mgr 的实现 （以下为单主模式）
mgr 只是 数据库层面的 failover，集群中 master 发生切换时，业务层并不清楚是哪个节点是主节点，不能在业务层进行 failover。需要进行额外的操作判断 mgr 发生主节点切换时，master 飘到了那个节点上，然后控制 vip 也飘到该设备，业务层始终连接 vip ,实现 mgr 在业务层的自动 failover。
```
#
mysql 官方的 router 中间件 支持 读写负载均衡，读写分离，检测db状态自动 failover，看似能很完美的进行业务层的 failover，
经过测试，在 mgr 单主模式下，router 中间件并不判断 mgr 集群中谁是 主节点，这很容易导致业务层不可写数据的问题。
#
即使最新版本的 route 8.0 也不支持判断主节点，不知道一些大牛的分享称可以用 router 来实现控制 mgr vip 的漂移，是如何得出这一结论的，怀疑其是否真正的测试过。
在群里问 router+mgr 的方案时，竟然还有很多人在用，这是埋雷呀。

```

管理 mgr vip ，可以用 corosync + pacemaker，或者是 keepalived 等第三方组件。我是用 keepalived 进行控制的。  

mgr 单主集群 和 keepalived 服务的创建没啥说的，过程省略。
```
mgr 三节点：  MySQL 5.7.20  
10.10.3.54  primary  
10.10.3.55  secondary  
10.10.3.56  secondary

10.10.3.99  keepalived vip
每个 db 节点上 部署 keepalived 实例
```

keepalived 依据 priority 值，在多个keepalive 实例之间进行选举，priority 高的， vip 会漂移到该节点。priority 值可以根据 vrrp_script 的权重配置，来动态的调整，所以 vrrp_script 的权重规划很逻辑很关键。  

keepalived 配置文件如下：
```
! Configuration File for keepalived

global_defs {
    notification_email {
         ansible@example.com
    }
    notification_email_from billie@gmail.com
    smtp_server 127.0.0.1
    smtp_connect_timeout 30
    router_id 55001  # 三个keepalived节点 该值配置唯一
}

# 检测 db 节点是否存活，mgr 节点状态是否是 online
vrrp_script chk_db_status {
    script "/usr/local/keepalived/chk_db_status.sh"
    interval 2
    fall 2
    rise 1
    weight -5  # 如果db 挂掉或者 mgr 状态不是 online ,priority 值 -5
}
# 判断 mgr 集群中的主节点
vrrp_script chk_mgr_master {
    script "/usr/local/keepalived/chk_mgr_master.sh"
    interval 2
    rise 1
    weight 10   # 如果该节点是主节点，priority 值 +10
}

vrrp_instance MySQL_MGR_HA {
    state BACKUP  # 三个节点都要设置成 backup
    interface eth0
    virtual_router_id 10
    garp_master_delay 5 
    priority 120  # 其他节点依次 是 118 ，116
    #nopreempt  # 一定不要设置成非抢占模式，否则会vip 漂移失败
    advert_int 1

    authentication {
        auth_type PASS
        auth_pass 123456
    }

    track_script {
        chk_db_status
        chk_mgr_master
    }

    virtual_ipaddress {
        10.10.3.99
    }

    notify_master "/usr/local/keepalived/mailnotify.sh "Become master"
    notify_backup "/usr/local/keepalived/mailnotify.sh "Become backup"
    notify_fault "/usr/local/keepalived/mailnotify.sh "Become fault"
}
```

判断 mgr 节点状态是否健康的脚本：
```
[root@huiyoujia keepalived]# cat chk_db_status.sh 
#!/bin/bash
date=$(date "+%F_%T")
hostname=$(hostname)
myport="3307"
mytool="/usr/local/mysql/bin/mysql -S /data/mysql/mysql${myport}/var/mysql.sock"
member_state=`$mytool -Ne "select member_state from performance_schema.replication_group_members where MEMBER_HOST='$hostname';"`

# mysql status
if [ $(ps -C mysqld --no-header|wc -l) -eq 0 ];then
  systemctl stop keepalived
  exit 1
else # mgr status
  if [ "$member_state" != "ONLINE" ];then
    systemctl stop keepalived
    exit 1
  fi
fi

mgr 节点 crash 和 节点 状态不在线时，一定要 systemctl stop keepalived 关掉 keepalived 服务，重置 keepalived 的 priority 值，
防止节点再次恢复时，抢占 vip，造成 vip 和 mgr master 没有绑定到一起。
```
判断 mgr 主节点的脚本：
```
[root@huiyoujia keepalived]# more chk_mgr_master.sh 
#!/bin/bash
date=$(date "+%F_%T")
hostname=$(hostname)
myport="3307"
mytool="/usr/local/mysql/bin/mysql -S /data/mysql/mysql${myport}/var/mysql.sock"
member_state=`$mytool -Ne "select member_state from performance_schema.replication_group_members where MEMBER_HOST='$hostname';"`
chk_master_log=chk_master.log

chk_mgr_master () {
  cd /usr/local/keepalived
  echo "select * from performance_schema.global_variables where variable_name in ('read_only', 'super_read_only');"|$mytool >${chk_master_log}
  read_only=$(cat ${chk_master_log} |grep ^"read_only"|awk '{print $2}')
  super_read_only=$(cat ${chk_master_log} |grep "super_read_only"|awk '{print $2}')
  
  if [ "$read_only" == "OFF" ] && [ "$super_read_only" == "OFF" ] && [ "$member_state" == "ONLINE" ];then
    # mysql master ,change keepalived weight
    echo $date $read_only $super_read_only $member_state >mgr.log
    exit 0
  else
    rm -f mgr.log
    exit 1
  fi
}

chk_mgr_master

不能只判断两个 read_only 为 OFF 就认为该节点是主节点，因为节点掉线时该值也可能是 OFF。
```
总结：
1. keepalived 的 priority 值 和 weight 增减要提前计算好，否则可能 vip 漂移的不是 master 节点，业务层 faliover 失败。
2. keepalived 方式控制 vip 漂移不适合大 规模 db 集群环境，因为virtual_router_id 取值范围是 0-254，也就是同一局域网只能部署 254 个 kp 实例。db 实例较多的环境 建议使用 corosync + pacemaker 或者自己写程序控制 vip。
3. mgr 单主复制目前已具备生产环境使用的标准。完全可以替代 MHA 架构。
4. 期待 官方 mysql router 中间件支持 mgr 在业务层的HA。期待，innodb cluster，真正实现 sql 数据库的分布式多点读写。     