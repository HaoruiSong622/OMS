# OMS 多集群设计与上层业务适配

| 项目 | 内容 |
| --- | --- |
| 文档编号 | OMS-MC-001 |
| 版本 | V0.24（增量编写中） |
| 编写日期 | 2026-11-17 |
| 读者 | 架构评审人、OMS 研发、旧底座团队、运维与安全 |
| 上游依据 | `design/多集群关键点识别.md`（旧底座输入，K1–K14 / Q1–Q10）；`design/OMS-总体设计-精炼版.md`（OMS-HLD-001，V1.33）；`design/OMS-HLD-001A-附录册.md`（V1.16） |
| 文档关系 | HLD-001 定义单集群形态；本文只写多集群增量。冲突时以本文为准 |
| 实现分工 | OMS 底座由 OMS 团队实现；上层业务模块改造由旧底座团队实现，第 4 章即交付给对方的适配规格 |
| 参考稿 | `design/OMS-MC-001-full-draft.md`（一次性写成的全文，仅作素材，定稿后删除） |

> 状态：大纲已对齐，逐节讨论后落盘。未确认的小节保持「待定」，不预填结论。

---

## 0. 一页读懂

- 0.1 结论先行（待定）
- 0.2 范围、假设与不做的事（待定）
- 0.3 五条总体裁决（待定）
- 0.4 与 HLD-001 的关系（待定）
- 0.5 关键数字（待定）
- 0.6 阅读路线（待定）

## 1. 部署形态与边界

### 1.1 三种集群角色

| 角色 | 装什么 | 数量 | 判定职责 | 数据职责 |
| --- | --- | --- | --- | --- |
| 管理集群 | OMS（oms / nginx / PG / Redis）+ 业务管理服务 | 有且仅一个 | 唯一判定源 | 权威数据的唯一副本 |
| 业务集群 | 执行套件（controller-manager、ai-executor、xpu-info、Envoy/me-filter、本地 Redis、HAProxy、Prometheus、Volcano）+ oms-agent | 0..N | 不判定 | 只存运行态与待上报队列 |
| 单集群 | 两者合一 | N=1 | 判定与执行同集群 | 同管理集群 |

管理集群默认不承载业务负载。需要时它也可以注册为业务集群（`is_workload_cluster=true`），单集群形态下必然如此；这只是把管理集群同时放进业务集群列表，不改变“一个判定源”。

#### 1.1.1 结论：全网一个判定源

- **判定只在管理集群发生**：能力 × 资源范围 × 集群范围，三者的权威数据都在管理集群的 PG 里。
- **业务集群只执行**：它拿到的是已经判定过的控制面指令，不解释“谁能做什么”；租约属于 3.2 的集群访问，不是数据面请求的凭证。
- **事实只回传**：状态、审计、计量由 oms-agent 上报；业务集群没有权威库，也不产生第二套权限语义。

这个结论直接决定故障语义：中心失联时管理面停、数据面继续（第 5 章）；单个业务集群失联只影响该集群，不影响其他集群的判定。

#### 1.1.2 与“多套 OMS”的对比

| 维度 | 单 OMS（本文） | 多套 OMS（联邦） |
| --- | --- | --- |
| 判定源 | 1 个，在管理集群 | N 个，需跨集群同步 |
| 用户 / 角色 / 资源组 | 1 份权威数据 | N 份，需复制与冲突解决 |
| 集群授权 | 1 张表，事务内生效 | N 份，传播延迟不可控 |
| 跨集群资源归属 | 单库单事务可判 | 无全局事务，只能补偿 |
| 审计 | 单链，单包转储 | N 条链，需汇聚去重 |
| 三权分立 | 全局互斥 | 各集群各自互斥，跨集群失效 |
| License / 计量 | 中心一次校验 | 每套各校验，需去重 |
| 升级 | 一次 | N 次 + 兼容矩阵 |
| 故障域 | 管理面单点 | 单集群故障不外溢 |
| 适用 | 统一权限与资源视图 | 独立售卖、数据驻留 |

#### 1.1.3 不采用多套 OMS 的五个理由

1. **R-01 要求单一判定源**：授权变更若要在 N 套之间同步，R-04 的“≤1s 生效”做不到；做不到就只能降级为最终一致，默认拒绝随之出现窗口。
2. **跨集群资源与授权无法单事务判定**：资源归属、集群授权、队列配额分散在 N 套库里，没有全局事务，只能靠补偿和对账。
3. **R-07 要求审计不可删、单包转储**：N 条链无法证明“没有被删过”，汇聚层还要再做一次去重与排序。
4. **R-03 的三权分立会跨集群失效**：每套各有一套管理员，系统 / 安全 / 审计的互斥关系只在单套内成立。
5. **成本与升级**：N 套 PG、备份、证书、License，N 次升级和一张 N-2 兼容矩阵；多集群本是为了减少重复，多套 OMS 反而放大重复。

#### 1.1.4 什么时候才考虑多套

只有一种情况值得重新讨论：**每个集群独立售卖、数据不出集群、监管要求各自持有一份用户与审计**。那时产品的“全局用户”和“全局资源视图”本身要重新定义，R-01 / R-04 / R-07 只能按域收窄，本文的所有结论都要重写。这属于另一条产品线，不在本文范围。

#### 1.1.5 与“多实例”的区别

HLD-001 7.8 的“多实例”是同一 K8s 集群内多个命名空间各一套 OMS，彼此不共享、也不联邦；本文的“多集群”是跨 K8s 集群、共用一个判定源。两者正交，不要把“一个集群里装多套 OMS”当成多集群，也不要把本文的单判定源套到多实例上——多实例之间没有判定关系。

### 1.2 逻辑架构

1.2 只回答两个问题：组件放在哪、请求怎么走。它不展开凭证、租约、重试和选主；这些分别在 1.3、1.4、第 5 章和 HLD-001 7.x 里定。

#### 1.2.1 部署视图

```mermaid
flowchart TB
  subgraph U["用户"]
    B["浏览器 / API 客户端"]
  end

  subgraph MC["管理集群（唯一判定源）"]
    MI["管理入口<br/>HAProxy + Nginx"]
    OMS["OMS<br/>认证 · 授权 · 审计 · 任务 · 证书"]
    BM["业务管理服务<br/>模块 API · Terrabase 接口"]
    PG[("PostgreSQL<br/>OMS 权威库")]
    RD[("Redis<br/>会话与缓存")]
  end

  subgraph BC["业务集群 ×N"]
    AG["oms-agent<br/>队列 · 状态 · 指令"]
    EX["执行套件<br/>controller-manager · ai-executor · xpu-info"]
    VQ["Volcano Queue<br/>每资源组一个"]
    WL["业务负载<br/>推理 · 训练 · 数据处理"]
    BI["数据面入口<br/>HAProxy + Envoy（me-filter）"]
    BR[("业务 Redis<br/>me-filter 本地缓存")]
  end

  B -->|"HTTPS 管理请求"| MI
  MI -->|"OMS 自身请求"| OMS
  MI -->|"模块请求"| BM
  BM -->|"判定与资源查询"| OMS
  BM -->|"业务状态查询 / 事件"| EX
  EX -->|"业务管理 API（OMS JWT）"| MI
  OMS --> PG
  OMS --> RD

  OMS -->|"控制指令（mTLS）"| AG
  AG -->|"状态 / 队列 / 审计"| OMS
  AG --> EX
  AG -->|"apply Queue / 配置"| VQ
  EX -->|"创建 / 提交作业"| VQ
  VQ -->|"调度"| WL

  B -->|"HTTPS 数据面"| BI
  BI -->|"鉴权 / 路由"| WL
  BI -->|"读缓存"| BR
  BI -.->|"Terrabase 接口（未命中 / 启动）"| BM
```

五条读图规则：

1. **判定源只在管理集群**。OMS 与 PG 是唯一权威，业务集群没有授权库；管理集群默认不跑业务负载，注册为业务集群（`is_workload_cluster=true`）时才兼作执行面。
2. **业务管理服务只在管理集群**。模块元数据、期望状态、管理 API 都在管理集群，执行套件才按集群复制；把业务管理服务也复制到每个集群，等于又造了多套判定源。
3. **agent 是 OMS 的唯一跨集群通道**。OMS 不直接写业务集群的 CR，队列、配置、证书由 agent 以白名单 apply；业务集群不向管理集群暴露 apiserver。业务模块自己的控制面调用（执行套件 → 业务管理服务）是另一条通道，不经过 OMS 的代理，但用 OMS 签发的短期凭证，见 1.2.2 与 1.4。
4. **数据面入口每集群独立**。推理与训练流量走业务集群本地入口，不绕管理集群；Envoy 是业务数据入口，me-filter 挂在 Envoy 上，不属于执行套件；数据面不校验 OMS 的集群租约，鉴权（如果需要）由业务网关或推理服务自己做。me-filter 先读本地业务 Redis，只有缓存未命中或启动拉取才访问管理集群业务管理服务的 Terrabase 接口，这是低频辅助路径，不是每请求都走管理集群。
5. **业务状态与集群状态分开**。集群健康、队列快照由 agent 报 OMS；推理是否正常、训练是否完成，由业务管理服务直接问执行套件。业务管理服务访问执行套件的凭证，由 OMS 托管签发短期租约（3.2）。OMS 不存业务资源状态，agent 也不做业务消息总线。

#### 1.2.2 请求路径

```mermaid
flowchart LR
  U["用户 / API 客户端"]
  subgraph CP["管理面"]
    N["管理入口"]
    O["OMS 判定"]
    M["业务管理服务"]
    A["oms-agent"]
  end
  subgraph DP["业务集群"]
    E["执行套件"]
    Q["Volcano Queue"]
    W["业务负载"]
    I["数据面入口"]
    R["业务 Redis"]
  end

  U -->|"① 管理请求"| N
  N -->|"② OMS 请求"| O
  N -->|"③ 模块请求"| M
  M -->|"④ placement / scope"| O
  O -->|"⑤ 队列 / 配置下发（同步）"| A
  A -->|"⑥ apply 配置对象"| E
  A -->|"apply Queue"| Q
  E -->|"⑦ 提交作业"| Q
  Q -->|"⑧ 调度"| W
  A -->|"⑨ 状态 / 审计"| O
  U -->|"⑩ 数据面请求"| I
  I -->|"⑪ 鉴权 / 路由"| W
  M -->|"⑫ 业务状态查询"| E
  E -->|"⑬ 状态 / 事件"| M
  E -->|"⑭ 业务管理 API"| N
  I -->|"⑮ 读缓存"| R
  I -.->|"⑯ Terrabase 接口（未命中 / 启动）"| M
```

| 流 | 怎么走 | 跨什么 | 管理面失联时 |
| --- | --- | --- | --- |
| 控制 | 资源创建 / 换组：业务模块 → OMS 放置校验（同步）；队列 / 配置 / 证书：OMS → agent（同步 apply）。模块 API（controller-manager → 业务管理服务）另走 OMS JWT，不经过 OMS 代理 | 管理面 ↔ 业务集群 | 停新判定、新下发；已有负载继续 |
| 状态 | agent → OMS：队列 observed、集群健康、审计；业务管理服务 → 执行套件：推理 / 训练状态 | 双向 | 状态 stale；业务继续 |
| 数据 | 用户 → 业务集群数据面 → 负载；命中本地缓存时不跨集群 | 业务集群内；未命中 → 管理集群 | 已建立连接继续；未命中且管理面不可达按第 5 章降级 |
| 运维 | 运维 → 管理 API → agent：受审计的一次性操作 | 管理面 → 业务集群 | 管理 API 停；break-glass 走本地 |

四条流与上面的路径表一一对应：

| 流 | 一句话 | 细节在哪 |
| --- | --- | --- |
| 控制 | 判定与下发 | 准入同步、下发同步；失败由调用方重试：3.3.5 / 3.1.1 |
| 状态 | 现实 → 可观测 | observed 上报、业务状态：3.1.1 / 1.2.1 |
| 数据 | 用户 → 业务负载 | 缓存与降级：第 5 章 |
| 运维 | 人 → 集群 | 升级 / 回滚 / 漂移：第 6 章；代理禁令：第 8 章 |

**控制流时序（资源创建，同步判定）**：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant N as 管理入口
    participant M as 业务管理服务 / 模块
    participant O as OMS
    U->>N: 创建 / 换组
    N->>M: 模块 API
    M->>O: placement / scope（同步）
    O-->>M: allow + queueName / 4xx
    M->>M: 写自己的资源记录
    M-->>N: 201 / 4xx
    N-->>U: 结果
    Note over M,O: 资源行在业务模块；OMS 只判放置，不存资源
```

**控制流时序（队列 / 配置下发，同步 apply）**：

```mermaid
sequenceDiagram
    autonumber
    participant AD as 管理员
    participant N as 管理入口
    participant O as OMS
    participant A as oms-agent
    participant K as apiserver
    AD->>N: 加绑定 / 改容量 / 配置
    N->>O: 管理请求
    O->>A: PUT / DELETE（同步，10s）
    A->>K: apply Queue / 配置对象
    K-->>A: observed / error
    A-->>O: 200 / error
    O-->>N: 结果
    N-->>AD: 结果
    Note over O,A: 失败当场返回；调用方重试；无命令队列
```

**数据流时序（缓存命中与未命中）**：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant I as 数据面入口
    participant R as 业务 Redis
    participant M as 业务管理服务 / Terrabase
    participant W as 业务负载
    U->>I: 推理 / 训练请求
    I->>R: 读本地缓存
    alt 命中
        R-->>I: 密钥 / 策略
    else 未命中或启动
        I->>M: Terrabase 接口（500ms 超时）
        M-->>I: 可重建数据
        I->>R: 回填
    end
    I->>W: 鉴权 / 路由
    W-->>U: 响应
    Note over I,M: 管理集群不可达时：stale 缓存或 503，不转发其他集群
```

四点说明：

