# 分布式锁学习指南

> 从理论到生产实践的分布式锁系统化学习路径

```
理论基础 → 实现方案 → 框架实战 → 源码深度 → 架构实践
   ↓           ↓          ↓          ↓          ↓
并发控制    Redis锁    Redisson    源码分析   生产落地
```

---

## 为什么要学习分布式锁

在分布式系统中，锁是保证数据一致性的核心机制：

- **并发控制**: 防止多个节点同时操作共享资源
- **数据安全**: 避免超卖、重复提交、数据覆盖等问题
- **面试高频**: 大厂后端/架构师必考题
- **架构能力**: 衡量高并发系统设计能力的关键指标

**典型应用场景**:
- 电商库存扣减（防止超卖）
- 定时任务防重复执行
- 分布式ID生成
- 配置中心并发更新
- 支付防重复回调

---

## 第一阶段：理论基础（1-2周）

### 学习目标
- 理解锁的本质和并发控制原理
- 掌握分布式锁的核心特性和设计要求
- 了解分布式场景下的特殊挑战

### 推荐资源

#### 1. 《Java并发编程实战》
- **作者**: Brian Goetz 等
- **出版**: 2012年（经典权威）
- **难度**: ⭐⭐⭐⭐
- **⏱️ 预计时间**: 3-5天（重点第13-14章）
- **推荐理由**: 并发编程的圣经，理解锁的本质
- **核心收获**:
  - 内置锁与显式锁的区别
  - 可重入性、公平性、性能权衡
  - 死锁检测与避免
  - AQS同步器原理

#### 2. 《数据密集型应用系统设计》（DDIA）
- **作者**: Martin Kleppmann
- **出版**: 2017年
- **难度**: ⭐⭐⭐⭐⭐
- **⏱️ 预计时间**: 1周（第8-9章）
- **推荐理由**: 从分布式系统视角理解锁和一致性
- **核心收获**:
  - 分布式锁的安全问题
  - fencing token机制
  - 线性一致性与锁的关系
  - 共识算法与分布式锁

#### 3. 《凤凰架构》
- **作者**: 周志明
- **出版**: 2021年
- **难度**: ⭐⭐⭐
- **⏱️ 预计时间**: 2-3天
- **核心收获**: 分布式锁在架构设计中的定位

### 核心知识点

#### 锁的基本特性
| 特性 | 说明 | 重要性 |
|------|------|--------|
| **互斥性** | 同一时间只有一个客户端持有锁 | ⭐⭐⭐⭐⭐ |
| **防死锁** | 持有锁的客户端崩溃后仍能释放 | ⭐⭐⭐⭐⭐ |
| **可重入** | 同一客户端可多次获取同一把锁 | ⭐⭐⭐⭐ |
| **高性能** | 加锁/解锁开销小 | ⭐⭐⭐⭐ |
| **公平性** | 按请求顺序获取锁 | ⭐⭐⭐ |
| **阻塞/非阻塞** | 支持等待超时 | ⭐⭐⭐⭐ |

#### 分布式场景的特殊挑战
1. **网络不可靠**: 消息丢失、延迟、乱序
2. **节点故障**: 持有锁的节点崩溃
3. **时钟漂移**: 不同节点时间不一致
4. **脑裂问题**: 网络分区导致多主
5. **性能瓶颈**: 锁成为系统瓶颈

#### 经典问题：分布式锁的安全性
> **问题**: Redis主从架构下，主节点挂了，从节点没有同步到锁信息，新的主节点可以再次获取锁，导致两个客户端同时持有锁。

> **解决方案**:
> 1. Redlock算法（多节点共识）
> 2. fencing token（递增令牌）
> 3. 放弃强一致，接受最终一致

### 实践任务
- [ ] 总结本地锁与分布式锁的5个核心区别
- [ ] 分析3个实际业务场景的锁需求（库存、支付、任务）
- [ ] 阅读DDIA第8章"分布式系统的麻烦"
- [ ] 画图理解为什么简单的Redis锁在主从切换时不安全

---

## 第二阶段：实现方案（2-3周）

