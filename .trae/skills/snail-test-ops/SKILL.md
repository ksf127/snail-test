---
name: snail-test-ops
description: snail-test 综合实验仓库的专属操作手册，覆盖 company 微服务底座、trade-journal、arch-learning 三阶段学习工程与 company-web 的结构、端口、启动和测试命令。当在此仓库启动环境、跑测试、查端口或做变更后验证时使用。不用于通用代码规范审查。
---

# snail-test 项目操作手册

## 仓库结构
- 根 POM 聚合：`company-bom`、`company-parent`、`company-common`、`company-starters`、`company-api`、`company-services`、`trade-journal`、`arch-learning`。
- `company-*` 与 `company` 仓库同源：微服务底座（gateway/auth/system/order/user/demo01~10）与其前端 `company-web/`（npm workspaces + Module Federation）。`company-starters` 额外含 `company-lock-starter`、`company-threadpool-starter`。
- `trade-journal/`：交易复盘模块，内嵌在本仓库里，端口 8205，默认库 `trade_journal`（MySQL，root/root）。
- `arch-learning/`：三阶段独立学习工程，不接 Nacos、默认内存实现：`phase1-service`（8201，多线程+设计模式，虚拟线程需 JDK 21）、`phase2-service`（8202，缓存/中间件/锁）、`phase3-shortlink-service`（8203，百万 QPS 短链）、`phase3-mall-service`（8204，商城+分布式事务）、`arch-learning-benchmark`（JMH）。
- 其他目录：`docs/`（公司底座文档 + 交易复盘与股票复盘文档）、`account-auth-design/`（设计文档 HTML，未入库）。
- 注意：`README.md` 仍是 company 底座的说明，未覆盖 trade-journal 与 arch-learning。

## 端口与默认账号
| 组件 | 地址 |
|---|---|
| company-web shell | http://localhost:5000（admin 5003、user 5002、order 5001、demo01~10 5011~5020） |
| gateway / auth / system / order / user | 8080 / 8081 / 8082 / 8083 / 8084（demo01~10：8091–8100） |
| trade-journal（内嵌模块） | http://localhost:8205 |
| arch phase1 / phase2 | 8201（`/phase1/doc.html`）/ 8202（`/phase2/doc.html`） |
| arch phase3-shortlink / phase3-mall | 8203（`/shortlink/doc.html`）/ 8204（`/mall/doc.html`） |
| 基础设施（启动 company 栈时） | Nacos 8848、MySQL 3306、Redis 6379、RabbitMQ 5672/15672 |

- 默认账号：`admin / admin123`（company 底座）；trade-journal 与 arch-learning 无登录。

## 启动
- company 微服务栈：`cd deploy && docker compose up -d` → `node deploy/nacos-config/publish.mjs` → `mvn -B clean install -DskipTests` → `mvn -B -pl company-services/<name> spring-boot:run`；前端 `cd company-web && npm install && npm run dev`（5000）。
- arch-learning（纯本地，不依赖 Nacos，`-am` 带上同级 starter）：
  - `mvn -o -pl arch-learning/phase1-service -am spring-boot:run`（phase1 用 JDK 21；其余 JDK 17）。
  - 把 `phase1-service` 换成 `phase2-service` / `phase3-shortlink-service` / `phase3-mall-service` 即可；Knife4j 调试地址见上表，接口统一返回 `ApiResult<T>`，参数非法返回 `40001`。
  - phase2 需要 Redis / RabbitMQ 时改对应 `application.yml` 开关；phase3-mall 事务默认 `transport: memory`。
- trade-journal：先建库 `CREATE DATABASE trade_journal DEFAULT CHARSET utf8mb4;`，再 `mvn -pl trade-journal spring-boot:run`（Flyway 只建表不建库；环境变量 `SERVER_PORT`、`MYSQL_HOST/PORT/DB/USER/PASSWORD`）。
- 健康检查：`curl http://localhost:8080/actuator/health`。

## 构建与测试命令
- 全量验证（CI 同款，JDK 21）：`mvn -B -ntp verify`。
- 全部单测/架构测试：`mvn -B -ntp test`（company 服务单测 + ArchUnit、starters 的 lock/mq/threadpool 测试、trade-journal 的 `StatServiceTest`/`TradeServiceTest`、arch-learning 的 33 个实验测试，均不需要 MySQL）。
- 定向：`mvn -B -ntp -pl trade-journal test`；`mvn -B -ntp -pl arch-learning/phase1-service -am test`。
- 前端（`company-web/`）：`npm ci && npm run check && npm run lint && npm run typecheck && npm run build`。
- CI（`.github/workflows/ci.yml`）：后端 JDK 21 `mvn -B -ntp verify`，前端 Node 20 跑 `npm ci → check → lint → typecheck → build`。

## 回归与联调
- company-web 开发期 `/api/*` 由 `company-web/shell/vite.config.ts` 代理到各服务端口，生产走网关；改路由两边同步。
- trade-journal：改成交/统计后回归记账 → 统计（胜率/盈亏比/最大回撤/月度收益）→ 净值曲线 → 导入；`application-sector-import.yml` 是行业导入 profile（`-Dspring-boot.run.profiles=sector-import`）。
- 注意本仓库内嵌的 `trade-journal`（8205、库 `trade_journal`）与独立仓库 `snail-trade-journal`（8210、库 `snail_trade_journal`）是两套代码；修 bug 时确认是否两边都要改。
- arch-learning 实验改动后跑对应单测/接口对照数字；类上 Javadoc 写了「实验结论」，修改实验不要删结论说明。

## 约束
- 不提交未跟踪的 `.trae/`、`.trae-html-share-packages/`、`account-auth-design/`（确认用途后再决定是否入库）。
- arch-learning 是学习工程，依赖方向刻意独立于 company-services，不要为“统一风格”强行接入 Nacos 或链路追踪。
- trade-journal 的自动下载配置不得写入券商账号密码；新增环境变量同步到 `trade-journal` 文档/配置表。
- 公共模块（bom/parent/common/starter/api）改动必须跑全量 `mvn -B -ntp verify` 和前端整套检查。