- **控制流是同步的**。资源创建只做 placement 同步判定；队列、配置、证书由 OMS 同步调 agent，失败当场返回，由调用方重试。单集群 HLD 本来就是这样；v1 不建命令队列、不做后台重试，避免第二套任务系统。
- **准入与调度分开**。准入看授权、绑定、`cluster_state=READY` 和单作业容量上限；不看队列当前空闲容量。集群心跳超时、`cluster_state` 非 `READY` 时，该集群不能接新放置。当前队列满了，新作业仍可准入并由 Volcano 排队；`status.allocated` / `status.pending` 只用于展示、告警、对账。
- **业务状态不走 OMS**。推理是否健康、训练是否完成，由业务管理服务向执行套件查询或订阅；OMS 托管签发访问执行套件的短期租约（3.2），不存业务资源状态。
- **数据面不经过 OMS**。业务网关用自有凭证；OMS 签发的凭证只用于控制面。管理集群失联时，已建立的数据面继续，新请求按第 5 章降级；me-filter 只从本地业务 Redis 读缓存，未命中才访问 Terrabase 接口。

#### 1.2.3 与后续章节的边界

- 组件清单、部署单元、副本数：1.3。
- 信任边界、谁能连谁、凭证方向：1.4。
- 四条流的完整失败语义、超时、重试、缓冲：第 5 章。
- 集群注册、下线、`DRAINING`：3.1。
- 业务管理服务如何用 OMS 签发的短期租约访问执行套件：3.2 与第 4 章。
- 执行套件反向调用业务管理服务（业务管理 API）的协议、认证与授权：3.2 与第 4 章。
- me-filter 本地缓存与业务管理服务 Terrabase 接口未命中路径的失败语义：第 5 章与第 4 章。
- 凭证托管与租约：3.2。
- 放置、队列、配额、换组：3.3。

1.2 只定“谁在哪、谁连谁”，不在这里重复上述细节。

#### 1.2.4 单集群退化

N=1 时，管理集群同时注册为业务集群（`is_workload_cluster=true`），两张图合并成一个集群：OMS、业务管理服务（含 Terrabase 接口）、执行套件、agent、业务负载、业务 Redis 同处一个集群，数据面入口也在本地。

- **不装 agent**：退回 HLD-001 的单集群形态，多集群入口隐藏，队列管理不启用；HLD-001 的功能与验收全部通过（MC-R-09）。
- **装 agent**：队列模型生效，但所有流量都在集群内，没有跨集群链路；判定源、数据面与故障语义不变，只是没有“跨集群”这一层。

单集群不是另一套架构，只是把“管理集群 / 业务集群”两个角色合并；不要把 N=1 当成多集群的特例来另写一套逻辑。

### 1.3 组件归属：管理集群 / 业务集群

1.2 回答“放在哪、请求怎么走”，1.3 回答“有哪些部署单元、放在哪个集群、谁持有权威状态”。这里按部署单元列，不按代码模块列；副本数、资源规格、亲和性归 HLD-001 7.x，信任边界归 1.4，失败语义归第 5 章。

#### 1.3.1 先定口径：中心是逻辑，集群是部署位置

1.3 里两个词容易混，先分开：

- **中心**：逻辑概念，指管理侧的判定与权威状态（OMS、业务管理服务及其依赖）。它不是一个部署单元，也不对应某张表。
- **管理集群 / 业务集群**：部署位置。组件表按这两个位置分。

所以本节不再用“中心组件”“集群组件”这种说法：前者把逻辑当位置，后者没说清是哪个集群。统一说“管理集群组件”“业务集群组件”。

三条归属原则：

1. **判定与权威状态在管理集群**。OMS 与 OMS 的 PG 是唯一权威；业务集群没有授权库，也不产生第二套权限语义。
2. **执行与观测在业务集群**。执行套件、Volcano、数据面入口、业务负载、业务 Redis 都在业务集群；agent 是 OMS 的唯一跨集群通道，只做白名单 apply 和状态上报，不承载业务逻辑。执行套件到业务管理服务的调用是模块自己的控制面通道，不经过 OMS 的代理，但用 OMS 签发的短期凭证（1.4）。
3. **不为每个资源组复制控制面**。一个业务集群只有一套执行套件、一套数据面入口、一套 agent；资源组的差异只体现在 Queue 和绑定上。否则部署会变成“模块数 × 集群数”，Queue/CRD 的归属也会打架。

组件归属看“是否持有权威状态”，不看“谁调用谁”。OMS 不因为被业务管理服务调用就持有业务资源状态；agent 不因为能 apply 资源就成为第二个控制面。

#### 1.3.2 管理集群组件

| 组件 | 归属 | 形态 | 权威状态 / 职责 | 跨集群 |
| --- | --- | --- | --- | --- |
| 管理入口 | OMS | HAProxy + Nginx，HA | 无；路由、TLS 终止 | 否 |
| OMS | OMS | Deployment，多副本 + 选主 | 判定、授权、审计、任务、证书；权威在 PG | 是（→agent） |
| 业务管理服务 | 业务模块 | 按模块部署；含 Terrabase 接口 | 模块元数据、期望状态、管理 API、Terrabase 接口（me-filter 未命中 / 启动） | 是（↔执行套件；←me-filter 未命中） |
| PostgreSQL（OMS 权威库） | OMS | 主备 | OMS 的判定、授权、审计、注册数据 | 否 |
| Redis（OMS） | OMS | HA | 会话、缓存；非权威 | 否 |

- **管理入口**只做路由和 TLS 终止，不做授权判断；OMS 与业务管理服务按路径分流。它挂了，管理面不可达，但已建立的数据面不受影响。
- **OMS** 是唯一判定源：认证、授权、审计、任务、证书、License、注册表都在这里；后台任务用选主保证同一时刻只有一个实例执行。OMS 不直接写业务集群 apiserver，所有跨集群动作经 agent。
- **业务管理服务**按模块部署在管理集群，持有模块自己的元数据和期望状态；是每个模块一个进程，还是一个进程内多个模块，由旧底座定，OMS 只依赖它的 API。Terrabase 是它内部的接口 / 子服务，不是独立部署单元；me-filter 只在缓存未命中或启动时调它，不承接每请求数据面流量。业务管理服务调用 OMS 做 placement / scope，拿 OMS 签发的短期租约访问执行套件；它连业务库，业务库可在管理集群内或外部托管，都不按业务集群复制。
- **PostgreSQL（OMS 权威库）** 只存 OMS 的判定、授权、审计、注册数据；它不存 Terrabase / ModelLite 的业务数据。业务模块自带的 PG 是模块依赖，随业务管理服务部署在管理集群（或外部托管），不按业务集群复制。**Redis（OMS）** 只放 OMS 的会话和缓存。Redis 丢失会让会话失效、性能下降，但不会改变授权结论；OMS 的 PG 故障则 OMS 不可用，按第 6 章恢复。

本表只列管理集群的部署单元。业务模块自带的 PG、对象存储、消息队列不列为 OMS 组件，位置由模块自己定；默认跟随业务管理服务在管理集群，不随业务集群复制。这里说的“管理侧”是逻辑说法，部署位置是管理集群或管理集群可访问的外部托管实例。

#### 1.3.3 业务集群组件

| 组件 | 归属 | 形态 | 权威状态 / 职责 | 跨集群 |
| --- | --- | --- | --- | --- |
| oms-agent | OMS | 每集群一套 Deployment | OMS 的唯一跨集群通道；白名单 apply、状态上报 | 是（→OMS） |
| 执行套件 | 业务模块 | 每集群一套共享 | controller-manager / ai-executor / xpu-info；管 CR 与状态 | 是（→业务管理服务） |
| Volcano | 平台 | 集群基础组件 | 调度；Queue CR 的 spec/status | 否 |
| 数据面入口 | 业务模块 | 每集群一套 | HAProxy + Envoy（me-filter）；业务数据入口 | 否 |
| 业务 Redis | 业务模块 | 每集群一套（HA） | me-filter 本地缓存；只放可重建的密钥 / 策略 | 否 |
| 业务负载 | 业务模块 | 按业务 | 推理、训练、数据处理 | 否 |
| Queue | OMS / Volcano | CR，不是进程 | 每 (组,集群) 一个；agent apply，Volcano 消费 | 由 agent 管理 |

- **oms-agent** 是 Deployment，不是 DaemonSet：它只跟 apiserver 打交道，不处理节点本地数据。每集群一套，副本数与选主按 HLD-001 7.x。它执行 OMS 下发的白名单动作（Queue、配置、证书），上报队列 / 健康 / 审计；本地有缓冲，管理集群失联时先攒着。agent 不跑业务逻辑，也不做业务消息总线；它是 OMS 的唯一跨集群通道，业务模块自己的控制面调用不经过它。
- **执行套件**每集群一套，由所有资源组共享；不按模块复制，也不按资源组复制。controller-manager 管 CR 与状态，ai-executor 执行，xpu-info 上报加速器信息；controller-manager 还会调用管理集群的业务管理服务（业务管理 API，控制面），见 1.2.2。执行套件由管理员按集群用 Helm / 清单安装，OMS 不负责安装，也不下发安装任务；安装可以先于集群注册，注册后 OMS 才向该 agent 同步队列。旧底座当前就是一个集群一套，多集群只是把它按集群复制。
- **Volcano** 是集群基础组件，OMS 不发布它；OMS 只管理 Queue CR。Volcano 的调度器 / 控制器副本与 HA 归 HLD-001 7.x，不在 1.3 定。
- **数据面入口**每集群一套，Envoy 是业务数据入口，me-filter 挂在 Envoy 上；它不是执行套件的一部分。数据面不校验 OMS 的集群租约；如果业务网关要鉴权，用业务自己的凭证体系。me-filter 先读本地业务 Redis，只有未命中或启动拉取才调管理集群业务管理服务的 Terrabase 接口。
- **业务 Redis** 每业务集群一套（HA），是 me-filter 的本地缓存，不属于 OMS；只放可重建的密钥 / 策略缓存，丢了从 Terrabase 重建；不跨集群同步，不按资源组拆实例，用 key 前缀隔离。
- **业务负载**按业务部署；NPU 作业提交时写 placement check 返回的 `queueName`，由 Volcano 调度。
- **Queue** 是 CR，不是进程；每个 (资源组, 集群) 一个，由 agent apply，Volcano 消费。

#### 1.3.4 哪些东西不列为组件

- **Queue** 是 CR，不是 Deployment；它的生命周期由 3.1.1 和 3.3.3 定义。
- **ServiceAccount / RBAC**（如 `oms-queue-provisioner`）是身份和权限，不是独立服务；agent 使用它，不另起进程。
- **Namespace、ConfigMap、Secret、Label** 是配置与隔离手段，不是部署单元。
- **Volcano** 是集群基础组件，不是 OMS 发布的组件。
- **Terrabase** 是业务管理服务内的接口 / 子服务，不是独立部署单元；它的容量和副本随业务管理服务，不单列。
- **SMTP / SNMP** 等外部依赖不列入 OMS 组件清单。

把这些混进组件表，会让“谁挂了、谁负责”说不清；1.3 只列有进程、有副本、有生命周期的部署单元。

#### 1.3.5 角色合并与退化

- **N=1**：管理集群同时注册为业务集群（`is_workload_cluster=true`），管理集群组件与业务集群组件同处一个集群；执行套件、Envoy、agent、业务负载、业务 Redis 都在本地，业务管理服务（含 Terrabase 接口）也在本地，没有跨集群链路。判定源仍然只有一个。
- **管理集群默认不跑业务负载**：只有显式注册为业务集群时才跑；这时它多一套业务集群组件，不改变管理集群组件的职责。
- **不装 agent**：退回 HLD-001 的单集群形态，多集群入口隐藏，队列管理不启用；HLD-001 的功能与验收全部通过（MC-R-09）。
- **业务集群不部署业务管理服务**：业务管理服务只在管理集群；业务集群只有执行套件、agent、Envoy、业务 Redis 和负载。把管理服务复制到业务集群，等于又造多套判定源。

#### 1.3.6 与后续章节的边界

- 信任边界、证书方向、谁能连谁：1.4。
- 四条流的超时、重试、缓冲、失败语义：第 5 章。
- 集群注册、隔离、下线、`DRAINING`：3.1。
- 集群访问凭证与短期租约：3.2。
- 执行套件反向调用业务管理服务的认证与授权：3.2 与第 4 章。
- me-filter 本地缓存与业务管理服务 Terrabase 接口未命中路径的失败语义：第 5 章与第 4 章。
- 放置、Queue、配额、换组：3.3。
- 副本数、资源规格、亲和性、容量：HLD-001 7.x。
- 接口与错误码：第 8 章与附录 A。

### 1.4 信任边界

信任域是“共享同一套身份签发与校验规则、内部默认可信、对外只通过明确边界通信”的部署单元。本节只回答“谁信任谁、跨边界出示什么凭证”；TLS 版本、口令策略、审计字段等加固要求在第 4 章，签发、轮换、撤销的具体接口在 3.2。

#### 1.4.1 信任域

```mermaid
flowchart LR
  subgraph M["管理集群 · 信任域 M"]
    OMS["OMS<br/>唯一判定源 / 凭证签发"]
    BMS["业务管理服务<br/>模块 API + Terrabase"]
  end
  subgraph B1["业务集群 1 · 信任域 B1"]
    AG1["agent<br/>集群身份"]
    ES1["执行套件<br/>controller-manager / me-filter"]
    DP1["数据面入口 / 负载"]
  end
  subgraph BN["业务集群 N · 信任域 BN"]
    AGN["agent"]
    ESN["执行套件"]
    DPN["数据面"]
  end
  U["用户"] -->|"登录"| OMS
  AG1 -->|"mTLS：注册 / 心跳 / 换租约"| OMS
  OMS -->|"mTLS：指令 / 状态"| AG1
  AGN -->|"mTLS"| OMS
  OMS -->|"mTLS"| AGN
  ES1 -->|"SA token"| AG1
  AG1 -->|"短期 JWT"| ES1
  ESN -->|"SA token"| AGN
  AGN -->|"短期 JWT"| ESN
  ES1 -->|"OMS JWT<br/>aud=business-management"| BMS
  ESN -->|"OMS JWT<br/>aud=business-management"| BMS
  BMS -->|"OMS JWT<br/>aud=execution-suite"| ES1
  BMS -->|"OMS JWT<br/>aud=execution-suite"| ESN
  BMS -.->|"JWKS"| OMS
  U -->|"业务鉴权"| DP1
  U -->|"业务鉴权"| DPN
```

