# OMS 多集群设计与上层业务适配

| 项目 | 内容 |
| --- | --- |
| 文档编号 | OMS-MC-001 |
| 版本 | V0.1（评审稿） |
| 编写日期 | 2026-11-17 |
| 读者 | 架构评审人、OMS 研发、旧底座团队、运维与安全 |
| 上游依据 | `design/多集群关键点识别.md`（旧底座输入，K1–K14 / Q1–Q10）；`design/OMS-总体设计-精炼版.md`（OMS-HLD-001，V1.27）；`design/OMS-HLD-001A-附录册.md`（V1.16） |
| 文档关系 | HLD-001 定义单集群形态；本文只写多集群增量。冲突时以本文为准，回写清单见 11.3 |
| 实现分工 | OMS 底座由 OMS 团队实现；上层业务模块改造由旧底座团队实现，第 4 章即交付给对方的适配规格 |

> 本文不复述旧底座文档。采纳的点只写「落到哪一节」，修正的点明确写「为什么改」。
> 单集群是本文 N=1 的退化形态：**多集群引入的组件与约束，在 N=1 时必须可以整体关闭**（MC-R-09）。

---

## 0. 一页读懂

### 0.1 结论先行

多集群不是「把 OMS 复制到每个业务集群」，而是**一个中心管理面 + N 个执行面**：

- **管理面唯一**：OMS、业务管理服务、权威元数据、用户与授权、License 全部留在中心。业务集群不装 OMS，不建权威库，不复制用户目录。
- **执行面下沉**：每个业务集群只放执行套件（controller-manager、ai-executor、xpu-info、Envoy/me-filter、Volcano、artifact-sync 等）和 OMS 的一个轻量代理 `oms-agent`。
- **集群是第三维授权对象**：在「能力 × 资源范围」之外增加「集群范围」，但它**不是资源组里的资源**（3.3 说明为什么）。
- **跨集群只有两种通道**：业务管理服务持**短时租约**直连目标集群 API；`oms-agent` 用 mTLS 做状态上报与受控执行。OMS 不做通用 K8s 代理。
- **管理面不自治，数据面有限自治**：中心故障时已运行的训练/推理继续，新提交停止；推理数据面由 me-filter 本地闭环，自治窗口由业务定义（5.3）。

一句话：**中心决定「应该怎样」，集群负责「实际怎样」，两者用异步、幂等、可对账的通道连接。**

### 0.2 范围与假设

| 类别 | 内容 |
| --- | --- |
| 范围内 | 部署形态与信任边界；集群纳管与准入；集群访问（凭证托管与租约）；集群维度授权；配额与两级调度；配置与制品分发；审计/计量/License 聚合；DFX；故障域与降级；部署升级与版本兼容；存量迁移；上层业务适配规格与验收 |
| 范围外 | 业务模块内部实现；me-filter 插件链与推理协议；K8s/NPU 驱动安装；全局 DNS/GSLB 产品选型；字段级报文（归本文附录 A 的接口清单与各模块 DD 增量）；具体机房网络方案 |
| 假设 A1 | OMS 已按 HLD-001 完成重构：模块化单体、PG 权威、状态外置、七契约可用 |
| 假设 A2 | 业务管理服务（模型、数据集、服务编排等）部署在中心；业务集群只跑执行与数据面 |
| 假设 A3 | 业务集群 Kubernetes ≥ 1.24，支持 TokenRequest、PSA restricted、NetworkPolicy |
| 假设 A4 | 中心与每个业务集群之间三层可达（443），带宽 ≥ 100Mbps，RTT ≤ 50ms；不假设专线 |
| 假设 A5 | 一个 OMS 管理面管辖的集群数 ≤ 30（设计目标），硬上限 100 |

A2 是本文所有简化的前提。**如果将来业务管理服务要下沉到业务集群，3.3 与 5.3 必须重做**——那时才需要真正的边缘判定点。

### 0.3 五条总体裁决

| 编号 | 裁决 | 理由 | 代价 |
| --- | --- | --- | --- |
| T-MC-1 | **不复制底座**：中心管理面唯一，业务集群只放执行套件 + `oms-agent` | 复制底座会带来 N 份用户/授权/元数据，一致性无法收敛；升级变成 N 倍工作量；License 与 ESN 串号 | 中心成为管理面单点（AR-MC-02）；跨机房调用增加 RTT |
| T-MC-2 | **集群是第三条授权边**，不是资源组内的资源 | 集群天然多对多，且「读资源」与「写落点」的判定不对称；塞进资源组会迫使读也判集群，撤销授权后历史资源不可见 | 多一张授权表、多一个判定谓词；权限管理界面多一个维度 |
| T-MC-3 | **短时租约直连**，不做统一 K8s 代理 | 通用代理会把 OMS 变成 cluster-admin 网关与吞吐瓶颈，爆炸半径最大；租约把「谁能对哪个集群做什么」收敛到模板与 TTL | 业务需集成租约客户端；模板需要预先规划 |
| T-MC-4 | **执行套件上报 + 定期对账**，中心不 watch 业务集群 | 中心 watch N 个集群的 etcd 会形成 N 条长连接与 N 份缓存，网络抖动即雪崩；上报可批量、可重试、可限流 | 状态有秒级延迟；需要业务实现上报与对账 |
| T-MC-5 | **管理面不自治，数据面有限自治** | 管理面自治等于在集群里放第二套授权真相，与 R-01/R-04/R-05 冲突；数据面不自治则中心一抖推理全断 | 中心故障期间无法提交/发布；数据面自治窗口需要业务兜底 |

### 0.4 与 HLD-001 的关系

| 维度 | HLD-001（单集群） | 本文（多集群） | N=1 时 |
| --- | --- | --- | --- |
| 实例边界 | 一命名空间一套 OMS（含上层业务） | 管理集群一套 OMS；每个业务集群一套执行套件 + agent | 管理与业务同集群，agent 可不装 |
| 授权 | 能力 × 资源范围 | 能力 × 资源范围 × 集群范围 | 集群范围只有「本集群」，判定退化为二维 |
| 凭证 | 集群内 ServiceAccount / 证书 | 中心托管长期凭证，向业务发短时租约 | 业务可直接用集群内 SA，租约可选 |
| 状态 | OMS 自己写库 | 中心写期望态，集群报观测态 | 期望态与观测态同库，仍保留两套字段 |
| 部署 | 1 个 Helm chart | 4 个 chart（中心、agent、执行套件、bundle 元 chart，见 6.1） | 只装中心 chart |
| 失败语义 | 认证不可用即拒绝 | 管理面同左；数据面按业务自治窗口 | 同左 |

**冲突处理**：本文与 HLD-001 冲突时以本文为准；但本文不修改 HLD-001 正文，只列回写清单（11.3），由下一版 HLD-001 吸收。

### 0.5 关键数字（当前取值，上线前压测校准）

| 指标 | 取值 | 说明 |
| --- | --- | --- |
| 集群数 | 30 设计 / 100 硬上限 | 超过 30 需分区部署多个管理面 |
| 单集群工作负载 | ≤ 2,000 | 含训练、推理、批处理 |
| 全网工作负载 | ≤ 20,000 | 中心元数据与列表分页的上限依据 |
| 用户 / 并发会话 | 5,000 / 500 | 与 HLD-001 一致 |
| 中心授权判定 | 2,000 QPS（P95 ≤ 5ms） | `/_authz` 为主 |
| 集群租约 | 默认 TTL 15min，上限 60min | 80% 时续租 |
| 心跳 | 30s 一次，3 次丢失判失联 | 90s 内可见 |
| 审计峰值 | 1,000 事件/s | agent 批量 5s 或 500 条 |
| 授权快照 | 全量 ≤ 5MB，增量 ≤ 200KB | 10s 轮询 |
| 新增表 / 接口 / 权限点 | 12 / 11（+agent 7）/ 5 | 见附录 A |
| 新增 ADR / 待决项 | 12 / 18 | 见 11.1、11.2 |

### 0.6 阅读路线

- **评审人**：0.1 → 0.3 → 2.1 → 2.5 → 3.3 → 5.2 → 11。
- **OMS 研发**：3 全章 → 6 → 7。
- **旧底座团队**：4 全章 → 8.2 → 10.2；其中 4.2 是接口冻结项。
- **运维/安全**：1.4 → 3.2 → 3.5 → 5 → 8。

---

## 1. 部署形态与边界

### 1.1 三种角色

| 角色 | 定义 | 必装 | 可装 | 禁止 |
| --- | --- | --- | --- | --- |
| 管理集群 | 承载 OMS 管理面与业务管理服务 | OMS、Nginx、PG、Redis、业务管理服务 | 也可注册为业务集群（`workload_enabled=true`），默认不承载负载 | 把业务集群的 etcd/PVC 当共享存储 |
| 业务集群 | 承载训练/推理执行与数据面 | 执行套件、`oms-agent`、本地 Redis、Volcano、Prometheus | 多个资源组命名空间 | OMS 管理面、权威 PG、用户目录、License 组件、跨集群 VIP |
| 单集群 | 管理集群同时是唯一业务集群 | 同管理集群 | agent 可选（建议装，便于后续扩展） | — |

管理集群默认**不承载业务负载**，是为了让「中心故障」与「业务故障」两个故障域分开；小规模部署可显式打开 `workload_enabled`，此时 5.2 的故障矩阵按单集群退化。

### 1.2 逻辑架构

```mermaid
flowchart TB
  subgraph MGMT["管理集群 / TZ-1"]
    U["控制台 / 外部调用方"]
    NG["Nginx<br/>TLS 终结 + /_authz"]
    OMS["OMS 管理面<br/>认证 授权 审计 许可 集群纳管"]
    BM["业务管理服务<br/>模型 数据集 服务编排"]
    PG[("PostgreSQL<br/>唯一权威元数据")]
    RD[("Redis<br/>仅加速")]
    U -->|"HTTPS"| NG
    NG --> OMS
    NG --> BM
    OMS --- PG
    OMS --- RD
    BM --- PG
  end
  subgraph CA["业务集群 A / TZ-2"]
    AG1["oms-agent"]
    K1["Kubernetes API"]
    EX1["执行套件<br/>controller-manager / ai-executor"]
    DP1["Envoy + me-filter<br/>数据面"]
    AG1 --> K1
    EX1 --> K1
    DP1 --> EX1
  end
  subgraph CB["业务集群 B / TZ-2"]
    AG2["oms-agent"]
    K2["Kubernetes API"]
    EX2["执行套件"]
    DP2["Envoy + me-filter"]
    AG2 --> K2
    EX2 --> K2
    DP2 --> EX2
  end
  OMS -->|"探活 / 准入检查"| K1
  BM -->|"租约直连：apply CR"| K1
  AG1 -->|"mTLS 上报 / 拉配置"| OMS
  AG2 -->|"mTLS 上报 / 拉配置"| OMS
  OMS -->|"DFX 作业下发"| AG1
  USR["推理调用方"] -->|"数据面流量"| DP1
```

要点：

1. 只有业务管理服务写业务集群的 CR，OMS 不替业务写业务资源（除 DFX 作业，走 agent 白名单）。
2. `oms-agent` 是 OMS 在业务集群唯一的常驻进程，**不做授权判定**。
3. 数据面流量不经过中心，也不经过 OMS；中心只下发配置与令牌验证材料。

### 1.3 组件归属

| 组件 | 归属 | 部署位置 | 权威存储 | 跨集群行为 |
| --- | --- | --- | --- | --- |
| OMS 管理面 | OMS | 中心 | PG | 出：探活、签发租约、下发 DFX；入：agent 上报 |
| `oms-agent` | OMS | 每个业务集群 | 无（本地 WAL 可重建） | 入：中心配置/DFX；出：心跳、审计、计量、告警 |
| 业务管理服务 | 业务 | 中心 | 自身 DB | 出：租约 → 目标集群 API |
| controller-manager | 业务 | 业务集群 | etcd（CR 状态） | 无 |
| ai-executor | 业务 | 业务集群 | 无 | 出：拉制品 |
| xpu-info | 业务 | 业务集群 | 本地指标 | 经 agent 上报 |
| Envoy / me-filter | 业务 | 业务集群 | 本地 Redis 缓存 | 入：配置/令牌材料 |
| Volcano | 业务 | 业务集群 | etcd | 无 |
| artifact-sync | 业务 | 业务集群 | 本地缓存 | 出：对象存储 |
| Prometheus | 业务/运维 | 业务集群 | 本地 TSDB | 中心只读联邦 |
| HAProxy | 运维 | 宿主机 | 无 | 无 |

### 1.4 信任边界

| 编号 | 边界 | 跨越方式 | 明确禁止 |
| --- | --- | --- | --- |
| TZ-0→TZ-1 | 用户/外部调用方 → 管理集群 | TLS 1.2+、JWT、CAS、API 令牌 | 明文、自签证书、共享账号 |
| TZ-1→TZ-2 | 管理集群 → 业务集群 | 业务调 K8s API：TLS + 短时租约 Token；OMS→agent：mTLS | SSH 跳板、共享 kubeconfig、长期 token 下发、端口转发 |
| TZ-2→TZ-1 | 业务集群 → 管理集群 | 仅 agent 的 mTLS 通道 | 业务 Pod 直连中心 DB/Redis；反向隧道 |
| TZ-2↔TZ-2 | 业务集群之间 | **默认禁止** | 集群间互相 watch、共享 Redis、跨集群 Service |
| TZ-1→TZ-3 | 管理集群 → 外部依赖 | 出站白名单（CA/KMC/SMTP/SFTP/SNMP） | 任意出站 |
| TZ-2→TZ-3 | 业务集群 → 外部依赖 | 镜像仓库、对象存储白名单 | 直连 KMC；直连中心 CA |

TZ-2↔TZ-2 的例外只有一个：P2 才评估的制品 P2P 分发，默认关闭；开启时必须单独评审。

### 1.5 四条流

| 流 | 方向 | 触发 | 通道 | 失败语义 |
| --- | --- | --- | --- | --- |
| 控制流 | 中心 → 集群 | 提交、发布、删除、扩缩、DFX | 租约 → K8s API；DFX → agent API | 明确失败；幂等请求可重试，非幂等不自动重试 |
| 状态流 | 集群 → 中心 | 心跳 30s、观测态 30s、审计 5s/500 条、计量 60s | agent HTTPS 批量 + 本地 WAL | 本地重试、指数退避；不阻断业务 |
| 数据流 | 调用方 → 集群 | 推理请求 | 集群入口 → Envoy → me-filter → 后端 | 与本文无关；中心不参与 |
| 运维流 | 中心 → 集群 | 日志收集、诊断、巡检作业 | agent 受控作业 | 任务失败可重试；产物回传失败保留在集群 |

四条流**不共用连接池、不共用凭证、不共用限流器**。共用会让「审计上报把控制流打满」这类故障扩散。

### 1.6 命名空间与实例边界

| 命名空间 | 所在集群 | 内容 | 生命周期 |
| --- | --- | --- | --- |
| `oms` | 中心 | OMS、Nginx、PG、Redis、migrate Job、业务管理服务（默认同命名空间，沿用 R-10） | 随中心实例 |
| `oms-system` | 业务集群 | `oms-agent` | 随集群注册创建，随注销删除 |
| `me-system` | 业务集群 | 执行套件、Volcano、Prometheus、Envoy | 随 bundle 安装 |
| `rg-<code>` | 业务集群 | 该资源组的工作负载 | 首次落地时创建；有工作负载时禁止删除 |

- 业务集群**不再遵循**「一命名空间一套 OMS」——那里没有 OMS。修订后的表述见 2.2 的 R-10。
- 中心仍默认「一命名空间一套」：OMS 与业务管理服务同处 `oms` 命名空间，便于共享 Service 与 NetworkPolicy。若某业务模块坚持独立命名空间，按 R-10 的例外登记，并单独评审跨命名空间调用与网络策略。
- 资源组必须先「落地」到集群（`cluster_rg_binding`），才会创建 `rg-<code>` 命名空间并允许提交。落地是显式动作，不能由提交请求隐式触发。
- 小规模部署可开启共享命名空间 `me-shared`，跳过 `rg-<code>`；一旦开启，资源组之间不再有网络隔离，必须由安全评审批准。
- 所有 K8s 资源仍在命名空间内闭环：禁 ClusterRole（除平台只读聚合）、禁 CRD 跨集群共享、禁固定 NodePort。