### 学习目标
- 掌握5种主流分布式锁实现方案
- 理解各方案的优缺点和适用场景
- 能够根据业务场景进行技术选型

### 推荐资源

#### 1. 《Redis设计与实现》
- **作者**: 黄健宏
- **出版**: 2014年（经典常新）
- **难度**: ⭐⭐⭐⭐
- **⏱️ 预计时间**: 1周（第20-21章）
- **推荐理由**: 深入理解Redis底层机制，设计可靠锁的基础

#### 2. 《从Paxos到ZooKeeper》
- **作者**: 倪超
- **出版**: 2015年
- **难度**: ⭐⭐⭐⭐
- **⏱️ 预计时间**: 1周（ZooKeeper分布式锁章节）
- **核心收获**: 基于ZooKeeper的分布式锁实现原理

#### 3. 官方文档与论文
- Redis官方文档：Distributed Locks
- Redlock论文：https://redis.io/topics/distlock
- ZooKeeper Recipes：https://zookeeper.apache.org/doc/current/recipes.html

### 五大实现方案对比

| 方案 | 一致性 | 性能 | 可用性 | 实现难度 | 适用场景 |
|------|--------|------|--------|----------|----------|
| **数据库锁** | 强一致 | 低 | 中 | 低 | 简单场景、低并发 |
| **Redis锁** | 最终一致 | 高 | 中 | 中 | 高并发、性能敏感 |
| **ZooKeeper锁** | 强一致 | 中 | 高 | 中 | 强一致、高可用 |
| **Etcd锁** | 强一致 | 中 | 高 | 中 | K8s生态 |
| **自研锁** | 定制 | 定制 | 定制 | 高 | 特殊需求 |

#### 方案详解

**1. 数据库分布式锁**

**实现方式1：悲观锁（SELECT ... FOR UPDATE）**
```sql
BEGIN;
SELECT * FROM locks WHERE lock_key = 'order_123' FOR UPDATE;
-- 执行业务逻辑
COMMIT;
```
- **优点**: 实现简单、强一致
- **缺点**: 性能差、死锁风险、单点问题

**实现方式2：乐观锁（版本号）**
```sql
UPDATE inventory 
SET count = count - 1, version = version + 1 
WHERE id = 1 AND version = 10;
```
- **优点**: 无锁、高性能
- **缺点**: 冲突时重试、适用范围有限

**实现方式3：唯一索引防重**
```sql
INSERT INTO distributed_lock (lock_key, holder, expire_time)
VALUES ('order_123', 'client_1', '2024-01-01 12:00:00');
```

---

**2. Redis分布式锁 ⭐ 最常用**

**基础版本（有缺陷）**
```java
// 加锁
SET lock_key random_value NX PX 30000

// 解锁（必须用Lua脚本保证原子性）
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
```
- **NX**: 不存在才设置
- **PX**: 过期时间（毫秒）
- **random_value**: 随机值，防止误解锁

**存在的问题**:
1. 主从切换不安全
2. 锁过期时间难以确定
3. 不支持可重入
4. 不支持阻塞等待

**Redlock算法（Redis作者提出）**
```
在N个独立的Redis节点上：
1. 获取当前时间戳
2. 依次在N个节点上尝试获取锁
3. 统计成功获取的节点数 > N/2 + 1
4. 计算总耗时 < 锁过期时间
5. 满足条件则加锁成功
```
- **争议**: Martin Kleppmann与Redis作者的著名论战
- **结论**: 大多数场景下基础锁已够用，不必过度追求完美

---

**3. ZooKeeper分布式锁**

**原理**: 利用临时顺序节点 + Watch机制
```
1. 创建持久父节点：/locks/order_123
2. 每个客户端创建临时顺序子节点：/locks/order_123/lock_0000000001
3. 获取所有子节点，判断自己是不是序号最小的
4. 如果是最小的，获得锁
5. 如果不是，监听前一个节点的删除事件
6. 收到删除通知后，回到步骤3判断
```
- **优点**:
  - 天然支持阻塞等待（Watch机制）
  - 天然支持可重入（会话保持）
  - 无锁过期问题（临时节点会话断开自动删除）
  - 高可用（ZooKeeper集群）