四条读图规则：

1. **管理集群是唯一信任锚（信任域 M）**。OMS 的判定、凭证签发、审计都在这里；M 被攻破，全网失守。
2. **每个业务集群是一个独立信任域（B1…BN）**。图里 B1 与 BN 之间没有边：业务集群不互信、不互相调用；一个集群被攻破，不影响其他集群的判定与凭证。
3. **跨域认证只有三条通道**：用户→管理面（登录凭证）、agent↔OMS（mTLS）、执行套件↔业务管理服务（OMS 短期 JWT）。数据面是业务自己的认证，不在这三条里。
4. **执行套件不直接调 OMS**。它只调用本地 agent（换 token）和业务管理服务（业务 API / Terrabase）；agent 是业务集群对 OMS 的唯一身份，业务管理服务是执行套件在管理侧的唯一入口。

两点补充：

- `BMS -.-> OMS` 的 JWKS 是取公钥，不是信任授予；业务管理服务只信任 OMS 的签名密钥，不信任 OMS 的入站身份。
- 业务 Redis 是 me-filter 的本地缓存，不跨域，不构成信任边界。

#### 1.4.2 跨边界凭证矩阵

| 边界 | 发起方身份 | 凭证 | 签发 / 校验 | 生命周期 | 失败语义 |
|---|---|---|---|---|---|
| 用户 → 管理面 API | 用户 | 管理面登录凭证 / 会话 | 管理面登录签发；OMS 校验 | 会话级，可撤销 | 401，fail-closed |
| agent → OMS | 集群（agent） | mTLS 客户端证书，SAN 带 `cluster_id` | `oms-cluster-ca` 注册时签发；OMS agent gateway 校验 | 50 年，不轮换；吊销即时 | 401/403，agent 退避重连 |
| OMS → agent | OMS | mTLS（agent 服务端证书） | `oms-cluster-ca` 签发；agent 校验 | 50 年，不轮换 | 503 `MC_AGENT_UNAVAILABLE` |
| 业务管理服务 → 执行套件 | 模块 | OMS 短期 JWT，`aud=execution-suite`，`sub=module:<m>`，`cluster_id=<目标集群>` | OMS 签发；执行套件用 JWKS 校验 | 10 分钟 | 401，fail-closed |
| 执行套件（controller-manager / me-filter）→ 业务管理服务（含 Terrabase） | 集群（agent 代换） | OMS 短期 JWT，`aud=business-management`，`sub=cluster:<id>:module:<m>`，`scope=module/terrabase` | OMS 经 agent 换发；业务管理服务用 JWKS 校验 | 10 分钟 | 401/403，fail-closed；agent 不可用则无法换新 token |
| 用户 → 数据面 | 用户 / 业务身份 | 业务自有凭证（JWT / API key / mTLS） | 业务认证服务 / 网关签发与校验 | 业务定义 | 业务定义，不经过 OMS |
| agent → 本集群 apiserver | agent | ServiceAccount token | Kubernetes 签发；apiserver 校验 | 短期 | 本地失败，agent 不可用 |

表注：

1. 两个方向的 JWT 都是 OMS 签发、同一套 JWKS，靠 `aud` 区分；`aud=execution-suite` 的 token 不能拿去调业务管理服务，反之亦然。
2. 集群身份只放在 agent：agent 持有集群 mTLS 证书；执行套件用 ServiceAccount token 向 agent 换 JWT，自己不持有集群私钥。OMS 看到的是 `sub=cluster:<id>:module:<m>`，不是某个 Pod。
3. 模块身份先作为 `scope` / claim 出现，不单独发凭证；以后要细化到模块，加 claim 和授权策略，不换认证机制。
4. TTL 固定 10 分钟，刷新、撤销、JWKS 轮换在 3.2 定；撤销主要靠短 TTL + 集群状态，高风险场景走 introspection。
5. agent 不可用时换不到新 token，已有 token 到期前仍可用，到期后新跨域调用 fail-closed；第 5 章展开。
6. 业务管理服务缓存 JWKS；OMS 不可达时，未过期 token 仍可验签，但撤销 / 集群状态可能滞后，按 3.2 与第 5 章的降级策略处理。

#### 1.4.3 信任假设与禁止项

- **管理集群是唯一信任锚**。M 被攻破等于全网失守；这是单判定源的代价，也是不做多套 OMS 的原因。
- **业务集群之间不互信**。不允许 B1 直接调用 BN 的业务 API、数据库或 Redis；v1 不建立集群间信任，需要数据交换时走制品或数据通道，不靠网络互信。
- **agent 是业务集群对 OMS 的唯一身份**。agent 被攻破等于该集群身份失守；agent 只保留白名单 apply、状态上报、租约换发所需的最小权限。
- **执行套件不直接访问 OMS**。OMS 入站只接受 agent（mTLS）和管理面用户 / 业务管理服务（管理面登录凭证或管理面 SA token，OMS 用 TokenReview 校验）；执行套件没有 OMS 的网络身份。
- **业务管理服务是执行套件在管理侧的唯一入口**。执行套件不直接访问 OMS 的 PG、Redis 或其他管理服务；需要什么能力，由业务管理服务暴露 API。
- **禁止共享凭证**：不允许共享 kubeconfig、长期跨集群 token、业务模块自建共享密钥；业务进程跨域用 OMS 签发的短期凭证，集群身份用 agent 的 mTLS 证书（3.1.2）。
- **数据面不经过管理集群**。用户请求走业务集群本地入口；me-filter 只读本地业务 Redis，未命中才低频访问业务管理服务的 Terrabase 接口。

### 1.5 命名空间与规模上限

（待定）

## 2. 设计前提与铁律

- 2.1 多集群铁律 MC-R-01..10（待定）
- 2.2 对 HLD-001 十二条铁律的修订（待定）
- 2.3 与旧底座 K1–K14 的对照（待定）
- 2.4 对旧底座 Q1–Q10 的直接回答（待定）
- 2.5 被否决的方案与否决理由（待定）

## 3. OMS 底座的多集群设计

### 3.1 集群纳管与生命周期

#### 3.1.1 集群队列（Volcano Queue）

每个 `(资源组, 集群)` 绑定对应一个集群级 Volcano Queue，队列是配额的执行点：`spec.capability` 是 NPU 上限，`status.allocated` 是已分配量。OMS 只持有期望容量与队列名，不持有资源行；队列由 `oms-agent` 以白名单方式同步 apply，中心不直接持有业务集群的 CR 写权限。

`cluster_state` 的口径由 3.1.2 定义：取 `admin_state` 与 `health` 的组合，只有 `READY` 接受新放置；心跳 60s 未更新按 `DEGRADED`，180s 按 `OFFLINE`。执行套件 / 数据面是否健康不在此列，避免把业务状态混进集群状态。

**命名与标签**：

- 名称 `oms-rg-<resource_group_id>`；超过 63 字符时改用 `oms-rg-<sha256 前 16 位>`。实际名称写入 `resource_group_cluster.queue_name`，创建后不可变。
- 标签 `oms/managed=true`、`oms/resource-group-id=<id>`、`oms/cluster-id=<id>`；agent 只管理带 `oms/managed=true` 的队列，同名队列已存在时接管并 patch，不重复创建。

**agent 接口**（OMS → agent，mTLS；同步调用，单次超时 10s；agent 不可达返回 503 `MC_AGENT_UNAVAILABLE`）：

| 方法 | 路径 | 语义 |
| --- | --- | --- |
| `PUT` | `/oms-agent/v1/queues/{name}` | 幂等 ensure/update；body `{capability, labels}`；同步 apply 并返回 observed spec/status |
| `DELETE` | `/oms-agent/v1/queues/{name}` | 幂等删除；有活跃 Pod 时返回 409（in_use），OMS 保留绑定并告警 |
| `GET` | `/oms-agent/v1/queues/{name}` | 读 `spec.capability`、`status.allocated`、`status.pending`（作业数），用于展示与对账 |
| `GET` | `/oms-agent/v1/queues` | 列出 `oms/managed=true` 的队列，供对账 |

**权限**：agent 使用独立的 `oms-queue-provisioner` 身份，ClusterRole 只含 `scheduling.volcano.sh` 的 `queues` 的 get/list/watch/create/update/patch/delete；不复用 `oms-control` 的宽权限。该 ClusterRoleBinding 由集群管理员在安装 agent 时创建，安装完成后回收人手权限。

**同步生命周期**：

- 加绑定：OMS 先同步调 agent `PUT` ensure Queue；成功后才写 `resource_group_cluster`；失败不落绑定，返回错误，管理员重试。队列 apply 幂等，重试安全。
- 改容量：OMS 同步调 agent `PUT` patch `spec.capability`；成功后更新 `desired_capacity`；失败返回错误。只影响后续调度，不驱逐已运行任务。
- 删绑定：先按 `(组, 集群)` 盘点业务模块资源；为空后同步调 agent `DELETE`；成功后才删绑定；失败保留绑定并告警，管理员重试。不做异步删除队列。
- 集群下线：3.1.2 置 `DRAINING`，停止新放置；迁空后按上面的删绑定流程删 Queue。
- 漂移：agent 周期上报队列 observed（是否存在、`spec.capability`、`status.allocated`、`status.pending`）；OMS 与 `desired_capacity` 比对，漂移时重新同步 apply，连续失败告警。这里的 observed 指队列用量（是否存在、容量、已分配、排队数），只用于展示、告警与对账；集群是否健康由 `cluster_state` 单独表达，并参与准入。
- 审计：队列创建/改容量/删除记录 `cluster_id`、`queue_name`、`capability`、来源与操作者，与 3.9 审计同链。

**只设置 NPU**：`capability` 只写集群注册时登记的 NPU 资源名（如 `huawei.com/Ascend910`），CPU/内存不设组配额；如果 Volcano 要求完整 ResourceList，其余资源不填，表示不限制。v1 不做 `deserved` 保底/借还，见 11.1 MC-O-01。

#### 3.1.2 集群注册、隔离与下线

集群是多集群的唯一注册单元。OMS 不保存 kubeconfig，也不直连业务集群的 apiserver；所有集群侧操作通过 agent 完成。因此“注册”的本质是让 OMS 得到一个可验证的集群身份和一个可达的 agent 端点，而不是把一份 kubeconfig 交给 OMS。

本节定义集群对象、注册流程、心跳与健康、证书签发与吊销、隔离/下线/删除，以及对应的数据与接口。凭证的具体签发与校验在 3.2。

##### 3.1.2.1 集群对象与两个状态字段

`cluster` 表保存集群的注册信息与人为状态；`health` 是 OMS 维护的观测快照，由 agent 心跳、apiserver 自检和 OMS 的主动探测共同推导，读取时与 `admin_state` 组合成 `cluster_state`。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `cluster_id` | uuid | 主键；注册时生成；证书 SAN、队列名、审计都以它为准；创建后不可变 |
| `name` | varchar(63) | DNS label；全局唯一；创建后不可变 |
| `display_name` | varchar(128) | 展示名，可改 |
| `description` | varchar(512) | 可选 |
| `labels` | jsonb | 环境、地域、租户标签；不参与授权判定 |
| `agent_endpoint` | varchar(255) | agent 对外地址，`https://<vip>:8443`；创建后不可变，换地址按重注册处理 |
| `agent_installation_id` | uuid | agent 安装时生成；同一 OMS 内唯一；重装复用同一安装 Secret 时不变 |
| `admin_state` | varchar(16) | 人为状态：`ACTIVE` / `DRAINING` / `DISABLED` |
| `health` | varchar(16) | 最近的观测状态：`READY` / `DEGRADED` / `OFFLINE`；OMS 维护，管理员不可写 |
| `apiserver_ready` | boolean | 最近一次心跳的 apiserver 自检结果 |
| `control_probe_failures` | smallint | OMS → agent 控制探测连续失败次数；成功清零 |
| `agent_version` | varchar(32) | 最近一次心跳上报 |
| `k8s_version` | varchar(32) | 最近一次心跳上报 |
| `npu_resource_names` | text[] | 集群登记的 NPU 资源键，如 `{huawei.com/Ascend910}`；来自 agent 探测 |
| `last_heartbeat_at` | timestamptz | 最近一次心跳 |
| `registered_at` | timestamptz | 首次注册成功时间；为空表示未完成注册 |
| `created_by` | uuid | 创建人 |
| `created_at` / `updated_at` | timestamptz | 审计时间 |
| `deleted_at` | timestamptz | 软删除时间 |

`cluster_state` 不落库，读取时由 `admin_state` 与 `health` 计算，作为放置与凭证签发的唯一状态口径：

| `admin_state` | `health` | `cluster_state` | 新放置 | 说明 |
| --- | --- | --- | --- | --- |
| `ACTIVE` | `READY` | `READY` | 允许 | 唯一接受新放置的组合 |
| `ACTIVE` | `DEGRADED` | `DEGRADED` | 拒绝 | 心跳 60–180s、apiserver 自检失败或控制探测失败 |
| `ACTIVE` | `OFFLINE` | `OFFLINE` | 拒绝 | 心跳超过 180s |
| `DRAINING` | 任意 | `DRAINING` | 拒绝 | 只允许存量清理、删除与租约续签 |
| `DISABLED` | 任意 | `DISABLED` | 拒绝 | 停止新放置与新租约，保留 agent 通道做清理 |
| 未注册 | — | `REGISTERING` | 拒绝 | `registered_at` 为空 |

约束：

1. `cluster_id`、`name`、`agent_endpoint` 创建后不可变。换 agent 地址按“吊销旧凭证 → 重新注册”处理，不原地改。
2. `admin_state` 只由管理员改：`ACTIVE` 与 `DRAINING` 可互转；两者都可转 `DISABLED`；`DISABLED` 可直接转回 `ACTIVE`，但被吊销过凭证的集群必须先重新注册。
3. `health` 是观测值，管理员不能手写；`DEGRADED` / `OFFLINE` 不等于 `DISABLED`，前者是“暂时不能接新放置”，后者是“人为停止业务”。
4. 所有新放置只认 `cluster_state=READY`；`DRAINING` 只允许存量清理、删除与租约续签，`DISABLED` 只允许清理与审计。
5. 删除是软删除，只有 `DISABLED` 且没有绑定、没有资源、没有未过期租约时才允许。