---

## 2. 多集群铁律与关键裁决

### 2.1 十条多集群铁律

| 编号 | 铁律 | 可判定线（评审时怎么验） |
| --- | --- | --- |
| MC-R-01 | **唯一权威**：元数据只在中心写，业务集群不得有权威写源 | 业务集群组件清单中无 PG/无业务库；任何「写元数据」的接口只在中心 |
| MC-R-02 | **控制面依赖中心，运行面与数据面不依赖** | 拔掉中心网络：已运行训练/推理继续、HPA 继续；新提交失败且报错明确 |
| MC-R-03 | **集群显式**：每个可调度对象必须携带 `clusterId`，创建时校验存在性与授权 | 代码中不存在「不传 clusterId 则落默认集群」的分支（迁移期例外见 7.2，且必须打 `legacy` 标） |
| MC-R-04 | **凭证不出中心，只发租约** | 长期凭证密文只在中心 KMC 命名空间；页面/API/日志/事件中无长期凭证；租约 TTL ≤ 60min |
| MC-R-05 | **边缘只读**：agent 不写任何权威数据 | agent 的出站请求只有上报与拉取；agent 无中心 DB 账号 |
| MC-R-06 | **期望/观测分离**：中心写期望态，集群报观测态，二者不得互相覆盖 | 表中有 `desired_*` 与 `observed_*` 两组字段与两个写者；冲突时按 5.5 裁决 |
| MC-R-07 | **故障只标记不删除**：集群不可达时资源进入 `UNKNOWN`，禁止自动清理/重建 | 断网 24h 的集群上，中心侧 delete 调用数为 0；资源状态为 `UNKNOWN` 而非「已删除」 |
| MC-R-08 | **跨集群一律异步、可重试、幂等** | 每条跨集群写请求有幂等键；重放不产生第二条记录；无「同步等待集群 ACK 才落库」 |
| MC-R-09 | **单集群退化**：N=1 时 agent 可关闭，单集群功能与 HLD-001 等价 | 不装 agent 时，HLD-001 的功能与验收全部通过；多集群专属入口自动隐藏，不出现「多集群才可用」的功能 |
| MC-R-10 | **身份与密钥分域**：每个集群只持本集群 kid 与证书，不复用集群内共享证书 | 跨集群调用的证书 SAN 绑定集群；kid 清单按集群裁剪；无全网同一张客户端证书 |

### 2.2 对 HLD-001 十二条铁律的修订

| 铁律 | 是否受影响 | 修订 |
| --- | --- | --- |
| R-01 默认拒绝 | 扩展 | 增加第三维「集群范围」；判定仍是加法授权、无 deny（3.3） |
| R-02 账户→用户组唯一 | 不变 | 账户仍只在中心，业务集群无用户目录 |
| R-03 三权分立 | 不变 | 不新增「集群管理员」这种第四个管理员；集群纳管权限授予系统管理员组的内置角色，并记为高危操作 |
| R-04 授权变更即时生效 | **修订** | 单集群仍 ≤1s；多集群管理面落点判定在中心本地 ≤1s（实时 `authz/check`）；读过滤沿用 scope 60s；数据面按令牌 TTL 与撤销清单，P95 ≤2s、最坏 5min。见 3.3.5、3.3.6、5.7 |
| R-05 认证不可用不降级 | **修订** | 管理面不降级：中心不可用时新登录一律拒绝、管理面不可用。数据面由 me-filter 有限自治，窗口与动作由业务定义（5.3） |
| R-06 角色/资源归属受控写 | 不变 | 集群注册信息是 OMS 自有数据，不由业务注册；业务资源仍只读镜像 |
| R-07 审计告警不可删 | 扩展 | 中心仍不可删；agent 的 WAL 可在中心确认接收后裁剪；集群注销前必须完成审计回流 |
| R-08 凭据不出明文 | 扩展 | 每个集群独立 kid；长期凭证只存中心；租约不落盘、不进日志 |
| R-09 License 与自身功能解耦 | 扩展 | License 只在中心校验；业务集群不装 License 组件；超限只告警不杀负载 |
| R-10 部署与实例边界 | **修订** | 「一命名空间一套 OMS」改为「管理集群一命名空间一套 OMS；业务集群一集群一套执行套件，按资源组切命名空间」 |
| R-11 无状态化 | 扩展 | agent 有本地 WAL（非权威、可重建、有上限）；不引入集群侧数据库 |
| R-12 升级不丢数据 | 不变 | schema 迁移只在中心；业务集群 CRD 版本由 bundle 管理，不进 OMS 迁移器 |

### 2.3 与旧底座 K1–K14 的对照

| 旧底座 | 要点 | 本文处置 | 章节 |
| --- | --- | --- | --- |
| K1 | 中心统一纳管、集群路由、凭证保管、探活 | **修正**：拆成「租约直连 / agent 执行 / OMS 自用」三条窄通道，不做统一 K8s 代理 | 3.1、3.2 |
| K2 | 下发需带集群标识；状态需回传 | 采纳；补充期望/观测分离与对账 | 4.6、5.5 |
| K3 | 数据面集群内闭环 | 采纳；补充令牌本地验签与配置分发 | 4.7 |
| K4 | 集群作为权限对象 | **修正**：不塞进资源组，改为第三维授权边（A′） | 3.3 |
| K5 | 制品分发 | 采纳 Y（内容寻址、按需分发）；否决 X（全局共享存储） | 3.7、4.8 |
| K6 | 期望态/实际态；集群自治 | 采纳；管理面不自治、数据面有限自治 | 2.1、5.3 |
| K7 | 本地采集、本地决策、中心汇聚 | 采纳；中心只读联邦，不接管 HPA | 3.8 |
| K8 | KMC 按集群分域 | 采纳；补齐跨集群证书与 kid 命名 | 3.5 |
| K9 | 统一全局入口 | 采纳 DNS/GSLB v1；不做全局代理 | 4.9 |
| K10 | DFX 经独立轻量 agent | 采纳；agent 作业白名单化 | 3.10 |
| K11 | 执行套装分发、版本兼容 | 采纳；增加 bundle 元 chart 与兼容矩阵 | 6 |
| K12 | 跨集群配额 | 采纳；两级配额 + 预占协议 | 3.6 |
| K13 | License/计量按集群归集 | 采纳；中心单点校验、全网去重 | 3.9.3 |
| K14 | 局部故障不影响全局 | 采纳；按平面拆分并给出有界窗口 | 5 |

### 2.4 对旧底座 Q1–Q10 的直接回答

| # | 问题 | 结论 | 位置 |
| --- | --- | --- | --- |
| Q1 | 集群建模选 A / B / C | 选 **A′**：集群是一等对象，但授权上是第三条边，不塞进资源组。A 的「集群作为资源类型」会让资源组同时表达业务归属与位置，无法表达「同一资源组在不同集群有不同配额」 | 3.3 |
| Q2 | 存储选 X 还是 Y | **Y**，内容寻址 + 按需分发；X（全局共享存储）合并故障域，否决 | 3.7.2 |
| Q3 | me-filter 失联时 fail-open 还是 fail-closed | 管理面一律 fail-closed；数据面**新请求 fail-closed、已建立连接不中断**，缓存有效期由业务定义并显式登记 | 5.3、5.7 |
| Q4 | KMC 全栈共享还是按集群分域 | 按集群分域（`mc-<code>`、`dp-<code>`）；中心持有全部 kid，集群只持自己的 | 3.5 |
| Q5 | v1 全局入口用 DNS/GSLB 是否够 | 够；不做全局转发代理。服务名预留「全局服务名 → 集群 endpoint」两层，v2 调度层可替换解析器而不改业务 | 4.9 |
| Q6 | 是否支持跨集群迁移 | v1 **不支持**，只「销毁 + 新建」；迁移语义（数据、制品、排队任务）在 P3 评估 | 4.9 |
| Q7 | 状态回传走哪条路 | **执行套件/agent 上报为主**，中心不 watch 业务集群；中心定时对账兜底 | 4.3、5.5 |
| Q8 | IF-RES-QUERY 是否要扩集群维度 | 要，但只加可选字段 `clusterId`/`clusterCode`；不传时按「中心资源」处理，旧调用方不改 | 4.2 |
| Q9 | 兼容矩阵允许落后几版 | 中心 N 兼容 agent N、N-1、N-2；agent N 兼容中心 N、N-1 | 6.2 |
| Q10 | 「一命名空间一套 OMS」如何映射 | 中心仍是一命名空间一套；业务集群变成「一命名空间一套执行套件」，OMS 不在那里 | 1.6、2.2 |

### 2.5 被否决的三个方案

**方案一：每个业务集群部署一套完整 OMS。**
否决理由：用户、角色、资源组、元数据会出现 N 份真相，跨集群授权与审计无法收敛；升级是 N 倍工作量；ESN/License 会串号；与 R-01 的「单点判定」直接冲突。代价是把中心做成单点，但单点可以靠 HA/备份治理，N 份真相不能。

**方案二：在每个业务集群部署 OMS 边缘判定点（Edge PDP）。**
否决理由：业务管理服务在中心，判定点与调用点同域，边缘判定省不下跨集群 RTT；它反而引入第二套授权语义、快照一致性、撤销传播与密钥分域四件事，每一件都可能违背 R-01/R-04/R-05。真正需要边缘缓存的是**推理数据面**，那由 me-filter 承担，OMS 只发配置与验签材料。
重开条件：业务管理服务下沉到业务集群，或中心与集群 RTT > 100ms 且管理面 QPS > 5,000。

**方案三：OMS 提供统一的 Kubernetes 代理（业务把 CR 交给 OMS 代投）。**
否决理由：代理要支持 apply/get/logs/scale/exec，等于把 cluster-admin 能力收进一个服务，爆炸半径最大；所有集群的 API 流量过中心，中心变成吞吐瓶颈；代理层还要处理 CRD 版本差异、冲突重试、部分失败，复杂度高于租约。租约把权限收敛到「模板 + TTL + 命名空间」，业务直连，OMS 不在数据路径上。
重开条件：出现业务方无法直连集群的网络形态（如中心单侧可达），才考虑「受控代理」作为兜底，且只开白名单 verb。

---

## 3. OMS 底座的多集群设计

本章是 OMS 团队要实现的部分。所有新增表、接口、权限点在附录 A 登记，编码前先走 8.8 的登记流程。

### 3.1 集群纳管与生命周期

#### 3.1.1 对象模型

集群不是 K8s 的 `Cluster` 资源，而是 OMS 自有的一等对象。核心表：

| 表 | 关键字段 | 说明 |
| --- | --- | --- |
| `cluster_registry` | `id`、`code`、`display_name`、`api_server`、`ca_bundle`、`k8s_version`、`region`、`room`、`labels`、`npu_types`、`state`、`health`、`workload_enabled`、`credential_id`、`row_version` | 集群主数据；`code` 不可变、不复用 |
| `cluster_credential` | `id`、`cluster_id`、`kid`、`auth_type`、`ciphertext`、`fingerprint`、`issued_at`、`expires_at`、`status` | 信封加密的长期凭证；只存中心 |
| `cluster_health` | `cluster_id`、`last_heartbeat_at`、`agent_version`、`capacity`、`conditions`、`report_seq` | 观测态；由 agent 与主动探活共同更新 |
| `cluster_admission` | `id`、`cluster_id`、`report`、`passed`、`checked_at` | 准入报告，逐项留痕 |
| `cluster_event` | `id`、`cluster_id`、`type`、`payload`、`actor`、`at` | 生命周期事件流 |
| `cluster_rg_binding` | `resource_group_id`、`cluster_id`、`namespace`、`state` | **配置**：该资源组允许落在哪些集群 |
| `user_group_cluster` | `user_group_id`、`cluster_id`、`grant_type` | **授权**：该用户组能用哪些集群（3.3） |
| `cluster_lease` | `jti`、`cluster_id`、`client_id`、`template`、`namespace`、`issued_at`、`expires_at`、`status` | 租约台账，只记元数据不记 token |
| `cluster_quota` | `resource_group_id`、`cluster_id`、`resource_kind`、`limit_value`、`unit`、`version` | 两级配额的上限（3.6） |
| `quota_reservation` | `id`、`idempotency_key`、`resource_group_id`、`cluster_id`、`kind`、`amount`、`state`、`expires_at`、`workload_ref` | 预占台账 |

`cluster_id` 用 ULID，`code` 满足 `[a-z][a-z0-9-]{2,15}`，同时用于 kid（`mc-<code>`）、证书 SAN、Label 与审计。**`code` 一旦分配永不复用**：注销后保留墓碑，避免历史审计把两套集群混为一条时间线；确需复用域名时追加序号 `-2`。

集群状态机：

```mermaid
stateDiagram-v2
  [*] --> PENDING: 注册（发一次性 join token）
  PENDING --> PENDING: 准入未通过（可重试）
  PENDING --> ACTIVE: 准入通过
  ACTIVE --> CORDONED: 隔离（停新调度，不驱逐）
  CORDONED --> ACTIVE: 解除隔离
  ACTIVE --> OFFLINE: 失联超过 90s
  CORDONED --> OFFLINE: 失联超过 90s
  OFFLINE --> ACTIVE: 恢复且对账通过
  ACTIVE --> DECOMMISSIONED: 下线（无工作负载）
  CORDONED --> DECOMMISSIONED: 下线（无工作负载）
  OFFLINE --> DECOMMISSIONED: 强制下线（留档）
  DECOMMISSIONED --> [*]
```

状态与健康是两件事：`state` 是意图（能不能调度），`health` 是观测（通不通）。`OFFLINE` 是失联后的状态，**不等于下线**；下线只能显式触发（MC-R-07）。

#### 3.1.2 注册与准入

注册**不接收 kubeconfig**。接收一个 `cluster-admin` 凭证意味着中心长期持有一把能摧毁任意集群的钥匙，这是多集群里最不该存在的资产。改用一次性 join token：

| 步骤 | 动作 | 产出 |
| --- | --- | --- |
| 1 | 管理员在中心填 `code`、`api_server`、`CA 公钥`、区域/机房/标签 | `cluster_registry` 记录，状态 `PENDING` |
| 2 | 中心生成一次性 join token（默认 TTL 2h，可配最长 24h；绑定 `code` 与 CSR 公钥指纹，签名） | 安装命令 |
| 3 | 运维在业务集群 `helm install oms-agent --set joinToken=...` | agent 启动，生成本地私钥与 CSR |
| 4 | agent 调 `POST /oms-agent/v1/enroll`（mTLS 前的 TLS + join token） | 中心验证 token，签发 90 天客户端证书 |
| 5 | agent 在本集群创建 `oms-control` SA 与最小 RBAC，申请 1 年 token，经 mTLS 上报中心 | 中心密文入库（`cluster_credential`） |
| 6 | 中心用 `oms-control` token 跑准入检查 | 准入报告；全过则 `ACTIVE` |

`oms-control` 的权限只有两项：对 `rg-*` 命名空间的 `serviceaccounts/token` 执行 `create`；对 `nodes`、`namespaces` 执行 `get/list`。**它不能读写业务 CR、不能读 Secret、不能 exec、不能改 RBAC**。租约能做什么，由模板决定（3.2.3），不由这把凭证决定。

安装 `oms-agent` 本身需要集群管理员执行一次（创建 SA、ClusterRoleBinding、命名空间属集群级权限）；安装完成后这把人手权限即回收，agent 常驻身份只剩上述两项 + 每个 `rg-*` 命名空间里的 `oms-provisioner`（3.2.3）。

准入检查（必须全过，失败保持 `PENDING` 并给出逐项修复建议）：

