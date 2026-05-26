# Java并发编程学习指南

## 学习路线总览

```
基础入门 → 核心必读 → 进阶深入 → 实战应用 → 面试准备
```

**预计总时长**: 3-6个月（每周10-15小时）

---

## 第一阶段：基础入门（2-3周）

### 目标
理解并发基本概念，建立正确的并发思维

### 1. 入门书籍

#### 《Java并发编程：核心方法与框架》
- **作者**: 文伟 等
- **出版**: 2020年
- **难度**: ⭐⭐
- **推荐理由**: 知识点清晰，案例丰富，适合入门
- **核心内容**:
  - 并发编程基础概念
  - 线程与进程
  - 线程生命周期
  - 基本的线程操作
- **预计时间**: 1周

#### 《图解Java多线程设计模式》
- **作者**: 结城浩
- **出版**: 2017年（中文版）
- **难度**: ⭐⭐
- **推荐理由**: 用图解方式讲解多线程模式，易于理解
- **核心内容**:
  - 12种多线程设计模式
  - 可视化理解并发问题
  - 实际应用场景
- **预计时间**: 1周

### 2. 在线资源

#### Oracle官方教程
- **链接**: [The Java™ Tutorials - Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/)
- **特点**: 权威、免费、持续更新
- **重点章节**:
  - Processes and Threads
  - Thread Objects
  - Synchronization
  - Immutable Objects

#### 极客时间课程
- **课程**: 《Java并发编程实战》
- **讲师**: 王宝令（前京东架构师）
- **特点**: 视频课程，配套练习
- **预计时间**: 1周

### 3. 核心概念清单
完成本阶段后，应该理解：
- [ ] 什么是线程？什么是进程？
- [ ] 创建线程的几种方式
- [ ] 线程生命周期（6种状态）
- [ ] 什么是线程安全问题？
- [ ] synchronized 的基本用法

---

## 第二阶段：核心必读（4-6周）

### 目标
深入理解Java并发核心机制，掌握JUC工具包

### 1. 必读书籍（权威经典）

#### 《Java并发编程实战》⭐⭐⭐⭐⭐
- **作者**: Brian Goetz 等
- **出版**: 2006年（经典，仍是领域圣经）
- **难度**: ⭐⭐⭐⭐
- **地位**: Java并发编程的权威教材，被公认为必读神书
- **核心内容**:
  - **第一部分：基础**
    - 第2章：线程安全性
    - 第3章：对象的共享
    - 第4章：对象组合
  - **第二部分：并发实战**
    - 第5章：基础构建模块
    - 第6章：任务执行
    - 第7章：取消与关闭
    - 第8章：线程池的使用
  - **第三部分：高级**
    - 第9章：图形用户界面应用程序
    - 第10章：避免活跃性危险
    - 第11章：性能与可伸缩性
    - 第12章：并发程序的测试
- **预计时间**: 3-4周
- **学习建议**:
  - 每章都要跟着写代码验证
  - 第6-8章是重点，重点掌握线程池
  - 配合JDK源码阅读

#### 《Java并发编程的艺术》⭐⭐⭐⭐⭐
- **作者**: 方腾飞 等（阿里技术专家）
- **出版**: 2015年
- **难度**: ⭐⭐⭐⭐
- **地位**: 国内Java并发权威著作，深入JDK源码
- **核心内容**:
  - 第1章：并发编程的挑战
  - 第2章：Java并发机制的底层实现原理
  - 第3章：Java内存模型
  - 第4章：Java并发编程基础
  - 第5章：Java中的锁
  - 第6章：Java并发容器和框架
  - 第7章：Java中的13个原子操作类
  - 第8章：Java中的并发工具类
  - 第9章：Java中的线程池
  - 第10章：Executor框架
  - 第11章：Java并发编程实践
- **预计时间**: 2-3周
- **学习建议**:
  - 重点看第2、3、5、9章
  - AQS源码要仔细看
  - 与《Java并发编程实战》交叉学习