##### 3.1.2.2 注册：join token + CSR

注册是 agent 与 OMS 建立信任的引导过程，不是安装动作。agent 与执行套件可以由管理员用 Helm 或清单独立安装，安装不依赖 OMS 页面，也不要求先建集群记录；OMS 只负责建集群记录、签发 join token、接收注册。安装与取 token 的先后可以互换：先装后取 token，或先取 token 再装；安装本身不需要 join token，token 只在注册时用。agent 在未注册前处于 `UNREGISTERED`，只提供本地健康检查，不创建队列、不接业务。

```mermaid
sequenceDiagram
  autonumber
  participant A as 管理员
  participant O as OMS
  participant G as oms-agent
  participant K as apiserver
  A->>G: 安装 agent / 执行套件（可先于 OMS；生成 installation_id）
  A->>O: POST /oms/v1/clusters {name, labels}
  O-->>A: cluster_id + join_token（仅返回一次）
  A->>G: 配置 omsEndpoint / clusterId / joinToken（Helm upgrade 或 oms-agent register）
  G->>G: 生成密钥对 + CSR
  G->>O: POST /oms/v1/clusters/{id}/register {token, csr, endpoint, installationId, omsIssuer, boundAt, businessBound}
  O->>O: 校验 token / CSR / endpoint / 单管理绑定（3.1.2.8），用 oms-cluster-ca 签 50 年证书
  O-->>G: 证书链 + oms-cluster-ca + 心跳间隔
  G->>K: 确认 SA / RBAC / Queue CRD（安装时已由管理员创建）
  G->>O: 首次心跳（mTLS）
  O-->>A: health=READY，cluster_state=READY
```

若先建记录再安装，则第 1 步与第 2 步互换；安装时也可以直接带 `clusterId` / `joinToken`，装完再注册。OMS 不代装 agent，也不代装执行套件，也没有“安装业务集群”的下发接口；安装是管理员或交付工具的动作。

join token 规则：

| 项 | 规则 |
| --- | --- |
| 格式 | 32 字节随机数的 base64url，前缀 `oms-join-` |
| 存储 | 只存 SHA-256，不存明文；明文只在创建/重发时返回一次 |
| 有效期 | 1 小时；过期作废 |
| 次数 | 一次性；成功注册后置 `used_at` |
| 绑定 | 绑定 `cluster_id`；不能用于其他集群 |
| 重发 | 管理员重发即作废旧 token；旧 token 再用返回 401 |
| 限流 | 每集群 5 次/分钟；异常触发审计告警 |
| 日志 | 不写明文、不写完整 hash；只写 `token_id` |

CSR 要求：

- 密钥：ECDSA P-256；私钥只留在 agent 的 Secret，不经过 OMS。
- CN：`oms-agent:<cluster_id>`。
- SAN URI：`spiffe://oms/cluster/<cluster_id>`；SAN DNS/IP：`agent_endpoint` 的主机名与 IP。
- EKU：`clientAuth` + `serverAuth`；agent 既作为 mTLS 客户端连 OMS，也作为服务端接受 OMS 的同步调用。
- OMS 校验 CN/SAN 中的 `cluster_id` 与路径、token 绑定一致；不一致返回 400 `MC_CSR_INVALID`。

注册请求还带 `installationId`、`omsIssuer`、`boundAt`、`businessBound`（来自 agent 的 `oms-management-binding`）；OMS 用它们复核是否曾绑定其他 OMS、是否为空，规则见 3.1.2.8。

注册接口的幂等：

- 同一 token + 同一 CSR 指纹在 10 分钟内重试（例如响应丢失），返回同一张证书，不重复建凭证。
- 同一 token + 不同 CSR，返回 409 `MC_JOIN_TOKEN_USED`；这是“token 已被使用”的保护，不是可重试错误。
- token 过期返回 401 `MC_JOIN_TOKEN_EXPIRED`；token 不存在/不匹配返回 403 `MC_JOIN_TOKEN_INVALID`。
- 注册成功后，OMS 写 `registered_at`、`cluster_credential`，并把 `admin_state` 保持为 `ACTIVE`；首次心跳到达前 `cluster_state=REGISTERING`。

##### 3.1.2.3 心跳、健康与准入

agent 每 30s 调一次心跳；心跳是 agent → OMS 的出站连接，只能证明“agent 能到 OMS”，不能证明“OMS 能到 agent”。因此健康由三部分组成：心跳新鲜度、apiserver 自检、OMS 对 agent 的主动探测。

心跳请求：

| 字段 | 说明 |
| --- | --- |
| `agentVersion` | agent 版本 |
| `k8sVersion` | 集群版本 |
| `apiserverReady` | agent 自检：apiserver 可达、必要 CRD 存在 |
| `npuCapacity` | 集群 NPU 资源键与总量；用于校验队列容量 |
| `queues` | 本集群 `oms/managed=true` 的队列快照：`name`、`capability`、`allocated`、`pending`（作业数） |
| `startedAt` | agent 启动时间；用于识别重启 |
| `observedAt` | agent 侧观测时间；OMS 以服务器时间落库 |

健康判定：

| 条件 | `health` | 说明 |
| --- | --- | --- |
| 心跳 ≤60s、`apiserverReady=true`、控制探测成功 | `READY` | 可接新放置 |
| 心跳 60–180s，或 `apiserverReady=false`，或控制探测连续 3 次失败（约 90s） | `DEGRADED` | 暂停新放置；已有负载与数据面不受影响 |
| 心跳 >180s | `OFFLINE` | 视为失联；新放置、新租约都停 |

控制探测是 OMS → agent 的 `GET /oms-agent/v1/health`，每 60s 一次。它和心跳是两条方向相反的路径：心跳正常但控制探测失败，说明 OMS 到 agent 的入站路径断了，此时仍按 `DEGRADED` 处理，避免“状态看起来正常、实际下发不了命令”。

心跳的身份与时间：

- 心跳走 mTLS；OMS 从客户端证书的 SAN 取 `cluster_id`，请求体里的 `cluster_id` 必须与之一致，否则 401。
- OMS 用服务器时间计算 `last_heartbeat_at`；`observedAt` 只用于展示与漂移分析，不参与健康判定。
- 乱序/重复心跳按“只接受比当前 `last_heartbeat_at` 更新的观测”处理；旧心跳不覆盖新状态。

`health` 只影响“能不能接新放置/集群侧变更”，不改变已有负载：`DEGRADED` / `OFFLINE` 时，已运行的推理、训练和数据面继续；OMS 不向该集群下发新的队列/配置变更，业务模块的放置校验返回 `MC_CLUSTER_NOT_READY`。租约签发按 3.2：`DEGRADED` 不切断已有负载的认证，`OFFLINE` / `DISABLED` 拒绝新租约。

##### 3.1.2.4 证书签发、重注册与吊销

**CA 边界**：agent 的 mTLS 身份单开 `oms-cluster-ca`，不与管理面 `oms-ca`、内部服务 `oms-tls` 混用。`oms-cluster-ca` 只签 agent 证书，私钥只存在 OMS 的 Secret，挂载给 OMS 进程，不导出、不进 ConfigMap。

**有效期**：按内部通信证书规格，agent 证书 50 年，不做定期轮换。有效期长意味着吊销必须真的有效，不能依赖“到期自然失效”。

| 事件 | 处理 |
| --- | --- |
| 首次注册 | 用 CSR 签 50 年证书；写 `cluster_credential`（序列号、SHA-256 指纹、签发/到期） |
| agent 重装 | 同一 OMS、同一 `cluster_id` 的恢复：生成新密钥 + 新 CSR；管理员重发 join token；旧凭证吊销，新凭证 `rotation_of` 指向旧凭证。换 OMS 不是重装，按 3.1.2.8 先释放 |
| 管理员吊销 | 置 `revoked_at`；agent gateway 在下一次 mTLS 握手拒绝；已有长连接设置最大存活 5 分钟 |
| 集群删除 | 先吊销凭证，再软删除集群；审计保留 |
| CA 泄露 | 轮换 `oms-cluster-ca` 并重注册全部集群；这是应急流程，不在 v1 自动化范围 |

agent gateway 的校验顺序：证书链 → SAN `cluster_id` → 序列号/指纹是否在 `cluster_credential` 且未吊销 → 是否允许该操作。吊销是“新握手即时生效”，已有连接最多 5 分钟后断开；不引入 CRL/OCSP，避免把外部依赖带进控制面。

##### 3.1.2.5 隔离、下线与删除

| 动作 | `admin_state` | 新放置 | 新租约 | 已有负载 | 用途 |
| --- | --- | --- | --- | --- | --- |
| 隔离 | `DRAINING` | 拒绝 | 允许（3.2） | 继续 | 迁移/维护前停止新资源 |
| 停用 | `DISABLED` | 拒绝 | 拒绝 | 继续 | 人为停止业务，保留 agent 做清理 |
| 吊销身份 | 不变 | 拒绝 | 拒绝 | 新握手立即拒绝；已有 JWT 到期后停止 | 凭证泄露/集群被攻陷 |
| 删除 | `DISABLED` | 拒绝 | 拒绝 | 必须已清空 | 下线 |

- **DRAINING**：停止新放置、新增绑定、新建队列；已有资源可以删除，已有租约可以续（否则 10 分钟后业务认证中断，迁不完）。迁空后按 3.1.1 删绑定、删队列。
- **DISABLED**：停止新放置与新租约；保留 agent 通道，用于删队列、清理资源、导出审计。可直接转回 `ACTIVE`。
- **吊销身份**：独立于 `admin_state` 的应急动作，`POST /oms/v1/clusters/{id}/revoke-credential`。吊销后 agent 无法握手，集群进入 `OFFLINE`；只能重新注册恢复。它用于密钥泄露，不用于日常下线。
- **删除**：前置条件是 `DISABLED`、没有 `resource_group_cluster` 行、按模块查询没有该集群资源、没有未过期租约。顺序是：吊销凭证 → 通知 agent 退休绑定（3.1.2.8）→ 软删除集群 → 保留审计与历史凭证；join token 立即删除。退休失败时保留 `DISABLED`、不软删除，避免留下“OMS 已删、agent 仍绑定”的半状态。

##### 3.1.2.6 数据模型与接口

`cluster_join_token`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `token_id` | uuid | 主键 |
| `cluster_id` | uuid | 绑定集群 |
| `token_hash` | bytea | SHA-256 |
| `expires_at` | timestamptz | 1 小时 |
| `used_at` | timestamptz | 成功注册时间 |
| `created_by` | uuid | 管理员 |
| `created_at` | timestamptz | — |

`cluster_credential`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `credential_id` | uuid | 主键 |
| `cluster_id` | uuid | 所属集群 |
| `serial` | varchar(64) | 证书序列号 |
| `fingerprint_sha256` | char(64) | 证书指纹 |
| `cert_pem` | text | 证书链；私钥不在 OMS |
| `issued_at` / `expires_at` | timestamptz | 50 年 |
| `revoked_at` / `revoke_reason` | timestamptz / varchar(256) | 吊销 |
| `rotation_of` | uuid | 重注册时指向旧凭证 |

接口：

| 方法 | 路径 | 调用方 | 说明 |
| --- | --- | --- | --- |
| `POST` | `/oms/v1/clusters` | 管理员 | 建集群记录，返回 `cluster_id` 与一次性 join token |
| `GET` | `/oms/v1/clusters` / `/{id}` | 管理员 | 列表/详情；含 `admin_state`、`health`、`cluster_state` |
| `PATCH` | `/oms/v1/clusters/{id}` | 管理员 | 改 `display_name`、`labels`、`admin_state` |
| `POST` | `/oms/v1/clusters/{id}/join-tokens` | 管理员 | 重发 token，旧 token 作废 |
| `POST` | `/oms/v1/clusters/{id}/revoke-credential` | 管理员 | 应急吊销 |
| `DELETE` | `/oms/v1/clusters/{id}` | 管理员 | 软删除；前置条件见 3.1.2.5 |
| `POST` | `/oms/v1/clusters/{id}/register` | agent（join token） | 首次注册，返回证书链 |
| `POST` | `/oms/v1/clusters/{id}/heartbeat` | agent（mTLS） | 30s 心跳 |
| `GET` | `/oms-agent/v1/health` | OMS（mTLS） | 控制探测 |
| `POST` | `/oms-agent/v1/binding` | OMS（mTLS） | 创建任一 `resource_group_cluster` 绑定时置 `business_bound=true`；非 NPU 资源也要标，否则换 OMS 时会被当成空集群 |
| `POST` | `/oms-agent/v1/retire` | OMS（mTLS） | 旧 OMS 删除集群时退休绑定；agent 置 `RETIRED`，保留 `oms_issuer/bound_at`，不解除跨 OMS 限制 |

权限：管理接口要求 `fn.cluster.manage` + `cluster_admin`；查看要求 `fn.cluster.view`。agent 的注册/心跳只认 join token 或 mTLS 身份，不走用户权限。

##### 3.1.2.7 审计与失败语义

审计事件：`cluster.create`、`cluster.join_token.issue`、`cluster.register`、`cluster.credential.revoke`、`cluster.state.change`、`cluster.retire`、`cluster.delete`。注册被单管理绑定或非空拒绝时记 `cluster.binding.reject`；心跳失败只记指标，不逐条审计，避免噪声。

| 场景 | 表现 | 处理 |
| --- | --- | --- |
| join token 过期/已用 | 401 `MC_JOIN_TOKEN_EXPIRED` / 409 `MC_JOIN_TOKEN_USED` | 重发 token；不要复用旧 token |
| CSR/SAN 与集群不匹配 | 400 `MC_CSR_INVALID` | 检查 `cluster_id`、endpoint、CN/SAN |
| OMS 在注册时不可达 | agent 重试直到 token 过期 | token 过期后重发；不产生半注册集群 |
| 注册响应丢失 | 同 token + 同 CSR 重试返回同一证书 | 10 分钟内幂等；超过后重发 token |
| 注册成功但 agent 不可达 | `health=DEGRADED/OFFLINE` | 新放置被拒；已有负载继续；检查网络/VIP |
| 凭证被吊销 | 握手 401 `MC_CREDENTIAL_REVOKED` | agent 退避；管理员重发 token 重注册 |
| 心跳时间倒退 | 旧心跳被忽略 | 依赖 NTP；不覆盖新状态 |
| 集群名重复 | 409 `MC_CLUSTER_NAME_CONFLICT` | 换名或复用已有集群 |
| agent 曾接入其他 OMS | 409 `MC_AGENT_ALREADY_BOUND` | 不支持换 OMS；只能重建集群（3.1.2.8） |
| agent 从未接入但有托管对象 | 409 `MC_AGENT_NOT_EMPTY` | 先清空业务/修复绑定对象，再注册 |