- **缺点**: 性能不如Redis、ZooKeeper集群维护成本高

---

**4. Etcd分布式锁**

**原理**: 基于Raft共识算法 + Lease机制
```go
// Go官方客户端示例
cli, _ := clientv3.New(clientv3.Config{Endpoints: endpoints})
lock := concurrency.NewSession(cli)
m := concurrency.NewMutex(lock, "/locks/order_123")

m.Lock(ctx)    // 加锁
// 执行业务
m.Unlock(ctx)  // 解锁
```
- **优点**: 强一致、K8s生态友好、支持lease和revision
- **缺点**: 学习曲线陡峭

---

**5. 自研分布式锁**

基于Raft/Paxos共识算法实现，适合有特殊需求的场景。

### 实践任务
- [ ] 分别实现数据库、Redis、ZooKeeper三种分布式锁
- [ ] 对比测试三种方案的性能（QPS、延迟）
- [ ] 模拟Redis主从切换，验证锁的安全性问题
- [ ] 实现一个带看门狗（自动续期）的Redis锁

---

## 第三阶段：框架实战（3-4周）

### 学习目标
- 精通Redisson框架的核心使用
- 掌握各种锁类型的应用场景
- 能够在生产环境正确使用分布式锁

### 推荐资源

#### 1. Redisson官方文档
- **链接**: https://redisson.org/
- **难度**: ⭐⭐⭐
- **⏱️ 预计时间**: 2周
- **推荐理由**: 最完善的Java Redis客户端，分布式锁实现的标杆
- **核心收获**: 8种锁类型的使用、看门狗机制、异步/反应式API

#### 2. Apache Curator官方文档
- **链接**: https://curator.apache.org/
- **难度**: ⭐⭐⭐
- **⏱️ 预计时间**: 1周
- **核心收获**: ZooKeeper分布式锁的最佳实践

### Redisson框架详解

#### Redisson架构
```
┌─────────────────────────────────────────────────┐
│              Redisson 客户端                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ RLock    │ │ RReadWriteLock │ │ RSemaphore │  │
│  └──────────┘ └──────────┘ └──────────┘       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ RCountDownLatch │ │ RLockFair │ │ ...    │  │
│  └──────────┘ └──────────┘ └──────────┘       │
│                    │                             │
│         ┌──────────┴──────────┐                │
│         │  看门狗 (Watch Dog)  │                │
│         │  自动续期机制        │                │
│         └─────────────────────┘                │
└────────────────────┬────────────────────────────┘
                     │
         ┌───────────▼───────────┐
         │     Redis 集群/单机    │
         └───────────────────────┘
```

#### 8种锁类型详解

**1. 可重入锁（RLock）** ⭐ 最常用
```java
RLock lock = redisson.getLock("order_123");

// 1. 最基础用法
lock.lock();  // 阻塞等待，默认30秒过期，看门狗自动续期
try {
    // 业务逻辑
} finally {
    lock.unlock();
}

// 2. 带过期时间
lock.lock(10, TimeUnit.SECONDS);  // 10秒后自动释放

// 3. 尝试获取锁，最多等待3秒
boolean locked = lock.tryLock(3, 10, TimeUnit.SECONDS);
if (locked) {
    try {
        // 业务逻辑
    } finally {
        lock.unlock();
    }
}
```
- **核心特性**: 可重入、看门狗自动续期、Lua脚本原子性

**2. 公平锁（RLockFair）**
```java
RLock lock = redisson.getFairLock("fair_lock");
```
- 按请求顺序获取锁，避免饥饿
- 性能比非公平锁低约30%

**3. 读写锁（RReadWriteLock）**
```java
RReadWriteLock rwLock = redisson.getReadWriteLock("rw_lock");

// 读锁（共享）
rwLock.readLock().lock();
// 多个线程可以同时持有读锁

// 写锁（排他）
rwLock.writeLock().lock();
// 写锁与所有锁都互斥
```
- **适用场景**: 读多写少，大幅提升并发性能

