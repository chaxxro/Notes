# Redis 笔记补充 TODO

> 本文件用于跟踪 Redis 笔记复习时发现的遗漏点，按优先级分类，逐项完成后打勾。
> 优先级：🔴 高（生产准入/上线必踩）｜🟠 中（调优+面试）｜🟡 低（视业务规模）

---

## 一、内容纠错（准确性更新）

- [ ] **radix-tree 笔记补充**
  - 补充 radix-tree（基数树/压缩前缀树）数据结构笔记，包括结构定义、插入/查找流程、在 Redis 中的应用场景（Stream 底层实现）

---

## 二、🔴 高优先级（完全遗漏，生产必配/必踩）

### 安全与权限
- [ ] **3. Redis 6.0 ACL**：`ACL SETUSER`、命令/键权限、密码隔离
- [ ] **4. 认证与加固**：`requirepass`/`AUTH`、`rename-command`（禁用 `FLUSHALL`/`KEYS`/`CONFIG`）、`bind`/`protected-mode`
- [ ] **5. TLS 加密连接**：Redis 6+ `tls-port`（合规场景）

### 客户端连接与监控排查
- [ ] **6. CLIENT 系列**：`CLIENT LIST/KILL/PAUSE/GETNAME/SETNAME/TRACKING`（排查慢连接、缓冲区占用）
- [ ] **7. 连接泄漏防护**：`maxclients`/`timeout`/`tcp-keepalive`，`max number of clients reached` 故障
- [ ] **8. SLOWLOG 配置**：`slowlog-log-slower-than`、`slowlog-max-len`
- [ ] **9. INFO 各模块梳理**：`memory`(碎片/峰值)、`stats`(命中率/淘汰/过期/`latest_fork_usec`)、`persistence`、`replication`、`cpu`、`clients`、`cluster`、`keyspace`

### 集群运维与故障处理
- [ ] **10. 集群伸缩运维**：`CLUSTER MEET/ADDSLOTS/FAILOVER`、resharding、`redis-cli --cluster` 工具
- [x] **11. CROSSSLOT 错误**：集群下 MGET/MSET/DEL/事务/Lua 多 key 跨槽报错，需 hashtag
- [x] **12. 脑裂与数据丢失防护**：`min-replicas-to-write`+`min-replicas-max-lag`、`WAIT` 命令
- [x] **13. 集群可用性配置**：`cluster-node-timeout`、`cluster-require-full-coverage`
- [ ] **14. 集群规模经验**：16384 槽、官方建议 ≤1000 节点、`repl_backlog_size` 调优经验值

### 数据迁移与容灾
- [ ] **15. 备份/恢复实战**：RDB/AOF 文件拷贝备份、恢复流程、`stop-writes-on-bgsave-error`
- [ ] **16. 数据迁移工具**：`MIGRATE`、`redis-shake`、跨集群/云上迁移

---

## 三、🟠 中优先级（新特性/偏浅考点）

- [ ] **17. Client-side caching / Tracking（Redis 6）**：服务端通知客户端本地缓存失效
- [ ] **18. Redis Functions（Redis 7）**：`FUNCTION LOAD`，可复制/可持久化，取代 Lua 的更优方案
- [ ] **19. Lua 脚本机制展开**：`EVAL/EVALSHA/SCRIPT LOAD`、脚本复制、超时(`lua-time-limit`)、集群下需 hashtag
- [ ] **22. LRU/LFU 抽样参数**：`maxmemory-samples`（默认 5，权衡精度与 CPU）
- [ ] **23. AOF 防阻塞配置**：`no-appendfsync-on-rewrite`、`aof-rewrite-incremental-fsync`、`rdb-save-incremental-fsync`
- [ ] **24. 异步删除默认开关**：`lazyfree-lazy-eviction/expire/server-del/user-del`
- [ ] **25. 过期删除细节**：`activeExpireCycle` 抽样机制、lazy expire、CPU 尖刺
- [ ] **26. 客户端库实践**：Jedis/Lettuce/Redisson 区别、连接池配置

---

## 四、🟡 低优先级

- [ ] **27. 多级缓存架构**：Redis + 本地缓存(Caffeine/Guava) + 一致性
- [ ] **28. Redis 8.0 / Module 扩展**：RediSearch、RedisJSON、RedisTimeSeries 作为能力边界

---

## 进度记录

| 日期 | 完成项 | 备注 |
|------|--------|------|
| 2026-08-24 | 第1、20、21项 | 底层编码方式复习中已覆盖（listpack/skiplist/intset） |
| 2026-08-25 | 第2、11、12、13项 | AOF混合持久化开关已在RDB.md补充；CROSSSLOT已在切片集群补充；脑裂防护已在哨兵集群补充；集群可用性配置已在切片集群补充 |