##### 3.1.2.8 单管理集群绑定：一次接入，终身绑定

判断“这个业务集群是不是旧的”由业务集群自己完成，不由新 OMS 推断：agent 在集群内维护 `oms-system/oms-management-binding`，记录是否曾经成功注册过。只要曾经接入过一个 OMS，`bound_at` 就非空，`state` 从 `UNBOUND` 变为 `BOUND`，且不会回到 `UNBOUND`。此后无论业务是否清空、旧 OMS 是否删除记录，agent 都主动拒绝接入另一个 OMS；新 OMS 也拒绝签发证书。

这比“空 agent”更强：空只是必要条件，不是充分条件。一个曾经接入 B、后来清空业务的集群仍是“旧集群”，不能接 C；换管理集群只能重建集群（本节末尾）。

**agent 侧绑定对象**：`oms-system/oms-management-binding`（ConfigMap 或 CR，agent 是唯一写者）：

| 字段 | 说明 |
| --- | --- |
| `installation_id` | 安装时生成，持久化在 agent 本地 Secret；全新安装生成新值 |
| `oms_issuer` | 首次成功注册的 OMS issuer；写入后不再改 |
| `cluster_id` | 最近一次绑定的集群 ID |
| `state` | `UNBOUND` / `BOUND` / `RETIRED`；`RETIRED` 只表示旧 OMS 已删除记录，不解除跨 OMS 限制 |
| `bound_at` | 首次成功注册时间；非空 = 曾经接入过 |
| `retired_at` | 旧 OMS 删除记录的时间 |
| `business_bound` | 是否承载过业务；信息用途，不参与“换 OMS”判断 |

**注册判断（agent 先判，OMS 复核）**：

1. `bound_at` 非空且目标 `oms_issuer` 与已记录不同：agent 直接拒绝，不生成 CSR；OMS 即使收到请求也返回 409 `MC_AGENT_ALREADY_BOUND`。
2. `bound_at` 为空但集群内已有 `oms-rg-*` Queue 或 `oms/managed=true` 负载：上报 `businessBound=true`，OMS 返回 409 `MC_AGENT_NOT_EMPTY`；这是“绑定对象丢失但业务还在”的异常，先查清再重装。
3. 目标 `oms_issuer` 与已记录相同：允许恢复注册（同一 OMS、同一或重建的 cluster record），按 3.1.2.4 走重注册/新证书；`state` 仍为 `BOUND`。
4. `state=RETIRED` 且目标 `oms_issuer` 不同：拒绝；同 OMS 可以重新建记录后注册，但 agent 仍保留 `bound_at` 历史。

**退休（retire）**：

- 旧 OMS 删除集群记录时调 `POST /oms-agent/v1/retire`；agent 置 `state=RETIRED`、写 `retired_at`，保留 `oms_issuer` 与 `bound_at`。退休只表示“旧 OMS 不再管这个集群”，不表示“可以接新 OMS”。
- 不提供“retire 到另一个 OMS”的路径。要换 OMS，只能重建集群：清空业务、卸载 agent、删除 `oms-management-binding`、重新安装（新 `installation_id`），再由新 OMS 注册；这是破坏性操作，必须停机并审计。
- 旧 OMS 不可达时，管理员可 `oms-agent retire --confirm-empty` 完成本地收尾；它同样不解除跨 OMS 限制。

**边界**：判断依据是集群内绑定对象；如果管理员主动删除它，agent 失去历史，新 OMS 无法识别。这是不支持的绕过路径，不能作为正常迁移手段。OMS 不做跨实例的全局注册表；A/B/C 之间不互信，也不共享数据库。能保证的是：只要绑定对象还在，agent 就主动拒绝；新 OMS 也会复核 `boundAt` / `omsIssuer`。


### 3.2 集群访问：凭证托管与短期租约

多集群里有三类“访问”，凭证不能混：

1. 人访问管理面：登录会话，由管理面签发，OMS 只校验，不是本节重点。
2. OMS 与 agent 之间：集群身份，走 mTLS，证书由 `oms-cluster-ca` 签发（3.1.2）。
3. 业务进程之间：执行套件 ↔ 业务管理服务，走 OMS 签发的短期 JWT 租约。业务管理服务访问执行套件、执行套件访问业务管理服务，都是这一条。

本节只定义第 3 类，以及它与前两类的边界。租约是“有期限的调用凭证”，不是会话、不是权限判定、不是数据面用户令牌。

#### 3.2.1 凭证分类

| 通道 | 凭证 | 签发方 | 校验方 | 生命周期 |
| --- | --- | --- | --- | --- |
| 用户 → 管理面 | 登录会话（管理面签发） | 管理面 | 管理面 / OMS | 会话策略 |
| agent → OMS | 集群证书（mTLS） | `oms-cluster-ca` | OMS agent gateway | 50 年 + 吊销 |
| OMS → agent | agent 服务端证书（mTLS） | `oms-cluster-ca` | OMS | 同上 |
| 执行套件 Pod → agent | SA token（aud `oms-agent`） | K8s | agent TokenReview | 1h（projected） |
| 业务管理服务 → OMS | SA token（aud `oms`） | K8s | OMS TokenReview | 1h（projected） |
| 执行套件 → 业务管理服务 | JWT `aud=business-management` | OMS | 业务管理服务 JWKS | 10 分钟 |
| 业务管理服务 → 执行套件 | JWT `aud=execution-suite` | OMS | 执行套件 JWKS | 10 分钟 |
| agent → apiserver | SA token | K8s | apiserver | 1h |
| 用户 → 数据面 | 业务自有认证 | 业务 | 业务 | 业务定义 |

两个方向都走 OMS 签发，是为了让“谁在什么集群、以什么模块身份、能做什么”只有一个签发方；audience 区分调用方向，`cluster_id` 区分目标/来源集群。

#### 3.2.2 租约对象

JWT claims：

| claim | 说明 |
| --- | --- |
| `iss` | OMS 的稳定 issuer URL |
| `sub` | 执行套件：`cluster:<cluster_id>:module:<module>`；业务管理服务：`module:<module>` |
| `aud` | `business-management` 或 `execution-suite` |
| `scope` | 字符串数组，如 `["model:read","dataset:read"]`；接收方按操作校验 |
| `cluster_id` | 执行套件方向是来源集群；业务管理服务方向是目标集群 |
| `jti` | 唯一 ID；撤销与审计用 |
| `iat` / `nbf` / `exp` | 签发/生效/到期；TTL 10 分钟，`nbf=iat-30s` |
| `ver` | 版本，v1 |

约束：

- TTL 10 分钟；调用方在 8 分钟时续签；不提供 refresh token，过期重新申请。
- 允许 60s 时钟偏移；超过按过期处理。
- `scope` 是“能做什么”，不是“能访问哪些资源实例”；资源级授权仍由业务模块判。
- `cluster_id` 必须与接收方所在/目标集群一致：执行套件收到 `aud=execution-suite` 的 token，校验 `cluster_id` 等于本集群；业务管理服务收到 `aud=business-management` 的 token，把 `cluster_id` 当来源集群做审计。
- 签名算法 ES256；JWKS 在 `/.well-known/jwks.json`；签名密钥 90 天轮换，旧公钥保留 24 小时。

#### 3.2.3 签发

```mermaid
sequenceDiagram
  autonumber
  participant P as 执行套件 Pod
  participant A as oms-agent
  participant O as OMS
  participant B as 业务管理服务
  P->>A: POST /oms-agent/v1/leases（SA token, aud, scope）
  A->>A: TokenReview + namespace 注解映射 module
  A->>O: POST /oms/v1/leases（mTLS, clusterId, subject, aud, scope）
  O->>O: 校验集群凭证/状态、模块、scope；签 JWT；写 credential_lease
  O-->>A: JWT
  A-->>P: JWT（按 SA/aud/scope 缓存到 80% TTL）
  P->>B: Authorization: Bearer JWT
  B->>B: JWKS 本地验签 + aud/scope/cluster_id
```

业务管理服务 → 执行套件：

```mermaid
sequenceDiagram
  autonumber
  participant B as 业务管理服务
  participant O as OMS
  participant E as 执行套件
  B->>O: POST /oms/v1/leases（SA token, module, clusterId, aud=execution-suite, scope）
  O->>O: TokenReview + 模块映射；签 JWT；写 credential_lease
  O-->>B: JWT
  B->>E: Authorization: Bearer JWT
  E->>E: JWKS 本地验签；校验 aud、scope、cluster_id=本集群
```

两条路径的共同点：

- 申请方先用本地信任点证明“我是谁”：执行套件用 Pod 的 SA token 找 agent；业务管理服务用管理集群的 SA token 找 OMS，OMS 用管理集群 TokenReview 校验并读 namespace 注解。
- 映射模块靠 namespace 注解 `oms/module`，不靠调用方自报；注解由部署时写入，改动走审计。
- OMS 只签“模块 + 集群 + audience + scope”的短期凭证；不签资源实例级权限。

签发校验：

| 检查 | 失败 |
| --- | --- |
| 集群凭证有效且未吊销 | 401 `MC_CREDENTIAL_REVOKED` |
| `cluster_state` 不是 `DISABLED` / `OFFLINE` / `REGISTERING` | 409 `MC_CLUSTER_DISABLED` / `MC_CLUSTER_NOT_READY` |
| 模块在 OMS 已注册且启用（不校验目标集群是否实际部署） | 403 `MC_MODULE_DISABLED` |
| `scope` 在模块允许集合内 | 403 `MC_SCOPE_DENIED` |
| audience 合法 | 400 `MC_AUDIENCE_INVALID` |

`DRAINING` 允许签发：否则 10 分钟后存量业务无法调用，迁不完。`DEGRADED` 也允许：租约是认证，不是放置；集群健康影响新放置，不因心跳抖动切断已有负载的认证。`OFFLINE` / `DISABLED` 拒绝新租约，已有 JWT 到期为止。

#### 3.2.4 校验、撤销与密钥

- 接收方本地验签：JWKS 缓存 5 分钟；`kid` 未命中时刷新一次；仍失败按 401。
- 校验 `aud`、`exp/nbf`、`cluster_id`、`scope`；不查 OMS。
- 撤销：`POST /oms/v1/leases/{jti}/revoke` 置 `revoked_at`。普通调用不逐次回查，已签发 token 最多再用 10 分钟；高风险场景由接收方调 `POST /oms/v1/leases/introspect` 即时校验。
- 集群 `DISABLED` / 凭证吊销：拒绝新租约；已有 token 到期为止；应急可批量撤销该集群未过期租约。
- `oms-jwt` 密钥 90 天轮换；JWKS 同时发布新旧公钥 24 小时；不停机。
- 审计：`lease.issue`、`lease.revoke`；只记 `jti`，不记 token 明文。

#### 3.2.5 失败语义

| 场景 | 新租约 | 已有 JWT | 处理 |
| --- | --- | --- | --- |
| OMS 不可用 | 拒绝（agent/BMS 拿不到） | 到期前可用；JWKS 缓存 | 调用方重试；不本地签发 |
| agent 不可用 | 执行套件拿不到；BMS 直连 OMS 不受影响 | 到期前可用 | 恢复后重试；不降级为无凭证 |
| 业务管理服务不可用 | 租约仍可签 | 执行套件调用失败 | 业务重试 |
| 集群 `DRAINING` | 允许 | 可用 | 只停新放置 |
| 集群 `DEGRADED` | 允许 | 可用 | 只停新放置 |
| 集群 `OFFLINE` | 拒绝 | 到期前可用 | 检查 agent/网络 |
| 集群 `DISABLED` | 拒绝 | 到期前可用 | 清理/删除 |
| 集群凭证吊销 | 拒绝 | 到期前可用；introspect 可即时拒 | 重新注册 |
| JWKS 拉取失败 | 不影响签发 | 有缓存可用；无缓存 fail-closed | 检查网络 |
| 时钟偏移 >60s | 拒绝 | 可能被拒 | NTP |

#### 3.2.6 数据模型、保留与接口

`credential_lease` 是签发账本，不是会话表：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `lease_id` | uuid | 主键 |
| `jti` | varchar(64) | 唯一；JWT ID |
| `cluster_id` | uuid | 来源/目标集群 |
| `subject` | varchar(255) | `cluster:<id>:module:<m>` 或 `module:<m>` |
| `audience` | varchar(64) | `business-management` / `execution-suite` |
| `scope` | text[] | 签发的 scope |
| `issued_at` / `expires_at` | timestamptz | 10 分钟 |
| `revoked_at` / `revoke_reason` | timestamptz / varchar(256) | 应急撤销 |
| `request_id` | varchar(64) | 关联审计链路 |
| `issuer_key_id` | varchar(64) | 签名密钥 `kid` |

- 保留 180 天；每天 03:00 清理 `issued_at < now()-180d` 的行；按月分区，保留最近 6 个分区，过期分区直接 drop。
- 索引：`jti` 唯一、`(cluster_id, issued_at)`、`expires_at`、`revoked_at`。
- 不存 token 明文、不存 SA token、不存用户身份。

接口：

| 方法 | 路径 | 调用方 | 说明 |
| --- | --- | --- | --- |
| `POST` | `/oms/v1/leases` | agent（mTLS）/ BMS（SA token） | 申请租约 |
| `POST` | `/oms-agent/v1/leases` | 执行套件 Pod（SA token） | 本地换取租约 |
| `POST` | `/oms/v1/leases/{jti}/revoke` | 管理员/安全 | 撤销 |
| `POST` | `/oms/v1/leases/introspect` | 接收方（高风险） | 即时校验 |
| `GET` | `/.well-known/jwks.json` | 接收方 | 公钥 |
| `GET` | `/oms/v1/leases` | 管理员 | 审计查询；按集群/主体/时间过滤 |