**4. 联锁（MultiLock）**
```java
RLock lock1 = redisson1.getLock("lock1");
RLock lock2 = redisson2.getLock("lock2");
RLock lock3 = redisson3.getLock("lock3");

RedissonMultiLock multiLock = new RedissonMultiLock(lock1, lock2, lock3);
multiLock.lock();  // 必须所有锁都获取成功
```
- **原理**: Redlock算法的实现

**5. 红锁（RedLock）**
```java
// 大多数节点成功才认为加锁成功
RedissonRedLock redLock = new RedissonRedLock(lock1, lock2, lock3);
redLock.lock();
```

**6. 信号量（RSemaphore）**
```java
RSemaphore semaphore = redisson.getSemaphore("semaphore");
semaphore.trySetPermits(10);  // 设置10个许可

semaphore.acquire();  // 获取1个许可
// 业务逻辑
semaphore.release();  // 释放许可
```
- **适用场景**: 限流、资源池控制

**7. 可过期性信号量（RPermitExpirableSemaphore）**
```java
RPermitExpirableSemaphore semaphore = 
    redisson.getPermitExpirableSemaphore("expirable_semaphore");

String permitId = semaphore.acquire(5, TimeUnit.SECONDS);  // 5秒后过期
semaphore.release(permitId);
```

**8. 闭锁（RCountDownLatch）**
```java
RCountDownLatch latch = redisson.getCountDownLatch("latch");
latch.trySetCount(3);  // 设置计数为3

// 等待计数归零
latch.await();

// 其他节点计数减一
latch.countDown();
```

#### 看门狗机制详解
```
原理:
  1. 加锁成功后，启动定时任务
  2. 每 锁过期时间/3 检查一次（默认每10秒）
  3. 如果客户端还持有锁，自动续期
  4. 如果客户端崩溃，任务停止，锁自动过期

配置:
  lockWatchdogTimeout = 30000  // 默认30秒
```
- **解决的问题**: 业务执行时间超过锁过期时间

### 实践任务清单

#### Redisson基础
- [ ] 本地搭建Redis环境，集成Redisson到Spring Boot
- [ ] 测试RLock可重入性（同一个线程多次加锁）
- [ ] 验证看门狗自动续期机制（断点调试观察TTL）
- [ ] 模拟客户端崩溃，验证锁能否自动释放

#### 高级锁类型
- [ ] 使用读写锁实现商品详情缓存（读多写少）
- [ ] 使用公平锁实现订单处理，观察顺序性
- [ ] 使用信号量实现接口限流
- [ ] 使用闭锁实现分布式任务倒计时

#### 性能压测
- [ ] 压测1000并发下的加锁解锁性能
- [ ] 对比公平锁 vs 非公平锁的性能差异
- [ ] 对比本地锁 vs 分布式锁的性能差异
- [ ] 调整看门狗参数，观察对性能的影响

#### 集成Curator
- [ ] 使用Curator实现ZooKeeper分布式锁
- [ ] 对比Redis锁与ZK锁的性能和特性差异

---

## 第四阶段：源码深度（3-4周）

### 学习目标
- 深入理解Redisson分布式锁的实现原理
- 掌握高性能锁框架的设计思想
- 具备生产环境问题排查能力

### 推荐资源

#### 1. Redisson源码
- **GitHub**: https://github.com/redisson/redisson
- **推荐版本**: 3.20.x+
- **难度**: ⭐⭐⭐⭐⭐
- **⏱️ 预计时间**: 2-3周

#### 2. AQS源码
- **JDK源码**: `java.util.concurrent.locks.AbstractQueuedSynchronizer`
- **难度**: ⭐⭐⭐⭐⭐
- **⏱️ 预计时间**: 1周

### Redisson核心源码分析