| # | 检查 | 通过条件 | 失败处置 |
| --- | --- | --- | --- |
| 1 | API 可达 | `/version` 200，5s 内 | 检查网络/证书/端口 |
| 2 | 版本兼容 | K8s 1.24–1.30（6.2） | 升级或登记豁免 |
| 3 | 凭证可用 | `oms-control` 能创建 token | 重装 agent |
| 4 | 必备 CRD | Volcano、ECE、InferServiceSet 等按 bundle 清单存在且版本匹配 | 装/升 bundle |
| 5 | NPU 生态 | driver、device-plugin、operator 版本匹配；节点标签齐全 | 按型号装驱动 |
| 6 | 存储 | 所需 StorageClass 存在，容量 ≥ 预留值，访问模式匹配 | 补 StorageClass |
| 7 | 网络 | 中心→集群 443、集群→中心 443、DNS 可解析、NTP 偏差 ≤30s | 放通/校时 |
| 8 | 镜像仓库 | 在集群内拉取一个测试镜像成功 | 配镜像加速/白名单 |
| 9 | 安全基线 | PSA restricted、NetworkPolicy 生效、无 cluster-admin 绑定给 agent | 整改 |
| 10 | 资源余量 | NPU ≥ 1 个节点可用，CPU/内存水位 < 80% | 扩容或降载 |

准入报告存 `cluster_admission.report`，包含每项的实测值、时间、执行者。**准入不是一次性仪式**：bundle 大版本升级、K8s 大版本升级、节点池更换后都要重跑（6.3）。

#### 3.1.3 生命周期操作

| 操作 | 前置条件 | 行为 | 禁止 |
| --- | --- | --- | --- |
| 隔离 `cordon` | `ACTIVE` | 停止新提交与迁移落点；已运行负载不驱逐；租约仍可签发（读/删） | 借隔离变相驱逐 |
| 解除隔离 | `CORDONED` | 恢复调度；先跑一次对账 | 跳过对账直接恢复 |
| 强制隔离 | `ACTIVE/OFFLINE` | 安全事件时切断控制流；数据面不受影响 | 同时删数据 |
| 下线 `decommission` | 观测态工作负载 = 0；无活跃租约；审计/计量积压已清 | 停 agent、吊销凭证、状态置 `DECOMMISSIONED`、元数据留档 | 自动删除 K8s 命名空间；自动删历史资源 |
| 强制下线 | 失联 > 7 天且业务书面确认 | 保存最后一次观测快照，状态置 `DECOMMISSIONED`，资源标 `ORPHANED` | 把资源标成「已删除」 |

下线时**不删任何业务元数据**，只改状态。原因：多集群下「集群没了」与「资源没了」必须分开表达，否则恢复一个集群后无法重建归属。

#### 3.1.4 探活与健康

两条互补的探活：

1. **主动探活**：OMS 每 30s 用 `oms-control` 调 `/version` 与 `/apis`，5s 超时；只判「API 通不通」。
2. **被动心跳**：agent 每 30s 上报 `agent_state`（版本、配置版本、WAL 深度、最近错误、容量快照）。

合成健康条件：

| 条件 | 判据 | 影响 |
| --- | --- | --- |
| `ApiServerReady` | 主动探活连续成功 | 控制流可用 |
| `AgentReady` | 心跳 < 90s | 状态流/DFX 可用 |
| `NpuReady` | device-plugin 就绪节点 > 0 | 可调度 NPU |
| `StorageReady` | 所需 StorageClass 可用容量 > 阈值 | 可提交 |
| `NetworkReady` | 中心↔集群双向探测成功 | 租约/上报可用 |
| `ClockSynced` | NTP 偏差 ≤30s | 审计排序可信 |
| `QuotaSynced` | 中心配额与本地 Volcano 队列一致（误差 ≤1%） | 配额可信 |

`health` 由条件合成：全绿 `HEALTHY`；任一非关键条件红 `DEGRADED`；`ApiServerReady=false` 为 `UNREACHABLE`；两者都为 false 且心跳丢失为 `UNKNOWN`。UI 必须展示**具体哪个条件红**，不能只给一个红点。

### 3.2 集群访问：凭证托管与租约

#### 3.2.1 为什么不做统一代理

再强调一次边界：OMS 不做通用 K8s 代理（2.5 方案三）。它只做三件窄事：

- **自用**：准入、探活、配额同步、DFX 下发，用 `oms-control` 与 agent。
- **发租约**：业务管理服务拿短时 token 直连目标集群。
- **不代投**：业务 CR 由业务自己 apply，OMS 不在数据路径上。

这样 OMS 的爆炸半径被限制在「签发 token」，而不是「代执行任意 verb」。

#### 3.2.2 凭证分层

| 层 | 形态 | 生命周期 | 存放 | 能力 |
| --- | --- | --- | --- | --- |
| L0 join token | 一次性签名串 | 2h（可配 ≤24h） | 只在安装命令里 | 只能 enroll 一次 |
| L1 `oms-control` token | K8s SA token（TokenRequest） | 1 年，80% 轮换 | 中心 KMC 密文 | 创建租约 token；只读探活 |
| L2 租约 token | K8s SA token（TokenRequest） | 15min 默认，≤60min | **不落盘**，仅在调用方内存 | 模板限定的 verb |

L1 轮换由 agent 发起：到期前 20%，agent 用本集群权限为 `oms-control` 申请新 token，经 mTLS 上报；中心把旧凭证置 `RETIRING`，重叠 7 天后 `REVOKED`。轮换失败不影响已签发的 L2，但会阻止新租约——这是有意的：宁可停新提交，不用过期凭证。

#### 3.2.3 租约协议

```http
POST /oms/internal/v1/clusters/{clusterId}/leases
Content-Type: application/json
X-OMS-Client-Id: model-manage
X-OMS-Contract-Version: 1.1

{
  "template": "cr-writer",
  "namespace": "rg-a",
  "subjectSid": "s-01JC...",
  "resourceGroupId": "01JA...",
  "action": "cap.inference.create",
  "ttlSeconds": 900,
  "purpose": "create-inferenceservice",
  "traceId": "..."
}
```

```json
{
  "code": "0",
  "data": {
    "leaseId": "01JC...",
    "token": "eyJ...",
    "apiServer": "https://10.0.0.10:6443",
    "caBundle": "-----BEGIN CERTIFICATE-----...",
    "expiresAt": "2026-11-17T12:15:00Z",
    "template": "cr-writer",
    "namespace": "rg-a"
  }
}
```

模板只有三个，v1 不接受自定义 verb：

| 模板 | 绑定 SA | 允许 | 明确禁止 | 使用者 |
| --- | --- | --- | --- | --- |
| `cr-writer` | `oms-lease-<client>` | 声明过的 CR 组在**一个命名空间**内 create/get/list/watch/update/patch/delete | Pods、Exec、Secrets、RBAC、Namespace、Node | 业务管理服务 |
| `readonly` | 同上 | 声明过的资源 get/list/watch；Pod 日志 | 任何写 | 控制台查询、巡检 |
| `dfx-runner` | `oms-lease-<client>` | Job create/get/delete（仅本 client 创建）；Pod get/log | 其他命名空间、其他 Job | DFX（也可走 agent，见 3.10） |

约束：

- **租约不是纯传输，是判定的一部分**：OMS 用 `subjectSid` 重跑 3.3.3 的判定（能力 × 资源范围 × 集群范围），任一不满足返回 403；`cluster_lease` 记录 `subject_sid`、判定时的 `authz_version` 与 `resourceGroupId`。异步任务在执行时用同一 `subjectSid` 重判，不依赖创建者会话是否还在。`subjectSid` 可以是用户会话，也可以是机器主体 `client:<id>`；后者按 3.4 的 client→模板/集群绑定判定。
- **SA 是服务级共享**：`oms-lease-<client>` 在一个命名空间内对本 client 的所有用户共用，因此用户级的资源归属仍由业务判定；租约只保证「这个服务此刻能把哪类操作落到哪个集群的哪个命名空间」，不保证「这条 CR 属于哪个用户」。
- **SA 与 RoleBinding 由 agent 创建，不由中心创建**：每个 `rg-*` 命名空间预置 `oms-provisioner` Role（仅 `serviceaccounts`、`rolebindings` 的 create/delete）；agent 的 SA 绑定该 Role，且代码只创建 `oms-lease-*` 名称与 `oms-lease-*` Role 的绑定。K8s 1.24 的 RBAC 不能用 `resourceNames` 约束 create，因此由 agent 每 5min 巡检并删除越界对象；K8s ≥1.28 后加 ValidatingAdmissionPolicy 在 API 层强制前缀（6.2 的版本矩阵允许）。中心只调 TokenRequest，不持 RBAC 写权限。
- **一个 (client_id, cluster) 一个 SA** `oms-lease-<client>`，RoleBinding 指向模板 Role。撤销时删 SA 与 RoleBinding，该 client 在该集群的所有租约立即失效（K8s 校验 SA 存在性），撤销粒度是「服务 × 集群」，与事件响应粒度一致。
- **注册的 CR 组受控**：模块在注册时声明的 `crGroups[]` 必须属于该模块拥有的资源类型，且不得包含 `pods`、`secrets`、`rbac.authorization.k8s.io`、`apiextensions.k8s.io` 等核心/集群级组；由模块注册审核校验（R-06），审核记录进审计。模板本身不可由模块自定义。
- 租约不承诺 token 幂等：同一请求重放会得到新 token，旧 token 自然过期；服务端按 `(client, cluster, template, namespace)` 做并发合并与上限（默认 500 个活跃租约/client/cluster），防止雪崩续租。
- 限流：单 client 20 次/s、突发 100；超限 429，不排队。
- token 的 `audience` 固定为 `https://kubernetes.default.svc`（或该集群 `--api-audiences` 中登记的值），不接受业务自定义 audience；准入时校验集群 `--api-audiences` 与签发值一致，否则租约不可用。`expirationSeconds` 不超过模板上限（`dfx-runner` 2h，其余 1h）。
- 响应中的 token **不进日志、不进审计、不进前端**；审计只记 `jti`、模板、命名空间、TTL、client。

#### 3.2.4 破窗与吊销

- **常规吊销**：删 `oms-lease-<client>` SA + RoleBinding，立即生效；中心把相关 `cluster_lease` 置 `REVOKED`。
- **凭证泄露**：吊销 L1，agent 重新 enroll；期间该集群所有租约失败，业务报错明确（不是静默重试）。
- **破窗**：仅 `fn.cluster.credential` + `ADMIN` + 安全管理员二次审批 + 工单号，TTL ≤30min，模板只能是 `readonly` 或 `dfx-runner`。**OMS 永不签发 cluster-admin**；确需 cluster-admin 的抢修由集群属主在 OMS 之外执行并补录审计。
- 所有签发与吊销写 `operation_log`，高危操作同时发告警。

#### 3.2.5 异常检测

v1 只做中心侧可观测的异常，不假设能拿到集群侧 API 审计日志：

| 信号 | 阈值 | 动作 |
| --- | --- | --- |
| 单 client 租约申请速率 | > 5× 7 天基线 | 告警 + 临时限流 |
| 单 client 跨集群覆盖数 | > 7 天基线的 1.5 倍 | 告警（可能是越权探测） |
| 租约使用命名空间 | 不在 `rg-*` 清单 | 拒绝 + 告警 |
| L1 轮换失败 | 连续 3 次 | 告警；集群标 `DEGRADED` |
| token 在非预期 IP 使用 | 需 API 审计日志，P2 | — |

### 3.3 授权模型：集群是第三维

#### 3.3.1 为什么「集群作为资源组内的资源」不成立

旧底座 K4 给了四个方案，其中方案 A 是「集群作为一种特殊资源，归属于某个资源组」。它看起来最省事，但有三个硬伤：

1. **基数不对**。集群与资源组是多对多：`RG-A` 与 `RG-B` 都要用集群 `C1`。若 `C1` 只能属于一个资源组，第二个组就用不了；若允许属于多个，`C1` 就有了多个父节点，而 R-01 的范围维度依赖「资源 → 唯一资源组」这条链。
2. **读写不对称无法表达**。读一个已有资源只需要资源范围；决定「落到哪个集群」才需要集群范围。把集群塞进资源组后，判定会被迫统一：要么读也判集群（撤销集群授权后，用户连历史资源都看不见），要么写也不判（集群授权形同虚设）。
3. **语义污染**。资源组的产品含义是「业务数据边界」，不是「机房」。把集群放进去，权限管理员会被迫用资源组表达基础设施拓扑，后面再想拆就拆不出来了。

#### 3.3.2 A′：显式授权边

新增一张**授权边**表 `user_group_cluster(user_group_id, cluster_id, grant_type)`，`grant_type` 只有两个值：

| 值 | 含义 | 典型角色 |
| --- | --- | --- |
| `USE` | 可以在该集群提交、重启、扩缩、迁移落点、执行 DFX | 业务运维 |
| `ADMIN` | 可以注册、隔离、下线、改配额、轮换凭证 | 系统管理员 |

判定仍是加法授权、组内并集、无 deny，与 R-01 一致：

```mermaid
flowchart LR
  REQ["操作请求<br/>动作 + 资源 + 目标集群"] --> CAP{"能力<br/>角色是否含<br/>对应 cap.* / fn.*"}
  CAP -->|否| D1["403 能力不足"]
  CAP -->|是| RG{"资源范围<br/>资源是否属于<br/>用户组可见资源组"}
  RG -->|否| D2["403 范围不足"]
  RG -->|是| KIND{"是否消耗<br/>集群资源"}
  KIND -->|否| OK["放行<br/>（纯元数据操作）"]
  KIND -->|是| CL{"集群范围<br/>目标集群是否<br/>在该组 USE 集合"}
  CL -->|否| D3["403 集群不足"]
  CL -->|是| OK
```

**配置与授权必须分开**：

- `cluster_rg_binding` 是**配置**：这个资源组允许落在哪些集群。由管理员维护，决定「能不能」。
- `user_group_cluster` 是**授权**：这个用户组能用哪些集群。由授权管理员维护，决定「谁可以」。
- 提交时必须同时满足：`(rg, cluster)` binding 为 `READY`，且 `cluster` 在用户组的 `USE` 集合里。两个条件缺一不可，但它们的属主、变更流程、审计语义都不同。

#### 3.3.3 判定矩阵

| 操作 | 能力 | 资源范围 | 集群范围 |
| --- | --- | --- | --- |
| 列表/详情/导出 | `cap.*.view` / `fn.*.view` | 是 | **否** |
| 创建训练/推理/批处理 | `cap.<type>.create` | 是（目标资源组） | 是（`USE`） |
| 修改描述/标签/备注 | `cap.<type>.update` | 是 | 否 |
| 重启/扩缩/重跑 | `cap.<type>.operate` | 是 | 是（消耗集群资源） |
| 删除 | `cap.<type>.delete` | 是 | **否**（允许撤权后清理） |
| 跨集群迁移（P3 预留） | `cap.<type>.migrate` | 是 | 是（源与目标都 `USE`） |
| DFX（针对工作负载） | `fn.cluster.dfx` | 是 | 是（`USE`） |
| DFX（集群级诊断） | `fn.cluster.dfx` | 否 | 是（`ADMIN`） |
| 集群列表/健康 | `fn.cluster.view` | 否 | 是（只返回可见集群） |
| 集群注册/隔离/下线 | `fn.cluster.manage` | 否 | 是（`ADMIN`） |
| 配额查看 | `fn.cluster.quota` | 是 | 是（聚合可见集群） |
| 配额修改 | `fn.cluster.quota` | 是 | 是（`ADMIN`） |
| 凭证轮换/吊销/破窗 | `fn.cluster.credential` | 否 | 是（`ADMIN` + 二次审批） |

**读不判集群、删不判集群、落点才判集群**——这三条是矩阵的核心。理由：读是历史事实，删是清理义务，只有「占用集群资源」的写才需要集群授权。

#### 3.3.4 撤销语义

| 撤销对象 | 立即影响 | 不立即影响 | 说明 |
| --- | --- | --- | --- |
| `USE` | 不能再提交/重启/扩缩/迁移到该集群 | 已有资源可读、可改元数据、可删除 | 撤权不回收资产，回收由资源范围权限决定 |
| `ADMIN` | 不能再纳管/改配额/轮换 | 已注册集群仍在册 | 需另一名管理员接管 |
| 集群 `CORDONED` | 所有新提交被拒（不论授权） | 已运行负载、读、删 | 隔离是运维动作，优先于授权 |
| 集群 `DECOMMISSIONED` | 所有写被拒 | 历史资源只读、可导出 | 资源标 `ORPHANED`，不删 |

#### 3.3.5 契约扩展

