# Redis 学习指南

> 从入门到精通的 Redis 学习路径

```
初级 (入门) → 中级 (进阶) → 高级 (深入) → 专家 (架构)
     ↓           ↓           ↓           ↓
  基础操作    性能优化    源码分析    大规模部署
```

---

## 当前主流版本

**Redis 7.x 系列** 是当前推荐使用的稳定版本
- Redis 7.2.x - 最新稳定分支 (推荐生产环境使用)
- Redis 7.0.x - 长期支持版本

**为什么选择 7.x:**
- 支持 Redis Functions (函数)
- 改进的持久化性能
- 更好的集群功能
- ACL 增强安全性
- 更高效的内存管理

---

## 第一阶段：初级入门 (1-2周)

### 学习目标
- 理解 Redis 是什么
- 掌握基本安装和配置
- 熟悉 5 种基础数据结构
- 学会常用命令

### 推荐资源

#### 1. 官方入门教程
- **Redis 官方文档** - https://redis.io/docs/
- **Redis 交互式教程** - https://try.redis.io/
  - ⭐ 难度: ★☆☆☆☆
  - ⏱️ 时间: 2-3 小时
  - 💡 优势: 边学边练，无需安装

#### 2. 视频教程
- **B站 - 尚硅谷 Redis 教程**
  - ⭐ 难度: ★☆☆☆☆
  - ⏱️ 时间: 10-15 小时
  - 💡 优势: 中文讲解，案例丰富

#### 3. 入门书籍
- **《Redis入门指南》** - 李子骅
  - ⭐ 难度: ★☆☆☆☆
  - ⏱️ 时间: 1 周
  - 💡 优势: 适合零基础，中文友好

### 实践任务
- [ ] 安装 Redis 7.x (Docker 或本地)
- [ ] 练习 String、Hash、List、Set、ZSet 操作
- [ ] 实现一个简单的缓存功能
- [ ] 使用 Redis 做一个简单的计数器

---

## 第二阶段：中级进阶 (3-4周)

### 学习目标
- 理解 Redis 持久化机制
- 掌握事务和 Lua 脚本
- 了解主从复制
- 性能调优基础

### 推荐资源

#### 1. 核心书籍
- **《Redis实战》** - Josiah L. Carlson
  - ⭐ 难度: ★★☆☆☆
  - ⏱️ 时间: 2-3 周
  - 💡 优势: 实战案例多，覆盖常见应用场景

- **《Redis开发与运维》** - 付磊 等
  - ⭐ 难度: ★★☆☆☆
  - ⏱️ 时间: 2 周
  - 💡 优势: 面向中文开发环境，运维视角

#### 2. 在线课程
- **Redis University** - https://university.redis.com/
  - ⭐ 难度: ★★☆☆☆
  - ⏱️ 时间: 8-12 小时
  - 💡 优势: 官方认证，免费课程

#### 3. 文档资源
- **Redis 持久化文档** - https://redis.io/docs/manual/persistence/
- **Redis 复制文档** - https://redis.io/docs/manual/replication/

### 重点学习内容
- **持久化**: RDB vs AOF，混合持久化
- **事务**: MULTI/EXEC，乐观锁
- **Lua 脚本**: EVAL，原子操作
- **主从复制**: 主从切换，读写分离

### 实践任务
- [ ] 配置 RDB 和 AOF 持久化
- [ ] 实现主从复制环境
- [ ] 使用 Lua 脚本实现原子操作
- [ ] 分析 Redis 慢查询日志
- [ ] 实现 Redis 分布式锁

---

## 第三阶段：高级深入 (1-2个月)

### 学习目标
- 掌握 Redis 集群
- 深入理解内部实现
- 性能优化和问题排查
- Redis Stack 高级特性

### 推荐资源

#### 1. 深度书籍
- **《Redis设计与实现》** - 黄健宏
  - ⭐ 难度: ★★★★☆
  - ⏱️ 时间: 3-4 周
  - 💡 优势: 深入源码级别理解，必读经典

- **《Redis 5设计与源码分析》** - 陈屹 等
  - ⭐ 难度: ★★★★☆
  - ⏱️ 时间: 4 周
  - 💡 优势: 源码详细分析，适合想深入底层