#### 模块一：RLock实现
```java
// 核心类: RedissonLock
public class RedissonLock extends RedissonExpirable implements RLock {
    
    // 加锁核心方法
    <T> RFuture<T> tryLockInnerAsync(long waitTime, long leaseTime, 
                                     TimeUnit unit, long threadId, 
                                     RedisCommand<T> command) {
        return evalWriteAsync(getName(), LongCodec.INSTANCE, command,
            "if (redis.call('exists', KEYS[1]) == 0) then " +
                "redis.call('hset', KEYS[1], ARGV[2], 1); " +
                "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                "return nil; " +
            "end; " +
            "if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then " +
                "redis.call('hincrby', KEYS[1], ARGV[2], 1); " +
                "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                "return nil; " +
            "end; " +
            "return redis.call('pttl', KEYS[1]);",
            Collections.singletonList(getName()),
            unit.toMillis(leaseTime), getLockName(threadId));
    }
}
```
**Lua脚本解读**:
1. 锁不存在（exists == 0）: 创建hash，设置重入次数为1，设置过期时间
2. 锁已存在且是当前线程持有（hexists == 1）: 重入次数+1，续期
3. 否则: 返回锁的剩余过期时间

#### 模块二：解锁实现
```java
protected RFuture<Boolean> unlockInnerAsync(long threadId) {
    return evalWriteAsync(getName(), LongCodec.INSTANCE, 
                         RedisCommands.EVAL_BOOLEAN,
        "if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then " +
            "return nil;" +
        "end; " +
        "local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1); " +
        "if (counter > 0) then " +
            "redis.call('pexpire', KEYS[1], ARGV[2]); " +
            "return 0; " +
        "else " +
            "redis.call('del', KEYS[1]); " +
            "redis.call('publish', KEYS[2], ARGV[1]); " +
            "return 1; " +
        "end; " +
        "return nil;",
        Arrays.asList(getName(), getChannelName()),
        LockPubSub.UNLOCK_MESSAGE, internalLockLeaseTime, 
        getLockName(threadId));
}
```
**解锁逻辑**:
1. 不是自己的锁: 返回nil（抛异常）
2. 是自己的锁: 重入次数-1
3. 次数 > 0: 续期，返回0（不释放）
4. 次数 == 0: 删除锁，发布解锁消息，返回1（释放）

#### 模块三：看门狗机制
```java
// 核心类: LockWatchdog
private void scheduleExpirationRenewal(long threadId) {
    ExpirationEntry entry = new ExpirationEntry();
    ExpirationEntry oldEntry = EXPIRATION_RENEWAL_MAP.putIfAbsent(
        getEntryName(), entry);
    if (oldEntry != null) {
        oldEntry.addThreadId(threadId);
    } else {
        entry.addThreadId(threadId);
        renewExpiration();  // 启动续期任务
    }
}

private void renewExpiration() {
    Timeout task = commandExecutor.getConnectionManager().newTimeout(
        timeout -> {
            // 每 internalLockLeaseTime/3 执行一次续期
            renewExpirationAsync(threadId).onComplete((res, e) -> {
                // 续期成功，继续调度下一次
                renewExpiration();  
            });
        }, 
        internalLockLeaseTime / 3,  // 默认 30秒/3 = 10秒
        TimeUnit.MILLISECONDS);
}
```

#### 模块四：锁等待（订阅发布机制）
```java
// 不是自旋，而是通过Redis PubSub等待通知
public void lock(long leaseTime, TimeUnit unit) throws InterruptedException {
    long threadId = Thread.currentThread().getId();
    Long ttl = tryAcquire(leaseTime, unit, threadId);
    
    if (ttl == null) {  // 加锁成功
        return;
    }
    
    // 加锁失败，订阅解锁消息
    CompletableFuture<RedissonLockEntry> future = subscribe(threadId);
    RedissonLockEntry entry = commandExecutor.get(future);
    
    try {
        while (true) {
            ttl = tryAcquire(leaseTime, unit, threadId);
            if (ttl == null) {
                return;
            }
            // 等待ttl时间，或者收到解锁通知
            entry.getLatch().tryAcquire(ttl, TimeUnit.MILLISECONDS);
        }
    } finally {
        unsubscribe(entry, threadId);
    }
}
```
- **优化点**: 不是忙等，而是通过PubSub减少无效请求