| 契约 | 增量 | 兼容性 |
| --- | --- | --- |
| `POST /registry/modules` | 新增 `clusterAware: bool`、`resourceTypes[].clusterScoped: bool`、`leaseTemplate`（枚举）、`crGroups[]`、`allowedNamespaces[]` | 可选；缺省 false，按单集群处理 |
| `GET /resources` | 入参新增 `clusterId`；返回描述符新增 `clusterId`、`clusterCode` | 可选；旧业务不返回时 OMS 标 `clusterId=null` |
| `GET /authz/scope` | 返回新增 `clusters: [{id, code, grant}]`、`clusterVersion` | 可选；旧业务忽略 |
| `GET /authz/snapshot` | 快照新增 `user_group_cluster`、`cluster_rg_binding`、`clusterVersion` | 同上；仍只用于展示/映射，不作判定 |
| `POST /authz/check`（新增） | 入参 `(sid, action, resourceGroupId, clusterId)`；返回 `allow/deny/reason` | 仅内部服务可调，mTLS + client_id |
| `POST /metering/report` | 新增 `clusterId`、`deviceId`、`periodStart/End`、`dedupeKey` | 旧业务可缺省为 `default` |
| `POST /audit/oplog` | 新增 `clusterId`、`origin`、`eventTime` | 同上 |

**落点判定必须走实时 `authz/check`，不能只靠 scope 缓存。** 既有设计中 `scope` 按 sid 缓存 ≤60s，用于列表过滤可以，用于「能不能提交到 C1」就太慢；提交是低频操作，多一次同步调用换 1s 内生效，值得。读过滤仍用 scope，维持 60s 缓存，不改变 HLD-001 的语义。

#### 3.3.6 变更传播

- 任何授权变更（角色权限、组-资源组、组-集群、绑定）在同一事务里递增 `authz_version`，写 outbox；提交后清 `perm`/`rg`/`clusters` 缓存并写 `stale`。
- 中心判定读 `stale` → 会话缓存 → 回源，与 HLD-001 3.1.6 一致，目标 ≤1s。
- 业务读过滤：按 sid 缓存 scope ≤60s；撤销组-资源组后，最坏 60s 内列表仍可能多显示，但点进去的详情会 403（详情走实时判定）。这是既有取舍，多集群不放大。
- 数据面令牌另算：TTL 5–15min + 撤销清单推送（3.7.3、5.7），不依赖 scope。

### 3.4 认证与会话

| 项 | 多集群做法 | 与 HLD-001 的差异 |
| --- | --- | --- |
| 登录 | **只在中心**；业务集群无登录页、无用户目录 | 无 |
| JWT | `iss=oms-center`、`aud=oms`、`sid`、`exp`；不含权限、不含集群清单 | `aud` 增加 `oms` 显式值 |
| 会话存储 | 只在中心 PG；Redis 只加速 | 无 |
| 会话撤销 | 中心写 `stale` + 撤销事件；业务读过滤 60s 内生效 | 无 |
| 机器令牌 | `client_credentials`，`client_id` 绑定允许的模板与集群 | 新增绑定 |
| CAS/SSO | 不变；SLO 单点登出只打中心 | 无 |
| 数据面令牌 | 建议 OMS 签发短期 JWT（`aud=inference:<code>`），me-filter 本地验签 | **新增**，见 3.7.3 |

业务集群不设登录入口，是因为那里没有需要登录的管理面。若某业务模块坚持在集群内提供页面，它必须把登录重定向到中心，并接受「中心不可用时页面不可用」——这与 MC-R-02 一致。

### 3.5 证书与密钥分域

#### 3.5.1 两类证书，两种寿命

HLD-001 的集群内证书是 50 年（CA 100 年），靠「换证 = 换 Secret」维持。跨集群不能沿用：

| 类别 | 签发者 | 寿命 | 轮换 | 用途 |
| --- | --- | --- | --- | --- |
| 集群内 TLS / mTLS | 内部 CA | 50 年 | 手动/Job | 单集群内 Nginx、准入 |
| **跨集群客户端证书** | 中心 CA | **90 天** | agent 自动，60 天起轮换 | agent↔中心、业务服务↔OMS |
| 数据面入口证书 | 中心 CA 或客户 CA | 90 天 | 自动 | 推理入口 TLS |

90 天不是拍脑袋：没有 CRL/OCSP 的前提下（AR-07），短寿命是唯一能约束「泄露后长期可用」的手段。轮换提前 30 天，重叠 15 天，失败告警但不阻断已建立的连接。

#### 3.5.2 为什么不做「每集群中间 CA」

曾考虑 root → per-cluster intermediate → leaf，理由是「集群被攻破时只暴露一个中间 CA」。否决理由：agent 要把中间 CA 私钥放在集群里，而集群管理员本来就能读 Secret（AR-01），等于把「能给自己签发任意证书」的能力送出去；而它换来的收益只是「不暴露中心 root」——中心 root 本来就不出中心。**v1 用中心 CA 直接签叶子，SAN 绑定集群**；等出现「集群需要给本地服务自发证书」的需求，再引入带 Name Constraints 的中间 CA。

#### 3.5.3 kid 分域

| kid | 归属 | 存放 | 用途 |
| --- | --- | --- | --- |
| `oms` | 中心 | `kmc-oms` | 中心自身密文（DB 口令、SMTP 等） |
| `mc-<code>` | 某业务集群 | 中心 `kmc-oms` + 该集群 agent 挂载 | 该集群长期凭证、集群内业务密文 |
| `dp-<code>` | 数据面 | 该集群 | 推理请求中的敏感字段 |

规则：**kid 按数据归属域划分，不按调用方位置划分**。上海集群产生的密文用 `mc-sh`，拿到北京也只用 `mc-sh` 解；调用方在哪不影响。这样跨集群搬迁时不需要重新加密，也不会因为「在哪个集群调用」而换钥。

每个 agent 只挂载本集群的 kid 与证书；OMS 中心侧持有全部 kid，但按请求裁剪。同 kid 下无逐调用授权（AR-15）在多集群下不变，只是分域更细。

#### 3.5.4 身份标识

- agent：SAN URI `urn:oms:cluster:<code>:agent`，客户端证书由中心签发；中心侧按 URI 反查集群，不信任 CN。
- 业务服务：SAN URI `urn:oms:service:<module>`；调 OMS 内部接口时双向 mTLS。
- 中心 Nginx→OMS：沿用集群内 mTLS，不跨集群。
- 禁止：一张证书给多个集群用；用 IP 做身份；用共享 Secret 做双向认证。

### 3.6 配额与两级调度

#### 3.6.1 两级配额

| 层级 | 位置 | 权威 | 作用 |
| --- | --- | --- | --- |
| 资源组 × 集群配额 | 中心 `cluster_quota` | 是 | 上限、审批、报表、License |
| Volcano 队列 | 业务集群 | 否（由中心同步） | 本地排队、抢占、gang 调度 |

中心是唯一上限来源；集群侧队列只是执行副本。**不允许集群本地改配额**（改了也会被下一次同步覆盖，并触发漂移告警）。

#### 3.6.2 预占协议

跨集群提交不能靠「查一下余量再创建」——两个并发请求会同时通过。用**有 TTL 的预占**代替分布式事务：

```mermaid
sequenceDiagram
  participant B as 业务管理服务
  participant O as OMS
  participant K as 业务集群
  B->>O: POST /quota/reserve (rg, cluster, kind, amount, idempotencyKey)
  O->>O: available = limit - max(committed, observed) - held
  alt 余量足够
    O-->>B: reservationId, expiresAt=+10min
  else 不足
    O-->>B: 409 QUOTA_EXCEEDED
  end
  B->>K: 创建 CR
  alt 创建成功
    B->>O: POST /quota/confirm (reservationId, workloadRef)
  else 创建失败
    B->>O: POST /quota/release (reservationId)
  end
```

口径：

- `committed` = 已确认且工作负载未终态的预占之和；`observed` = 计量上报的实际用量。两者测的是同一件事，取 `max` 防止重复计数。
- `available = limit - max(committed, observed) - held`。
- 预占 TTL 10min，到期自动 `EXPIRED`；确认后保留到工作负载终态或 24h（之后以 observed 为准）。
- 幂等键唯一索引；重复请求返回同一 `reservationId`。
- 漂移：`|committed - observed| / limit > 10%` 告警，不自动改写。

#### 3.6.3 集群选择

- **v1 显式选择**：用户在 UI 选集群；不选则报错（MC-R-03）。默认值只能是「上次选择」，不能是「唯一可用集群」——隐式默认会在扩容后把负载静默送到错误集群。
- **v2 自动选择**：先按授权与 `binding=READY` 过滤，再按余量、健康、标签亲和、分布策略打分，选一个后仍然走预占；apply 失败则释放并换下一个（最多 2 次）。不做全局最优，不做跨集群抢占。
- 集群 `CORDONED`/`OFFLINE` 不参与选择；`DEGRADED` 参与但降权。

#### 3.6.4 与 Volcano 的映射

- 每 `(rg, cluster)` 一个队列 `q-<rg-code>`，capacity 等于该集群配额。
- 由 agent 以白名单方式 apply `volcano.sh/v1beta1 queues`（只此一种 CR），避免中心持有业务 CR 写权限。
- 同步失败：队列保持旧值，`QuotaSynced=false`，中心告警；不阻断已运行负载。
- 超卖：Volcano 允许 queue 内超卖（取决于配置），OMS 的预占是硬闸；两者不一致时以中心为准，漂移告警。

### 3.7 配置与制品分发

#### 3.7.1 配置分发

| 配置 | 消费者 | 载体 | 生效方式 |
| --- | --- | --- | --- |
| 模型路由 / 灰度权重 | Envoy / me-filter | 中心签名 manifest → agent 拉取 | 原子切换 + 健康检查失败回滚 |
| 限流 / 配额 | Envoy | 同上 | 同上 |
| ACL / 令牌验签材料 | me-filter | 同上 | 同上 |
| 集群参数（日志级别等） | agent / 执行套件 | 同上 | 重启或热加载按组件能力 |

- 拉取协议：`GET /oms-agent/v1/config?since=<version>`；中心返回全量或增量 + Ed25519 签名；agent 验签、校验版本单调（回退即拒），写版本目录，`current` 符号链接原子切换。
- 保留最近 3 个版本用于回滚；回滚也走同一签名校验。
- 配置版本与业务模块版本解耦：配置只描述行为，不携带镜像 tag。

#### 3.7.2 制品分发：选 Y

| 方案 | 结论 | 理由 |
| --- | --- | --- |
| X 全局共享存储（所有集群挂同一 NAS/对象网关） | **否决** | 跨机房挂载对延迟/丢包极敏感；一个集群的 IO 会打爆共享带宽；故障域合并，违背 K3 |
| Y 内容寻址 + 按需分发 | **采纳** | 各集群本地缓存，传输可限速、可断点续传、可去重；故障域隔离 |
| Z 中心对象存储 + 推理时远程读 | 否决 | 推理加载延迟不可接受；中心成为数据面单点 |

设计要点：

- 制品标识 `sha256:<hash>`；同一模型版本在所有集群是同一个 hash。
- 每集群状态：`MISSING → SYNCING → READY`，失败 `FAILED`，被新版本替代 `STALE`。
- **发布门禁**：服务/版本在某集群激活前，该集群必须 `READY`；批量发布时逐集群检查，部分失败不回滚已成功的集群，但整体标「部分成功」并列出缺口。
- 传输由业务 `artifact-sync` 负责（旧底座实现）；OMS 只存状态、做门禁、做容量水位告警，**不搬字节**。
- 去重：同 hash 只存一份；GC 按「无引用 + 超过保留期」回收，回收前二次确认。
- 限速与窗口：可按机房配置带宽上限与允许时段；跨机房默认不超过链路 50%。

#### 3.7.3 数据面令牌

推理请求的鉴权目前在 me-filter 做「本地 Redis 缓存 + 未命中远程校验」。多集群下远程校验会跨机房，且中心故障即数据面失效。建议：

- OMS 为数据面签发**短期 JWT**：`aud=inference:<clusterCode>`、`sub=调用方`、`scope=[...]`、`exp ≤15min`；签名密钥与管理系统分离（独立 kid `dp-<code>`）。
- me-filter 通过配置分发拿到 JWKS，本地验签 + 校验 `aud`/`exp`/`scope`；不再逐请求回源。
- 撤销：短期 TTL 是主手段；撤销清单（jti 集合）随配置分发，P95 ≤2s；清单断流超过 5min 则拒绝新请求（fail-closed），已建立连接不受影响。
- 旧的不透明 token 保留一条兼容路径：本地缓存未命中时回源一次，回源失败即拒。

这是**建议**而非定论（MC-O-13）：它要求旧底座改 me-filter 的验签逻辑，收益是数据面彻底摆脱中心依赖。

### 3.8 监控与可观测

| 原则 | 做法 | 反例 |
| --- | --- | --- |
| 本地采集 | 每集群 Prometheus，保留 15 天 | 所有指标直传中心 |
| 本地决策 | HPA/队列/重试在集群内闭环 | HPA 依赖中心指标 |
| 中心联邦 | 中心 Thanos/联邦只读查询，按 `cluster` 标签下钻 | 中心接管全部 series |
| 告警收敛 | 本地 Alertmanager → agent 批量 → 中心台账；按 fingerprint 去重 | 每个集群直连中心 Alertmanager |
| 标签统一 | `cluster`、`resource_group`、`module`、`workload` 四个必填标签 | 各集群自定义标签 |

中心必须有的多集群自监控指标：

| 指标 | 阈值 | 含义 |
| --- | --- | --- |
| `mc_heartbeat_age_seconds` | >90 告警 | 集群失联 |
| `mc_agent_spool_bytes` | >80% 容量告警 | 上报积压 |
| `mc_lease_latency_p95` | >200ms 告警 | 租约签发慢 |
| `mc_lease_errors_total` | 5min 内 >10 | 凭证/网络问题 |
| `mc_credential_expiry_days` | <30 告警 | 轮换失败 |
| `mc_config_version_lag` | >3 个版本 | 配置分发卡住 |
| `mc_quota_drift_ratio` | >10% | 配额与队列不一致 |
| `mc_admission_failures_total` | 任一失败 | 准入/升级问题 |

### 3.9 审计、计量与 License 聚合

#### 3.9.1 审计批次

agent 把业务上报的审计与自身操作日志打成批次：

```json
{
  "batchId": "01JC...",
  "clusterId": "01JA...",
  "seq": 1024,
  "count": 500,
  "prevHash": "sha256:...",
  "hash": "sha256:...",
  "hmac": "base64:...",
  "events": [
    {"eventId": "...", "eventTime": "...", "actor": "...", "action": "...", "resource": "...", "result": "..."}
  ]
}
```

- 中心校验 HMAC、`seq` 连续、`prevHash` 衔接；断链/缺口立即告警。
- 去重键 `(clusterId, seq)`；重复批次返回已接收，不重复入库。
- `eventTime` 由集群给，`receivedAt` 由中心给；排序与展示用 `receivedAt`，偏差 >30s 标 `clock_skew`。
- 中心 `operation_log` 增列 `cluster_id`、`origin`（CENTER/CLUSTER/AGENT）、`batch_id`、`event_time`；按 `received_at` 月分区。
- 保留与转储沿用 HLD-001：审计不可删，转储单 zip（含 manifest 与 SHA-256），保留 10 个包。

#### 3.9.2 计量

- agent 每 60s 聚合一次：按 `(cluster, rg, metric, deviceType, period)` 汇总，不全量转发原始点。
- 去重键 `sha256(cluster|device|metric|periodStart|periodEnd|value)`；中心幂等入库。
- 迟到窗口 7 天；超过窗口的补报只入流水，不回算历史账单（避免已出账数据漂移）。
- 计量项仍由业务注册、OMS 通配匹配，不内置清单。

#### 3.9.3 License

| 项 | 多集群做法 |
| --- | --- |
| ESN | 只在中心生成与保存；业务集群不生成 ESN |
| 授权范围 | 全网 NPU 总数（各 ACTIVE 集群 allocatable 之和，按 device UUID 去重） |
| 校验点 | 只在提交/发布时检查，返回标志 + 告警；**不杀已运行负载** |
| 失效 | 未导入/过期/吊销只影响商业授权提示，不影响 OMS 自身功能（R-09） |
| 超限 | 新增集群或扩容导致总数超限 → 告警 + 标志；是否阻断由业务决定 |
| 离线集群 | 用最后一次上报值；恢复后补报；期间可能短暂超发，由告警兜底 |

