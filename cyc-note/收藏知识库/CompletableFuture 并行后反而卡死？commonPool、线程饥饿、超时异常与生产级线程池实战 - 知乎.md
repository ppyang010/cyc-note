[(99+ 封私信 / 82 条消息) CompletableFuture 并行后反而卡死？commonPool、线程饥饿、超时异常与生产级线程池实战 - 知乎](https://zhuanlan.zhihu.com/p/2069100077742830403) 

 为什么 CompletableFuture 上线后会卡死？问题往往不在“异步”，而在线[程池](https://zhida.zhihu.com/search?content_id=280825095&content_type=Article&match_order=1&q=%E7%A8%8B%E6%B1%A0&zhida_source=entity)边界
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

先给结论：`CompletableFuture` 上线后偶发卡住，最常见的根因不是 API 有 bug，而是公共线程池被阻塞、父任务等待同池子任务、超时只改变 Future 状态却没有终止底层 I/O，或一个无限队列把过载藏成了长尾延迟。排查时不要先把线程数翻倍；先确认“谁提交、谁执行、谁等待、谁负责取消”。

下面不做 API 百科，而是按一个真实排错问题展开：三个远程查询并行之后，为什么吞吐没有提升，反而开始超时？我会用用户画像聚合接口复现线程饥饿，给出能直接运行的 JDK 21 示例，再把组合操作、三层超时、有界线程池、故障注入和虚拟线程的适用边界串成一条完整路径。读完后，你应当能根据线程栈和池指标判断故障位置，而不是靠试参数碰运气。

如果你正在事故现场，可以先按症状跳读：`activeCount` 到顶且队列持续增长，先看第二、六、九节；接口返回了默认值但下游流量没下降，直接看第五节；公共池里混有大量 Socket read，先看第二节；数据库连接耗尽但应用线程仍在增加，看第六节的稀缺资源限流；准备从 CompletableFuture 改成虚拟线程，则先读第七节的“不解决什么”。

### 一、一分钟判断：你的问题属于哪一类

上线前请先记住六条结论：

1.  不传 `Executor` 的 `supplyAsync`、`runAsync` 以及带 `Async` 后缀的阶段，通常使用 `ForkJoinPool.commonPool()`；公共池会被同一 JVM 中其他模块共享，不适合承载不可控的阻塞 I/O。
2.  `thenApply` 只转换已有结果；下一步本身又返回异步任务时用 `thenCompose`；彼此独立的两个任务用 `thenCombine`，一组任务用 `[allOf](https://zhida.zhihu.com/search?content_id=280825095&content_type=Article&match_order=1&q=allOf&zhida_source=entity)`。
3.  在一个容量固定的池内，让父任务占住全部线程并同步 `join()` 同池子任务，会形成线程饥饿。它未必存在锁环，却同样可以永远不前进。
4.  `orTimeout` 与 `completeOnTimeout` 改变的是 Future 的完成状态，并不保证底层网络请求或阻塞方法立刻停止。客户端连接超时、读取超时和整体业务超时必须同时存在。
5.  生产线程池需要命名、有界队列、明确拒绝策略、业务隔离和指标。线程数不是越大越好，队列也不是越长越安全。
6.  虚拟线程适合大量阻塞 I/O，不能让 CPU 计算变快，也不能替代下游限流、超时、取消、追踪和容量规划。

### 二、为什么“并行”会变成卡死

### 2.1 默认执行器并不是一个私有线程池

下面的代码看起来简单，却把运行位置交给了默认策略：

```text
CompletableFuture<String> user =
    CompletableFuture.supplyAsync(() -> queryUser());
```

Oracle JDK 21 API 明确说明：没有显式 Executor 的异步方法使用 `ForkJoinPool.commonPool()`，除非公共池并行度不足二，此时会为每个任务创建线程。公共池的定位更接近 JVM 级共享计算资源；如果业务 A 把慢 HTTP 调用塞进去，业务 B 的并行计算也可能排队。更隐蔽的是，不带 `Async` 的依赖动作可以由完成前一阶段的线程执行，也可能由调用完成方法的线程执行。因此，“链上的每一步都在哪个线程运行”不能靠方法名猜，必须在设计和日志中明确。

![](https://pic4.zhimg.com/v2-2e8987b67f704a5a188e72c11cf81b49_1440w.jpg)

> 官方证据图。来源：Oracle，《CompletableFuture (Java SE 21 & JDK 21)》，原始链接：[https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html](https://link.zhihu.com/?target=https%3A//docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

### 2.2 线程饥饿不是传统锁死锁

设固定线程池只有两个线程，同时提交两个“父任务”。每个父任务启动后，又向同一个池提交一个子任务，随后立即 `join()`。此时两个工作线程都被父任务占住，两个子任务只能留在队列中；父任务等子任务，子任务又等父任务释放线程。这里没有 `synchronized` 锁形成的环，但系统仍然失去进展能力。

![](https://pic3.zhimg.com/v2-c29dc52b929d936b0b18d80ec1d7b1b8_1440w.jpg)

> 教学图：线程饥饿的形成条件与两种修复路径。由 Image2 生成并人工检查节点、箭头和术语。

可运行复现位于 `code/ThreadStarvationDemo.java`。关键错误只有一行：

```text
return CompletableFuture
    .supplyAsync(() -> "child", pool)
    .join(); // 父任务占着 pool 的线程，等待同一个 pool 中的子任务
```

修复优先级如下：第一选择是删除中间的同步等待，用 `thenCompose` 或 `thenCombine` 让依赖关系继续异步传播；第二选择是把性质不同的工作拆到独立执行器，但不能用“多建一个大池”掩盖无边界阻塞；最后才是在确有容量依据时调整线程数。只增加核心线程数可能推迟故障，却没有消除结构性风险。

### 三、四个组合操作到底怎样选

很多“莫名其妙等待”其实源于依赖图写错。先判断任务之间有没有数据依赖，而不是先选 API。

![](https://pic4.zhimg.com/v2-e83b3cc917afe0c5c488a70bc8121477_1440w.jpg)

> 教学图：四种组合方式的输入、输出和决策条件。由 Image2 生成。

### 3.1 thenApply：同步转换，不创建新的异步层

用户查询完成后只提取姓名，用 `thenApply`：

```text
CompletableFuture<String> nameFuture =
    userFuture.thenApply(User::name);
```

转换函数返回普通值。若函数返回的是 `CompletableFuture<Order>`，结果会变成嵌套的 `CompletableFuture<CompletableFuture<Order>>`，后续处理容易被迫 `join()`，这正是很多阻塞链的起点。

### 3.2 thenCompose：后一步依赖前一步

只有拿到用户 ID 才能查订单，应该展平异步结果：

```text
CompletableFuture<List<Order>> orders =
    userFuture.thenCompose(user -> queryOrdersAsync(user.id()));
```

它表达的是“先用户、后订单”的串联，不会让有依赖的两个调用神奇并行；价值在于不需要同步等待与手动拆 Future。

### 3.3 thenCombine 与 allOf：真正的独立并行

用户、订单和推荐若都只依赖请求参数，可以先同时提交，再组合结果。两个任务用 `thenCombine` 类型最清楚；任务数量动态或超过三个时，可用 `allOf` 等待完成，再从已经完成的 Future 中取值。注意 `allOf` 返回 `CompletableFuture<Void>`，不会自动收集结果；其中一个阶段异常完成时，组合阶段也会异常完成，业务仍需决定是整体失败还是允许部分降级。

```text
flowchart LR
    A["HTTP 请求"] --> B["并行查询用户、订单、推荐"]
    B --> C1["userFuture"]
    B --> C2["orderFuture"]
    B --> C3["recommendFuture"]
    C1 --> D["allOf 等待完成"]
    C2 --> D
    C3 --> D
    D --> E{"是否异常或超时？"}
    E -- "否" --> F["组装响应"]
    E -- "是" --> G["降级、记录原因"]
    G --> F
```

### 四、完整可运行示例：聚合接口的正确骨架

`code/CompletableFutureProductionDemo.java` 使用 JDK 21，可直接执行：

```text
javac CompletableFutureProductionDemo.java
java CompletableFutureProductionDemo
```

核心部分如下：

```text
CompletableFuture<String> user = CompletableFuture
    .supplyAsync(() -> remoteCall("user", 120), IO_POOL);

CompletableFuture<String> orders = CompletableFuture
    .supplyAsync(() -> remoteCall("orders", 220), IO_POOL)
    .orTimeout(500, TimeUnit.MILLISECONDS);

CompletableFuture<String> recommendations = CompletableFuture
    .supplyAsync(() -> remoteCall("recommendations", 800), IO_POOL)
    .completeOnTimeout("recommendations-fallback", 300, TimeUnit.MILLISECONDS);

return user.thenCombine(orders, (u, o) -> new String[]{u, o})
    .thenCombine(recommendations,
        (base, rec) -> new Profile(base[0], base[1], rec));
```

实测输出为：

```text
Profile[user=user-ok, orders=orders-ok, recommendations=recommendations-fallback]
elapsedMs=314
active=1 queue=0 completed=2
```

推荐任务模拟耗时 800 ms，但聚合结果约 300 ms 返回默认值。输出中的 `active=1` 说明接口虽然已经拿到结果，底层推荐任务当时仍可能继续执行。这不是 bug，而是超时完成语义与任务取消语义的差别。真实 HTTP 客户端必须配置读超时；如果任务支持中断或显式取消，还要把取消信号传递下去。

### 五、超时与异常：三条结果路径不能混为一谈

![](https://pic3.zhimg.com/v2-9d4555c36210b6c3a0129e2ca1f8d9bc_1440w.jpg)

> 教学图：正常、超时、异常三条路径，以及 `whenComplete`、`[exceptionally](https://zhida.zhihu.com/search?content_id=280825095&content_type=Article&match_order=1&q=exceptionally&zhida_source=entity)`、`handle` 的职责。由 Image2 生成。

### 5.1 orTimeout 与 completeOnTimeout

`orTimeout(500, MILLISECONDS)` 会让当前 CompletableFuture 在超时后以 `TimeoutException` 异常完成；适合“数据不可缺，超时就让上层失败”的场景。`completeOnTimeout(defaultValue, 300, MILLISECONDS)` 则以默认值正常完成；适合推荐、画像标签等可降级字段。二者都不会天然停止原任务，因此不要把 Future 超时当作资源释放证明。

生产环境建议建立三层预算。第一层是连接超时，限制建立连接的时间；第二层是客户端读取或调用超时，负责停止实际 I/O；第三层是聚合业务超时，保证接口整体 SLA。上层预算应该略大于下层，并为序列化、线程调度和网络抖动留余量。若聚合接口总预算 800 ms，一个关键下游可以设连接 100 ms、读取 500 ms、Future 600 ms，而不是三个地方都写 800 ms。

### 5.2 whenComplete、exceptionally、handle

`whenComplete` 适合记录耗时、异常类型和追踪 ID，它同时接收结果与异常，但通常不改变原完成状态。`exceptionally` 只在异常时执行，用一个同类型值恢复；如果你返回空列表，就必须同时记录“为什么为空”，否则真实的权限错误或参数错误会被伪装成“没有数据”。`handle` 无论成功失败都会执行，适合把两条路径统一转换成领域结果，例如 `Result<T>`。

异常通常包在 `CompletionException` 中。日志应同时记录最外层异常和根因，指标按超时、拒绝、下游 4xx、下游 5xx、反序列化失败分组，不能只有一个 `async_error_total`。

### 六、线程池应该怎样配：公式只能给起点

![](https://picx.zhimg.com/v2-3bb4d8ec3fa2637188bb80e2fe5d716b_1440w.jpg)

> 教学图：CPU、外部 I/O、批处理池的隔离，以及有界队列、拒绝策略、信号量和指标。由 Image2 生成。

### 6.1 CPU 密集任务

纯计算任务的线程数通常从“可用处理器数”或“核数加一”附近开始压测。增加线程不会增加 CPU，反而会带来上下文切换和缓存失效。若计算任务与 HTTP 阻塞调用混在同一池中，阻塞任务会占走计算吞吐，因此必须分离。

### 6.2 阻塞 I/O 任务

常见估算起点是：线程数约等于 CPU 核数乘以 `(1 + 等待时间 / 计算时间)`。它不是生产答案，因为下游连接池、服务端 QPS、内存、文件描述符也会先成为边界。正确方法是从小容量开始压测，观察吞吐、P95/P99、队列等待、拒绝率和下游错误率，再逐级调整。

队列必须有界。无界队列会把过载转换为越来越长的等待与堆内存压力；过大的有界队列也会让已无价值的请求排很久。队列容量可以从“峰值允许排队速率 × 可接受排队时间”估算。例如峰值每秒多出 200 个任务，而最多接受 250 ms 排队，起点约为 50，而不是随手写 10000。

### 6.3 拒绝策略不是技术细节

`AbortPolicy` 明确抛出异常，便于上层快速失败和监控；`CallerRunsPolicy` 让提交线程执行任务，能形成一定背压，但若提交线程是 Web 请求线程，会拉长请求并可能扩散阻塞；`DiscardPolicy` 和 `DiscardOldestPolicy` 会丢任务，除非业务明确允许且有独立审计，否则很危险。生产中通常宁可可观测地失败，也不要静默丢失。

线程池只能限制本地执行数量，不能等价限制数据库连接或第三方 API QPS。对稀缺下游还要在调用前使用 `Semaphore`、速率限制器或独立连接池。批处理、在线请求、关键支付与低优先级推荐应分别隔离，避免一个慢依赖拖垮所有链路。

### 七、JDK 21 虚拟线程：什么时候该换思路

![](https://pic3.zhimg.com/v2-50023987ad0b8a6786dcaa1b09c9b252_1440w.jpg)

> 教学图：平台线程池排队与“一请求一虚拟线程”模型。依据 JEP 444 的设计原则生成。

JEP 444 在 JDK 21 将虚拟线程正式交付。对大量采用阻塞式 JDBC、HTTP、文件 I/O 的服务，虚拟线程让代码保持直线式写法，同时显著降低“平台线程被等待占住”的成本。官方特别提醒，不要为了复用而池化虚拟线程；它们本来就应按任务创建。若数据库只能承受 50 个并发请求，应使用 50 个许可的信号量限制资源，而不是创建一个 50 线程的虚拟线程池。

虚拟线程不是 `CompletableFuture` 的自动替代品。前者主要回答“任务怎样被低成本承载”，后者擅长“多个结果怎样组合”。对于三个独立远程调用，你可以继续使用 CompletableFuture 表达聚合，也可以在虚拟线程中以结构化方式发起阻塞调用；无论选择哪种模型，超时、取消、限流和错误语义仍然必须设计。CPU 密集计算不会因为换成虚拟线程更快。

### 八、七个高频失败案例与修复

### 8.1 忘记传 Executor

症状是本地正常，线上与另一个并行模块互相影响。修复是为业务 I/O 建立命名的专用执行器，并在每个异步入口显式传入；同时搜索代码中裸用的 `supplyAsync`、`runAsync` 和带 Async 后缀的方法。

### 8.2 在线程池任务内部 join 同池子任务

症状是 activeCount 达上限、队列中有任务、completedTaskCount 长时间不增长，线程栈显示多个工作线程停在 `CompletableFuture.join`。修复是用组合操作删除同步等待，必要时按工作类型隔离执行器。

### 8.3 把超时当取消

接口已经返回降级结果，下游 QPS、连接数和线程占用却没有下降。修复是同时设置 HTTP 客户端超时，使用可响应中断的调用，并验证取消信号确实到达底层库。

### 8.4 exceptionally 吞掉所有异常

返回空列表让成功率看起来很高，却隐藏鉴权失败、字段不兼容和程序 bug。修复是仅对明确可降级的异常恢复，记录根因、阶段、耗时和 traceId，关键依赖继续向上失败。

### 8.5 使用无界队列

短暂流量尖峰变成长尾延迟，最终出现堆内存压力。修复是有界队列、快速拒绝、入口限流，并依据允许等待时间反推容量。

### 8.6 盲目增大线程数

应用线程更多了，数据库连接池仍只有 50，最终线程都堵在取连接。修复是把线程、连接、下游 QPS 与内存作为一组容量约束，使用信号量限制稀缺资源。

### 8.7 所有业务共用一个池

低优先级批任务占满线程后，在线查询也超时。修复是按延迟目标与故障域隔离：在线关键调用、普通外部 I/O、CPU 计算、批处理分别配置，并对每个池建立单独告警。

### 九、系统化排错流程

```text
flowchart TD
    A["请求变慢或一直等待"] --> B{"线程池 active 是否到上限？"}
    B -- "否" --> C{"下游调用是否超时？"}
    B -- "是" --> D{"队列是否持续增长？"}
    D -- "是" --> E["检查阻塞 I/O、同池嵌套 join、容量"]
    D -- "否" --> F["检查锁竞争、拒绝策略、任务丢弃"]
    C -- "是" --> G["设置连接、读取、Future 三层超时"]
    C -- "否" --> H["检查异常是否被吞、依赖链是否未返回"]
    E --> I["隔离线程池并消除同步等待"]
    F --> I
    G --> J["降级并确认底层任务能被取消"]
    H --> J
```

第一步先看现象，不要先改参数：接口 P99、超时率、线程池 active、poolSize、queueSize、completedTaskCount、rejectCount 是否同时变化。第二步抓取至少两次间隔数秒的线程栈；若同一批线程反复停在 `join/get`、Socket read、连接池获取或锁等待，才能判断阻塞位置。第三步把任务提交、真正开始、完成三个时间点分别记录，队列等待时间等于“开始减提交”，执行时间等于“完成减开始”。只有总耗时无法区分排队与下游慢。

第四步做小流量故障注入：让一个下游稳定延迟、返回错误或拒绝连接，验证三层超时、异常分类、降级内容和取消行为。第五步逐级压测而不是一次打满，观察吞吐何时不再增长、P99 何时陡升、拒绝是否可控。最后再调整池大小、队列和并发上限，并保留调整前后的数据。

### 十、上线检查清单

*   \[ \] 每个 `supplyAsync/runAsync` 都明确知道执行器是谁。
*   \[ \] 没有在同池父任务内用 `join/get` 等待同池子任务。
*   \[ \] 依赖任务用 `thenCompose`，独立任务用 `thenCombine/allOf`。
*   \[ \] 连接、读取、整体 Future 三层超时互相匹配。
*   \[ \] 降级只覆盖允许失败的非关键字段，异常根因可追踪。
*   \[ \] 线程池有名称、有界队列、明确拒绝策略和关闭流程。
*   \[ \] 监控 active、queue、completed、reject、timeout 与 P95/P99。
*   \[ \] 数据库连接数、第三方 QPS 等稀缺资源另有限流。
*   \[ \] 已验证超时后底层任务是否继续，并决定取消策略。
*   \[ \] 使用虚拟线程时不池化它，并继续保留限流与超时。

`CompletableFuture` 的价值不是把同步代码机械地套上一层“异步”，而是显式表达依赖图。真正可靠的并发系统还需要明确执行位置、容量边界、失败语义和观测证据。做到这些，并行才是缩短关键路径的工具；否则，它只会把原来容易发现的慢调用，变成更难复现的线程饥饿和长尾故障。