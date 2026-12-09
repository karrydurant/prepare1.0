# Redis

## Redis 基础

### Redis 为什么这么快

纯内存操作：这是最主要的原因。Redis 数据读写操作都发生在内存中，访问速度是纳秒级别，而传统数据库频繁读写磁盘的速度是毫秒级别。

高效的 IO 模型：Redis 使用单线程事件循环配合 IO 多路复用技术，让单个线程可以同时处理多个网络连接上的 IO 事件，避免了多线程模型中的上下文切换和锁竞争问题。虽然是单线程，但结合内存操作的高效性和 I/O 多路复用，使得 Redis 能轻松处理大量并发请求

优化的内部数据结构：Redis 提供多种数据类型，其内部实现采用高度优化的编码方式。Redis 会根据数据大小和类型动态选择最合适的内部编码，以在性能和空间效率之间取得最佳平衡

简洁高效的通信协议：Redis 使用的是自己设计的 RESP (REdis Serialization Protocol) 协议。这个协议实现简单、解析性能好，并且是二进制安全的。客户端和服务端之间通信的序列化/反序列化开销很小，有助于提升整体的交互速度。

为什么不直接用 Redis 当主数据库？

主要是因为内存成本太高，并且 Redis 提供的数据持久化仍然有数据丢失的风险

### 为什么要用 Redis

1.访问速度更快

传统数据库数据保存在磁盘，而 Redis 基于内存，内存的访问速度比磁盘快很多。引入 Redis 之后，我们可以把一些高频访问的数据放到 Redis 中，这样下次就可以直接从内存中读取，速度可以提升几十倍甚至上百倍。

2.高并发

由此可见，直接操作缓存能够承受的数据库请求数量是远远大于直接访问数据库的，所以我们可以考虑把数据库中的部分数据转移到缓存中去，这样用户的一部分请求会直接到缓存这里而不用经过数据库。进而，我们也就提高了系统整体的并发。

3.功能全面

Redis 除了可以用作缓存之外，还可以用于分布式锁、限流、消息队列、延时队列等场景，功能强大

### 为什么用 Redis 而不用本地缓存



## 基于 Redis 实现分布式锁

### ✔️基于 Redis 实现一个最简易的分布式锁

不论是本地锁还是分布式锁，核心都在于"互斥"。在 Redis 中，SETNX 命令可以帮助实现互斥。SETNX 即 SET if Not eXists，如果 key 不存在的话才会设置 key 的值。如果 key 已经存在，SETNX 什么也不做。

```bash
> SETNX lockKey uniqueValue
(integer) 1
> SETNX lockKey uniqueValue
(Integer) 0
```

释放锁的话，直接通过 DEL 命令删除对应的 key 即可

```bash
>DEL lockKey
(integer) 1
```

为防止误删到其他锁，这里建议使用 Lua 脚本先比对 key 对应的 value 是否为加锁时写入的唯一值，校验通过后再删除。

选用 Lua 脚本是为了保证解锁操作的原子性。因为 Redis 在执行 Lua 脚本时，可以以原子性的方式执行，从而保证了锁释放操作的原子性。