### 2. JDK源码学习

#### java.util.concurrent (JUC) 源码
- **学习顺序**:
  1. 基础接口：`Executor`, `ExecutorService`, `Future`
  2. 原子类：`AtomicInteger`, `AtomicReference`
  3. 锁：`ReentrantLock`, `ReentrantReadWriteLock`
  4. 同步器：`AQS` (AbstractQueuedSynchronizer)
  5. 容器：`ConcurrentHashMap`, `CopyOnWriteArrayList`
  6. 工具类：`CountDownLatch`, `CyclicBarrier`, `Semaphore`
  7. 队列：`ArrayBlockingQueue`, `LinkedBlockingQueue`
  8. 线程池：`ThreadPoolExecutor`, `ForkJoinPool`

- **源码阅读资源**:
  - OpenJDK 源码：https://openjdk.org/groups/hotspot/docs/
  - JDK 源码在线阅读：https://github.com/openjdk/jdk

### 3. 核心知识点清单
完成本阶段后，应该掌握：
- [ ] Java内存模型（JMM）
- [ ] happens-before 规则
- [ ] volatile 的原理和使用场景
- [ ] synchronized 的原理（偏向锁/轻量级锁/重量级锁）
- [ ] ReentrantLock 的使用和原理
- [ ] AQS 核心原理
- [ ] ConcurrentHashMap 的实现原理
- [ ] 线程池的7个参数和拒绝策略
- [ ] 原子类的原理（CAS + volatile）

---

## 第三阶段：进阶深入（4-6周）

### 目标
理解并发在JVM层面的实现，掌握高级并发模式

### 1. JVM层面的并发

#### 《深入理解Java虚拟机 第3版》
- **作者**: 周志明
- **出版**: 2019年
- **相关章节**:
  - **第12章：Java内存模型与线程**
    - Java内存模型
    - 线程
    - 线程安全与锁优化
  - **第13章：线程安全与锁优化**
    - 锁优化
    - 无锁
    - 并发编程实践
- **预计时间**: 1-2周
- **学习建议**:
  - 重点理解JMM如何保证可见性、原子性、有序性
  - 理解锁优化的原理（锁消除、锁粗化、偏向锁、轻量级锁）

### 2. 高级并发模式

#### 《Java高并发程序设计》
- **作者**: 葛一鸣
- **出版**: 2021年
- **难度**: ⭐⭐⭐⭐
- **核心内容**:
  - 高并发编程挑战
  - 锁的深度解析
  - 并发编程实战案例
  - 性能调优技巧
- **预计时间**: 2-3周

#### 《深入理解Java虚拟机：JVM高级特性与最佳实践（第3版）》
- **作者**: 周志明
- **出版**: 2019年
- **补充**: JVM层面的并发优化

### 3. 响应式编程

#### 《Reactive Programming with Java》
- **作者**: Rahul Srivastava 等
- **出版**: 2022年
- **难度**: ⭐⭐⭐⭐
- **核心内容**:
  - Reactive Streams 规范
  - Project Reactor
  - 响应式编程模式
- **预计时间**: 1-2周

### 4. 新特性学习

#### Java 17+ 新并发特性
- **虚拟线程 (Virtual Threads)** - Java 21
- **结构化并发 (Structured Concurrency)** - Java 21
- **Scoped Values** - Java 21 预览

**学习资源**:
- Oracle JEP文档：https://openjdk.org/jeps/8289326 (Virtual Threads)
- JDK 21 Release Notes

### 5. 进阶知识点清单
完成本阶段后，应该理解：
- [ ] 锁的优化原理（偏向锁、轻量级锁、重量级锁）
- [ ] 对象头与Mark Word
- [ ] 锁消除、锁粗化
- [ ] 伪共享与缓存行
- [ ] 虚拟线程的原理和使用
- [ ] 响应式编程概念
- [ ] 并发性能分析方法