P1 只做「总量 + 告警」，不做按集群配额扣减；按集群的 License 细分是商业策略，等产品确认（MC-O-15）。

### 3.10 DFX 与任务中心

- DFX 作业由 agent 执行（3.2.3 的 `dfx-runner` 也可用，但优先 agent，避免业务持有 Job 写权限）。
- 作业模板白名单：`log-collect`、`diag`、`netcheck`、`diskcheck`、`npu-health`；每个模板固定镜像（按 digest）、固定命令、参数 JSON Schema 校验。
- 资源限制：CPU 1 / 内存 1Gi / 超时 1h / 产物 ≤200MB；产物加密后回传，中心按 `taskId` 归档到 `oms-data`。
- 审批：`fn.cluster.dfx` + `USE`；跨资源组或集群级诊断要 `ADMIN`；破坏性动作（如重启节点）**不提供**。
- 审计：模板 id、参数 hash、发起人、目标集群、结果；参数中的敏感值脱敏。

任务中心本身不变（`task` 表在中心），新增任务类型 `MC_DFX`、`MC_ARTIFACT_SYNC`（后者只跟踪状态，不搬字节）。

### 3.11 备份与恢复

- 中心备份：沿用 HLD-001，新增 `cluster_registry`、`cluster_credential`、`user_group_cluster`、`cluster_quota`。凭证密文依赖 KMC 主密钥，**恢复时必须先恢复 KMC**，否则凭证不可解。
- 业务组件备份：OMS 调模块注册的 `backupEndPoint`，入参新增 `clusterId`；模块自行决定备份哪些集群侧数据（CR、PVC 清单、配置），返回 tar.gz；OMS 只负责编排、加密、留存。
- 灾难恢复顺序：① 中心 PG + KMC → ② 中心 OMS/Nginx → ③ agent 重连（证书丢失则用新 join token 重新 enroll）→ ④ 业务集群对账 → ⑤ 恢复未完成的任务。**不要从中心恢复业务集群**，业务集群的 etcd/PVC 由各自备份体系负责。
- RTO/RPO（v1，单中心）：中心 RTO ≤4h、RPO ≤24h；业务集群 RTO/RPO 由执行套件与业务定义。这是 AR-MC-02，必须在评审时确认可接受。
- 集群注销：先完成审计/计量回流与备份，再归档元数据；K8s 命名空间由运维删除，OMS 不代删。

---

## 4. 上层业务模块适配

本章是**交付给旧底座团队的规格**：写清每个模块必须改什么、不必改什么、怎么验收。OMS 团队负责提供 `oms-mc-client` 与契约实现，业务团队负责把模块接上去。

### 4.0 交付边界

| 事项 | 提供方 | 形式 | 冻结时点 |
| --- | --- | --- | --- |
| 集群/租约/配额/审计/计量接口 | OMS | OpenAPI + 联调用 Mock | P1 开工前 |
| `oms-mc-client` SDK | OMS | Maven 包 + 示例 | P1 第 2 周 |
| 资源描述符与错误码扩展 | OMS | 契约文档 v1.1 | P1 开工前 |
| 模块侧资源模型改造 | 业务 | 各模块 DD 增量 | P1 第 4 周 |
| 状态上报与对账 | 业务 | 代码 + 对账任务 | P2 开工前 |
| 数据面配置与验签 | 业务（me-filter） | 代码 | P2 第 2 周 |
| 制品分发 | 业务（artifact-sync） | 代码 | P2 第 4 周 |
| 联调与混沌测试 | 双方 | 用例集 + 报告 | 每个里程碑 |

### 4.1 六条适配原则

1. **只改落点，不改判定**：业务不实现权限判定，只传 `clusterId` 与 `resourceGroupId`；判定由 OMS 做（实时 `authz/check`）。业务里出现 `if (user.hasCluster(...))` 就是错的。
2. **一次请求只面向一个集群**：禁止在请求路径里扇出到多个集群；跨集群聚合只允许在读接口的列表页做，且必须分页/限时。
3. **期望态在中心，观测态在集群**：两套字段、两个写者；中心不拿观测态覆盖期望态，集群不回写期望态。
4. **跨集群调用必须可重试、幂等、有超时**：默认连接超时 2s、读超时 10s；重试只对幂等请求，最多 2 次，指数退避。
5. **不持有长期凭证**：只用租约；token 不落盘、不进日志、不进前端、不进异常堆栈。
6. **失败必须显式**：`CLUSTER_UNREACHABLE`、`QUOTA_EXCEEDED`、`NO_CLUSTER_GRANT`、`ARTIFACT_NOT_READY` 分开报；禁止静默回退默认集群。

### 4.2 契约增量

所有增量都是**可选字段**，旧实现忽略即可；破坏性变更走 v2 路径，不在 v1 内改语义。

| # | 契约 | 方向 | 新增 | 必填 | 失败语义 |
| --- | --- | --- | --- | --- | --- |
| 1 | `POST /oms/internal/v1/registry/modules` | 模块 → OMS | `clusterAware`、`resourceTypes[].clusterScoped`、`leaseTemplate`（枚举）、`crGroups[]`、`allowedNamespaces[]` | 否（缺省 false） | 注册失败则模块不可用；不得降级为单集群 |
| 2 | `GET /resources?type=&ids=&clusterId=` | OMS → 模块 | 入参 `clusterId`；返回 `clusterId`、`clusterCode` | 否 | 失败标「清单陈旧」，不删归属 |
| 3 | `POST <backupEndPoint>` | OMS → 模块 | `clusterId` | 是（多集群模块） | 该组件备份失败，不阻断其他组件 |
| 4 | `GET /oms/internal/v1/authz/scope` | 模块 → OMS | 返回 `clusters[]`、`clusterVersion` | 否 | 失败拒绝，fail-closed |
| 5 | `GET /oms/internal/v1/authz/snapshot?since=` | 模块 → OMS | 快照含集群授权与绑定 | 否 | 失败沿用上次，但不得用于判定 |
| 6 | `POST /oms/internal/v1/authz/check` | 模块 → OMS | **新增**：`(sid, action, resourceGroupId, clusterId)` | 是（落点判定） | 失败拒绝；不得本地放行 |
| 7 | `POST /oms/internal/v1/metering/report` | 模块 → OMS | `clusterId`、`deviceId`、`periodStart/End`、`dedupeKey` | 是 | 失败重试，不阻断 |
| 8 | `POST /oms/internal/v1/audit/oplog` | 模块 → OMS | `clusterId`、`origin`、`eventTime` | 是 | 失败重试，超限告警 |

两条补充规则：

- **集群侧组件不直连中心**：`xpu-info`、`ai-executor`、`artifact-sync` 等把请求发到本集群 agent 的**同名端点**（`/oms/internal/v1/audit/oplog`、`/metering/report`、`/artifacts/state`），agent 校验来源后加 `origin` 转发。业务代码只改 base URL，不改协议。
- **错误码统一**：新增 `MC_` 前缀错误码（附录 A），与既有 `0404xxxx` 体系并存；HTTP 状态与 `code` 的映射沿用 8.2。

### 4.3 运行态上报（业务自建）

中心业务服务必须能回答「这个工作负载现在怎么样」，且不依赖中心 watch 集群。定义模块内部契约（不属于七契约，由各模块 DD 定义）：

```http
POST /<module>/internal/v1/workloads/status
{
  "reports": [
    {
      "workloadId": "01JC...",
      "clusterId": "01JA...",
      "observedState": "RUNNING",
      "observedAt": "2026-11-17T10:00:00Z",
      "reportSeq": 42,
      "reason": "",
      "endpoints": ["10.0.0.21:8080"],
      "conditions": [{"type": "Ready", "status": "True"}]
    }
  ]
}
```

| 规则 | 要求 |
| --- | --- |
| 形式 | 全量快照，不做增量；重复上报无副作用 |
| 频率 | 状态变化即报 + 每 30s 心跳式全量 |
| 顺序 | `reportSeq` 按 `(workloadId, clusterId)` 单调；乱序丢弃 |
| 缺失 | 超过 2 个周期未报 → `STALE`；超过 10 个 → `UNKNOWN` |
| 删除 | 只有显式 `DELETED` 事件才置删除；**缺报不等于删除**（MC-R-07） |
| 对账 | 每 5min 全量对账一次；差异 >1% 告警 |

`observedState` 枚举：`PENDING`、`RUNNING`、`SUCCEEDED`、`FAILED`、`CANCELLED`、`UNKNOWN`、`DELETED`。`UNKNOWN` 是合法状态，UI 必须能展示，不能当成失败。

### 4.4 模块类型适配矩阵

| 模块类型 | 代表 | 必须改 | 不必改 | 验收断言 |
| --- | --- | --- | --- | --- |
| 管理服务 | model_manage、dataset、service | 资源加 `clusterId`；接租约；配额预占；状态对账；UI 集群选择 | 权限判定逻辑 | 不传 `clusterId` 提交 → 400；传未授权集群 → 403；预占失败 → 409 |
| 控制器 | controller-manager | CR 加 `oms.huawei.com/cluster-id` 标签；上报观测态；不再假设单集群 | 调度算法 | 同一 CR 名在两个集群可共存；删除只影响本集群 |
| 执行器 | ai-executor | 按 `clusterId` 拉制品；作业状态上报；失败原因分类 | 镜像与启动参数 | 制品未就绪时拒绝启动并报 `ARTIFACT_NOT_READY` |
| 数据面 | Envoy、me-filter | 配置从 agent 拉；JWKS 本地验签；本地 Redis 只存本集群 | 插件链 | 断中心 30min，已建立推理不断；新请求按策略失败 |
| 采集 | xpu-info | 本地聚合；经 agent 上报；补 `clusterId`/`deviceId` | 采集项 | 断网 24h 后恢复，数据不丢不重 |
| 制品 | artifact-sync | 内容寻址；断点续传；限速；状态上报 | 存储协议 | 100GB 制品 15min 内到齐；hash 不符拒绝激活 |
| 前端 | 控制台模块页 | 集群选择器；集群列/筛选；`UNKNOWN` 态；错误分类 | 页面主体 | 无可用集群时提交按钮禁用并说明原因 |

### 4.5 资源模型改造

每个跨集群资源至少增加五个字段：

| 字段 | 类型 | 约束 | 说明 |
| --- | --- | --- | --- |
| `clusterId` | string | **创建后不可变**；新建必填 | 落点；跨集群迁移 = 新建 + 删除（v2 才做原地迁移） |
| `clusterCode` | string | 只读、冗余 | 列表展示，避免每次 join |
| `desiredState` | enum | 中心写 | 期望态 |
| `observedState` | enum | 集群写 | 观测态，见 4.3 |
| `observedAt` | timestamp | 集群写 | 观测时间；过期判 `STALE` |

约束调整：

- 唯一索引从 `(resource_group_id, name)` 改为 `(resource_group_id, cluster_id, name)`；否则两个集群不能有同名工作负载。
- 全局 ID 仍用 ULID；`(clusterId, namespace, name)` 只作为集群内定位。
- 外部引用（如服务引用模型版本）必须同时带 `artifactId` 与 `clusterId`，不能只带名字。
- 删除语义：中心置 `DELETING` → 删 CR → 收到 `DELETED` 观测 → 中心置 `DELETED`；超时 24h 未确认置 `ORPHANED`，**不物理删元数据**。

存量数据迁移（旧底座执行）：

1. 新增可空 `cluster_id`；
2. 全部回填为默认集群 id，并打 `legacy=true`；
3. 双写期：新数据必填，旧数据读取时补默认值；
4. 校验无空值后加 `NOT NULL`；
5. UI 对 `legacy=true` 显示「未标注集群」，禁止作为新提交目标，但允许读/删。

### 4.6 生命周期与失败路径

```mermaid
sequenceDiagram
  participant UI as 控制台
  participant BM as 业务管理服务（中心）
  participant O as OMS
  participant K as 业务集群
  participant AG as oms-agent
  UI->>BM: 提交（rg, clusterId, spec）
  BM->>O: authz/check（sid, action, rg, cluster）
  O-->>BM: allow
  BM->>O: 配额预占 reserve
  O-->>BM: reservationId（TTL 10min）
  BM->>O: 申请租约（sid, template, namespace）
  O-->>BM: 短时 token
  BM->>K: 创建 CR（带 cluster-id 标签）
  K-->>BM: 201 Created
  BM->>O: 确认预占 confirm(workloadRef)
  AG->>O: 观测态批次 / 审计 / 计量
  O-->>UI: desired + observed
```

失败路径必须逐条实现，不能只写 happy path：

| 失败点 | 处理 | 用户可见 |
| --- | --- | --- |
| 预占失败 | 不创建 CR；返回 409 + 缺口 | `QUOTA_EXCEEDED`，显示剩余量 |
| 判定失败 | 不创建；返回 403 | 按失败维度提示：无集群授权 / 无资源范围 / 无能力 |
| 租约失败 | 释放预占；返回 503 | `LEASE_DENIED`，附 traceId |
| apply 409 | 按幂等键查已有对象，复用 | 成功或 `CONFLICT` |
| apply 403 | 释放预占；告警配置漂移 | `CLUSTER_RBAC_MISMATCH` |
| apply 超时 | 不重试创建；先按 label 查，查到即成功 | `UNKNOWN`，可刷新 |
| confirm 失败 | 重试 3 次；仍失败靠对账修正 | 无感 |
| 删除超时 | 保持 `DELETING` 重试；24h 后 `ORPHANED` | 显示「删除未确认」 |
| 状态缺失 | 标 `STALE`/`UNKNOWN`，不删 | 黄色/灰色状态 |

幂等键建议：`sha256(module|resourceGroupId|clusterId|name|specHash)`，写进 CR 的 annotation（`oms.huawei.com/idempotency-key`），重试前先查。

### 4.7 数据面适配

| 项 | 要求 | 原因 |
| --- | --- | --- |
| 配置来源 | 只从本集群 agent 拉，不直连中心 | 中心故障不影响已运行推理 |
| 缓存 | 本地 Redis 只存本集群数据；禁止跨集群共享 Redis | 避免故障域与数据越界 |
| 令牌 | 本地验签 + `aud` 校验 + `exp`；撤销清单断流 5min 即拒新请求 | 不逐请求回源 |
| 路由 | 每集群一份路由表；全局名由 DNS 解析，不在网关里做跨集群转发 | 避免中心成为数据面瓶颈 |
| 失败 | 配置缺失/验签材料过期 → 拒绝，不放行 | R-05 同源 |
| 连接 | 已建立的长连接不因中心抖动断开；新连接按策略 | 训练/推理长任务 |

### 4.8 制品与存储

- 模型/数据集元数据在中心，字节在集群；同一版本用同一 `sha256`。
- 激活门禁：目标集群 `artifactState=READY` 才允许发布；部分集群未就绪时，发布结果必须逐集群展示，不能只报「成功」。
- 存储：每集群独立 StorageClass/PVC；禁止跨集群 RWX；存储配额纳入 `cluster_quota`。
- GC：无引用 + 超过保留期才回收；回收前展示影响面（哪些服务版本还在用）。
- 带宽：跨机房默认限速为链路 50%，可配窗口；同步失败退避，不无限重试打爆链路。

### 4.9 全局入口

| 项 | v1 做法 | 说明 |
| --- | --- | --- |
| 命名 | `<service>.<rg>.<global-domain>`；调试用 `<service>.<cluster>.<global-domain>` | 全局名不指向中心 |
| 解析 | DNS/GSLB，健康检查后返回可用集群 A 记录，TTL 30s | 不做全局七层代理 |
| 健康 | 数据面 `/healthz` 独立于管理面 | 避免管理面抖动误摘流量 |
| 故障切换 | 摘除不健康记录；客户端重试幂等请求 | 切换粒度受 TTL 限制（AR-MC-04） |
| TLS | 集群入口证书，中心 CA 或客户 CA 签发，90 天 | 不用中心入口证书 |
| 限流 | 集群入口按租户/模型限流 | 中心不参与 |