### 源码阅读实践任务
- [ ] 本地编译调试Redisson源码
- [ ] 断点调试加锁流程，理解Lua脚本
- [ ] 断点调试解锁流程，理解重入计数
- [ ] 断点调试看门狗续期机制
- [ ] 分析公平锁的实现（队列维护）
- [ ] 理解PubSub机制如何实现高效等待

---

## 第五阶段：架构实践（持续学习）

### 学习目标
- 掌握分布式锁生产环境最佳实践
- 具备性能优化和问题排查能力
- 能够设计复杂场景的锁方案

### 推荐资源

#### 大厂实践分享
- **阿里**: 双十一分布式锁优化实践
- **美团**: 高并发库存扣减方案
- **字节跳动**: 千万QPS下的锁优化
- **京东**: 分布式锁在交易系统的应用

### 架构实践核心内容

#### 一、性能优化策略

**1. 锁粒度优化**
```
❌ 粗粒度锁:
  lock("order");  // 整个订单服务一把锁
  
✅ 细粒度锁:
  lock("order_" + orderId);  // 每个订单一把锁
  
✅ 分段锁:
  lock("inventory_" + productId + "_" + segment);
  // 100个分段，并发提升100倍
```

**2. 锁范围优化**
```
❌ 锁范围太大:
  lock.lock();
  try {
      // 查询库存（耗时100ms）
      // 扣减库存（耗时10ms）  
      // 发送消息（耗时200ms）
  } finally {
      lock.unlock();
  }
  
✅ 锁最小范围:
  // 查询库存（无锁）
  lock.lock();
  try {
      // 扣减库存（仅核心操作加锁）
  } finally {
      lock.unlock();
  }
  // 发送消息（无锁）
```

**3. 无锁化设计**
- **乐观锁**: 版本号、CAS
- **原子操作**: Redis INCR、HINCRBY
- **消息队列**: 串行化处理
- **幂等设计**: 允许多次调用，结果一致

**4. 热点锁优化**
```
方案1: 本地锁 + 分布式锁二级缓存
方案2: 排队机制，请求合并
方案3: 异步化，削峰填谷
方案4: 放弃强一致，接受最终一致
```

#### 二、高可用最佳实践

**锁降级策略**
```
┌─────────────────────────────────────────────────┐
│           分布式锁降级开关                        │
│  降级级别:                                       │
│  1. 正常: 使用分布式锁                           │
│  2. 一级降级: Redis不可用，使用本地锁             │
│  3. 二级降级: 关闭锁，依赖幂等和最终一致           │
└─────────────────────────────────────────────────┘
```

**多机房部署**
- 方案1: 全局锁（跨机房共享）- 一致性好，性能差
- 方案2: 机房独立锁（最终一致）- 性能好，一致性差
- 方案3: 主从锁（主机房持有）- 折中方案

**熔断保护**
- 加锁失败率超过阈值自动熔断
- 快速失败，防止级联故障
- 自动恢复机制

#### 三、问题排查方法论

**常见问题定位**

| 问题现象 | 可能原因 | 排查方向 |
|----------|----------|----------|
| **死锁** | 循环等待、锁未释放 | 检查锁顺序、超时设置、异常处理 |
| **性能差** | 锁粒度太粗、热点锁 | 拆分锁、优化锁范围、无锁化 |
| **锁失效** | 业务执行超时、看门狗失效 | 检查超时时间、续期机制 |
| **数据不一致** | 锁覆盖、主从切换 | fencing token、幂等设计 |
| **惊群效应** | 大量线程等待同一锁 | 公平锁、分段锁、PubSub优化 |

**排查工具**
1. **Redis监控**: BigKey、慢查询、命令执行耗时
2. **链路追踪**: SkyWalking显示加锁等待时间
3. **日志分析**: 关键路径日志、异常堆栈
4. **Arthas**: 线上动态调试、方法耗时统计

**线上应急流程**
```
1. 发现问题 → 监控告警、业务反馈
2. 影响评估 → 影响范围、严重程度
3. 紧急处理 → 降级开关、流量切走
4. 定位根因 → 日志分析、源码排查
5. 修复验证 → 测试环境复现验证
6. 恢复业务 → 逐步恢复流量
7. 复盘总结 → 优化措施、文档沉淀
```