---

## 第四阶段：实战应用（持续）

### 目标
通过实际项目巩固并发知识，解决真实问题

### 1. 开源项目学习

#### Netty（网络并发框架）
- **官网**: https://netty.io/
- **源码**: https://github.com/netty/netty
- **学习重点**:
  - EventLoop 模型
  - NIO 线程模型
  - 异步非阻塞设计
- **预计时间**: 2-3周

#### Disruptor（高性能队列）
- **官网**: https://lmax-exchange.github.io/disruptor/
- **源码**: https://github.com/LMAX-Exchange/disruptor
- **学习重点**:
  - RingBuffer 设计
  - 无锁算法
  - 内存屏障应用
- **预计时间**: 1-2周

#### Apache ShardingSphere
- **官网**: https://shardingsphere.apache.org/
- **学习重点**:
  - 分布式事务
  - 并发控制
- **预计时间**: 2-3周

### 2. 项目实战建议

#### 实战项目1：高并发缓存系统
- **需求**: 实现一个支持高并发的本地缓存
- **技术点**:
  - ConcurrentHashMap 使用
  - 读写锁应用
  - 缓存击穿/穿透/雪崩处理
- **预计时间**: 2周

#### 实战项目2：异步任务调度平台
- **需求**: 实现一个分布式任务调度系统
- **技术点**:
  - 线程池定制
  - 异步编程（CompletableFuture）
  - 任务队列设计
- **预计时间**: 3周

#### 实战项目3：秒杀系统
- **需求**: 模拟秒杀场景
- **技术点**:
  - 限流（Semaphore）
  - 分布式锁
  - 库存扣减
- **预计时间**: 2周

### 3. 性能调优

#### 工具推荐
- **JProfiler**: JVM性能分析
- **Arthas**: 阿里开源的Java诊断工具
- **JConsole**: JDK自带监控工具
- **VisualVM**: JDK自带性能分析工具
- **JMH**: Java Microbenchmark Harness

#### 调优方向
- [ ] 线程池参数调优
- [ ] 锁竞争分析
- [ ] GC调优（G1CMSZGC）
- [ ] 堆外内存使用
- [ ] CPU使用率优化

---

## 第五阶段：面试准备（2-3周）

### 目标
掌握面试常见并发问题，能深入讲解原理

### 1. 面试题库

#### 基础题
1. 什么是线程？什么是进程？区别是什么？
2. 创建线程的几种方式，各有什么优缺点？
3. 线程的生命周期有哪些状态？
4. 什么是线程安全？如何实现线程安全？
5. synchronized 和 ReentrantLock 的区别？
6. volatile 关键字的作用？
7. 什么是死锁？如何避免？
8. 什么是乐观锁和悲观锁？

#### 进阶题
1. 深入理解 synchronized（偏向锁、轻量级锁、重量级锁）
2. AQS 的核心原理？
3. ConcurrentHashMap 的实现原理（1.7 vs 1.8）
4. 线程池的7个参数及拒绝策略？
5. ThreadLocal 的原理和使用场景？
6. CountDownLatch、CyclicBarrier、Semaphore 的区别？
7. CAS 的原理？ABA 问题如何解决？
8. 伪共享是什么？如何解决？

#### 高级题
1. Java 内存模型（JMM）深度理解
2. happens-before 规则详解
3. 虚拟线程（Virtual Thread）的原理和适用场景
4. ForkJoinPool 的工作窃取算法
5. 分布式锁的实现方案
6. 如何排查并发问题？

### 2. 面试准备书籍

#### 《Java并发编程之美》
- **作者**: 翟陆续 等
- **出版**: 2021年
- **特点**: 包含大量面试题和源码解析
- **预计时间**: 1-2周

#### 《Java并发编程实战精讲》
- **作者**: 汪文君
- **出版**: 2022年
- **特点**: 结合面试场景讲解
- **预计时间**: 1-2周