明确不支持：跨集群会话保持、全局请求排队、按用户的地理路由（P2 再评估）。

### 4.10 调度与配额

- UI 流程：选资源组 → 集群列表（只显示 `USE` + `binding=READY` + 健康）→ 显示该集群余量 → 提交。
- 提交必须「先预占、再创建、后确认」；三步缺一不可。
- v1 不做自动选集群；v2 的自动选择也必须走预占，且失败可回退到用户手选。
- 不做跨集群 bin-packing：那需要全局资源视图与抢占语义，收益低、复杂度高。

### 4.11 UI 适配

| 位置 | 要求 |
| --- | --- |
| 集群选择器 | 只列可用集群；记住上次选择；**不提供「默认集群」隐式项** |
| 列表 | 增加「集群」列与筛选；支持「全部集群」只读视图 |
| 详情 | 显示期望态与观测态两行，观测时间与新鲜度 |
| 异常态 | `UNKNOWN`/`STALE`/`ORPHANED` 各有独立样式与解释文案 |
| 批量操作 | 逐集群结果；部分成功必须列失败集群与原因 |
| 错误提示 | 按 4.2 的错误码给可操作建议（扩容/申请授权/等制品） |

### 4.12 反模式

| 反模式 | 后果 | 正确做法 |
| --- | --- | --- |
| 业务自己保存 kubeconfig | 凭证扩散，无法轮换与审计 | 只用租约 |
| 业务直接 watch 所有集群 | N 条长连接、缓存爆炸、网络抖动雪崩 | 上报 + 对账 |
| 提交时「查余量再创建」 | 并发超卖 | 预占 |
| 未传 `clusterId` 落默认集群 | 扩容后静默错投 | 必填；迁移期打 legacy |
| 业务内做权限判断 | 与 OMS 判定不一致，撤权不生效 | 调 `authz/check` |
| 跨集群共享 Redis | 故障域合并、数据越界 | 每集群独立 |
| 中心同步等待集群 ACK 才返回 | 中心被集群拖死 | 异步 + 观测态 |
| 缺报即判删除 | 网络抖动导致误删元数据 | 显式 `DELETED` + 宽限 |
| 全局代理转发推理 | 中心成数据面瓶颈 | DNS + 客户端重试 |
| 用同一张客户端证书访问所有集群 | 一处泄露全网通行 | 按集群分域 |

### 4.13 验收清单

功能：

- [ ] 不传 `clusterId` 的新建请求返回 400（迁移期 `legacy` 除外）。
- [ ] 传未授权集群返回 403，且错误码为 `MC_NO_CLUSTER_GRANT`。
- [ ] 同一资源组在两个集群可创建同名工作负载，互不冲突。
- [ ] 集群 `CORDONED` 后新提交被拒，已运行负载不受影响。
- [ ] 制品未就绪时发布被拒，错误码 `MC_ARTIFACT_NOT_READY`。
- [ ] 批量发布部分失败时，逐集群结果可见。

一致性：

- [ ] 预占并发 50 个请求，成功数不超过余量，无超卖。
- [ ] 预占超时 10min 后自动释放，余量恢复。
- [ ] `confirm` 丢失后，对账任务能把 `committed` 修正到与 `observed` 一致。
- [ ] 状态乱序到达时，旧 `reportSeq` 被丢弃。
- [ ] 中心与集群配额漂移 >10% 时产生告警。

故障：

- [ ] 拔掉中心网络 30min：已运行推理/训练继续；新提交失败且报错明确；恢复后自动对账。
- [ ] 拔掉单个集群网络 24h：该集群资源 `UNKNOWN`；中心无 delete 调用；恢复后状态收敛。
- [ ] agent 停止 10min：控制流仍可用（租约直连）；状态流积压；恢复后补传不重复。
- [ ] 集群时钟偏移 5min：审计标记 `clock_skew`，不丢事件。
- [ ] 中心 PG 主备切换：租约签发中断 <30s；无重复扣减。

安全：

- [ ] 页面/日志/异常中搜索不到长期凭证与租约 token。
- [ ] 删除某 client 的 SA 后，其全部租约在 1 个 API 调用内失效。
- [ ] 撤销用户组集群授权后，新提交在 1s 内被拒；历史资源仍可读。
- [ ] 集群证书过期后 agent 自动轮换，无需人工。
- [ ] 伪造 join token 无法 enroll；重放失败。

性能：

- [ ] `authz/check` P95 ≤20ms（含网络）。
- [ ] 租约签发 P95 ≤200ms。
- [ ] 1,000 事件/s 审计上报时，中心入库延迟 P95 ≤30s。
- [ ] 单集群 2,000 工作负载时，列表页 P95 ≤1s。

### 4.14 改造顺序

1. **契约与 SDK**（OMS）：OpenAPI、`oms-mc-client`、Mock、错误码。
2. **资源模型**（业务）：加字段、改唯一索引、存量回填、UI 只读展示。
3. **租约客户端**（业务）：替换直连 K8s 的 client 构造；缓存到 80% TTL；401 只重试一次。
4. **实时判定与预占**（业务）：提交路径接入 `authz/check` + `reserve/confirm/release`。
5. **状态上报与对账**（业务）：4.3 契约 + 5min 对账任务。
6. **制品与数据面**（业务）：内容寻址、门禁、配置拉取、本地验签。
7. **DFX 与运维**（OMS + 运维）：agent 作业模板、日志收集。
8. **混沌测试**（双方）：按 4.13 故障项逐条演练。

依赖关系：1 → 2 → 3 → 4；5 可与 4 并行；6 依赖 3；7 依赖 agent 可用；8 最后。

---

## 5. 故障域与边缘自治

### 5.1 分平面原则

多集群的可用性不能用「一个整体是否可用」描述，必须分平面：

| 平面 | 内容 | 依赖中心 | 故障时用户感知 |
| --- | --- | --- | --- |
| 控制面 | 提交、发布、删除、扩缩、迁移 | **是** | 操作失败，报错明确 |
| 运行面 | 已提交的训练/推理、HPA、队列 | 否 | 无感，任务继续 |
| 数据面 | 推理请求 | 否（仅配置/令牌材料） | 无感或按策略拒绝 |
| 观测面 | 指标、日志、告警 | 部分 | 本地仍可看，中心延迟 |
| 审计面 | 操作审计、计量 | 部分 | 本地缓冲，恢复后补传 |

规则：**下游平面不因上游平面故障而停摆，但也不替上游做决定**。运行面不因为中心失联就重启负载；数据面不因为中心失联就放行未授权请求。

### 5.2 故障矩阵

| # | 场景 | 控制面 | 运行面 | 数据面 | 观测/审计 | 恢复动作 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 中心 OMS 进程不可用 | 全停（5xx） | 继续 | 继续 | 本地告警；审计缓冲 | 重启；会话不丢（PG） |
| 2 | 中心 PG 不可用 | 全停 | 继续 | 继续 | 同上 | 切主备；租约签发暂停 |
| 3 | 中心 Redis 不可用 | 降级（每请求查库） | 继续 | 继续 | 同上 | 重启；缓存重建 |
| 4 | 单个集群 API 不可达 | 该集群操作失败 | 该集群 Pod 继续（kubelet 自治） | 该集群继续 | 心跳丢失 → `UNREACHABLE` | 恢复后对账 |
| 5 | 整个业务机房断网 | 该集群操作失败 | 继续 | 本地继续；全局名摘除 | 本地缓冲 | 网络恢复后补传 |
| 6 | agent 停止 | 该集群 DFX/状态流停；租约仍可用 | 继续 | 继续 | 状态积压 | 重启 agent；WAL 续传 |
| 7 | 集群→中心单向断 | 同上 | 继续 | 继续 | 上报积压 | 恢复后补传 |
| 8 | 中心→集群单向断 | 该集群写失败；读可能可用 | 继续 | 继续 | 心跳仍在，健康误判 | 以主动探活为准 |
| 9 | 高延迟/丢包（RTT>200ms） | 超时增多；租约慢 | 继续 | 可能有长尾 | 上报延迟 | 限流 + 增大超时；不自动切中心 |
| 10 | 时钟偏移 >30s | 审计排序异常 | 继续 | 令牌 `exp` 可能偏差 | 标 `clock_skew` | 校时；必要时重签令牌 |
| 11 | 跨集群证书过期 | 该集群 agent/租约失败 | 继续 | 继续 | 告警 | 自动轮换；失败则人工 |
| 12 | 凭证轮换失败 | 新租约失败 | 继续 | 继续 | 告警 | 修轮换；旧凭证重叠期内可用 |
| 13 | 配额漂移 | 提交可能被拒/超卖 | 继续 | 继续 | 告警 | 对账修正；以中心为准 |
| 14 | 制品同步失败 | 发布被门禁拦住 | 已运行继续 | 已加载模型继续 | 状态 `FAILED` | 重试/换源；不删旧版本 |
| 15 | 配置版本回退攻击 | — | — | 可能读错配置 | 告警 | 拒用低版本；回滚到 last-known-good |
| 16 | 集群被误删命名空间 | 该 RG 操作失败 | 该 RG 负载丢失 | 该 RG 失败 | 观测态缺失 | 从期望态重建；需人工确认 |

第 8 行值得单独说：中心→集群断、集群→中心通时，心跳还在，很容易误判「健康」。所以健康判定必须以**主动探活**为主，心跳只作辅助；两者矛盾时取「不可用」。

### 5.3 中心失联时到底停什么

| 能力 | 中心失联 0–5min | 5min–4h | >4h |
| --- | --- | --- | --- |
| 新登录 | 拒绝 | 拒绝 | 拒绝 |
| 已有管理会话 | 可用（本地 JWT 未过期） | 过期即失效 | 失效 |
| 新提交/发布/删除 | 拒绝 | 拒绝 | 拒绝 |
| 已运行训练/推理 | 继续 | 继续 | 继续 |
| HPA/队列 | 继续 | 继续 | 继续 |
| 数据面推理 | 继续 | 继续 | 继续 |
| 数据面新请求 | 允许（本地验签 + 撤销清单新鲜） | 仅持续到清单过期（默认 10min），之后拒绝 | 拒绝 |
| 撤销生效 | 本地清单有效 | 清单过期 → 按策略 | 拒绝新请求 |
| 审计/计量 | 本地缓冲 | 本地缓冲 | 缓冲满则背压 |
| DFX | 拒绝 | 拒绝 | 拒绝 |
| 全局名解析 | 继续（DNS 缓存） | TTL 到期后可能失效 | 依赖 DNS 容灾 |

「5min–4h」是**数据面**的自治区间，不是管理面。管理面在中心失联的第一秒就停——这是 MC-R-02 的代价，也是 R-05 的要求。

### 5.4 单集群失联

- 90s 未心跳 → `health=UNREACHABLE`、`state=OFFLINE`；不立即摘全局 DNS，等连续 3 次健康检查失败（默认 90s）再摘，避免抖动。
- 该集群上的资源：`observedState` 停止更新 → `STALE` → `UNKNOWN`；`desiredState` 不变。
- 配额：预占不释放（防止恢复后双花）；超过 24h 仍未恢复，标 `ORPHANED` 并释放预占，但**不删资源**。
- 新提交：该集群从可选列表移除；已排队但未 apply 的请求失败并释放预占。
- 恢复：先对账（5.5），再解除 `OFFLINE`/`UNREACHABLE`；对账不通过保持 `CORDONED`，不自动接流量。

### 5.5 恢复与对账

三个真相源：

| 源 | 位置 | 权威范围 |
| --- | --- | --- |
| 期望态 | 中心 DB | 用户意图：应该有什么、什么配置 |
| 实际态 | 集群 K8s API | 现在真的有什么 |
| 观测态 | 中心 DB（业务上报） | 业务看到的运行状态（缓存，可陈旧） |

对账规则：

1. **存在性以实际为准**：实际有、期望无 → 标 `ORPHANED`，**不自动删**，等人工确认。
2. **配置以期望为准**：实际有、期望有、spec 不一致 → 重新 apply（仅声明式字段）；apply 失败只告警，不回写期望。
3. **删除只认双条件**：期望 `DELETING` 且实际 `NotFound` → 才置 `DELETED`。
4. **观测态不参与对账结论**：它只用于展示与告警；与实际冲突时以实际为准，并触发一次立即上报。
5. **对账必须幂等**：同一轮重复执行不产生额外写；每轮有 `reconcile_id` 与统计。

对账频率：集群恢复时全量；平时每 5min 增量（按 `resourceVersion`/`generation`）。

### 5.6 脑裂、时钟与版本

- **脑裂**：中心是唯一写者，元数据不会双写。风险在「业务重试」——用幂等键 + 先查后建解决。集群侧控制器只认 CR，不认中心，因此分区期间仍能自愈；恢复后以 CR 为准。
- **强制下线后重连**：集群状态已是 `DECOMMISSIONED`，agent 重连必须被拒（409 `MC_CLUSTER_RETIRED`），并进入隔离；需要重新注册（新 code），不能「复活」。
- **时钟**：所有跨集群令牌用中心时间签发，API server 用自己的时间校验；偏差 >5min 会导致令牌立即过期或延长。NTP 是硬要求，偏差 >30s 告警，>5min 拒绝新租约。
- **版本**：`k8s_version`、`agent_version`、`bundle_version` 三者都要上报；任一超出兼容矩阵（6.2）→ 自动 `CORDONED` + 告警，**不自动升级**。

### 5.7 自治窗口参数

| 参数 | 默认 | 上限 | 超限行为 |
| --- | --- | --- | --- |
| 管理面会话（中心失联） | 跟随 JWT `exp` | 8h | 失效，重新登录 |
| 数据面令牌 TTL | 5min | 15min | 拒绝新请求 |
| 数据面撤销清单有效期 | 5min | 10min | 拒绝新请求（fail-closed） |
| agent 审计缓冲 | 5GiB / 24h（低峰可 7 天） | 20GiB | 90% 背压 429；不静默丢弃 |
| 计量缓冲 | 7 天 | 14 天 | 同上 |
| 集群失联判定 | 90s | — | `UNREACHABLE` |
| 资源 `STALE` | 60s | — | UI 提示 |
| 资源 `UNKNOWN` | 5min | — | UI 灰显，禁止操作 |
| 预占保留（失联） | 24h | — | 释放预占，资源标 `ORPHANED` |

这些是**产品参数**，不是实现细节；安全评审必须逐项确认，尤其是「数据面撤销清单断流 5min 即拒新请求」——它意味着中心长时间故障会让数据面停新请求，这是有意的 fail-closed。

### 5.8 演练清单

每个季度至少跑一遍，全部在预发环境：

1. 拔中心网络 30min：验证运行面/数据面不受影响，控制面报错明确。
2. 单集群断网 24h：验证 `UNKNOWN`、无 delete、恢复对账。
3. agent 杀进程 10min：验证 WAL 续传、不重复。
4. 中心 PG 主备切换：验证租约中断 <30s、会话不丢。
5. 证书过期模拟：验证 60 天自动轮换。
6. 时钟偏移 5min：验证审计标记与令牌行为。
7. 配额并发 100 请求：验证不超卖。
8. 配置版本回退：验证拒用与回滚。

---

## 6. 部署、升级与兼容

### 6.1 交付物

| Chart | 归属 | 部署位置 | 内容 |
| --- | --- | --- | --- |
| `oms-center` | OMS | 管理集群 | 现有 OMS + 集群纳管/租约/配额/聚合 |
| `oms-agent` | OMS | 每个业务集群 | agent、RBAC、NetworkPolicy、WAL PVC |
| `me-exec-suite` | 旧底座 | 每个业务集群 | controller-manager、ai-executor、xpu-info、Envoy、me-filter、Volcano、Prometheus、artifact-sync |
| `me-bundle` | 旧底座 | 每个业务集群 | 元 chart：依赖上面两个 + 版本清单 + 兼容性校验 hook |

`me-bundle` 的版本清单是**唯一兼容性真相**：

```yaml
apiVersion: oms.io/v1
kind: Bundle
metadata:
  version: 1.4.0
spec:
  center: ">=1.28 <2.0"
  agent: ">=1.2 <2.0"
  suite: "1.4.x"
  kubernetes: ">=1.24 <1.31"
  crds:
    - name: inferenceservices.serving.ome.io
      version: v1beta1
```