#### 3.2.7 边界与非目标

- 不签用户令牌；用户面仍是管理面登录 + 数据面业务认证。
- 不签数据面令牌；推理请求不经过 OMS。
- 不做资源级授权；`scope` 只到“模块能做什么”，资源实例权限在业务模块。
- 不做 refresh token / 会话；到期重新申请。
- 不跨集群复用：`cluster_id` 绑定目标/来源；执行套件只接受本集群的 token。
- OMS 不判断“目标集群里模块是否真的部署了”：它只校验模块在 OMS 已注册且启用；实际部署由业务管理服务与执行套件负责，调用失败按业务错误处理。
- 租约不是准入：签发不检查放置、配额、绑定；这些在 3.3.5。
- 与 HLD-001 3.4 的边界：管理面/内部服务证书仍按 3.4；agent 的 mTLS 身份是 3.1.2 的单开例外；JWT 租约不在 3.4 的证书体系内。

### 3.3 集群与资源组：放置模型

#### 3.3.1 问题与三种关系

前提是固定的：**一个资源属于一个资源组，落在一个集群**。在这个前提下，集群与资源组只有三种关系，差别只在“放置单位”是资源组还是资源：

- **N:1（一个资源组含多个集群，一个集群只服务一个资源组）**：直接否决。单集群场景已经有多资源组，一个集群不可能只属于一个资源组。
- **1:N（一个集群含多个资源组，一个资源组的允许集合只有一个集群）**：放置单位是资源组；它是 M:N 的退化特例。
- **M:N（一个资源组可对接一个或多个集群，不同资源可以落在不同集群；一个集群也可服务多个资源组）**：放置单位是资源；资源仍只属于一个资源组、只落在一个集群。

#### 3.3.2 1:N 与 M:N 的详细对比

3.3.1 列出的是候选关系。1:N 和 M:N 的差别不在集群数量，而在**放置单位**：1:N 把资源组当放置单位，M:N 把资源当放置单位。放置单位一变，授权、配额、故障边界和界面都跟着变。

| 维度 | 1:N：资源组只绑一个集群 | M:N：资源组绑一个或多个集群 |
| --- | --- | --- |
| 放置单位 | 资源组 | 资源 |
| 一个资源组跨集群 | 不允许（只有一个绑定） | 允许（创建时在绑定集合内选择） |
| 落点来源 | `resource_group_cluster` 的唯一行 | `resource_group_cluster` 的绑定行 + `resource.cluster_id` |
| 授权判定 | 能力 × 资源组（集群由绑定推导） | 读：能力 × 资源组；写：再加 (资源组, 集群) 绑定存在（占 NPU 的资源还要求目标集群 READY 且单任务不超上限） |
| 配额 | 按资源组一维 | 按 (资源组, 集群) 二维，队列容量（NPU） |
| 故障影响 | 整组 | 部分资源 |
| 界面 | 无需集群选择器 | 需要集群列与选择器 |
| 实现成本 | 低 | 中 |
| 适用语义 | 资源组 = 项目 / 环境，单集群部署 | 资源组 = 项目 / 环境，可跨集群分置 |

**1:N 是什么**：资源组创建时绑一个集群，组内所有资源都在这个集群；一个集群可以服务多个资源组。它的吸引力是四个“单位”对齐：授权单位 = 配额单位 = 故障单位 = 资源组。一套账、一个边界，评审和值班都好解释——“这个组在 C1，C1 挂了这组就挂了”。

**1:N 为什么不够**：业务要求一个资源组能对接多个集群——模型在 GPU 集群、推理在边缘集群。1:N 表达不了这种分置，只有三条路：逐个资源新建 + 删除（没有整组一起搬的办法，期间业务不完整，需要停机窗口）、复制成两个资源组（权限、配额、账单都碎片化）、或把推理服务登记到**同一集群**的另一个资源组（仍然跨不了集群，只是换了组；跨组引用还要再判一次授权）。三条路都把“一个项目”拆成了多个账本。资源组还会被迫同时承担“租户”和“放置域”两个语义，部门合并、地域扩展都要动资源组结构。

**M:N 是什么**：M:N 把这个业务要求直接写进模型——资源组绑一个或多个集群，资源创建时在绑定里选一个（占 NPU 的资源还要求目标集群 READY），选完固定；一个集群仍可服务多个资源组。代价不是“多一张表”：

- 每个资源多一个 `cluster_id`，写路径多一个判定；配额从一维变二维，按 (组, 集群) 的队列容量表达；不预占，由 Volcano 排队。
- 故障影响碎片化：一个集群挂，每个资源组都挂一部分，监控和值班要按 (资源组, 集群) 聚合。
- 同一资源组的资源可能分散在多个集群，跨集群引用必须依赖制品分发（4.8）；否则看起来“在一个组里”，实际拉不到模型或数据集。
- 列表、审计、备份都要带集群维度；界面要有集群列、选择器、默认值。

这些是支持“一个资源组对接一个或多个集群”必须付的成本；v1 接受，并在 4.8 制品分发、3.9 审计聚合、3.6 队列配额里消化。

收益也明确：资源组保持纯租户语义；创建时可以按集群能力分置（训练卡型、推理边缘）；配额按 (资源组, 集群) 的队列容量，能防止一个组吃光一个集群；集群下线时按资源逐个**重建**到其他集群（新建 + 删除，ID 会变）。

**两条共同边界**不属于选型维度，单独列在这里：

- **都不提供运行期换集群**。`cluster_id` 创建后不可变；要换只能新建 + 删除，新资源是新 ID。M:N 的“多”只体现在**创建时**可以在不同集群放资源，不体现在运行期搬运。
- **换组是另一件事**：只改 `resource_group_id`，不改 `cluster_id`；目标组必须在资源所在集群有绑定，否则不允许。详细规则见 3.3.4。

选型的落点因此很清楚：业务要求资源组能跨集群，1:N 表达不了；两条共同边界在两种模型下都成立。3.3.3 据此取 M:N，并把它写成不变式。

#### 3.3.3 结论：资源组对接一个或多个集群

正式结论：资源组与集群是多对多。一个资源组可以只对接一个集群，也可以对接多个集群；两种都是正常产品形态，单集群只是绑定集合大小为 1 的特例，不是默认门禁。

**归属边界**：资源实例由上层业务模块持有，`resource_group_id` / `cluster_id` 是业务记录上的字段；OMS 只持有 `resource_group_cluster`（允许哪些组落在哪些集群、队列名、期望容量）和授权关系，不建资源表。创建资源前，业务模块调用 OMS 的放置校验（接口在 4.2 定义）；删除绑定、删除资源组时，OMS 回调模块的资源清单接口实时盘点（按 `resourceGroupId + clusterId` 过滤，契约见 HLD-001 8.6）。这样 OMS 不需要、也不应该复制一份资源清单。

- **业务行为**：创建资源组时可绑定一个或多个集群；也允许先建空组、再补绑定。绑定可后续增减；创建资源时在绑定内选一个集群，`cluster_id` 选定后不可变。只配一个绑定时就是单集群资源组，不需要额外开关。
- **数据模型**：`resource_group_cluster(resource_group_id, cluster_id, queue_name, desired_capacity)` 一行一个 (资源组, 集群) 绑定，`(resource_group_id, cluster_id)` 唯一。`queue_name` 是集群内唯一的 Volcano Queue 名，创建后不可变；`desired_capacity` 是该队列的 NPU 容量上限（ResourceList；v1 只设置集群的 NPU 资源名，CPU/内存不作为组配额）。不设 `queue_state`：绑定存在即表示队列已在加绑定时同步创建成功；集群是否健康由 agent 心跳的 `cluster_state` 回答（3.1.2）。
- **不设 `placement_policy`**：绑定集合本身就是策略；`SINGLE_CLUSTER` / `MULTI_CLUSTER` 这种二值开关会成为第二个真相源。
- **不设 `accepting_new`**：绑定行存在就表示允许；能不能真正调度由集群是否 READY、队列是否存在、以及 Volcano 的容量决定。要停止新放置，删绑定；集群级 `DRAINING` 见 3.1.2，落地后作为额外门禁。
- **约束在写入时校验**：创建资源、换组迁入时检查目标 `(组, 集群)` 绑定存在；占用 NPU 的资源再加目标集群 `cluster_state=READY`、单任务 `request ≤ desired_capacity`（按作业总 NPU 请求）。当前 `allocated + request > capacity` 不拒绝，交给 Volcano 排队。非 NPU 资源（数据集、模型、配置）不检查队列。更新或删除存量资源只要求绑定行存在；集群暂时 `DEGRADED` 不阻断更新/删除。

五条不变式：

1. **`resource.cluster_id` 创建后不可变**。任何更新都返回 `MC_CLUSTER_IMMUTABLE`；换集群只能新建 + 删除，新资源是新 ID。
2. **绑定集合可含 0..N 个集群；删绑定前必须实时盘点**。有资源的集群不能直接删绑定：OMS 调业务模块的资源清单接口，按 `(resourceGroupId, clusterId)` 查询；有资源就拒绝，查询失败 fail-closed。组可以暂时没有绑定，但没有绑定时不能创建新资源。
3. **资源创建时在所属组的绑定中选一个集群**；占用 NPU 的资源还要求目标集群 `cluster_state=READY`，非 NPU 资源只要求绑定存在。选完即固定；一个集群可同时服务多个资源组。
4. **换组只允许同集群**：资源当前 `cluster_id` 必须命中目标组的绑定；占用 NPU 的资源还要求目标集群 `cluster_state=READY`。源组绑定状态不影响迁出。否则返回 `MC_PLACEMENT_CONFLICT`（无绑定）或 `MC_CLUSTER_NOT_READY`（集群未就绪）。入边判定见 HLD-001 3.1.8（3.3.4 只写多集群增量）：source 已在目标组不阻断，其余阻断。
5. **OMS 不持有资源行**：资源实例、`resource_group_id`、`cluster_id` 由业务模块记录；业务模块写入 `cluster_id` 前必须调 OMS 放置校验，OMS 只在删绑定、删组、换组时通过资源清单接口实时核对。OMS 不做资源级常驻巡检，避免复制第二份资源表。

**绑定标记**：任何 `resource_group_cluster` 绑定创建（无论是否占 NPU）都同步调 agent 的 `POST /oms-agent/v1/binding`，把集群标记为 `business_bound=true`。非 NPU 资源（数据集、模型、配置）不建 Queue，如果只看 Queue，集群会被误判为空；该标记是绑定创建的一部分，agent 不可达时返回 `MC_AGENT_UNAVAILABLE`、不落绑定，避免“绑定已建、集群仍被当成空”的缺口。删除绑定不自动清零，只有按 3.1.2.8 释放时清零。

**队列生命周期**（agent 接口见 3.1.1；只有占用 NPU 的资源受集群就绪约束）：

- 加绑定：OMS 同步调 agent ensure `volcano.sh/v1beta1 Queue`，`spec.capability` 取 `desired_capacity`；成功后写绑定；失败不落绑定，返回错误。
- 改容量：OMS 同步调 agent patch `spec.capability`；成功后更新 `desired_capacity`；失败返回错误。只影响后续调度，不驱逐已运行任务。调低到低于当前 `allocated` 时，存量继续跑，新任务排队。
- 删绑定：先按 `(组, 集群)` 查业务模块资源；为空后同步调 agent 删 Queue；成功后才删绑定；失败保留绑定并告警。
- 集群下线：3.1.2 置 `DRAINING`，停止新放置；迁空后删绑定与 Queue。
- 漂移：agent 周期上报 observed（队列是否存在、`spec.capability`、`status.allocated`）；与 `desired_capacity` 不一致时重新同步 apply，连续失败告警；队列 observed（用量）不参与准入；集群健康由 `cluster_state` 表达，并参与准入。

演进方向因此不是“1:N 升 M:N”，而是“绑定集合的增减”：单集群 → 多集群只加绑定、不改 schema；多集群 → 单集群要先清空其他集群的资源再删绑定。不可逆的是数据收敛，不是表结构。

#### 3.3.4 资源换组：多集群增量

通用规则（入边判定、查询契约、fail-closed、409 展示）见 HLD-001 3.1.8，本节只写多集群多出来的部分。

换组的前置条件是资源所在集群在目标组的绑定内（3.3.3 不变式 4）；占用 NPU 的资源还要求目标集群 `cluster_state=READY`。无绑定返回 `MC_PLACEMENT_CONFLICT`，集群未就绪返回 `MC_CLUSTER_NOT_READY`，都不进入依赖查询。

1. **换组不改集群**：`cluster_id` 创建后不可变，所以换组不会把资源搬到另一个集群，也不会新增或消除跨集群引用；制品位置也不变。
2. **查询不按集群过滤**：source 可能在另一个集群，必须查全网；只看同集群会漏掉跨集群入边，放行后引用方失去可见性。
3. **判定按目标组**：source 已在目标组 → 允许（换组后同组）；source 不在目标组 → 阻断。跨集群但同目标组的 source 也允许，它本来就能访问该组。
4. **只有换组触发检查**：资源没有换集群操作；换集群只能新建 + 删除，不走这条路径。

换组还会改变资源应使用的队列。对不占 NPU 的资源（数据集、模型、配置），换组是元数据操作，与队列无关；对 Volcano 作业（训练、推理），队列在 PodGroup/Job 创建时固定，换组后必须用目标组的队列重新提交，不能原地改 queue。因此 v1 对运行中的计算资源不支持无感换组：业务模块必须先停作业，再调换组，换组成功后用目标队列启动；OMS 不转移队列额度，也不检查作业是否已停（它不持有资源行），这条由业务模块保证并写审计。依赖检查仍在换组前做。

`runtime` 边（PVC/Service/ConfigMap/Secret）要求两端同集群，`reference` 边跨集群要求 target 所在集群有可用制品副本（4.8）；这两条是创建/使用约束，换组不改变两端集群，不因换组重新判定。

#### 3.3.5 判定与配额

