# Amazon Builders' Library 深度学习笔记

> 系统性精读 Amazon Builders' Library 全部 **23 篇核心文章**，结合 **Java 微服务 / 云原生 / 交易订单系统 / 大流量票价搜索系统** 场景做深度拆解与实战落地。

## 学习路线与进度

### 阶段一：分布式系统心智模型与基础韧性（5 篇）
- [ ] 01. [分布式系统相关挑战](./01-challenges-with-distributed-systems.md)（[原文](./originals/01-challenges-with-distributed-systems.md)）— *进行中*
- [ ] 02. 超时、重试和抖动回退（Timeouts, retries, and backoff with jitter）
- [ ] 03. 使用幂等 API 确保重试安全（Making retries safe with idempotent APIs）
- [ ] 04. 缓存挑战和策略（Caching challenges and strategies）
- [ ] 05. 避免在分布式系统中回退（Avoiding fallback in distributed systems）

### 阶段二：过载保护、队列管理与反压机制（5 篇）
- [ ] 06. 午餐高峰的韧性经验教训（Resilience lessons from the lunch rush）
- [ ] 07. 通过卸除负载来避免过载（Using load shedding to avoid overload）
- [ ] 08. 避免无法克服的队列积压（Avoiding insurmountable queue backlogs）
- [ ] 09. 通过控制小型服务来避免分布式系统中的过载（Putting the smaller service in control）
- [ ] 10. 多租户系统的公平性（Fairness in multi-tenant systems）

### 阶段三：故障隔离、高可用与静态稳定性（7 篇）
- [ ] 11. 使用依赖隔离来遏制并发过载（Dependency isolation）
- [ ] 12. 最大限度地减少分布式系统中的关联性故障（Minimizing correlated failures）
- [ ] 13. 实施运行状况检查（Implementing health checks）
- [ ] 14. 分布式系统中的领导选举（Leader election in distributed systems）
- [ ] 15. 使用随机分片进行工作负载隔离（Workload isolation using shuffle sharding）
- [ ] 16. 使用可用区的静态稳定性（Static stability using Availability Zones）
- [ ] 17. 可靠性、持续工作和一杯美味的咖啡（Reliability and constant work）

### 阶段四：可观测性与生产运营（2 篇）
- [ ] 18. 检测分布式系统以获得运营可见性（Instrumenting distributed systems）
- [ ] 19. 构建控制面板以获取操作可见性（Building dashboards for operational visibility）

### 阶段五：持续交付与零中断部署（4 篇）
- [ ] 20. 采用持续交付，加速交付进度（Going faster with continuous delivery）
- [ ] 21. 我的 CI/CD 管道就是我的发布队长（My CI/CD pipeline is my release captain）
- [ ] 22. 自动实现无需干预的安全部署（Automating safe, hands-off deployments）
- [ ] 23. 确保部署期间安全回滚（Ensuring rollback safety during deployments）