`helm install/upgrade` 前置 hook 校验：不满足就失败，不允许「先装上再说」。

### 6.2 版本矩阵

| 组件 | 兼容策略 | 说明 |
| --- | --- | --- |
| 中心 ↔ agent | 中心 N 支持 agent N、N-1、N-2 | 中心先升级，agent 灰度 |
| 中心 ↔ 业务契约 | v1 内只加可选字段；破坏性变更走 v2 | 契约版本头 `X-OMS-Contract-Version` |
| agent ↔ bundle | bundle 声明 `agent` 范围 | 不满足则拒绝安装 |
| 业务 ↔ K8s | bundle 声明 `kubernetes` 范围 | 超出则准入门禁拦住 |
| 业务模块 ↔ 业务模块 | 不跨集群互调，无版本耦合 | 这是不做跨集群扇出的额外收益 |

升级顺序固定：**中心 → agent 金丝雀 → suite 金丝雀 → 分批全量**。禁止中心与全部 agent 在同一窗口升级。

### 6.3 升级前检查

在准入门禁（3.1.2）之上追加：

- [ ] 目标版本在兼容矩阵内。
- [ ] 中心已完成备份，且 KMC 可用。
- [ ] 无进行中的 DFX/迁移/批量发布。
- [ ] 该集群无 `ORPHANED` 未处理资源（或有书面豁免）。
- [ ] 配额漂移 <1%，否则先对账。
- [ ] 审计/计量积压 <10%，否则先排空。

### 6.4 升级波次

```mermaid
flowchart LR
  C["中心升级 N+1<br/>向后兼容 N-1"] --> K["金丝雀集群<br/>agent + suite"]
  K --> O["观察 24h<br/>提交成功率 / 心跳 / 租约错误 / DFX"]
  O -->|通过| W1["第一批 10%<br/>按机房标签"]
  O -->|不通过| R["回滚 agent/suite"]
  W1 --> W2["第二批 50%"]
  W2 --> W3["全量"]
  R --> C
```

- 波次按 `room`/`region` 标签分组，同机房不跨波次，避免同机房同时不可用。
- 金丝雀观察指标：提交成功率 ≥99%、心跳缺失 =0、租约错误 <0.1%、DFX 成功率 ≥99%、无新增 P1 告警。
- 自动回滚只对 agent/suite；中心回滚需人工，且受 expand-migrate-contract 约束（R-12）。

### 6.5 回滚

| 对象 | 方式 | 约束 |
| --- | --- | --- |
| agent | `helm rollback` | 不需要重新 enroll；证书与 SA 不变 |
| suite | `helm rollback` | CRD 不降级；只回滚工作负载 |
| bundle | 回滚到上一版清单 | 兼容性 hook 重跑 |
| 中心 | 镜像回退 + 反向迁移脚本 | 仅 contract 阶段前；contract 后只能前滚 |
| 数据 | 不自动回滚 | 备份恢复是独立流程 |

### 6.6 单集群退化

- 升级时自动创建 `default` 集群记录（`code=default`），`workload_enabled=true`，`legacy=true`。
- agent 可不装：此时状态流退化为「中心直连 K8s 探活 + 业务上报」，DFX 退化为 Job（由业务执行）。
- 租约可关闭：业务直接用集群内 SA；`mc.lease.enabled=false`。
- UI 只有 1 个集群时隐藏选择器，但仍显示集群列（避免用户形成「没有集群概念」的错觉）。

### 6.7 配置漂移

agent 每 5min 上报：bundle 版本、镜像 digest、CRD 版本、关键 ConfigMap hash、RBAC 摘要。中心比对期望值：

| 漂移 | 动作 |
| --- | --- |
| 镜像 digest 不一致 | 告警；不自动拉回（可能是热修复） |
| CRD 版本不一致 | 告警；阻止新提交直到修复 |
| ConfigMap hash 不一致 | 告警；配置类可自动重推，镜像类不自动 |
| RBAC 摘要不一致 | 告警；可能是人工提权，需安全复核 |

---

## 7. 迁移路径

### 7.1 阶段

| 阶段 | 内容 | 出口条件 |
| --- | --- | --- |
| M0 单集群基线 | 升级到含多集群代码的版本；创建 `default` 集群记录；`mc.enabled=false` | 现有功能零回归 |
| M1 默认集群纳管 | 装 agent；跑准入；开状态流 | 连续 7 天心跳/审计/计量正常 |
| M2 第二集群试点 | 注册第二个集群；只开推理一种负载；显式选集群 | 一个真实服务跨两集群运行 2 周 |
| M3 生产推广 | 开配额预占、DFX、制品门禁、波次扩容 | 4.13 验收通过 |

### 7.2 存量数据

- 中心：新增表随版本创建；`default` 集群记录由迁移脚本插入（固定 UUID，便于回填）。
- 业务：按 4.5 的五步回填；回填期间双写；校验后加非空约束。
- K8s：给存量 CR 补 `oms.huawei.com/cluster-id=default` 标签（可选，便于排查）。
- 审计：历史记录 `cluster_id` 置 `default`，`origin=CENTER`。

### 7.3 并行与开关

`mc.enabled` 是总开关，关闭时：

- 只允许 `default` 集群；其他集群记录只读。
- 租约接口返回 `MC_DISABLED`；业务回退到集群内 SA（仅单集群）。
- UI 隐藏集群选择器。
- agent 可继续运行（只上报），也可卸载。

开关是**运维兜底**，不是长期形态。M1 之后业务已切到租约，关闭开关不再受支持——它会让业务回落到「直连 K8s」，而那条路径已不再被测试与授权。此时只能整体回滚版本。

### 7.4 回滚

- 代码回滚：M0/M1 阶段保留多集群表（不删），关闭开关即可；进入 M2 后只回滚应用镜像，表与开关保持开启。
- 数据回滚：不回滚 `cluster_id` 回填（不可逆但无害）；`legacy` 标记保留。
- agent 卸载：先排空 WAL，再 `helm uninstall`；未排空的数据留在 PVC，手工导出。

### 7.5 验收

M1：单集群功能与 HLD-001 完全一致；agent 故障不影响业务。
M2：跨集群提交/查询/删除闭环；断网演练通过。
M3：4.13 全量通过；容量达到 10 集群/5,000 工作负载。

---

## 8. 安全增补

### 8.1 新增资产

| 资产 | 位置 | 泄露影响 | 现有保护 | 多集群增量 |
| --- | --- | --- | --- | --- |
| 中心 CA 私钥 | 中心 KMC/Secret | 可签发任意集群证书 | 不出明文、不可导出（R-08/ADR-018） | 仍只在中心；业务集群无 CA |
| L1 控制面 token | 中心 | 可管理全部已注册集群 | 加密存储、KMC 分域 | 新增 `mc` kid；按集群 code 标注 |
| 租约 token | 业务集群内存 | 单集群、单模板、单命名空间内提权 | 短 TTL、SA 绑定 | 新增；不落盘 |
| agent 私钥 | 业务集群 Secret/PVC | 可冒充该集群 agent | 90 天证书、mTLS | 新增 |
| join token | 一次性 | 可注册一个伪集群 | 一次性、2h（最长 24h）、绑定 code | 新增 |
| 审计 WAL | 业务集群 PVC | 本集群操作记录 | 加密、HMAC | 新增；不存中心凭证 |
| 集群拓扑/配额/License | 中心 DB | 暴露部署结构 | RBAC + 审计 | 新增表 |
| 制品字节 | 各集群对象存储/PVC | 模型窃取 | 加密、签名 | 新增分发链路 |
| 数据面 JWT 公钥 | 各集群 ConfigMap | 无（公钥） | 签名校验 | 新增 JWKS 分发 |

### 8.2 新增攻击路径

| # | 路径 | 前提 | 影响 | 缓解 | 残余 |
| --- | --- | --- | --- | --- | --- |
| 1 | 中心沦陷 → 全网 | 拿到 OMS 管理员 + KMC | 可向所有集群签发凭证 | kid 分域、最小 RBAC、破窗双人、全量审计 | **高**（AR-MC-01） |
| 2 | 业务集群沦陷 → 本集群 | 拿到集群管理员 | 读本集群 Secret/PVC；伪造本集群审计 | 无跨集群信任、90 天证书、审计链 | 中（AR-MC-03） |
| 3 | 租约横向 | 窃取租约 token | 在模板/命名空间内操作 | TTL、模板约束、按 client SA 吊销、限流 | 低 |
| 4 | join token 重放 | 拿到 token | 注册伪集群 | 一次性、2h、绑定 code、注册告警 | 低 |
| 5 | 仿冒 agent | 偷到 agent 私钥 | 伪造心跳/上报 | mTLS + SAN + 中心侧 allowlist | 低 |
| 6 | 制品投毒 | 能写制品源 | 集群执行恶意模型 | sha256 + 签名 + 门禁 + 来源校验 | 中 |
| 7 | 审计删改 | 拿到集群 root | 掩盖本集群操作 | hash chain + 批次序号 + 中心侧缺口检测 | 中 |
| 8 | DNS 劫持 | 控制 DNS/GSLB | 推理流量被导走 | DNSSEC、TLS 校验、就近解析 | 中 |
| 9 | 业务越权取租约 | 模块被控或有缺陷 | 以服务身份向未授权集群写入 | `subjectSid` 重判、租约台账、命名空间绑定 | 中 |

### 8.3 与 HLD-001 威胁模型的差异

HLD-001 第 5 章的 STRIDE 分析以「单集群、单信任域」为前提。多集群新增三类威胁主体：

- **受信但可被攻陷的业务集群**：它在本集群内是 root，但不应该能影响其他集群。
- **网络路径上的中间人**：跨机房链路比集群内网络更不可信。
- **中心自身的集中性**：中心成为最高价值目标。

因此 STRIDE 需要新增一行「跨集群信任」维度，并把「抵赖」的边界写清：集群侧审计由集群自己产生，中心只能保证「收到后不被删改」，不能保证「集群没有伪造」。这一点必须在安全评审上书面接受（AR-MC-03）。

### 8.4 已接受风险

| 编号 | 风险 | 等级 | 缓解 | 接受方 |
| --- | --- | --- | --- | --- |
| AR-MC-01 | 中心集中持有全网凭证，中心沦陷即全网沦陷 | 高 | kid 分域、最小 RBAC、90 天证书、破窗双人、审计 | 安全 + 架构 |
| AR-MC-02 | 管理面单点，中心故障时管理中断 | 高 | PG 主备、RTO 4h、演练 | 架构 |
| AR-MC-03 | 集群可伪造本集群审计内容 | 中 | hash chain 防删改、缺口检测、抽查 | 安全 |
| AR-MC-04 | 全局 DNS 切换慢，最坏 2min | 中 | TTL 30s、健康检查、客户端重试 | 架构 |
| AR-MC-05 | 数据面撤销窗口内已撤权仍可调用 | 中 | 5min 清单、短令牌、断流即拒 | 安全 |
| AR-MC-06 | 90 天证书轮换失败导致集群失联 | 中 | 自动轮换、到期前 30 天告警、演练 | 运维 |
| AR-MC-07 | 制品滞后导致发布缺口 | 低 | 门禁、逐集群结果 | 产品 |
| AR-MC-08 | 30 集群上限未经压测 | 低 | P1 压测、软上限 | 架构 |

### 8.5 安全评审必须表态的六件事

1. 是否批准 **A′ 第三维授权**（而不是 K4 的「集群映射成资源组」）。
2. 是否接受 **管理面不自治**（R-05 在多集群的边界，5.3）。
3. 数据面自治窗口：令牌 5min、撤销清单 5min、断流即拒，是否可接受。
4. **AR-MC-01**（中心持有全网凭证）是否可接受；是否需要 HSM/双人解锁。
5. 跨集群证书 **90 天、无 CRL/OCSP** 是否可接受。
6. **AR-MC-03**（集群可伪造审计）是否书面接受；是否需要第三方时间戳/远端见证。

### 8.6 红线

- 业务模块不得保存 kubeconfig 或长期 token。
- 不得跨集群共享 kid、Redis、PVC、ESN。
- agent 不得拥有 `cluster-admin`；不得创建 ClusterRole/CRD。
- 中心不得自动删除集群侧资源；删除必须双条件确认。
- 审计不得静默丢弃；缓冲满必须背压并告警。
- 不得为了「高可用」关闭 fail-closed 开关；确需关闭必须有书面豁免与到期日。

---

## 9. 容量与 SLO

### 9.1 规模假设

| 维度 | 设计值 | 硬上限 | 说明 |
| --- | --- | --- | --- |
| 集群数 | 30 | 100 | 超过 30 需重新评估中心容量 |
| 单集群工作负载 | 2,000 | 10,000 | 含训练、推理、开发环境 |
| 全网工作负载 | 20,000 | 50,000 | 中心只存元数据，不存 Pod |
| 用户数 | 5,000 | 20,000 | 与 HLD-001 一致 |
| 并发管理请求 | 200 | 500 | 提交/查询/操作混合 |
| `authz/check` QPS | 2,000 | 5,000 | 含业务落点判定 |
| 审计 | 50/s 均值，1,000/s 峰值 | 2,000/s | 峰值持续 ≤10min |
| 计量 | 30/s | 100/s | 按集群聚合后上报 |
| 租约签发 | 20/s 峰值 | 50/s | 批量提交时 |
| DFX 并发 | 10/集群 | 20/集群 | agent 侧限流 |

### 9.2 延迟预算

| 路径 | P50 | P95 | 分解 |
| --- | --- | --- | --- |
| 提交端到端 | 500ms | 1.5s | 判定 5 + 预占 50 + 租约 100 + apply 300 + confirm 50 + 余量 |
| 租约签发 | 50ms | 200ms | TokenRequest 100 + 审计 20 + 网络 |
| `authz/check` | 5ms | 20ms | 缓存命中 1ms；回源 10ms |
| `scope` | 5ms | 20ms | 同上 |
| 心跳处理 | 10ms | 50ms | 单条；批量摊薄 |
| 审计入库 | 1s | 30s | 批次 5s/500 条 |
| 状态可见 | 10s | 60s | 上报周期 30s |
| 配置下发 | 10s | 60s | 拉取 + 校验 + 切换 |
| 撤销生效（数据面） | 500ms | 2s | 事件推送；最坏 5min（清单） |
| 列表页 | 300ms | 1s | 2,000 工作负载/集群 |

### 9.3 带宽与存储

| 项 | 估算 | 说明 |
| --- | --- | --- |
| 心跳 | 30 × 2KB / 30s ≈ 2KB/s | 可忽略 |
| 审计 | 50KB/s 均值，1MB/s 峰值 | 压缩后约 1/3 |
| 计量 | ≈1KB/s | 聚合后 |
| 配置 | 单次全量 5MB；30 集群同时 ≤15MB/s | 必须加 ±30% 抖动 |
| 制品 | 单模型 100GB/集群；10 模型/集群 ≈1TB | 1Gbps 下 100GB ≈14min |
| 中心库（审计） | 50/s × 1KB ≈4.3GB/天；180 天 ≈780GB | 需分区 + 转储 |
| 中心库（计量） | 30/s × 0.5KB ≈1.3GB/天 | 保留 13 个月 |
| agent WAL | 5GiB/集群 | 约 24h@50 ev/s |

### 9.4 SLO

| 指标 | 目标 | 测量方式 |
| --- | --- | --- |
| 管理面可用性 | 99.9%/月 | 5xx 比例 + 探活 |
| 数据面可用性 | 99.95%/月（集群内） | 入口 5xx/超时 |
| 提交成功率 | ≥99.5% | 排除用户错误 |
| 租约签发成功率 | ≥99.9% | 含重试 |
| 状态新鲜度 | P95 ≤60s | `now - observedAt` |
| 审计可见延迟 | P95 ≤30s | 事件时间到可查 |
| 撤销生效 | P95 ≤2s | 变更到拒绝 |
| 配置下发 | P95 ≤60s | 发布到生效 |
| 中心 RTO/RPO | 4h / 24h | 演练 |

### 9.5 压测场景