- **读**：能力 × 资源所属资源组。集群只是资源属性，读不判集群。
- **创建 / 换组（所有资源）**：能力 × 资源所属资源组 × 目标 `(资源组, 集群)` 绑定存在。
- **创建 / 换组（占用 NPU 的资源）**：再加目标集群 `cluster_state=READY`、单任务 `request ≤ desired_capacity`（按作业总 NPU 请求，不是单 Pod）。当前 `allocated + request > capacity` 不拒绝，交给 Volcano 排队。放置校验（接口在 4.2 定义）返回 `queueName`；业务模块必须把作业提交到该队列，否则作业落到 default queue，配额被绕过。
- **非 NPU 资源**（数据集、模型、配置）：只检查绑定存在，不检查队列；模块注册时用 `consumesNpu` 声明资源类型是否占 NPU（4.2）。
- **更新 / 删除存量资源**：能力 × 资源所属资源组 × 绑定行存在即可；集群暂时 `DEGRADED` 不阻断更新/删除。
- **换组**：在写判定的基础上，再加 HLD-001 3.1.8 的依赖检查、3.3.4 的多集群判定。占用 NPU 的资源，业务模块必须先停作业、再调换组，换组成功后按目标队列启动；非 NPU 资源可直接换组。OMS 不转移配额。元数据校验在同一事务内完成；队列切换本身不是事务的一部分。
- **集群生命周期**（注册、隔离、下线、轮换凭证）：`fn.cluster.manage` × `cluster_admin` 绑定，与业务读写分开。
- **不设 `user_group_cluster` 的 USE 档**。用户对集群的使用权来自“他对某个资源组有权限，且该资源组被允许落在该集群”。再挂一条用户组→集群会产生双重记账，判定要取交集，管理员要维护两处。
- **配额用量是观测值，不是准入值**：OMS 从 agent 读取 `status.allocated` 作为用量、`status.pending` 作为排队作业数；`capacity - allocated` 只用于展示，不作为拒绝依据。`capability` / `allocated` 只取集群登记的 NPU 资源键，其他资源键不参与配额计算。真正的调度由 Volcano 完成。

**准入判定的时点与输入**：准入是业务模块在创建资源、换组前同步调用 OMS 的放置校验；它读 OMS 自己的授权、绑定与集群状态，不实时读 Volcano 的 `allocated`。`cluster_state` 由 `admin_state` 与 `health` 计算；心跳 60s 未更新按 `DEGRADED`，180s 按 `OFFLINE`（3.1.2）。

| 时点 | 谁调用 | 看什么 | 不看什么 | 结果 |
| --- | --- | --- | --- | --- |
| 创建占用 NPU 的资源 | 业务模块 → OMS 放置校验 | 授权；`(组, 集群)` 绑定存在；`cluster_state=READY`；作业总 NPU request ≤ `desired_capacity` | `status.allocated`、`status.pending` | 通过则返回 `queueName`；否则 403 / 409 / 400 |
| 创建非 NPU 资源 | 同上 | 授权；绑定存在 | 队列状态、容量 | 通过；无 `queueName` |
| 换组（占用 NPU） | 同上 | 上述 + 目标组绑定 + 目标集群 READY + 3.1.8 依赖检查 | 运行态用量 | 通过；否则 409 |
| 作业提交与调度 | 业务模块 → Volcano | Volcano 自己的队列 `allocated` / `pending` | OMS 不参与 | pending / running |

准入回答的是“能不能放在这个队列”，不是“现在有没有空位”：前者是 OMS 的放置边界，后者是 Volcano 的调度。把两者混在一起，就会把动态排队变成硬拒绝。

错误语义要分开，不能都返回 403：

| 场景 | 错误码 | HTTP |
| --- | --- | --- |
| 新建资源时资源组未绑定该集群 | `MC_RG_CLUSTER_NOT_ALLOWED` | 403 |
| 换组时目标组未绑定资源所在集群 | `MC_PLACEMENT_CONFLICT` | 409 |
| 占用 NPU 的资源：目标集群未就绪（心跳超时 / DEGRADED / OFFLINE） | `MC_CLUSTER_NOT_READY` | 409 |
| 加/删绑定、改容量时 agent 不可达或 apiserver 失败 | `MC_AGENT_UNAVAILABLE` | 503 |
| 单任务 NPU 请求超过队列容量 | `MC_QUEUE_CAPACITY_EXCEEDED` | 400 |
| 试图修改 `cluster_id` | `MC_CLUSTER_IMMUTABLE` | 409 |
| 入边 source 不在目标组，换组会破依赖 | `MC_RESOURCE_DEPENDED` | 409 |
| 引用的资源对目标组成员不可见 | `MC_REFERENCE_SCOPE_DENIED` | 409 |
| target 所在集群没有可用制品副本 | `MC_REFERENCE_UNAVAILABLE` | 409 |
| 依赖查询模块不可达 | `MC_DEPENDENCY_UNAVAILABLE` | 503 |
| 用户无该资源组权限 | `AUTHZ_SCOPE_DENIED` | 403 |

集群名作为业务资源的普通属性返回；容量、凭证、节点池等敏感字段另由 `fn.cluster.view` 与集群 ADMIN 控制，不随业务资源列表下发。

#### 3.3.6 早期“第三维”方案的取舍

讨论初期曾把 `user_group_cluster` 作为独立的第三维授权边（能力 × 资源范围 × 集群范围）。它能表达“同一用户组内，一部分人只能落 C1”，但代价是双重记账与判定交集。最终收敛为“资源组的绑定集合”，原因：

- 资源组已经是授权范围，集群是该范围的放置约束，不是第二个范围。
- “部门只能用某几个集群”可以用该部门资源组的绑定集合表达，不需要再建一张用户组表。
- 集群生命周期的管理员边界仍然独立，用 `cluster_admin` 表达，不与业务读写混在一起。

代价是放弃“同一资源组内按人细分集群”的能力。这项列为非目标，v1 不做；确有需求时再引入用户组级集群约束，届时判定改为交集，不影响现有数据。

#### 3.3.7 本文范围内不做的事

- 不做跨集群迁移（任何模型都没有）：换集群只能新建 + 删除，新资源是新 ID；同集群内的资源换组对非 NPU 资源是元数据操作，对 Volcano 作业需先停再按目标队列重启（3.3.4），不走迁移。
- 不做依赖的自动级联迁移：v1 只阻断并给出依赖清单，是否批量换组由调用方显式发起。
- 不做跨集群的 runtime 依赖：PVC、Service、ConfigMap、Secret 只在同集群绑定；跨集群只允许 reference 类型，且依赖 4.8 的制品分发。
- 不做资源组的层级（region / room / 集群组）：v1 只有平铺的资源组与集群。
- 不做按资源类型的差异化放置策略：所有资源类型共用同一套资源组绑定集合；队列只对 NPU 设配额，其他资源类型不单独设组配额。

- 3.4 认证、会话与撤销（待定）
- 3.5 证书与密钥分域（待定）
- 3.6 配额与两级调度（待定）
- 3.7 配置与制品分发（待定）
- 3.8 监控与可观测（待定）
- 3.9 审计、计量与 License 聚合（待定）
- 3.10 DFX 与任务中心（待定）
- 3.11 备份与恢复（待定）

## 4. 上层业务模块适配

- 4.0 交付边界与冻结时点（待定）
- 4.1 六条适配原则（待定）
- 4.2 契约增量（待定）
- 4.3 运行态上报契约（待定）
- 4.4 模块类型矩阵（待定）
- 4.5 资源模型改造（待定）
- 4.6 生命周期与失败路径（待定）
- 4.7 数据面适配（待定）
- 4.8 制品分发（待定）
- 4.9 全局入口（待定）
- 4.10 调度与配额（待定）
- 4.11 UI 适配（待定）
- 4.12 反模式（待定）
- 4.13 验收清单（待定）
- 4.14 改造顺序（待定）

## 5. 故障域与边缘自治（草稿，待逐节讨论）

本章回答“管理面、网络、单个业务集群坏了，哪些流停、哪些不停、怎么恢复”。1.2 只画流向，本章定失败语义；RTO / RPO 与 SLO 数字归第 9 章，部署升级步骤归第 6 章。

### 5.1 分平面原则

分平面不是分进程，是按失败域切：

| 平面 | 谁在用 | 故障时 | 不能做什么 |
| --- | --- | --- | --- |
| 控制 | 用户 / 管理面 / OMS → agent | 停新变更；已发起的同步调用按超时结束 | 不阻塞数据面 |
| 状态 | agent → OMS；业务管理服务 → 执行套件 | 可见性下降，标 stale；集群心跳超时会使该集群退出新放置 | 不影响已有负载与数据面 |
| 数据 | 用户 → 业务集群数据面 | 本地降级 | 不跨集群转发、不等待管理面 |
| 运维 | 运维人员 → 管理面 / agent | 管理面 API 停；break-glass 留本地 | 不做 kubectl / exec 代理 |

五条原则：

1. 管理面故障停“新变更”，不停“已有负载”。
2. 状态面故障主要影响可见性；但集群健康心跳超时会让该集群退出新放置（60s 后 `DEGRADED`，180s 后 `OFFLINE`），队列用量与业务状态不影响准入与数据面。
3. 数据面故障不反向阻塞控制面。
4. 单个业务集群故障不影响其他集群；v1 不做跨集群故障转移。
5. 分平面不等于多套 OMS；判定源仍然只有一个（1.1）。

### 5.2 故障矩阵

下表只定义“每条流怎么表现”，不定义 RTO / RPO；RTO / RPO 与 SLO 在第 9 章，对账见 5.5。

| 故障 | 控制流 | 状态流 | 数据流 | 运维流 |
| --- | --- | --- | --- | --- |
| OMS 不可用 | 停新判定、新下发；同步调用失败 | agent 本地缓冲，恢复后补传 | 已建立连接继续；缓存命中继续 | 管理面运维 API 不可用；break-glass 走本地 |
| OMS PG 不可用 | 判定与写入失败，停新变更 | 缓冲；恢复后补传 | 不受影响 | 停新运维操作 |
| agent 不可用 | 该集群同步调用失败，返回 503 | 状态 stale；60s 后 `DEGRADED`，180s 后 `OFFLINE` | 不受影响 | 该集群运维调用失败 |
| 管理集群 ↔ 业务集群网络分区 | 同 agent 不可用 | 同 agent 不可用 | 集群内数据面继续 | 跨集群运维阻塞 |
| 业务管理服务不可用 | OMS 自身判定可用；模块 API 失败 | 业务状态 stale；集群 / 队列上报不受影响 | 缓存未命中时降级或 503 | 不受直接影响 |
| 业务集群不可用 | 该集群同步调用失败 | 该集群状态 stale | 该集群数据面不可用 | 该集群运维阻塞 |
| 业务 Redis 不可用 | 不受影响 | 不受影响 | 缓存未命中转 Terrabase；Terrabase 也不可达则降级 | 不受影响 |
| Volcano 不可用 | 队列 apply 失败，绑定操作失败 | 队列 observed stale | 已运行推理可继续；新 NPU 作业无法调度 | 可重启 Volcano |

矩阵的读法：**控制面故障停“新变更”，不等于停“已有负载”**；**队列用量与业务状态故障只影响可见性；集群健康心跳超时会让该集群退出新放置，但不停已有负载与数据面**；**数据面故障不反向阻塞控制面**。

### 5.3 管理面失联：停什么、不停什么

“管理面失联”指 OMS / OMS PG / 管理集群网络不可用；业务管理服务单独列。

**停**：

- 新 placement / scope 判定；业务模块拿不到 allow，不能新建或换组。
- 新同步下发：队列、配置、证书、模块。
- 新运维命令与管理面 API。
- 新短期 JWT / 租约签发；已有未过期 token 仍可用（1.4 / 3.2）。

**不停**：

- 已建立的数据面连接；本地缓存命中。
- 已运行负载；不因管理面失联重启或迁移。
- agent 的本地状态采集与审计缓冲（有界，细节待可靠性专题讨论）。

**同步下发语义**：

- OMS → agent 是同步调用，单次超时 10s；超时、连接失败、agent 5xx 都返回 503 `MC_AGENT_UNAVAILABLE`。
- 不做后台重试、命令表、`command_id`、`desired_version`、本地命令队列；失败由调用方重试。
- 队列 / 配置 apply 幂等；同一 `(组, 集群)` 的变更由 OMS 串行化，避免并发覆盖。
- 失败不回滚业务事务；加绑定失败不落绑定，改容量失败保留旧容量，删绑定失败保留绑定并告警。

**状态缓冲**：

- 快照 last-write-wins，可丢；审计至少一次、按 `event_id` 去重、不可静默丢。
- 审计缓冲达硬上限时，agent 拒绝新的受审计操作并告警。
- 恢复后先补审计，再发全量快照；OMS 检测缺口，不拿旧快照冒充新状态。

### 5.4 单个业务集群失联

- 该集群：同步调用失败；状态 stale；数据面不可用；运维阻塞。
- 其他集群不受影响；v1 不把流量切到其他集群。
- 恢复：agent 重连 → 补审计 / 全量快照 → OMS 对账队列 / 配置 → 漂移重下发；业务负载是否重启由业务模块决定。
- 业务 Redis 丢失：从 Terrabase 重建；Terrabase 也不可达时按 5.3 的数据面降级。
- 单集群故障不触发 OMS 选主或全局切换；OMS 仍在管理集群。

### 5.5 三真相源与对账

| 真相源 | 持有什么 | 权威范围 | 冲突时 |
| --- | --- | --- | --- |
| OMS PG | 授权、绑定、队列期望容量 / 名称 | 判定与期望状态 | 期望状态以 OMS 为准；实际状态以 agent 为准 |
| agent / Volcano | 队列 observed、集群健康 | 运行态 | 实际状态以 observed 为准；OMS 只告警，不改写 observed |
| 业务模块 | 资源是否存在、类型、`cluster_id`、组归属 | 资源事实 | 资源事实以业务模块为准；OMS 不建资源表 |

对账：

- 队列 `spec.capability` vs `desired_capacity`：漂移时重新同步 apply；连续失败告警（3.1.1）。
- 审计按 `event_id` 去重与缺口检测；缺口超阈值告警。
- 删除绑定 / 删组前按 `resourceGroupId + clusterId` 实时查业务模块资源清单（HLD-001 8.6）；查询失败 fail-closed。
- OMS 不持有资源行；`resource.cluster_id` 由业务模块记录，OMS 只在放置与盘点时引用。