#### 2. 高级文档
- **Redis 集群教程** - https://redis.io/docs/manual/scaling/
- **Redis Functions** - https://redis.io/docs/manual/programmability/
- **Redis 性能调优指南** - https://redis.io/topics/latency

#### 3. 进阶文章
- **Redis 延迟问题排查** - 官方博客
- **Redis 内存优化** - 最佳实践
- **Redis 慢查询分析** - 生产环境经验

### 重点学习内容
- **集群**: Redis Cluster，Sentinel，分片原理
- **内存管理**: 对象编码，内存碎片，淘汰策略
- **性能优化**: 网络优化，命令优化，硬件调优
- **问题排查**: 延迟分析，内存泄漏，CPU 飙高

### 实践任务
- [ ] 搭建 Redis Cluster 环境
- [ ] 使用 Sentinel 实现高可用
- [ ] 分析 Redis 内存使用情况
- [ ] 排查和解决 Redis 性能问题
- [ ] 实现 Redis 消息队列

---

## 第四阶段：专家架构 (持续学习)

### 学习目标
- 大规模 Redis 架构设计
- Redis 与其他系统的集成
- 自定义 Redis 模块
- Redis 在生产环境的最佳实践

### 推荐资源

#### 1. 架构书籍
- **《Redis核心原理与实践》** - 钱文品
  - ⭐ 难度: ★★★★★
  - ⏱️ 时间: 4-6 周
  - 💡 优势: 结合生产实践，架构视角

#### 2. 社区资源
- **Redis 官方博客** - https://redis.com/blog/
- **Redis Modules** - https://redis.io/resources/modules/
- **Awesome Redis** - https://github.com/qiangmzsx/Redis-reading

#### 3. 会议和演讲
- **RedisConf** - 官方年度会议视频
- **各技术大会 Redis 专题演讲**
- **大厂 Redis 实践分享** (阿里、腾讯、美团等)

### 重点学习内容
- **架构模式**: 多级缓存，缓存预热，缓存击穿/穿透/雪崩
- **集群扩展**: 跨机房部署，混合云架构
- **高级特性**: Redis Streams，Search，JSON，TimeSeries
- **自定义开发**: Redis Modules，C 扩展开发

### 实践任务
- [ ] 设计多级缓存架构
- [ ] 实现跨机房 Redis 部署
- [ ] 开发 Redis 自定义模块
- [ ] 使用 Redis Stack 高级特性
- [ ] 参与 Redis 开源社区

---

## 学习路线图总览

```
第 1-2 周: 入门
├── 安装配置
├── 基础数据结构
└── 常用命令

第 3-6 周: 进阶
├── 持久化机制
├── 事务与 Lua
├── 主从复制
└── 《Redis实战》

第 7-14 周: 深入
├── 集群架构
├── 源码分析
├── 性能优化
└── 《Redis设计与实现》

第 15 周+: 架构
├── 大规模部署
├── 高级特性
├── 模块开发
└── 持续学习
```

---

## 实用工具推荐

| 工具 | 用途 | 推荐度 |
|------|------|--------|
| redis-cli | 命令行工具 | ⭐⭐⭐⭐⭐ |
| RedisInsight | 图形化管理界面 | ⭐⭐⭐⭐⭐ |
| redis-benchmark | 性能测试 | ⭐⭐⭐⭐ |
| RDBTools | RDB 文件分析 | ⭐⭐⭐⭐ |
| redis-rdb-cli | RDB 文件查看 | ⭐⭐⭐ |

---

## 注意事项

1. **版本选择**: 生产环境建议使用 7.2.x 或更高版本
2. **实践为主**: 每个阶段都要动手实践
3. **循序渐进**: 不要跳过基础知识直接深入
4. **关注官方**: 官方文档是最权威的资料
5. **社区参与**: 关注 Redis GitHub、论坛、邮件列表

---

## 资源汇总链接

- 官方网站: https://redis.io/
- 官方文档: https://redis.io/docs/
- GitHub: https://github.com/redis/redis
- Redis University: https://university.redis.com/
- 下载地址: https://redis.io/download

---

**祝你学习愉快，成为 Redis 专家！** 🚀