1. 30 集群 × 2,000 工作负载全量对账。
2. 1,000 事件/s 审计持续 10min，验证背压与不丢。
3. 100 并发提交抢同一配额，验证不超卖。
4. 中心 PG 主备切换时有 200 QPS 判定流量。
5. 30 个 agent 同时重连（模拟机房恢复）。
6. 30 集群同时拉配置（验证抖动与中心带宽）。
7. 单集群 10,000 工作负载列表查询。

### 9.6 容量公式（粗算）

- 中心 CPU ≈ `authz_qps × 0.5ms + audit_qps × 0.2ms + lease_qps × 20ms`，按 2 倍余量。
- 中心 DB 连接 ≈ `并发请求 × 0.3 + 定时任务数`，PgBouncer 前置。
- agent 内存 ≈ `100MB + 0.05MB × 本集群工作负载数`。
- 中心存储 ≈ 审计 4.3GB/天 + 计量 1.3GB/天 + 元数据 50GB。

---

## 10. 分期、分工与验收

### 10.1 分期

| 阶段 | 周期 | 范围 | 出口条件 |
| --- | --- | --- | --- |
| P0 评审与定案 | 2 周 | 本文评审；A′、租约、制品 Y、DNS、兼容矩阵定案；契约 v1.1 冻结 | 六项安全表态完成；MC-O-01/02/03/08/09/10 关闭 |
| P1 最小闭环 | 8 周 | 中心纳管/准入/凭证/租约；授权第三维；agent 心跳；配额预占；一种负载端到端；UI 选择器 | 单集群零回归；两集群跑通一个推理服务 |
| P2 生产可用 | 8 周 | 审计/计量补传；DFX；制品门禁；监控联邦；故障演练；升级回滚 | 4.13 全量通过；8 项演练通过 |
| P3 规模化 | 持续 | 全局 DNS；多机房；License 聚合；自动选集群评估；跨集群迁移评估 | 10 集群/5,000 工作负载稳定 1 个月 |

P1 只做**一种**负载类型（建议推理），不要同时铺训练、开发环境、批量作业。先把「提交-租约-apply-上报-对账」跑通，再复制到其他类型。

### 10.2 责任矩阵

R=负责，A=批准，C=咨询，I=知情。

| 工作项 | OMS 团队 | 旧底座团队 | 运维 | 安全 |
| --- | --- | --- | --- | --- |
| 中心纳管/准入/租约/授权 | R/A | C | C | C |
| `oms-agent` 与 DFX | R/A | C | C | I |
| 业务资源模型与状态上报 | C | R/A | I | I |
| 数据面配置与验签 | C | R/A | I | C |
| 制品分发与门禁 | C | R/A | C | I |
| 部署编排与升级 | C | R | R/A | I |
| 契约与 SDK | R/A | C | I | I |
| 安全评审与红线 | C | C | I | R/A |
| 混沌演练 | R | R | R/A | C |

注意：**部署编排的 A 在运维**，不在任何一个研发团队。多集群的安装包、波次、回滚必须由运维签字。

### 10.3 接口冻结顺序

1. 错误码与枚举（第 1 周）——所有团队先对齐失败语义。
2. OpenAPI（第 2 周）——含 `authz/check`、配额三接口、agent 七接口。
3. `oms-mc-client` SDK（第 3 周）——业务只依赖 SDK，不直接拼 HTTP。
4. 中心/agent 数据库 schema（第 3 周）——表属主按 8.3 登记。
5. UI 契约（第 4 周）——集群选择器、状态字段、错误码映射。

冻结后只允许加可选字段；删字段/改语义必须走 v2 并提前一个迭代通知。

### 10.4 里程碑

| 里程碑 | 时间 | 判定 |
| --- | --- | --- |
| M0 评审通过 | P0 末 | 六项表态有结论；P0 待决项关闭 |
| M1 契约冻结 | P1 第 4 周 | OpenAPI/SDK/schema 不再变 |
| M2 两集群演示 | P1 末 | 提交、查询、删除、断网恢复全流程 |
| M3 试点上线 | P2 中 | 一个真实业务跨两集群运行 2 周 |
| M4 GA | P2 末 | 4.13 全绿；演练报告签字 |

---

## 11. 未决项、风险与回写

### 11.1 未决项

| 编号 | 问题 | 推荐 | 影响 | 期限 |
| --- | --- | --- | --- | --- |
| MC-O-01 | 集群授权用 A′ 还是 K4 的资源组映射 | A′ | 3.3、4.2 | P0 |
| MC-O-02 | 制品分发 X 还是 Y | Y（内容寻址） | 3.7.2、4.8 | P0 |
| MC-O-03 | kid 是否按集群分域 | 分域 `mc-<code>` | 3.5 | P0 |
| MC-O-04 | 管理面是否允许离线自治 | 不允许 | 5.3 | P0 |
| MC-O-05 | 数据面自治窗口 | 令牌 5min、清单 5min、断流即拒 | 5.7 | P1 |
| MC-O-06 | 全局入口形态 | DNS/GSLB，不做全局七层代理 | 4.9 | P1 |
| MC-O-07 | 状态回传通道 | 上报 + 对账，不 watch | 4.3、5.5 | P1 |
| MC-O-08 | 契约是否加 `clusterId` 与 `authz/check` | 加 | 4.2 | P0 |
| MC-O-09 | 兼容矩阵跨度 | 中心支持 agent N-2 | 6.2 | P0 |
| MC-O-10 | 一命名空间一套是否延续 | 延续（R-10） | 1.6 | P0 |
| MC-O-11 | 租约 TTL 与模板 | 15min、三模板 | 3.2 | P1 |
| MC-O-12 | 中心 HA/DR | PG 主备，RTO 4h | 9.4 | P1 |
| MC-O-13 | 数据面令牌形态 | OMS 签 JWT + JWKS | 3.7.3 | P2 |
| MC-O-14 | 集群数上限 | 30 设计、100 硬限 | 9.1 | P1 |
| MC-O-15 | License 计量口径 | 全网 NPU 总数去重 | 3.9.3 | P2 |
| MC-O-16 | 配额是否允许超发 | 0 超发，告警 | 3.6 | P1 |
| MC-O-17 | 管理 UI 是否下沉到集群 | 不下沉 | 4.11 | P1 |
| MC-O-18 | 审计 hash chain 是否 v1 就有 | 是 | 3.9.1 | P1 |

### 11.2 风险

见 8.4（AR-MC-01..08）。其中 AR-MC-01、AR-MC-02 为高，必须在 P0 评审上明确接受方；其余为中/低，P1 前完成缓解验证。

### 11.3 对 HLD-001 与附录册的回写

| 文档/章节 | 回写内容 | 优先级 |
| --- | --- | --- |
| HLD-001 2.3 运行形态 | 增加「管理集群 + 业务集群」形态，指向本文 | 高 |
| HLD-001 3.1.3 执行位置 | 判定增加 `clusterId` 第三维；业务只调 `authz/check` | 高 |
| HLD-001 3.1.7 快照 | 快照增加集群授权与绑定；版本号覆盖集群授权 | 高 |
| HLD-001 3.4 证书 | 增加 90 天跨集群叶子；说明与 50 年内部叶子的差异 | 高 |
| HLD-001 3.5 KID | 增加 `mc-<code>`、`dp-<code>` 分域 | 高 |
| HLD-001 7.2 部署清单 | 增加 `oms-agent` 与 `me-bundle` | 高 |
| HLD-001 7.8 多实例 | 明确「一命名空间一套」在多集群下的映射 | 中 |
| HLD-001 8.6 七契约 | 新增 `authz/check` 契约与各契约字段增量 | 高 |
| HLD-001 9.1 待决 | 引用 MC-O-01..18 | 中 |
| HLD-001 9.2 风险 | 引用 AR-MC-01..08 | 中 |
| 铁律 R-04/R-05/R-10 | 按 2.2 修订表述 | 高 |
| 附录册 | 表 48→60；接口 80→91（+agent 7）；权限点 58→63；ADR 24→36；新增错误码/枚举 | 中 |

回写不在本文内直接改 HLD-001，避免两份文档同时变更；按 P0 评审结论一次性回写。

### 11.4 文档状态

- 版本 V0.1，状态：**评审中**。
- 批准条件：六项安全表态有结论；MC-O-01/02/03/08/09/10 关闭；旧底座确认第 4 章可作为交付规格。
- 批准后升 V1.0，并同步回写 HLD-001。

---

## 附录 A 新增清单

### A.1 表（12 张）

| 表 | 属主 | 说明 |
| --- | --- | --- |
| `cluster_registry` | OMS | 集群注册、状态、容量、标签 |
| `cluster_credential` | OMS | L1 token/SA 引用、kid、轮换状态 |
| `cluster_health` | OMS | 最近心跳、探活结果、条件 |
| `cluster_admission` | OMS | 准入检查项与结果 |
| `cluster_event` | OMS | 注册/隔离/下线/轮换事件 |
| `cluster_rg_binding` | OMS | 资源组与集群绑定 |
| `user_group_cluster` | OMS | 用户组集群授权（A′） |
| `cluster_lease` | OMS | 租约记录（jti、主体、模板、TTL） |
| `cluster_quota` | OMS | 两级配额 |
| `quota_reservation` | OMS | 预占记录 |
| `audit_batch_receipt` | OMS | 集群审计批次回执与缺口 |
| `artifact_state` | OMS | 制品在各集群的就绪状态（业务上报、OMS 持有时序） |

### A.2 接口（11 + agent 7）

中心对外：

1. `POST /oms/internal/v1/clusters`
2. `GET /oms/internal/v1/clusters`
3. `PATCH /oms/internal/v1/clusters/{id}`
4. `POST /oms/internal/v1/clusters/{id}/admission`
5. `POST /oms/internal/v1/clusters/{id}/leases`
6. `DELETE /oms/internal/v1/clusters/{id}/leases/{jti}`
7. `POST /oms/internal/v1/clusters/{id}/rotate-credential`
8. `POST /oms/internal/v1/authz/check`
9. `POST /oms/internal/v1/quota/reserve`
10. `POST /oms/internal/v1/quota/confirm`
11. `POST /oms/internal/v1/quota/release`

agent 协议（集群内）：

1. `POST /oms-agent/v1/enroll`
2. `POST /oms-agent/v1/heartbeat`
3. `GET /oms-agent/v1/config?since=`
4. `POST /oms-agent/v1/audit/batches`
5. `POST /oms-agent/v1/metering/batches`
6. `POST /oms-agent/v1/dfx/jobs`
7. `POST /oms-agent/v1/artifacts/state`

### A.3 权限点（5 个）

| 编码 | 说明 | 默认授予 |
| --- | --- | --- |
| `fn.cluster.view` | 查看集群列表、健康、容量 | 系统管理员、运维角色 |
| `fn.cluster.manage` | 注册、隔离、下线、改配额 | 系统管理员 |
| `fn.cluster.credential` | 轮换凭证、签发破窗凭证 | 系统管理员 + 安全管理员（双人） |
| `fn.cluster.quota` | 调整资源组配额 | 系统管理员 |
| `fn.cluster.dfx` | 发起 DFX 作业 | 运维角色 |

### A.4 错误码（11 个）

| 码 | HTTP | 说明 |
| --- | --- | --- |
| `MC_CLUSTER_NOT_FOUND` | 404 | 集群不存在或已注销 |
| `MC_CLUSTER_UNREACHABLE` | 503 | 集群不可达 |
| `MC_CLUSTER_CORDONED` | 409 | 集群已隔离，禁止新提交 |
| `MC_NO_CLUSTER_GRANT` | 403 | 用户组无该集群授权 |
| `MC_LEASE_DENIED` | 503 | 租约签发失败 |
| `MC_QUOTA_EXCEEDED` | 409 | 配额不足 |
| `MC_RESERVATION_EXPIRED` | 409 | 预占过期 |
| `MC_ARTIFACT_NOT_READY` | 409 | 制品未就绪 |
| `MC_CLUSTER_RBAC_MISMATCH` | 403 | 集群侧 RBAC 与期望不符 |
| `MC_VERSION_INCOMPATIBLE` | 409 | 版本不在兼容矩阵 |
| `MC_DISABLED` | 503 | 多集群开关关闭，租约接口不可用 |

数值段在实现时按 8.2 登记分配（建议 `04049xxx`），不在此处硬编码。

### A.5 枚举（7 组）

`cluster_state`：`PENDING`、`ACTIVE`、`CORDONED`、`OFFLINE`、`DECOMMISSIONED`、`QUARANTINED`
`cluster_health`：`HEALTHY`、`DEGRADED`、`UNREACHABLE`、`UNKNOWN`
`grant_type`：`USE`、`ADMIN`
`lease_template`：`cr-writer`、`readonly`、`dfx-runner`
`reservation_state`：`HELD`、`COMMITTED`、`RELEASED`、`EXPIRED`
`artifact_state`：`MISSING`、`SYNCING`、`READY`、`FAILED`、`STALE`
`report_origin`：`CENTER`、`CLUSTER`、`AGENT`

### A.6 ADR（ADR-025..036）

| 编号 | 决策 | 理由 |
| --- | --- | --- |
| ADR-025 | 中心唯一管理面，业务集群只放执行套件 | 避免复制底座；判定点与调用点同域 |
| ADR-026 | 集群访问用短时租约，不做统一 K8s 代理 | 避免中心成为带宽与故障瓶颈 |
| ADR-027 | 集群授权作为第三维 A′ | 避免资源组组合爆炸；读/写语义不同 |
| ADR-028 | 制品内容寻址 Y + 激活门禁 | 跨集群完整性可验证；发布可控 |
| ADR-029 | kid 按集群分域 | 限制泄露半径；满足密文不跨域 |
| ADR-030 | 跨集群证书 90 天直签，无中间 CA | 撤销靠短周期；避免 CRL 依赖 |
| ADR-031 | 状态回传用上报 + 对账，不 watch | 避免 N 条长连接；故障可恢复 |
| ADR-032 | 管理面不自治，数据面有限自治 | 与 R-05 一致；避免脑裂 |
| ADR-033 | 配额预占三阶段 | 防超卖；可对账 |
| ADR-034 | agent 作为集群侧统一出口 | 业务只改 base URL；审计/计量不直连 |
| ADR-035 | `me-bundle` 元 chart 作为兼容性真相 | 避免版本组合失控 |
| ADR-036 | 单集群退化路径 | 保证 N=1 零回归 |

---

## 附录 B 术语

| 术语 | 含义 |
| --- | --- |
| 管理集群 | 部署 OMS 与业务管理服务的集群 |
| 业务集群 | 只部署执行套件与 agent、承载负载的集群 |
| 执行套件 | controller-manager、ai-executor、xpu-info、Envoy、me-filter 等 |
| agent | `oms-agent`，集群侧唯一出口与执行代理，不做授权判定 |
| 集群租约 | 中心为某个调用方、某个集群、某个模板签发的短时凭证 |
| 集群范围 | 授权第三维：用户组可用的集群集合 |
| 期望态/实际态/观测态 | 中心意图 / K8s 事实 / 业务上报 |
| 制品就绪 | 目标集群已具备该制品且 hash 校验通过 |
| 全局名 | 跨集群的服务域名，由 DNS/GSLB 解析到具体集群 |
| 破窗 | 正常凭证链路失效时的应急访问，需双人审批 |
| A′ | 在能力×范围之外增加集群维度的授权模型 |
| L0/L1/L2 | 注册引导凭证 / 中心持有凭证 / 租约 |
| join token | 一次性集群注册凭证 |
| WAL | agent 本地预写日志，用于审计/计量补传 |

---

## 附录 C 参考

1. `design/OMS-总体设计-精炼版.md`（OMS-HLD-001，V1.27）
2. `design/OMS-HLD-001A-附录册.md`（V1.16）
3. `design/OMS-MIG-001-存量迁移.md`
4. `design/多集群关键点识别.md`（旧底座输入）
5. Kubernetes TokenRequest API、ServiceAccount 最小权限实践
6. Volcano 队列与 Gang Scheduling 文档

---

## 变更记录

| 版本 | 日期 | 作者 | 变更 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-17 | OMS 架构组 | 初稿：部署形态、铁律、底座设计、业务适配、故障域、升级、迁移、安全、容量、分期 |