#### 四、监控与告警

**关键指标**
| 指标 | 说明 | 阈值 |
|------|------|------|
| 加锁成功率 | (成功次数/总次数)*100% | > 99.9% |
| 平均加锁耗时 | 从请求到获取锁的时间 | < 10ms |
| 锁持有时间 | 从获取到释放的时间 | < 1s |
| 锁等待队列 | 等待中的线程数 | < 100 |
| 看门狗续期失败率 | 自动续期失败次数 | = 0 |

**告警规则**
- 加锁成功率 < 99% 持续5分钟
- 平均加锁耗时 > 100ms 持续5分钟
- 锁持有时间 > 5s（业务可能卡住）
- 看门狗续期失败 > 0

### 架构实践任务
- [ ] 设计一个电商库存扣减的分布式锁方案（高并发、防超卖）
- [ ] 实现分布式锁监控面板（成功率、耗时、队列长度）
- [ ] 设计分布式锁降级和熔断机制
- [ ] 总结3-5个生产环境踩坑经验
- [ ] 参与开源社区，贡献Lock相关改进

---

## 学习路线图总览

```
第 1-2 周: 理论基础
├── 锁的本质与并发控制
├── ACID/CAP与分布式锁
├── 分布式锁的8个核心特性
├── 经典问题：安全性与主从切换
└── 《Java并发编程实战》《DDIA》

第 3-5 周: 实现方案
├── 数据库锁（悲观/乐观/唯一索引）
├── Redis锁（SET NX PX、Redlock论战）
├── ZooKeeper锁（临时顺序节点+Watch）
├── Etcd锁（Raft+Lease）
└── 五大方案对比选型

第 6-9 周: 框架实战 ⭐ 重点
├── Redisson架构与核心概念
├── 8种锁类型实战（RLock/Fair/ReadWrite...）
├── 看门狗自动续期机制
├── PubSub等待通知机制
├── 性能压测与调优
└── Curator ZooKeeper锁

第 10-13 周: 源码深度
├── RLock加锁Lua脚本分析
├── 解锁与重入计数实现
├── 看门狗续期调度机制
├── 公平锁队列实现
├── PubSub订阅通知机制
└── AQS源码对比学习

第 14 周+: 架构实践
├── 性能优化（粒度/范围/分段/无锁）
├── 高可用（降级/熔断/多机房）
├── 问题排查方法论（常见坑与解决方案）
├── 监控告警体系设计
├── 复杂业务场景方案设计
└── 持续学习与开源贡献
```

---

## 常见面试题汇总

### 基础题（必须掌握）⭐⭐⭐
1. **本地锁与分布式锁的区别？**
   - 提示：跨JVM、网络问题、节点故障、高可用

2. **分布式锁需要具备哪些特性？**
   - 提示：互斥、防死锁、可重入、高性能、高可用

3. **Redis分布式锁的实现原理？**
   - 提示：SET NX PX、Lua脚本、随机值防误解锁

4. **为什么解锁必须用Lua脚本？**
   - 提示：原子性，get和del必须是原子操作

5. **什么是看门狗机制？解决什么问题？**
   - 提示：自动续期、业务执行时间超过锁过期

6. **可重入锁如何实现？**
   - 提示：记录线程ID和重入次数（Hash结构）

7. **公平锁与非公平锁的区别？**
   - 提示：顺序性、性能、饥饿问题

8. **读写锁的适用场景？**
   - 提示：读多写少、读共享写排他

### 进阶题（重点准备）⭐⭐⭐⭐
1. **Redis主从切换时锁不安全的问题如何解决？**
   - 提示：Redlock、fencing token、接受最终一致

2. **Martin Kleppmann与Redis作者关于Redlock的论战？**
   - 提示：系统模型假设、时钟漂移问题、fencing token

3. **如何实现一个带阻塞等待的分布式锁？**
   - 提示：PubSub订阅通知、不是自旋

4. **分布式锁的死锁如何避免？**
   - 提示：超时释放、有序加锁、tryLock超时