---

## 推荐资源汇总

### 书籍清单

| 书名 | 作者 | 出版年 | 难度 | 类型 | 必读 |
|------|------|--------|------|------|------|
| Java并发编程实战 | Brian Goetz | 2006 | ⭐⭐⭐⭐ | 经典 | ✅ |
| Java并发编程的艺术 | 方腾飞 | 2015 | ⭐⭐⭐⭐ | 权威 | ✅ |
| 深入理解Java虚拟机 第3版 | 周志明 | 2019 | ⭐⭐⭐⭐ | JVM | ✅ |
| Java并发编程之美 | 翟陆续 | 2021 | ⭐⭐⭐ | 面试 | |
| Java高并发程序设计 | 葛一鸣 | 2021 | ⭐⭐⭐⭐ | 实战 | |
| 图解Java多线程设计模式 | 结城浩 | 2017 | ⭐⭐ | 入门 | |
| Java并发编程：核心方法与框架 | 文伟 | 2020 | ⭐⭐ | 入门 | |
| Reactive Programming with Java | Rahul Srivastava | 2022 | ⭐⭐⭐⭐ | 响应式 | |

### 在线资源

#### 官方文档
- Oracle Java Tutorials - Concurrency: https://docs.oracle.com/javase/tutorial/essential/concurrency/
- JUC Package Summary: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html
- OpenJDK JEP文档: https://openjdk.org/jeps/

#### 优质博客
- Martin Fowler (并发相关文章): https://martinfowler.com/
- 极客时间 - 王宝令专栏: 《Java并发编程实战》
- InfoQ - 架构师专栏
- 知乎 - Java并发话题

#### 视频课程
- 慕课网 - Java并发编程实战
- 网易云课堂 - 并发编程核心原理
- B站 - 尚硅谷 Java并发编程

#### 开源项目
- OpenJDK: https://openjdk.org/
- Netty: https://github.com/netty/netty
- Disruptor: https://github.com/LMAX-Exchange/disruptor
- Apache ShardingSphere: https://shardingsphere.apache.org/

---

## 学习建议

### 时间规划

**快速版（3个月）**:
- 第1个月：第一阶段 + 第二阶段基础
- 第2个月：第二阶段核心 + 第三阶段基础
- 第3个月：第三阶段进阶 + 实战

**完整版（6个月）**:
- 按上述各阶段时间执行，深入每个知识点

### 学习方法

1. **理论 + 实践结合**
   - 读完一个知识点，立即写代码验证
   - 每个知识点至少写一个demo

2. **源码阅读**
   - 不要只看文档，要看源码
   - 用IDE调试源码执行流程
   - 画图理解核心逻辑

3. **输出倒逼输入**
   - 写技术博客总结
   - 做技术分享
   - 参与开源项目讨论

4. **问题驱动**
   - 带着问题去学习
   - 结合实际工作中的并发问题

### 常见误区

❌ **不要只看不用** - 并发编程必须实践
❌ **不要迷信框架** - 理解底层原理更重要
❌ **不要过早优化** - 先正确，再优化
❌ **不要忽视JMM** - 很多问题源于JMM理解不足

### 学习检验

完成学习后，检验自己是否掌握：

**基础检验**：
- 能解释线程安全的原因
- 能正确使用synchronized和ReentrantLock
- 能配置合适的线程池参数

**进阶检验**：
- 能阅读JUC源码
- 能分析死锁、活锁问题
- 能进行并发性能调优

**高级检验**：
- 能设计高并发系统
- 能解决生产环境的并发bug
- 能进行并发相关技术选型

---

## 最后提醒

1. **持续学习**: Java并发领域在不断发展（如虚拟线程），保持关注
2. **实践为王**: 理论再好，不实践等于零
3. **深入原理**: 不要只会用API，要理解背后的原理
4. **循序渐进**: 不要急于求成，打好基础最重要

祝你在Java并发编程之路上不断精进！