### 5.6 脑裂、时钟与版本

- **OMS 单写者**：PG 主库唯一；多副本选主；不做跨集群多写。选主与 fencing 细节归 HLD-001 7.x。
- **网络分区**：管理侧可能认为集群离线；集群侧不自升为第二判定源，不启本地 OMS；数据面按 5.3 继续。
- **并发写**：同一 `(组, 集群)` 的队列变更由 OMS 串行化；同步调用天然串行，不存在旧命令覆盖新状态的问题。
- **幂等**：队列 apply 是幂等的；agent 重复 apply 不产生副作用。
- **时钟**：审计排序用 OMS 接收时间，agent 事件时间只作诊断；JWT / 租约过期按签发方时钟（3.2）；允许有限时钟偏移，超阈值告警。
- **脑裂检测**：同一集群出现两个 agent 身份或两个 OMS 写入时，以 PG 主库与集群注册状态为准；冲突告警并停止下发，人工处理。

### 5.7 自治窗口参数

| 参数 | 示例 | 语义 | 归属 |
| --- | --- | --- | --- |
| 队列 observed 周期 | 30s | agent 上报，用于展示 / 对账 | 3.1.1 |
| 集群心跳 / stale | 30s / 60s / 180s | 60s 后 `DEGRADED`，180s 后 `OFFLINE` | 3.1.2 |
| agent 调用超时 | 10s | 失败返回 503 | 3.1.1 / 5.3 |
| 审计缓冲 | 有界，阈值告警 | 满则拒绝新受审计操作 | 5.3 |
| 数据缓存未命中 | 500ms | 熔断 / 降级 | 5.3 / 5.4 |
| 业务状态查询 | 2s / 缓存 30s / 60s stale | 不阻塞业务 | 1.2.2 |
| 自治窗口 | 数据面：已建立连接与缓存命中不设上限；控制面：立即停新变更 | 恢复后对账 | 5.3 |

“自治窗口”不是“集群可以脱离 OMS 独立运行”；它只说明管理面失联时哪些已有能力继续。

### 5.8 演练清单

（待定；至少覆盖 OMS 停机、PG 主备切换、agent 停机、管理-业务网络分区、业务 Redis 丢失、Volcano 停机。）

## 6. 部署、升级与兼容

### 6.1 交付物

（待定）

### 6.2 版本矩阵

（待定）

### 6.3 升级前检查

（待定）

### 6.4 升级波次

（待定）

### 6.5 回滚

（待定）

### 6.6 单集群退化

（待定）

### 6.7 配置漂移

（待定）

### 6.8 运维通道

运维流是**人发起的一次性受控操作**，不是 OMS 持续对账的期望状态。典型动作：drain / undrain、升级、证书轮换、日志 / 指标导出、备份恢复、故障处置。

- **入口**：运维人员 → 管理面 API（OMS 管理入口），用管理面登录凭证与 `cluster_admin` 权限；集群侧运维命令由 OMS 生成、agent 执行，结果回报并写审计；管理面自身的升级走部署工具，不在本节。
- **不做通用代理**：OMS 不提供 kubectl、exec、port-forward、任意 K8s API 代理，也不提供 shell。需要这些能力的场景走集群本地运维通道，不经过 OMS。
- **break-glass 留在本地**：集群管理员可以直接用集群凭证处置故障；这条路径不经过 OMS，按集群自身审计。恢复后 OMS 通过状态对账发现漂移，再按控制流纠正；不共享长期 kubeconfig，不把 break-glass 凭证放进 OMS。
- **高风险操作要二次确认**：drain、删除队列、CA / 证书轮换这类操作要求显式确认并写审计；是否再加双人审批，归 8.x 的运维规范。
- **与控制流的区别**：控制流是“OMS 把期望状态持续变成现实”，失败会重试到收敛；运维流是“人做一次动作”，做完就结束，不进入持续对账。运维流如果要改变期望状态，必须显式写回 OMS，不能只改集群本地。
- **失败语义**：OMS 不可用时运维 API 不可用，break-glass 仍可在本地用；agent 不可用时集群级运维同步调用失败，调用方重试；OMS 不绕过 agent 直连 apiserver。
- **日志 / 指标 / 备份**：走 HLD-001 7.x 的可观测性与备份工具，不把 OMS 当通用日志或文件代理；需要跨集群汇总时由运维平台拉取，不经过业务数据面。

## 7. 迁移路径

- 7.1 阶段划分（待定）
- 7.2 存量数据补集群维度（待定）
- 7.3 并行期与开关（待定）
- 7.4 回滚（待定）
- 7.5 迁移验收（待定）

## 8. 安全增补

- 8.1 新增资产（待定）
- 8.2 新增攻击路径（待定）
- 8.3 与 HLD-001 威胁模型的差异（待定）
- 8.4 已接受风险 AR-MC（待定）
- 8.5 安全评审必须表态的事项（待定）
- 8.6 红线（草稿）：不做 kubectl / exec / port-forward 代理；break-glass 只走本地集群通道，不进 OMS（6.8）

## 9. 容量与 SLO

- 9.1 规模假设（待定）
- 9.2 延迟预算（待定）
- 9.3 带宽与存储（待定）
- 9.4 SLO（待定）
- 9.5 压测场景（待定）
- 9.6 容量公式（待定）

## 10. 分期、分工与验收

- 10.1 分期（待定）
- 10.2 责任矩阵（待定）
- 10.3 接口冻结顺序（待定）
- 10.4 里程碑（待定）

## 11. 未决项、风险与回写

### 11.1 未决项 MC-O

| 编号 | 事项 | 阻塞什么 | 责任方 | 状态 |
| --- | --- | --- | --- | --- |
| MC-O-01 | Volcano Queue 的 `capability` 与 `deserved` 如何配置：v1 只用 `capability` 硬上限，是否还需要 `deserved` 保底/借还 | 3.3.3 队列容量语义、3.3.5 判定 | 旧底座团队 | 待确认；不阻塞 v1，先按 `capability` 硬上限 |
| MC-O-02 | 业务模块提交 Volcano 作业时是否必须写入 placement check 返回的 `queueName`；OMS 不持有作业 spec，无法强制 | 配额被绕过（作业落到 default queue） | 旧底座团队 / OMS | 待确认；v1 靠模块适配 + 审计抽检，不做 K8s 准入 |
| MC-O-03 | 换组时如何确认占用 NPU 的作业已停；OMS 不持有运行态，v1 由业务模块保证 | 换组后旧队列仍在消耗，归属与配额不一致 | 旧底座团队 | 待确认；可加资源状态查询，或由模块在换组前自检 |

- 11.2 已接受风险（待定）
- 11.3 对 HLD-001 与附录册的回写（待定）
- 11.4 文档状态（待定）

## 附录 A 新增清单

- A.1 新增表（待定）
- A.2 新增接口（待定）
- A.3 新增权限点（待定）
- A.4 新增错误码（待定）
- A.5 新增枚举（待定）
- A.6 新增 ADR（待定）

## 附录 B 术语（待定）

## 附录 C 参考（待定）

---

## 变更记录

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| V0.1 | 2026-11-17 | 建立大纲；1.1 落盘（单 OMS 判定源，与多套 OMS 对比） |
| V0.2 | 2026-11-18 | 3.3 落盘（集群与资源组：1:N 与 M:N 对比；数据模型 M:N、业务约束默认 1:N） |
| V0.3 | 2026-11-19 | 3.3 重写：落点不可变（不提供跨集群迁移）；补资源依赖检查、换组规则与 7 个错误码 |
| V0.4 | 2026-11-19 | 3.3.4 改为多集群增量（换组不改集群、查询不按集群过滤、判定按目标组），通用规则指向 HLD 3.1.8；明确没有整组迁移；3.3.5 增 503 |
| V0.5 | 2026-11-24 | 3.3 改为资源组正式对接一个或多个集群：删除 `placement_policy` 单集群默认门禁，重写结论与五条不变式，补换组前置条件与绑定增减规则 |
| V0.6 | 2026-11-24 | 3.3.2 重写：按“放置单位 → 1:N 是什么/为什么不够 → M:N 是什么/代价与收益 → 两条共同边界 → 选型落点”的顺序展开，不再以“迁移”开篇 |
| V0.7 | 2026-11-24 | 绑定字段 `enabled` 改名 `accepting_new` 并收窄语义：只控制新放置；修正“冻结后存量资源被判漂移”“冻结后无法迁出”两处矛盾 |
| V0.8 | 2026-11-24 | 3.3 改为 Volcano Queue 动态配额：每 (组,集群) 一个队列，`desired_capacity`/`queue_state` 替代 `quota`/`accepting_new`；OMS 不建资源表，删绑定/删组实时查模块；删 `MC_QUOTA_EXCEEDED`，换组补队列切换；新增 3.1.1 队列 agent 接口与 11.1 MC-O-01 |
| V0.9 | 2026-12-01 | 1.2 逻辑架构落盘：部署视图（管理集群 / 业务集群 ×N / 数据面入口）、请求路径（控制 / 状态 / 业务状态 / 数据）、与 1.3–3.3 的边界、单集群退化；补“业务管理服务→执行套件”的业务状态通道，明确 OMS 不存业务状态；1.1 把“租约或指令”改为“控制面指令”，明确租约不属于数据面 |
| V0.10 | 2026-12-01 | 明确业务管理服务访问执行套件的凭证由 OMS 托管签发短期租约（1.2、3.2）；租约仅用于控制面集群访问，不用于数据面 |
| V0.11 | 2026-12-01 | 1.3 组件归属落盘：中心/集群部署单元、权威状态、三条归属原则、非组件清单、角色合并与退化；1.2 修正 Envoy 归属（数据面入口独占，执行套件不含 Envoy） |
| V0.12 | 2026-12-01 | 澄清 1.3 的 PostgreSQL 仅指 OMS 权威库；业务模块（Terrabase / ModelLite）自带的 PG 属模块依赖，随业务管理服务在管理集群，不按业务集群复制 |
| V0.13 | 2026-12-01 | 补执行套件 → 业务管理服务的控制面路径（业务管理 API）；把“agent 是唯一跨集群通道”修正为“agent 是 OMS 的唯一跨集群通道”，执行套件跨集群列改为“是（→业务管理服务）” |
| V0.14 | 2026-12-01 | 明确 me-filter 低频访问 Terrabase：本地业务 Redis 缓存可重建数据，未命中/启动才到管理集群 Terrabase；补数据面缓存路径、业务 Redis 归属、Terrabase 中心侧位置与“中心/外部托管”口径 |
| V0.15 | 2026-12-01 | 重写 1.3：按“管理集群组件 / 业务集群组件”部署位置分表，先定“中心是逻辑、集群是部署位置”的口径；Terrabase 并入业务管理服务，不再单列；业务集群组件表补业务 Redis |
| V0.16 | 2026-12-02 | 写 1.4 信任边界：管理集群 / 每个业务集群 / 外部依赖三类边界，三条跨域认证通道，凭证矩阵与信任假设；明确执行套件→业务管理服务用 OMS 短期 JWT，controller-manager 与 me-filter 同一路径，集群身份只放 agent |
| V0.17 | 2026-12-02 | 按反馈去掉外部 IdP / 制品仓库的显式建模：1.4 只保留管理集群与业务集群两类信任域，1.2.1 不再画外部系统节点，1.3.4 只保留 SMTP/SNMP 等外部依赖；用户登录统一写管理面 |
| V0.18 | 2026-12-02 | 写 1.5 四条数据流：控制（同步判定 / 异步命令、at-least-once + 幂等、失败不回滚业务事务）、状态（快照可丢 / 审计不可丢 / 业务状态为子路径）、数据（本地缓存与降级）、运维（受审计 API、不做 kubectl / exec 代理、break-glass 留本地），并补故障矩阵；1.2.2 路径表按四条流重标 |
| V0.19 | 2026-12-02 | 按“1.5 冗余”反馈重构：1.2.2 补控制流 / 数据流两张时序图与四流对应表；删除原 1.5，1.6 顺延为 1.5；可靠性内容移入第 5 章（5.1–5.7），运维通道移入 6.8，代理禁令写入 8.6；相关“见 1.5”引用改为“第 5 章” |
| V0.20 | 2026-12-02 | 多集群控制改同步：删除 `queue_state` 与命令队列 / 状态机，1.2.2 重画资源创建与队列下发两张同步时序图；3.1.1 队列改为同步 ensure/update/delete；3.3.3/3.3.5 改用 `cluster_state=READY` 与单作业容量做准入；第 5 章按同步失败语义简化；错误码 `MC_QUEUE_NOT_READY` → `MC_CLUSTER_NOT_READY`，新增 `MC_AGENT_UNAVAILABLE`；HLD V1.32 同步 |
| V0.22 | 2026-12-02 | 写 3.1.2 集群注册、隔离与下线（join token + CSR、50 年 agent 证书、`oms-cluster-ca`、心跳 30/60/180s、`admin_state` + `health` 两字段）与 3.2 短期租约（JWT claims、两条签发路径、`credential_lease` 保留 180 天、撤销与失败语义）；明确 agent mTLS 身份例外，其余内部服务仍按 HLD-001 3.4 |
| V0.21 | 2026-12-02 | 修正“状态上报不参与准入”的歧义：明确队列用量 observed 不参与准入，但集群健康 `cluster_state` 参与准入；集群心跳超时会使该集群退出新放置；第 5 章状态面原则同步修正 |
| V0.23 | 2026-12-02 | 3.1.2 注册与安装解耦：agent / 执行套件可独立安装，join token 与安装顺序可互换，OMS 不代装；新增 3.1.2.8 单管理集群绑定与“空 agent”约束（`oms-management-binding`、`business_bound`、`POST /oms-agent/v1/retire`、`MC_AGENT_NOT_EMPTY`）；1.3.3 明确执行套件由管理员安装 |
| V0.24 | 2026-12-02 | 按“业务集群自己判断是否旧集群”收紧：3.1.2.8 改为一次接入、终身绑定，`bound_at` 非空即拒绝其他 OMS（`MC_AGENT_ALREADY_BOUND`）；`retire` 只置 `RETIRED`，不解除限制；删除“释放后可接新 OMS”的路径，换 OMS 只能重建集群 |
