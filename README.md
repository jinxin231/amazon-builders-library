# Amazon Builders' Library 深度学习笔记

> 系统性精读 Amazon Builders' Library 全部 **23 篇核心文章**，结合 **Java 微服务 / 云原生 / 交易订单系统 / 大流量票价搜索系统** 场景做深度拆解与实战落地。

- **Kindle 全中文电子书合集（全部 23 篇原文）**：[Amazon-Builders-Library-Collection.epub](./Amazon-Builders-Library-Collection.epub)（14 篇 AWS 官方中文版 + 9 篇官方英文原版全文中文精译，按下方 5 阶段顺序编排）

## 学习路线与进度

### 阶段一：分布式系统心智模型与基础韧性（5 篇）
- [ ] 01. [分布式系统相关挑战](./01-challenges-with-distributed-systems.md)（[原文·官方中文](./originals/01-challenges-with-distributed-systems.md)）— *进行中*
- [ ] 02. 超时、重试和抖动回退（[原文·官方中文](./originals/02-timeouts-retries-and-backoff-with-jitter.md)）
- [ ] 03. 使用幂等 API 确保重试安全（[原文·中文译本](./originals/03-making-retries-safe-with-idempotent-apis.md)）
- [ ] 04. 缓存挑战和策略（[原文·中文译本](./originals/04-caching-challenges-and-strategies.md)）
- [ ] 05. 避免在分布式系统中回退（[原文·官方中文](./originals/05-avoiding-fallback-in-distributed-systems.md)）

### 阶段二：过载保护、队列管理与反压机制（5 篇）
- [ ] 06. 午餐高峰的韧性经验教训（[原文·中文译本](./originals/06-resilience-lessons-from-the-lunch-rush.md)）
- [ ] 07. 通过卸除负载来避免过载（[原文·官方中文](./originals/07-using-load-shedding-to-avoid-overload.md)）
- [ ] 08. 避免无法克服的队列积压（[原文·官方中文](./originals/08-avoiding-insurmountable-queue-backlogs.md)）
- [ ] 09. 通过控制小型服务来避免分布式系统中的过载（[原文·中文译本](./originals/09-avoiding-overload-in-distributed-systems-by-putting-the-smaller-service-in-control.md)）
- [ ] 10. 多租户系统的公平性（[原文·中文译本](./originals/10-fairness-in-multi-tenant-systems.md)）

### 阶段三：故障隔离、高可用与静态稳定性（7 篇）
- [ ] 11. 使用依赖隔离来遏制并发过载（[原文·中文译本](./originals/11-dependency-isolation.md)）
- [ ] 12. 最大限度地减少分布式系统中的关联性故障（[原文·中文译本](./originals/12-minimizing-correlated-failures-in-distributed-systems.md)）
- [ ] 13. 实施运行状况检查（[原文·官方中文](./originals/13-implementing-health-checks.md)）
- [ ] 14. 分布式系统中的领导选举（[原文·官方中文](./originals/14-leader-election-in-distributed-systems.md)）
- [ ] 15. 使用随机分片进行工作负载隔离（[原文·官方中文](./originals/15-workload-isolation-using-shuffle-sharding.md)）
- [ ] 16. 使用可用区的静态稳定性（[原文·官方中文](./originals/16-static-stability-using-availability-zones.md)）
- [ ] 17. 可靠性、持续工作和一杯美味的咖啡（[原文·中文译本](./originals/17-reliability-and-constant-work.md)）

### 阶段四：可观测性与生产运营（2 篇）
- [ ] 18. 检测分布式系统以获得运营可见性（[原文·官方中文](./originals/18-instrumenting-distributed-systems-for-operational-visibility.md)）
- [ ] 19. 构建控制面板以获取操作可见性（[原文·官方中文](./originals/19-building-dashboards-for-operational-visibility.md)）

### 阶段五：持续交付与零中断部署（4 篇）
- [ ] 20. 采用持续交付，加速交付进度（[原文·官方中文](./originals/20-going-faster-with-continuous-delivery.md)）
- [ ] 21. 我的 CI/CD 管道就是我的发布队长（[原文·中文译本](./originals/21-cicd-pipeline.md)）
- [ ] 22. 自动实现无需干预的安全部署（[原文·官方中文](./originals/22-automating-safe-hands-off-deployments.md)）
- [ ] 23. 确保部署期间安全回滚（[原文·官方中文](./originals/23-ensuring-rollback-safety-during-deployments.md)）