5. **惊群效应是什么？如何避免？**
   - 提示：大量线程同时唤醒、分段锁、公平锁

6. **热点锁如何优化？**
   - 提示：分段锁、排队合并、异步化、无锁化

7. **Redis锁与ZooKeeper锁的对比？**
   - 提示：性能vs一致性、复杂度vs维护成本

8. **如何设计分布式锁的监控告警？**
   - 提示：成功率、耗时、持有时间、队列长度

### 高级题（架构师）⭐⭐⭐⭐⭐
1. **如何设计一个高可用、高性能的分布式锁框架？**
   - 提示：分层设计、可扩展、可观测、容错

2. **什么情况下不应该使用分布式锁？**
   - 提示：能不用就不用，业务设计优化优先

3. **无锁化设计有哪些方案？对比优缺点**
   - 提示：乐观锁、原子操作、消息队列、幂等

4. **跨机房场景下分布式锁如何设计？**
   - 提示：全局锁vs机房锁、折中方案、一致性权衡

5. **如何评估分布式锁对系统性能的影响？**
   - 提示：Amdahl定律、锁竞争率、临界区大小

---

## 开源项目推荐

| 项目 | Star | 特点 | 学习价值 |
|------|------|------|----------|
| **Redisson** | 23k+ | 最完善的Java Redis客户端，8种锁 | ⭐⭐⭐⭐⭐ |
| **Apache Curator** | 3k+ | ZooKeeper客户端，分布式锁最佳实践 | ⭐⭐⭐⭐ |
| **Jedis** | 11k+ | 轻量级Redis客户端，基础锁实现 | ⭐⭐⭐ |
| **Spring Integration** | 1.5k+ | Spring生态分布式锁抽象 | ⭐⭐⭐ |
| **ShedLock** | 3k+ | 分布式定时任务锁 | ⭐⭐⭐⭐ |

---

## 实用工具推荐

| 工具 | 用途 | 推荐度 |
|------|------|--------|
| Redisson PRO | 监控、诊断、高级特性 | ⭐⭐⭐⭐⭐ |
| RedisInsight | Redis可视化监控 | ⭐⭐⭐⭐⭐ |
| SkyWalking | 链路追踪、锁耗时分析 | ⭐⭐⭐⭐⭐ |
| Arthas | 线上问题诊断 | ⭐⭐⭐⭐ |
| JMeter/Gatling | 锁性能压测 | ⭐⭐⭐⭐ |

---

## 资源汇总链接

| 资源 | 链接 |
|------|------|
| Redisson官网 | https://redisson.org/ |
| Redisson GitHub | https://github.com/redisson/redisson |
| Redis分布式锁文档 | https://redis.io/topics/distlock |
| Redlock论文论战 | https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html |
| Apache Curator | https://curator.apache.org/ |

---

## 学习建议

### 时间规划
- **快速入门**: 1周（理论+Redis锁基础）
- **系统掌握**: 2-3个月（完成前四个阶段）
- **架构师级别**: 4个月+（生产实践+源码深度）

### 学习方法
1. **原理先行**: 理解为什么，而不只是怎么做
2. **动手实践**: 每个方案都写代码验证
3. **源码阅读**: 优秀框架的源码是最好的老师
4. **性能对比**: 用数据说话，不要凭感觉
5. **踩坑总结**: 记录每个遇到的问题和解决方案

### 架构师思维
```
能用本地锁就不用分布式锁
能用乐观锁就不用悲观锁
能无锁化就不要加锁
能细粒度就不要粗粒度
能短时间持有就不要长时间持有
```

---

## 最后提醒

分布式锁是**典型的架构权衡问题**:

1. **没有完美的锁**: 一致性、性能、可用性三者不可兼得
2. **业务优先**: 能通过业务设计避免的锁就不要用
3. **可观测性**: 没有监控的锁就是黑盒
4. **容错设计**: 锁迟早会出问题，想好降级方案
5. **简单为王**: 不要过度设计，简单方案能解决就不要复杂

**祝你在分布式锁的学习道路上不断精进，成为高并发架构专家！** 🚀
