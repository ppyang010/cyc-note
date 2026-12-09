[(99+ 封私信 / 82 条消息) HikariPool 报 Connection is not available，连接池调到 30 后反而卡了 52 秒 - 知乎](https://zhuanlan.zhihu.com/p/2110668427270607017) 

 > Spring Boot 4.2.0 + HikariCP 7.1.0 + MySQL 8.2 实测：事务里夹一次 2 秒的远程调用，30 并发、连接池 10 时 10 个请求拿不到连接；连接池调到 30、30 个请求改同一行时，变成 52.2 秒、4 个锁等待超时；把远程调用移出事务，连接池保持 10，30 个请求 2.0 秒全部成功。区分成因只要看两处：报错括号里的 total/active，和 MySQL processlist 里应用连接的 command 列（Query 是慢 SQL，Sleep 加未提交事务是应用拿着连接干别的）。  
> 这个报错网上最常见的答案是”把 maximum-pool-size 调大”。我在 Spring Boot 4.2.0 + HikariCP 7.1.0 + MySQL 8.2 上把 4 种成因各复现了一遍：其中一种调大连接池确实有用，一种调大后从”拿不到连接”变成了”等行锁 50 秒”。下面按”看报错括号里的数字 → 看 MySQL 那边连接在干什么 → 对症处理”的顺序讲。

* * *

### 一、这个报错是什么意思

应用和数据库之间不是每次查询都新建连接，而是由连接池（Spring Boot 默认是 HikariCP）预先建好一批连接，谁要用就借一个，用完还回去。HikariCP 7.1.0 默认最多 10 个连接，借不到时最多等 30 秒（`connectionTimeout=30000`）。30 秒内一直没人还，就抛出：

```text
java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms (total=10, active=10, idle=0, waiting=0)
```

不处理的后果很直接：接口先卡 30 秒再报 500，[线程池](https://zhida.zhihu.com/search?content_id=288522094&content_type=Article&match_order=1&q=%E7%BA%BF%E7%A8%8B%E6%B1%A0&zhida_source=entity)里的线程全卡在等连接上，整个服务看起来像”挂了”，可数据库 CPU 可能很闲。

什么时候该查：日志里出现这一行，或者接口偶发 30 秒超时、超时时间正好等于 `connection-timeout` 的配置值，就是它。

> ⚠️ 括号里的 `total/active/idle/waiting` 是排查的第一手线索，贴报错时别只贴前半句。

* * *

### 二、实测环境和复现方法

| 项 | 版本 / 值 |
| --- | --- |
| Spring Boot | 4.2.0（spring-boot-starter-jdbc） |
| HikariCP | 7.1.0（Boot 4.2.0 默认带的版本，从打包后的 jar 里确认） |
| MySQL 驱动 | mysql-connector-j 26.10.0（Boot 4.2.0 默认） |
| MySQL | 8.2.0，本机临时实例，max\_connections=151 |
| JDK | 17.0.12，macOS arm64 |

为了不每次等 30 秒，测试时把超时改成 3 秒，其余参数保持默认：

```properties
# application.properties：只改超时，方便复现
spring.datasource.url=jdbc:mysql://127.0.0.1:33090/t
spring.datasource.username=root
spring.datasource.hikari.connection-timeout=3000
```

HikariCP 7.1.0 的默认值，直接 `new HikariConfig()` 读出来的：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| maximumPoolSize | 10 | 最多 10 个连接 |
| connectionTimeout | 30000 ms | 借连接最多等 30 秒 |
| idleTimeout | 600000 ms | 空闲 10 分钟回收 |
| maxLifetime | 1800000 ms | 连接最长活 30 分钟 |
| leakDetectionThreshold | 0 | 泄漏检测默认关闭 |

每个场景用固定大小的线程池并发跑同一个任务，另开一个定时线程每秒打印一次连接池状态。打印状态用的是 HikariCP 自带的 MXBean，生产代码里也能这么取：

```java
// 每秒打印一次连接池状态，HikariDataSource 由 Spring Boot 自动注入
HikariPoolMXBean mx = hikariDataSource.getHikariPoolMXBean();
System.out.printf("total=%d active=%d idle=%d waiting=%d%n",
        mx.getTotalConnections(), mx.getActiveConnections(),
        mx.getIdleConnections(), mx.getThreadsAwaitingConnection());
```

四个数字的含义：`total` 池里现有连接数，`active` 被借走的，`idle` 空闲的，`waiting` 正在排队等连接的线程数。

* * *

### 三、原因一：慢 SQL 把 10 个连接全占住

最好理解的一种：每条 SQL 执行太久，连接一直被占着。用 `SELECT SLEEP(5)` 模拟一条 5 秒的慢查询，20 个线程同时跑：

```java
// 20 个线程同时执行一条 5 秒的 SQL
jdbcTemplate.queryForObject("SELECT SLEEP(5)", Integer.class);
```

输出：

```text
hikari maxPool=10 minIdle=-1 connTimeout=3000ms leakThreshold=0ms
  t=1.5s total=10 active=10 idle=0 waiting=10
  t=2.5s total=10 active=10 idle=0 waiting=10
  t=3.5s total=10 active=10 idle=0 waiting=0
done n=20 ok=10 fail=10 elapsed=5.6s
  root=java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 3006ms (total=10, active=10, idle=0, waiting=0)
```

前 10 个线程拿到连接，后 10 个排队 3 秒后全部失败。同一时刻去 MySQL 看：

```sql
-- 应用占着的 10 个连接都在执行 SQL
SELECT id, command, time, state, LEFT(info,30) info
FROM information_schema.processlist WHERE db='t' ORDER BY time DESC LIMIT 3;
```

查询结果：

```text
id   command  time  state       info
200  Query    2     User sleep  SELECT SLEEP(5)
199  Query    2     User sleep  SELECT SLEEP(5)
201  Query    2     User sleep  SELECT SLEEP(5)
```

10 个连接的 `command` 都是 `Query`，`info` 列直接给出了是哪条 SQL。这种情况先优化 SQL（加索引、拆查询），连接池调大只是让更多慢 SQL 同时压到数据库上。

> 💡 报错括号里的 `waiting=0` 别当真。上面这次同时有 10 个线程在排队，可 10 条报错里 waiting 全是 0：它取的是抛异常那一刻的排队数，10 个线程几乎同时超时，各自看到的都是别人已经离开队列。要看排队情况，用上面的 MXBean 定时采样。

* * *

### 四、原因二：借了连接没还（连接泄漏）

手写 JDBC、或者用了 `DataSourceUtils.getConnection` 却没在 finally 里释放，连接借出去就回不来。复现：

```java
// 借 10 个连接，故意不 close
for (int i = 0; i < 10; i++) {
    leaked.add(dataSource.getConnection());
}
```

之后哪怕只有 1 个请求进来，也拿不到连接：

```text
borrowed 10 connections without close
  t=0.5s total=10 active=10 idle=0 waiting=1
  t=2.5s total=10 active=10 idle=0 waiting=1
done n=1 ok=0 fail=1 elapsed=3.0s
  root=java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 3006ms (total=10, active=10, idle=0, waiting=0)
```

只有 1 个请求还报错，这是泄漏和”并发太高”最明显的区别。HikariCP 自带泄漏检测，默认关着，打开后借出超过阈值没还就打警告并附上借连接的调用栈：

```properties
# 借出超过 2 秒没还就打 WARN；生产上设成比最长的正常事务稍长的时间
spring.datasource.hikari.leak-detection-threshold=2000
```

打开后的日志：

```text
WARN 73828 --- [l-1:housekeeper] com.zaxxer.hikari.pool.ProxyLeakTask : Connection leak detection triggered for com.mysql.cj.jdbc.ConnectionImpl@534180a2 on thread main, stack trace follows

java.lang.Exception: Apparent connection leak detected
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:127)
	at demo.App.leak(App.java:60)
	at demo.App.run(App.java:42)
```

`App.java:60` 正是那行 `dataSource.getConnection()`。阈值设太小会把正常的[长事务](https://zhida.zhihu.com/search?content_id=288522094&content_type=Article&match_order=1&q=%E9%95%BF%E4%BA%8B%E5%8A%A1&zhida_source=entity)也报成泄漏，所以它是排查工具，定位完可以调大或关掉。

* * *

### 五、原因三：事务里调了远程接口

这是业务代码里最常见、也最难一眼看出来的。下单逻辑写成这样：

```java
@Transactional
public void payInTx(int id) {
    jdbc.update("UPDATE orders SET status = 1 WHERE id = ?", id);
    callPaymentGateway(); // 调支付网关，这里用 Thread.sleep(2000) 模拟 2 秒的 HTTP 调用
}
```

`@Transactional` 方法一进来就从连接池借连接，直到方法结束提交事务才还。中间调远程接口的 2 秒，连接什么 SQL 都没执行，却一直被占着。30 个请求并发，每个更新不同的行（排除行锁干扰）：

```text
t=0.5s total=10 active=10 idle=0 waiting=20
  t=1.5s total=10 active=10 idle=0 waiting=20
  t=2.5s total=10 active=10 idle=0 waiting=10
done n=30 ok=20 fail=10 elapsed=4.4s
  CannotCreateTransactionException: Could not open JDBC Connection for transaction
  root=java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 3006ms (total=10, active=10, idle=0, waiting=10)
```

这时去 MySQL 看，和原因一完全不同：

```sql
-- 按 command 分组看应用的连接在干什么，再看有几个没提交的事务
SELECT command, COUNT(*) n, MAX(time) max_time
FROM information_schema.processlist WHERE db='t' GROUP BY command;
SELECT COUNT(*) open_trx FROM information_schema.innodb_trx;
```

查询结果：

```text
command  n   max_time
Sleep    10  1
open_trx
10
```

10 个连接全是 `Sleep`（连接上没有正在执行的语句），同时有 10 个事务开着没提交。连接池说 10 个全忙，数据库说 10 个全闲，这种矛盾就是”应用拿着连接在干别的事”。

把远程调用挪到事务外面：

```java
// 先调远程接口，再开一个只包住数据库操作的短事务
public void payOutsideTx(int id) {
    callPaymentGateway();
    jdbc.update("UPDATE orders SET status = 1 WHERE id = ?", id);
}
```

同样 30 并发、连接池仍然是 10：

```text
t=0.5s total=10 active=0 idle=10 waiting=0
  t=1.5s total=10 active=0 idle=10 waiting=0
done n=30 ok=30 fail=0 elapsed=2.0s
```

30 个全部成功，2.0 秒跑完，连接池全程几乎没被占用。注意这里用的是不加 `@Transactional` 的单条 UPDATE；真实业务里有多条 SQL 要放进一个事务时，把它们抽成单独的 `@Transactional` 方法放到另一个 Bean 里，远程调用放在外层，同类自调用会让事务失效。

* * *

### 六、原因四：调大连接池，问题换了个地方出现

原因三的场景，把连接池调到 30 确实能”解决”：

```text
hikari maxPool=30 minIdle=-1 connTimeout=3000ms leakThreshold=0ms
done n=30 ok=30 fail=0 elapsed=3.2s
```

但这只在每个请求更新不同行时成立。换成 30 个请求更新同一行（比如同一个商品的库存、同一个账户的余额），事务里同样有 2 秒的远程调用：

```text
hikari maxPool=30 minIdle=-1 connTimeout=3000ms leakThreshold=0ms
  t=1.5s total=30 active=30 idle=0 waiting=0
  t=10.5s total=30 active=25 idle=5 waiting=0
  t=30.5s total=30 active=15 idle=15 waiting=0
  t=50.5s total=30 active=5 idle=25 waiting=0
done n=30 ok=26 fail=4 elapsed=52.2s
  CannotAcquireLockException: ... Lock wait timeout exceeded; try restarting transaction
```

连接都拿到了，但第一个事务 UPDATE 后持有这一行的行锁 2 秒，其余 29 个事务拿着连接排队等锁，一个接一个地过，每 2 秒放行一个。排到后面的等满 InnoDB 默认的 50 秒（`innodb_lock_wait_timeout`），报锁等待超时。最终 52.2 秒、4 个失败；用户看到的是接口卡了快一分钟。

同样的场景连接池保持 10：

```text
done n=30 ok=11 fail=19 elapsed=22.1s
```

失败更多，但失败得快（3 秒拿不到连接就报错）。连接池大小 10 和 30 的两组数据放一起：

| 场景（30 并发，事务内 2 秒远程调用） | 连接池 | 成功 / 失败 | 总耗时 | 报错 |
| --- | --- | --- | --- | --- |
| 更新不同行 | 10 | 20 / 10 | 4.4 秒 | Connection is not available |
| 更新不同行 | 30 | 30 / 0 | 3.2 秒 | 无 |
| 远程调用移出事务 | 10 | 30 / 0 | 2.0 秒 | 无 |
| 更新同一行 | 10 | 11 / 19 | 22.1 秒 | Connection is not available |
| 更新同一行 | 30 | 26 / 4 | 52.2 秒 | Lock wait timeout exceeded |

调大连接池能治的只有”连接确实不够用”这一种情况。根因是事务里夹了慢操作时，最便宜也最彻底的改法是把慢操作移出事务，连接池保持默认就够了，表里”移出事务”那一行连接池只有 10，耗时却是最短的。

* * *

### 七、数据库连不上时不是这个报错

还有一种情况经常被混在一起：数据库本身连不上。把地址指向一个没有监听的端口：

```text
done n=1 ok=0 fail=1 elapsed=1.1s
  CannotGetJdbcConnectionException: Failed to obtain JDBC Connection
  root=java.net.ConnectException: Connection refused
```

1.1 秒就失败，根因是 `ConnectException`，不会出现 `Connection is not available`。这里测的是应用启动时连接池还没建起来的情况；运行中数据库宕机，HikariCP 的报错会不会变成带 `total=0` 的 Connection is not available，这次没测。看到 `total=10, active=10`，说明连接建得起来、只是都被借走了，可以先排除网络和账号问题。

* * *

### 八、排查顺序和速查表

拿到报错后，按这个顺序看：

1.  看报错括号：`total` 等于 `maximum-pool-size`、`active` 等于 `total`，说明池子满了；根因是 `ConnectException`、`[Access](https://zhida.zhihu.com/search?content_id=288522094&content_type=Article&match_order=1&q=Access&zhida_source=entity) denied` 的，是连不上，和池子无关
2.  看 MySQL 那边应用的连接在干什么：`SELECT command, COUNT(*) FROM information_schema.processlist WHERE user='应用账号' GROUP BY command`
3.  按下表对症

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 连接全是 Query，info 是同一条或几条 SQL | 慢 SQL | 优化 SQL；max\_execution\_time 或 JDBC queryTimeout 兜底 |
| 连接全是 Sleep，innodb\_trx 有大量未提交事务，并发不高也报错 | 事务里夹了远程调用、文件处理、MQ 发送等慢操作 | 慢操作移出事务，事务只包数据库操作 |
| 连接全是 Sleep，innodb\_trx 没事务，并发很低也报错 | 连接泄漏 | 开 leak-detection-threshold，按调用栈补 close |
| 拿到了连接，报 Lock wait timeout exceeded | 热点行锁，事务太长 | 缩短事务；热点更新改成原子 SQL 或排队 |
| 压测确认 SQL 很快、事务很短，并发就是超过 10 | 连接池确实小 | 调大 maximum-pool-size，所有实例加起来不要超过 MySQL max\_connections |

常用配置一览（Spring Boot 4.2，前缀 `spring.datasource.hikari`）：

| 配置 | 默认 | 建议 |
| --- | --- | --- |
| maximum-pool-size | 10 | 先保持默认，有压测数据再调 |
| connection-timeout | 30000 | 接口有超时要求的可以降到 3000～5000，失败得快，不把线程拖死 |
| leak-detection-threshold | 0（关） | 排查期间打开，设成比最长正常事务稍大的值 |
| max-lifetime | 1800000 | 比 MySQL wait\_timeout 和中间网络设备的空闲断开时间短 |

* * *

### 九、常见问题

**Q：我把 maximum-pool-size 调到 50 就不报了，还用改吗？**

先看是哪一类。如果 processlist 里连接大多是 `Sleep` 加未提交事务，调大只是把问题推后：并发再涨或者正好碰上同一行，就变成第六节那种行锁等待，接口从 3 秒失败变成卡 50 秒。另外每个实例 50 个连接，部署 4 个实例就是 200，已经超过 MySQL 默认的 151。

**Q：报错里 waiting 是 0，说明没人排队吗？**

不是。实测 10 个线程同时排队时，10 条报错里 waiting 全是 0。用 MXBean 定时采样才准。

**Q：connection-timeout 改小有什么副作用？**

高峰期会更快地报错，但不会让线程长时间卡住。对接口有超时要求的服务，3 秒失败比 30 秒失败更好排查，也不会因为线程全部堵住拖垮整个服务。这次所有场景都是在 3 秒超时下测的。

**Q：用了虚拟线程以后更容易出这个报错吗？**

这次没测虚拟线程。原理上虚拟线程让同时处理的请求数不再受线程池限制，连接池就成了唯一的闸门，第五节那种事务里夹慢操作的代码会更早暴露出来。

* * *

### 参考链接

*   HikariCP 配置说明（GitHub README）：[https://github.com/brettwooldridge/HikariCP](https://link.zhihu.com/?target=https%3A//github.com/brettwooldridge/HikariCP)
*   HikariCP 关于连接池大小的说明：[https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing](https://link.zhihu.com/?target=https%3A//github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
*   Spring Boot 数据源配置文档：[https://docs.spring.io/spring-boot/reference/data/sql.html](https://link.zhihu.com/?target=https%3A//docs.spring.io/spring-boot/reference/data/sql.html)
*   MySQL 8.0 innodb\_lock\_wait\_timeout：[https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html](https://link.zhihu.com/?target=https%3A//dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html)

* * *

这些实测都在这个号里持续更新，感兴趣可以关注。

你们线上碰到 Connection is not available，最后查出来是哪一种：A. 慢 SQL；B. 事务里调了远程接口；C. 连接泄漏；D. 就是连接池太小？