```lua
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

这是一种最简易的 Redis 分布式锁实现，实现方式比较简单，性能也很高效。不过，这种方式实现分布式锁存在一些问题，比如释放锁的逻辑突然挂掉，可能会导致锁无法被释放，进而造成共享资源无法再被其他线程/进程访问。

### ✔️给锁设置一个过期时间

为了避免锁无法被释放，我们可以想到的一个解决办法就是：给这个 key（也就是锁）设置一个过期时间。

```bash
127.0.0.1:6379> SET lockKey uniqueValue EX 3 NX
OK
```

lockKey：加锁的锁名

uniqueValue：能够唯一标识锁的随机字符串

NX：只有当 lockKey 对应的 key 值不存在的时候才能 SET 成功

EX：过期时间设置（秒为单位）。EX 3 表示这个锁有一个 3 秒的自动过期时间。与 EX 对应的是 PX（毫秒为单位），这两个都是过期时间设置。

一定要保证设置指定 key 的值和过期时间是一个原子操作。不然的话，依然可能会出现锁无法被释放的问题。

为什么要用 SET NX EX，而不是先 SETNX 再 EXPIRE 呢？早期常见的 SETNX 后再 EXPIRE 是两步操作，如果客户端在 SETNX 成功后、EXPIRE 前崩溃，会留下永久锁。

这种方式同样存在漏洞：如果操作共享资源的时间大于过期时间，就会出现锁提前过期，进而导致分布式锁直接失效。如果锁的超时时间设置过长，又会影响到性能。

### 如何实现可重入锁

可重入锁指的是在一个线程中可以多次获取同一把锁，比如一个线程在执行一个带锁的方法，该方法中又调用了另一个需要相同锁的方法，则该线程可以直接执行调用的方法即可重入，而无需重新获得锁。像 Java 中的 synchronized 和 ReentrantLock 都属于可重入锁。

### 如何实现锁的优雅续期

对于 Java ，已经有了现成的解决方案：Redisson

Redisson 是一个开源的 Java 语言 Redis 客户端，提供了很多开箱即用的功能，不仅仅包括多种分布式锁的实现。并且，Redisson 还支持 Redis 单机、Redis Sentinel、Redis Cluster 等多种部署架构。

Redisson 中的分布式锁自带自动续期机制，使用起来非常简单，原理也比较简单，其提供了一个专门用来监控和续期锁的 Watch Dog，如果操作共享资源的线程还未执行完的话，Watch Dog 会不断地延长锁的过期时间，进而保证锁不会因为超时而被释放。

默认情况下，每过 10 秒，看门狗就会执行续期操作，将锁的超时时间设置为 30 秒。看门狗续期前也会先判断是否需要执行续期操作，需要才会执行续期，否则取消续期操作。

## Redis 数据类型

### ✔️Redis 常用的数据类型有哪些

5 种基础数据类型：String（字符串）、List（列表）、Set（集合）、Hash（散列）、Zset（有序集合）

3 种特殊数据类型：HyperLogLog（基数统计）、Bitmap（位图）、Geospatial (地理位置)

除了上面提到的之外，还有一些其他的比如 Bloom filter（布隆过滤器）、Bitfield（位域）

### ✔️String

String 是一种二进制安全的数据类型，可以用来存储任何类型的数据比如字符串、整数、浮点数、图片（图片的 base64 编码或者解码或者图片的路径）、序列化后的对象。

常用命令：

SET key value：设置指定 key 的值

SETNX key value：只有在 key 不存在时设置 key 的值

GET key：获取指定 key 的值

MSET key1 value1 key2 value2 ......：设置一个或多个指定 key 的值

MGET key1 key2 ...：获取一个或多个指定 key 的值

STRLEN key：返回 key 所储存的字符串值的长度

INCR key：将 key 中储存的数字值增一

DECR key：将 key 中储存的数字值减一

EXISTS key：判断指定 key 是否存在

DEL key（通用）：删除指定的 key

EXPIRE key seconds（通用）：给指定 key 设置过期时间

应用场景：

需要存储常规数据：比如缓存 Session、Token、图片地址、序列化后的对象

需要计数的场景：用户单位时间的请求数（简单限流可以用到）、页面单位时间的访问数

分布式锁：利用 SETNX key value 命令可以实现一个最简易的分布式锁

### ✔️List

Redis 中的 List 其实就是链表数据结构的实现。Redis 的 List 的实现为一个双向链表，即可以支持反向查找和遍历，更方便操作，不过带来了部分额外的内存开销。

常用命令：

RPUSH key value1 value2 ...：在指定列表的尾部（右边）添加一个或多个元素

LPUSH key value1 value2 ...：在指定列表的头部（左边）添加一个或多个元素

LSET key index value：将指定列表索引 index 位置的值设置为 value

LPOP key：移除并获取指定列表的第一个元素(最左边)

RPOP key：移除并获取指定列表的最后一个元素(最右边)

LLEN key：获取列表元素数量

LRANGE key start end：获取列表 start 和 end 之间的元素([start, end])，通过这个命令，可以基于 List 实现分页查询，性能很高

应用场景：

信息流展示：比如最新文章、动态

消息队列：List 可以用来做消息队列，只是功能过于简单且存在很多缺陷

### ✔️Hash

Redis 中的 Hash 是一个 String 类型的 field-value（键值对）的映射表，特别适合用于存储对象，后续操作的时候，你可以直接修改这个对象中的某些字段的值。

常用命令：

HSET key field value：设置指定哈希表中指定字段的值

HSETNX key field value：只有指定字段不存在时设置指定字段的值

HMSET key field1 value1 field2 value2 ...：同时将一个或多个 field-value (域-值)对设置到指定哈希表中

HGET key field：获取指定哈希表中指定字段的值

HMGET key field1 field2 ...：获取指定哈希表中一个或者多个指定字段的值

HGETALL key：获取指定哈希表中所有的键值对

HEXISTS key field：查看指定哈希表中指定的字段是否存在

HDEL key field1 field2 ...：删除一个或多个哈希表字段

HLEN key：获取指定哈希表中字段的数量

HINCRBY key field increment：对指定哈希中的指定字段做运算操作（正数为加，负数为减）

应用场景：

对象数据存储：比如用户信息、商品信息、文章信息、购物车信息

模拟对象数据存储：

```bash
HMSET userInfoKey name "guide" description "dev" age 24
OK
HEXISTS userInfoKey name # 查看 key 对应的 value中指定的字段是否存在。
(integer) 1
HGET userInfoKey name # 获取存储在哈希表中指定字段的值。
"guide"
HGET userInfoKey age
"24"
HGETALL userInfoKey # 获取在哈希表中指定 key 的所有字段和值
1) "name"
2) "guide"
3) "description"
4) "dev"
5) "age"
6) "24"
HSET userInfoKey name "GuideGeGe"
HGET userInfoKey name
"GuideGeGe"
HINCRBY userInfoKey age 2
(integer) 26
```

### ✔️Set

Redis 中的 Set 类型是一种无序集合，集合中的元素没有先后顺序但都唯一，有点类似于 Java 中的 HashSet。当你需要存储一个列表数据，又不希望出现重复数据时，Set 是一个很好的选择，并且 Set 提供了判断某个元素是否在一个 Set 集合内的重要接口，这个也是 List 所不能提供的 

可以基于 Set 轻易实现交集、并集、差集的操作，比如可以将一个用户所有的关注者存在一个集合中，将其所有粉丝存在一个集合。这样的话，Set 可以非常方便的实现如共同关注、共同粉丝、共同喜好等功能。这个过程也就是求交集的过程。

常用命令：

SADD key member1 member2 ...：向指定集合添加一个或多个元素

SMEMBERS key：获取指定集合中的所有元素

SCARD key：获取指定集合的元素数量

SISMEMBER key member：判断指定元素是否在指定集合中

SINTER key1 key2 ...：获取给定所有集合的交集

SINTERSTORE destination key1 key2 ...：将给定所有集合的交集存储在 destination 中

SUNION key1 key2 ...：获取给定所有集合的并集

SUNIONSTORE destination key1 key2 ...：将给定所有集合的并集存储在 destination 中

SDIFF key1 key2 ...：获取给定所有集合的差集

SDIFFSTORE destination key1 key2 ...：将给定所有集合的差集存储在 destination 中

SPOP key count：随机移除并获取指定集合中一个或多个元素

SRANDMEMBER key count：随机获取指定集合中指定数量的元素

应用场景：

需要存放的数据不能重复：

网站 UV 统计（还是 HyperLogLog 更适合一点）、文章点赞、动态点赞

需要获取多个数据源交集、并集和差集：

共同好友(交集)、共同粉丝(交集)、共同关注(交集)、好友推荐（差集）、音乐推荐（差集）、订阅号推荐（差集+交集）

随机获取数据源中的元素：

抽奖系统、随机点名

### ✔️Sorted Set

Sorted Set 类似于 Set，但和 Set 比较，Sorted Set 增加了一个权重参数 score，使得集合中的元素能够按 score 进行有序排列，还可以通过 score 的范围来获取元素列表。有点像 Java 中 HashMap 和 TreeSet 的结合体

常用命令：

ZADD key score1 member1 score2 member2 ...：向指定有序集合添加一个或多个元素

ZCARD KEY：获取指定有序集合的元素数量

ZSCORE key member：获取指定有序集合中指定元素的 score 值

ZINTERSTORE destination numkeys key1 key2 ...：将给定所有有序集合的交集存储在 destination 中，对相同元素对应的 score 值进行 SUM 聚合操作，numkeys 为集合数量

ZUNIONSTORE destination numkeys key1 key2 ...：求并集，其它和 ZINTERSTORE 类似

ZDIFFSTORE destination numkeys key1 key2 ...：求差集，其它和 ZINTERSTORE 类似

ZRANGE key start end：获取指定有序集合 start 和 end 之间的元素（score 从低到高）

ZREVRANGE key start end：获取指定有序集合 start 和 end 之间的元素（score 从高到底）

ZREVRANK key member：获取指定有序集合中指定元素的排名(score 从大到小排序)

应用场景：

需要获取元素并按某个权重进行排序的场景，各种排行榜比如直播间送礼物的排行榜、朋友圈的微信步数排行榜、王者荣耀中的段位排行榜、话题热度排行榜等等

需要存储的数据有优先级或重要程度的场景，比如优先级队列

### ✔️如果想判断一个元素是否在海量元素

这是布隆过滤器的经典应用场景。布隆过滤器可以告诉你一个元素一定不存在或者可能存在，布隆过滤器说某个元素存在，小概率会误判。布隆过滤器说某个元素不在，那么这个元素一定不在。

## Redis 持久化机制

使用缓存的时候，经常要对内存中的数据进行持久化也就是将内存中的数据写入到硬盘中。大部分原因是为了之后重用数据（比如重启机器、机器故障之后恢复数据），或者是为了做数据同步（比如 Redis 集群的主从节点通过 RDB 文件同步数据）

Redis 不同于 Memcached 的很重要一点就是，Redis 支持持久化，而且支持 3 种持久化方式:

快照（RDB）、只追加文件（AOF）、RDB 和 AOF 的混合持久化（Redis 4.0 新增）

不同 Redis 版本的行为差异：

AOF rewrite 内存占用：Redis 7.0 之前重写期间增量数据要在内存中保留，7.0+ 使用 Multi-Part AOF 解决

混合持久化：Redis 4.0 默认关闭，需手动开启；Redis 5.0 起默认启用

### ✔️什么是 RDB 持久化

Redis 可以通过创建快照来获得存储在内存里的数据在某个时间节点上的副本。Redis 创建快照之后，可以对快照进行备份，可以将快照复制到其他服务器从而创建具有相同数据的服务器副本（Redis 主从结构，主要用来提高 Redis 性能），还可以将快照留在原地以便重启服务器的时候使用

快照持久化是 Redis 默认采用的持久化方式

### ✔️RDB 创建快照时会阻塞主线程吗

Redis 提供了两个命令来生成 RDB 快照文件：

save：同步保存操作，会阻塞 Redis 主线程

bgsave：fork 出一个子进程（注意不是主线程），子进程执行

##### fork 性能开销分析

虽然 bgsave 在子进程中执行，不会阻塞主线程处理命令请求，但 fork 操作本身是阻塞的，且会带来额外的内存开销

（这里以 bgsave 为例说明 fork 性能影响，但同样的机制也适用于 AOF 重写，AOF 重写同样需要 fork 子进程，同样面临 fork 延迟、COW 内存开销和 THP 风险。生产环境中，无论是 RDB 还是 AOF 重写，都需要关注 fork 相关的性能指标）

##### Copy-on-Write（COW）机制

fork 后，子进程共享父进程的内存页（标准页 4KB）

当父进程或子进程修改内存页时，内核复制该页（Copy-on-Write）

大数据集 + 高写负载时，会导致大量页面复制，影响性能

##### THP（透明大页）导致的内存雪崩问题

Linux 发行版默认开启 THP，大小为 2MB。THP 会增加大页被 COW 的概率，最坏情况下，如果内存被合并为 2MB 大页，即使客户端仅修改 10 字节的数据，内核也会复制完整的 2MB 内存页，导致 COW 的内存开销放大 512 倍

实际行为：内核不会强制所有内存都是用 2MB 大页，而是根据情况动态决定是否合并。只有在 THP 成功合并为大页后，修改才会触发 2MB 的 COW。但在高并发写入场景下，这仍会显著增加内存消耗，可能瞬间吸干宿主机内存，触发 OOM Killer 强杀 Redis 进程

解决方案：

在 Redis 启动脚本中添加 echo never > /sys/kernel/mm/transparent_hugepage/enabled 或使用 redis-server --disable-thp yes（Redis 6.0+ 支持）

Redis 检测到 THP 开启时会在启动日志中打印 WARNING you have Transparent Huge Pages (THP) support enabled in your kernel，必须立即处理

##### 生产环境建议

```bash
# 1. 监控 fork 风险指标
redis-cli INFO memory | grep -E "(used_memory|used_memory_rss)"
```

### ✔️什么是 AOF 持久化

与快照持久化相比，AOF 持久化的实时性更好。默认情况下 Redis 没有开启 AOF 方式的持久化，可以通过 appendonly 参数开启：

Redis 默认使用 RDB 持久化方式。若需使用 AOF，需要手动设置 appendonly yes。Redis 7.0 引入了 Multi-Part AOF 机制优化 AOF 性能，但并未改变默认持久化方式

开启 AOF 持久化后每执行一条会更改 Redis 中数据的命令，Redis 就会将命令写入到 AOF 缓冲区 server.aof_buf 中，然后再写入到 AOF 文件中（此时还在系统内核缓存区未同步到磁盘），最后再根据持久化方式（fsync 策略）的配置来决定何时将系统内核缓存区的数据同步到硬盘中

只有同步到磁盘中才算持久化保存了，否则依然存在数据丢失的风险，比如说：系统内核缓存区的数据还未同步，磁盘机器就宕机了，那这部分数据就算丢失了

AOF 文件的保存位置和 RDB 文件的位置相同，都是通过 dir 参数设置的，默认的文件名是 appendonly.aof

### AOF 工作基本流程是怎么样的

AOF 持久化功能的实现可以简单分为 5 步：

1.命令追加（append）：所有的写命令会追加到 AOF 缓冲区中

2.文件写入（write）：将 AOF 缓冲区的数据写入到 AOF 文件中，这一步要调用 write 函数（系统调用），write 将数据写入到了系统内核缓冲区之后直接返回了（延迟写）。此时还没有同步到磁盘

3.文件同步（fsync）：这一步是持久化的核心。根据 redis.conf 文件里 appendfsync 配置的策略，Redis 会在不同的时机，调用 fsync 函数（系统调用）。fsync 针对单个文件操作，对其进行强制硬盘同步（将文件在内核缓冲区里的数据写到硬盘），fsync 将阻塞直到写入磁盘完成后返回，保证了数据持久化

4.文件重写 rewrite：随着 AOF 文件越来越大，需要定期对 AOF 文件进行重写，达到压缩的目的

5.重启加载(load)：当 Redis 重启时，可以加载 AOF 文件进行数据恢复。

Linux 系统直接提供了一些函数用于对文件和设备进行访问和控制，这些函数被称为系统调用（syscall）

write 写入系统内核缓冲区之后直接返回（仅仅是写到缓冲区），不会立即同步到硬盘。虽然提高了效率，但也带来了数据丢失的风险。同步硬盘操作取决于 Linux 内核的脏页回写策略（Dirty Page Writeback），主要受这些参数影响：

/proc/sys/vm/dirty_expire_centisecs：脏页过期时间（默认 30 秒）

/proc/sys/vm/dirty_writeback_centisecs：内核回写线程的唤醒间隔（默认 5 秒）

系统内存压力：内存不足时会更积极触发同步

### ✔️AOF 持久化方式有哪些

在 Redis 的配置文件中存在三种不同的 AOF 持久化方式（fsync 策略），它们分别是：

##### appendfsync always

主线程调用 write 执行写操作后，会立即调用 fsync 函数同步 AOF 文件（刷盘），期间主线程阻塞，直到 fsync 将数据完全刷到磁盘后才会返回。always 策略由主线程直接执行 fsync，而非后台线程。这种方式数据最安全，理论上不会有任何数据丢失，但因为每个写操作都会同步阻塞主线程，所以性能极差

##### appendfsync everysec

主线程调用 write 执行写操作后立即返回，由后台线程（aof_fsync 线程）每秒调用 fsync 函数（系统调用）同步一次 AOF 文件，这种方式主线程的性能基本不受影响。在性能和数据安全之间做出了绝佳的平衡。不过，在 Redis 异常宕机时，通常可能丢失最近 1 s内的数据。

“最多丢失 1 s” 是理想情况。磁盘 IO 繁忙时，后台线程到时间发起 fsync，但这次 fsync 卡在磁盘 IO 上迟迟无法完成。主线程在写 AOF 前校验时间，如果当前距离上次成功 fsync 已经超过 2 s，并且存在这个后台已经发起却尚未完成的 fsync，主线程会阻塞等待它完成，防止脏页无限堆积。极端宕机时，最多可能丢失接近 2 秒的数据。

且磁盘抖动会直接导致 Redis P99 延迟（100 个请求里，最慢那 1 个的耗时）飙升（代表少量请求出现长时间阻塞）：

客户端侧个别请求超时、变慢；调用链雪崩风险，Redis 慢了，业务线程就卡在等待 Redis 返回；

必须监控指标：redis-cli INFO persistence | grep aof_delayed_fsync（记录主线程被 fsync 阻塞的累计次数，只有启用了 AOF 才有这个字段）

##### appendfsync no

主线程调用 write 执行写操作后立即返回，让操作系统决定何时进行同步，Linux 下一般为 30 秒一次（write但不fsync，fsync 的时机由操作系统决定）。 这种方式性能最好，因为避免了 fsync 的阻塞。但数据安全性最差，宕机时丢失的数据量不可控，取决于操作系统上一次同步的时间点

这三种持久化方式的主要区别在于 fsync 同步 AOF 文件的时机（刷盘）

为了兼顾数据和写入性能，可以考虑 appendfsync everysec 选项 ，让 Redis 每秒同步一次 AOF 文件，Redis 性能受到的影响较小。通常情况下，即使出现系统崩溃，用户最多只会丢失一秒之内产生的数据。当硬盘忙于执行写入操作的时候，Redis 还会优雅的放慢自己的速度以便适应硬盘的最大写入速度。

从 Redis 7.0.0 开始，Redis 使用了 Multi Part AOF 机制

## Redis 线程模型

对于读写命令来说，Redis 一直是单线程模型。不过在 Redis 4.0 版本之后引入了多线程来执行一些大键值对的异步删除操作，Redis 6.0 版本之后引入了多线程来处理网络请求（提高网络 IO 读写性能）

### Redis 单线程模型

## Redis 内存管理

### ✔️Redis 给缓存数据设置过期时间有什么用

内存是有限珍贵的，如果不对缓存数据设置过期时间，那内存占用就会一直增长，最终可能会导致 OOM 问题。通过合理设置过期时间，Redis 会自动删除暂时不需要的数据，为新缓存腾出空间

```bash
127.0.0.1:6379> expire key 60 # 数据在 60s 后过期
(integer) 1
127.0.0.1:6379> setex key 60 value # 数据在 60s 后过期 (setex:[set] + [ex]pire)
OK
127.0.0.1:6379> ttl key # 查看数据还有多久过期
(integer) 56
```

Redis 中除了字符串类型有自己独有设置过期时间的命令 setex 外，其他方法都要依靠 expire 命令来设置过期时间，另外，persist 命令可以移除一个键的过期时间

过期时间除了有助于缓解内存的消耗，还有什么其他用：

很多时候，我们的业务场景就是需要某个数据只在某一时间段内存在，比如我们的短信验证码可能只在 1 分钟内有效，用户登录的 Token 可能只在 1 天内有效

如果使用传统的数据库来处理的话，一般都是自己判断过期，这样更麻烦并且性能要差很多。

### Redis 过期 key 删除策略了解吗

如果假设你设置了一批 key 只能存活 1 分钟，那么 1 分钟后，Redis 是怎么对这批 key 进行删除的呢？

常用的过期数据的删除策略就下面这几种：

惰性删除：只会在取出/查询 key 的时候才对数据进行过期检查，这种方式对 CPU 最友好，但是可能会造成太多过期 key 没有被删除

定期删除：周期性地随机从设置了过期时间的 key 中抽查一批，然后逐个检查这些 key 是否过期，过期就删除 key。相比于惰性删除，对内存更友好，对 CPU 不太友好

延迟队列：把设置过期时间的 key 放到一个延迟队列里，到期之后就删除 key。这种方式可以保证每个过期 key 都能被删除，但维护延迟队列太麻烦，队列本身也要占用资源。

定时删除：每个设置了过期时间的 key 都会在设置的时间到达时立即被删除。这种方法可以确保内存中不会有过期的键，但是它对 CPU 的压力最大，因为它需要为每个键都设置一个定时器。

Redis 采用的是哪种删除策略：

定期删除 + 惰性删除结合，也是大部分缓存框架的选择。定期删除对内存更加友好，惰性删除对 CPU 更加友好

Redis 中的定期删除过程是随机的（周期性地随机从设置了过期时间的 key 中抽查一批），所以不保证所有过期键都立即被删，这也就解释了为什么有的 key 过期了，并没有被删除。并且 Redis 底层会通过限制删除操作执行的时长和频率来减少删除操作对 CPU 的影响

### 大量 key 集中过期怎么办



### ✔️Redis 内存淘汰策略了解吗

相关问题：MySQL 里有 2000w 数据，Redis 中只存 20w 的数据，如何保证 Redis 中的数据都是热点数据

Redis 的内存淘汰策略只有在运行内存达到了配置的最大内存阈值时才会触发，这个阈值是通过 redis.conf 的 maxmemory 参数来定义的。64 位操作系统下，maxmemory 默认为 0，表示不限制内存大小。32 位操作系统下，默认的最大内存值是 3GB。

可以使用命令 config get maxmemory 来查看 maxmemory 的值

```bash
config get maxmemory
maxmemory
0
```

Redis 提供了 6 种内存淘汰策略：

volatile-lru：挑选最近最少使用的数据淘汰

volatile-ttl：从已设置过期时间的数据集中挑选将要过期的数据淘汰

volatile-random：从已设置过期时间的数据集中任意选择数据淘汰

allkeys-lru：从数据集中移除最近最少使用的数据

no-eviction：禁止驱逐数据，当内存不足以容纳新写入数据时，新写入操作会报错

4.0 版本后增加以下两种：

volatile-lfu：从已设置过期时间的数据集中挑选最不经常使用的数据淘汰

allkeys-lfu：从数据集中移除最不经常使用的数据

可以使用 config get maxmemory-policy 命令来查看当前 Redis 的内存淘汰策略

```bash
config get maxmemory-policy
maxmemory-policy
noeviction
```

可以通过 config set maxmemory-policy 内存淘汰策略 命令修改内存淘汰策略，立即生效，但这种方式重启 Redis 之后就失效了。修改 redis.conf 中的 maxmemory-policy 参数不会因为重启而失效，不过，需要重启之后修改才能生效。

## Redis 生产问题

### 缓存穿透

##### 什么是缓存穿透

简单来说就是大量请求的 key 是不合理的，根本不存在于缓存中，也不存在于数据库中。这就导致这些请求直接到了数据库上，根本没有经过缓存这一层，对数据库造成了巨大的压力，可能直接就被这么多请求弄宕机了。

##### 有哪些解决办法

最基本的就是首先做好参数校验，一些不合法的参数请求直接抛出异常信息返回给客户端。比如查询的数据库 id 不能小于 0、传入的邮箱格式不对的时候直接返回错误消息给客户端等等。

1.缓存无效key

如果缓存和数据库都查不到某个 key 的数据，就写一个到 Redis 中去并设置过期时间，具体命令如 'SET key value EX 10086'。这种方式可以解决请求的 key 变化不频繁的情况，否则会导致 Redis 中缓存大量无效的 key，可以将 key 的存活时间设置得短一点

2.布隆过滤器



3.接口限流

根据用户或者 IP 对接口进行限流，对于异常频繁的访问行为，还可以采取黑名单机制，例如将异常 IP 列入黑名单。

## Redis 性能优化

### 使用批量操作减少网络传输

一个 Redis 命令的执行可以简化为以下 4 步：

1.发送命令

2.命令排队

3.命令执行

4.返回结果

第一步和第四步耗费时间之和称为 RTT，也就是数据在网络上传输的时间

使用批量操作可以减少网络传输次数，进而有效减小网络开销。

另外除了能减少 RTT 之外，发送一次命令的 socket I/O 成本也比较高（涉及上下文切换，存在 read() 和 write() 系统调用），批量操作还可以减少 socket I/O 成本

##### 原生批量操作

Redis 中有一些原生支持批量操作的命令，比如：

MGET（获取一个或多个指定 key 的值）、MSET（设置一个或多个指定 key 的值）、HMGET（获取指定哈希表中一个或者多个指定字段的值）、HMSET（同时将一个或多个 field-value 对设置到指定哈希表中）、SADD（向指定集合添加一个或多个元素）

不过，在 Redis 官方提供的分片集群解决方案 Redis Cluster 下，使用这些原生批量操作命令可能会存在一些问题。比如 MGET 无法保证所有的 key 都在同一个哈希槽上，MGET 可能还要多次网络传输，原子操作也无法保证了。不过相较于非批量操作，还是可以节省不少网络传输次数。

整个步骤的简化版如下：

1.找到 key 对应的所有 hash slot

2.分别向对应的 Redis 节点发起 MGET 请求获取数据

3.等待所有请求执行结束，重新组装结果数据，保持跟入参 key 的顺序一致，然后返回结果

##### pipeline

对于不支持批量操作的命令，我们可以利用 pipeline（流水线）将一批 Redis 命令封装为一组，这些 Redis 命令会被一次性提交到 Redis 服务器，只需要一次网络传输。不过要注意控制一次批量操作的元素个数，避免网络传输的数据量过大

与 MGET、MSET 等原生批量操作命令一样，pipeline 在 Redis Cluster 上同样会有问题。原因也类似，无法保证所有的 key 都在同一个哈希槽上。如果要使用的话，客户端要自己维护 key 与 slot 的关系

原生批量操作和 pipeline 是有区别的：

原生批量操作命令是原子操作，pipeline 是非原子操作

pipeline 可以打包不同的命令，原生批量操作命令不可以

原生批量操作命令是 Redis 服务端支持实现的，而 pipeline 需要服务端和客户端的共同实现

pipeline 和 Redis 事务的对比：

事务是原子操作（这个操作不会被其他操作打扰，但 Redis 不支持回滚操作），pipeline 是非原子操作。两个不同的事务不会同时运行，而 pipeline 可以同时以交错方式执行。

Redis 事务中每个命令都需要发送到服务端，而 Pipeline 只需要发送一次，请求次数更少。

pipeline 不适用于执行顺序有依赖关系的一批命令，比如说，你需要将前一个命令的结果给后续的命令使用，pipeline 就没办法满足你的需求了，对于这种需求，可以使用 Lua 脚本

##### Lua 脚本

Lua 脚本同样支持批量操作多条命令。一段 Lua 脚本可以视作一条命令执行，可以看作是原子操作。一段 Lua 脚本执行过程中不会有其它脚本或 Redis 命令同时执行，保证了操作不会被其他指令插入或打扰，这是 pipeline 所不具备的

并且 Lua 脚本中支持一些简单的逻辑处理比如使用命令读取值并在 Lua 脚本中进行处理，这同样是 pipeline 所不具备的

Lua 脚本依然存在下面这些缺陷：

如果 Lua 脚本运行时出错并中途退出，之后的操作不会进行，但是之前已经发生的写操作不会撤销，所以即使使用了 Lua 脚本，也不能实现类似数据库回滚的原子性

Redis Cluster 下 Lua 脚本的原子操作也无法保证了，原因同样是无法保证所有的 key 都在同一个哈希槽上。

### 大量 key 直接过期问题

对于过期 key，Redis 采用的是 定期删除 + 惰性/懒汉式删除 策略

定期删除执行过程中，如果突然遇到大量过期 key 的话，客户端请求必须等待定期清理过期 key 任务线程执行完成，因为这个定期任务线程是在 Redis 主线程中执行的。这就导致客户端请求没办法被及时处理，响应速度会比较慢

如何解决，下面是两种常见的方法：

1.给 key 设置随机过期时间

2.开启 lazy-free。lazy-free 特性是 Redis 4.0 开始引入的，指的是让 Redis 采用异步方式延迟释放 key 使用的内存，将该操作交给单独的子线程处理，避免阻塞主线程。

### Redis bigkey

##### 什么是 bigkey

如果一个 key 对应的 value 所占用的内存比较大，那这个 key 就可以看作是 bigkey：

比如 String 类型的 value 超过 1MB

复合类型（List、Hash、Set、Sorted Set 等）的 value 包含的元素超过 5000 个

##### bigkey 是怎么产生的

bigkey 通常是由于下面这些原因产生的：

程序设计不当，比如直接使用 String 类型存储较大的文件对应的二进制数据

对于业务的数据规模考虑不周，比如使用集合类型的时候没有考虑到数据量的快速增长。

未及时清理垃圾数据，比如哈希中冗余了大量的无用键值对

bigkey 除了会消耗更多的内存空间和带宽，还会对性能造成比较大的影响

大 key 还会造成阻塞问题，主要体现在：

1.客户端超时阻塞：由于 Redis 执行命令是单线程处理，在操作大 key 时会比较耗时，那么就会阻塞 Redis，从客户端视角看就是很久很久没有响应。

2.网络阻塞：每次获取大 key 产生的网络流量较大，如果一个 key 的大小是 1MB ，每秒访问量为 1000，那么每秒会产生 1000 MB 的阻塞，这对于普通千兆网卡的服务器来说是灾难性的。

3.工作线程阻塞：使用 del 删除大 key 时会阻塞工作线程，这样就无法处理后续命令

大 key 造成的阻塞问题还会进一步影响到主从同步和集群扩容

##### 如何发现 bigkey

使用 Redis 自带的 --bigkeys 参数来查找

### Redis hotkey

##### 什么是 hotkey

如果一个 key 的访问次数比较多且明显多于其他 key 的话，那这个 key 就可以看作是 hotkey。

hotkey 出现的原因主要是某个热点数据访问量暴增

##### hotkey 有什么危害

处理 hotkey 会占用大量的 CPU 和带宽，影响同一实例上其他请求的延迟。超过处理能力时，通常先表现为请求排队、超时和吞吐下降，并不

### 慢查询命令

##### 为什么会有慢查询命令

一个 Redis 命令的执行可以简化为以下 4 步：

1.发送命令

2.命令排队

3.命令执行

4.返回结果

Redis 慢查询统计的是命令执行这一步骤的耗时，慢查询命令也就是那些命令执行时间较长的命令

Redis 中的大部分命令都是 O(1) 时间复杂度，但也有少部分 O(n) 时间复杂度的命令，例如：

KEYS *：会返回所有符合规则的 key

HGETALL：会返回一个 Hash 中所有的键值对

LRANGE：会返回 List 中指定范围内的元素

SMEMBERS：返回 Set 中的所有元素

SINTER/SUNION/SDIFF：计算多个 Set 的交集/并集/差集

由于这些命令时间复杂度是 O(n)，有时候也会全表扫描，随着 n 的增大，执行耗时也会越长。不过， 这些命令并不是一定不能使用，但是需要明确 N 的值。另外，有遍历的需求可以使用 HSCAN、SSCAN、ZSCAN 代替

除了这些 O(n) 时间复杂度的命令可能会导致慢查询之外，还有一些时间复杂度可能在 O(N) 以上的命令，例如：

ZRANGE/ZREVRANGE：返回指定 Sorted Set 中指定排名范围内的所有元素。时间复杂度为 O(log(n)+m)，n 为所有元素的数量，m 为返回的元素数量，当 m 和 n 相当大时，O(n) 的时间复杂度更小

ZREMRANGEBYRANK/ZREMRANGEBYSCORE：移除 Sorted Set 中指定排名范围/指定 score 范围内的所有元素。时间复杂度为 O(log(n)+m)，n 为所有元素的数量，m 被删除元素的数量，当 m 和 n 相当大时，O(n) 的时间复杂度更小

##### 如何找到慢查询命令

Redis 提供了一个内置的慢查询日志（Slow Log）功能，专门用来记录执行时间超过指定阈值的命令。这对于排查性能瓶颈、找出导致 Redis 阻塞的 "慢" 操作很有帮助，原理和 MySQL 的慢查询日志类似

在 redis.conf 文件中，我们可以使用 slowlog-log-slower-than 参数设置耗时命令的阈值，并使用 slowlog-max-len 参数设置耗时命令的最大记录条数

当 Redis 服务器检测到执行时间超过 slowlog-log-slower-than 阈值的命令时，就会将该命令记录在慢查询日志（slow log）中，这点和 MySQL 记录慢查询语句类似。当慢查询日志超过设定的最大记录条数之后，Redis 会把最早的执行命令依次舍弃。

由于慢查询日志会占用一定内存空间，如果设置最大记录条数过大，可能会导致内存占用过高的问题。

除了修改配置文件之外，你也可以直接通过 CONFIG 命令直接设置

```bash
CONFIG SET slowlog-log-slower-than 10000
CONFIG SET slowlog-max-len 128
```

获取慢查询日志的内容很简单，直接使用 SLOWLOG GET 命令即可

```bash
127.0.0.1:6379> SLOWLOG GET #慢日志查询
 1) 1) (integer) 5
   2) (integer) 1684326682
   3) (integer) 12000
   4) 1) "KEYS"
      2) "*"
   5) "172.17.0.1:61152"
   6) ""
  // ...
```

慢查询日志中的每个条目都由以下 6 个值组成：

唯一 ID：日志条目的唯一标识符

时间戳 (Timestamp): 命令执行完成时的 Unix 时间戳

耗时 (Duration): 命令执行所花费的时间，单位是微秒

命令及参数 (Command): 执行的具体命令及其参数数组

客户端信息 (Client IP:Port): 执行命令的客户端地址和端口。

客户端名称 (Client Name): 如果客户端设置了名称 (CLIENT SETNAME)

SLOWLOG GET 命令默认返回最近 10 条的慢查询命令，你也自己可以指定返回的慢查询命令的数量 SLOWLOG GET N
