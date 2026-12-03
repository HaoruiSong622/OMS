# OMS 总体设计附录册

| 项目 | 内容 |
| --- | --- |
| 文档编号 | OMS-HLD-001A |
| 版本 | V1.16（3.5 加解密重写同步） |
| 编写日期 | 2026-10-27（V1.16：2026-11-12） |
| 配套文档 | `OMS-总体设计-精炼版.md`（OMS-HLD-001，V1.27） |
| 读者 | 评审人、架构师、各 DD 编写者 |
| 上游依据 | `docs/requirements/OMS-需求规格说明书.md` 及 18 个模块分册（79 条 FR） |
| 清单来源 | 旧稿 V0.45（已删除，tag `hld-old-freeze` 可查），按主文档 V1.12 对账后搬运 |

> 本册是**登记册**，不是设计。规则写在主文档，取值与清单写在这里。
> 两者冲突时，**以主文档的规则为准**；本册只负责「有哪些、归谁、叫什么」。
> 共 12 节：需求追踪矩阵、接口、表、错误码、枚举、权限点、ADR、遗留台账（含旧稿 ODI 处置）、关键配置项、DD 骨架、图清单、PG 能力登记。

---

## 1. 需求追踪矩阵

主追溯链：需求分册 → 主文档章节 → DD → DD 内的接口与表。**79 条全覆盖，无孤儿需求**——差异只体现在「由谁承接」。

### 1.1 结论口径

| 结论 | 含义 | 处理方式 |
| --- | --- | --- |
| **覆盖** | 主文档有明确机制或章节承载，评审可直接定位 | 无 |
| **DD 承接** | 主文档只在架构层给方向（或有意不写细），细节由 DD 落地 | 不算缺口；DD 编写时按此列取材 |
| **冲突** | 主文档的结论与需求**相反**，不是漏写 | 按 1.3 裁决：改设计、改需求，或两者都改 |
| **缺失** | 主文档没有任何承载机制 | 按 1.4 补入主文档或登记为偏差 |

后两类合计 **22 条**（冲突 15 行 / 缺失 7 行），其余 57 条不需要动主文档（覆盖 42 + DD 承接 15）。

### 1.2 主表

| FR | 名称 | 模块 | DD | 主文档章节 | 结论 |
| --- | --- | --- | --- | --- | --- |
| FR-ACC-001 | 三权分立角色建模 | M01 | DD-01/DD-04 | 3.1.4、R-03 | 覆盖 |
| FR-ACC-002 | 创建账户 | M01 | DD-01 | 3.1.1、3.9.1 | 待激活及登录限制已确认，接口细节由 DD-01 承接 |
| FR-ACC-003 | 查看账户 | M01 | DD-01 | 2.5、需求规格 §5、M01 §3.3 | 已确认查询范围、详情及字段 |
| FR-ACC-004 | 锁定账户 | M01 | DD-01 / DD-02 | 3.2.3、3.9.1 | 已明确手动与自动锁定边界，DD 补充实现细节 |
| FR-ACC-005 | 激活账户 | M01 | DD-01 | 3.9.1、M01 §3.5 | 外部账号暂按审核激活，开发时待确认（G-04） |
| FR-ACC-006 | 重置密码 | M01 | DD-01 / DD-02 | 3.2.2、3.9.1、M01 §3.6 | 已确认管理员手动填写，重置后会话立即失效且下次登录强制改密（O-14） |
| FR-ACC-007 | 删除账户 | M01 | DD-01 | 3.9.1、8.4、M01 §3.7 | 已确认外部账号可在 OMS 删除。批量失败整批拒绝并保留勾选 |
| FR-ACC-008 | 修改账户 | M01 | DD-01 / DD-02 | 3.1.4、3.1.7、3.2.6、M01 §3.8 | 已确认账户名只读，换组后旧会话失效，非默认成员可迁入或迁出内置组 |
| FR-AUTH-001 | 账号登录/密码认证 | M02 | DD-02 | 3.2.1、3.2.3 | 覆盖 |
| FR-AUTH-002 | JWT 生成与解析 | M02 | DD-02 | 3.2.2 | 覆盖 |
| FR-AUTH-003 | 会话过期与续期 | M02 | DD-02 | 3.2.2、3.1.7 | 覆盖 |
| FR-AUTH-004 | 在线用户查询与剔除 | M02 | DD-02 | 3.2.2、3.2.3 | DD 承接 |
| FR-AUTH-005 | 验证码生成与校验 | M02 | DD-02 | 3.2.1、3.2.3 | DD 承接 |
| FR-AUTH-006 | 首次登录强制修改密码 | M02 | DD-02 | 2.5（第 3 关）、3.2.3 | 覆盖 |
| FR-AUTH-007 | 会话登出 | M02 | DD-02 | 3.2.2 | 覆盖 |
| FR-AUTH-008 | 首次登录用户协议确认 | M02 | DD-02 | 2.5（第 4 关）、3.2.3 | 覆盖 |
| FR-ROLE-001 | 内置角色注册 | M03 | DD-04 | R-06、3.8.3、7.3 | 覆盖 |
| FR-ROLE-002 | 角色与用户组绑定 | M03 | DD-04 | 3.1.4、3.1.7 | 覆盖 |
| FR-ROLE-003 | 角色权限范围查看 | M03 | DD-04 | 3.8.3 | DD 承接 |
| FR-RG-001 | 资源组创建、查询、删除 | M04 | DD-04 | 3.1.1、8.6 | DD 承接 |
| FR-RG-002 | 用户组创建、查询、删除 | M04 | DD-04 | 3.1.4、3.1.5 | DD 承接 |
| FR-RG-003 | 用户组成员管理 | M04 | DD-04 | 3.1.7、R-02 | 覆盖 |
| FR-RG-004 | 用户组与资源组权限建模 | M04 | DD-04 | 3.1.1、3.1.2、3.1.3 | 覆盖 |
| FR-SSOS-001 | 客户端单点登录 | M05 | DD-03 | 3.2.4、3.2.7 | 覆盖 |
| FR-SSOS-002 | 客户端单点登出 | M05 | DD-03 | 3.2.4、3.2.7 | 覆盖 |
| FR-SSOS-003 | 登录成功重定向 | M05 | DD-03 | 3.2.4、3.2.7 | 覆盖 |
| FR-SSOC-001 | 对接第三方认证系统 | M06 | DD-03 | 3.2.4 | 覆盖 |
| FR-SSOC-002 | 级联登录与级联登出 | M06 | DD-03 | 3.2.4 | 覆盖 |
| FR-SSOC-003 | 外部账号导入 | M06 | DD-03 | 3.1.4、3.2.4、3.9.1 | 外部账号导入后的审核激活暂定，开发时待确认（G-04） |
| FR-LIC-001 | 生成 ESN、查询 ESN | M07 | DD-08 | 3.8.1 | 覆盖 |
| FR-LIC-002 | 上传 License 文件 | M07 | DD-08 | 3.8.1、3.8.5 | 冲突 C-07 |
| FR-LIC-003 | 激活 License | M07 | DD-08 | 3.8.1 | 覆盖 |
| FR-LIC-004 | 查询 License 信息 | M07 | DD-08 | 3.8.1 | DD 承接 |
| FR-LIC-005 | 吊销 License | M07 | DD-08 | 3.8.1 | 冲突 C-08 |
| FR-LIC-006 | 查询失效信息 | M07 | DD-08 | 3.8.1 | 缺失 G-02 |
| FR-LIC-007 | 计算 License 消耗 | M07 | DD-08 | 3.8.1 | 覆盖 |
| FR-LIC-008 | 定时 License 告警检查 | M07 | DD-08 | 3.8.1、3.8.4 | 冲突 C-09 |
| FR-OPLOG-001 | 操作日志接收 | M08 | DD-05 | 3.3.1、3.3.2 | 覆盖 |
| FR-OPLOG-002 | 操作日志查询 | M08 | DD-05 | 3.3.3、8.2 | DD 承接 |
| FR-OPLOG-003 | 操作日志导出 CSV | M08 | DD-05 | 3.3.3、3.6.1 | 覆盖 |
| FR-OPLOG-004 | 操作日志国际化 | M08 | DD-05/DD-11 | 3.3.1、3.8.2 | 覆盖 |
| FR-RTLOG-001 | 一键日志收集 | M09 | DD-05 | 3.3.5 | DD 承接 |
| FR-RTLOG-002 | 发起日志收集 | M09 | DD-05 | 3.3.5、3.6.1 | DD 承接 |
| FR-RTLOG-003 | 收集进度查询 | M09 | DD-05 | 3.6.1 | 覆盖 |
| FR-RTLOG-004 | 下载日志包 | M09 | DD-05 | 3.3.5、3.8.5 | DD 承接 |
| FR-BAK-001 | 立即备份 | M10 | DD-06 | 3.6.3 | 冲突 C-10 |
| FR-BAK-002 | 周期性备份 | M10 | DD-06 | 3.6.2、3.6.3 | 覆盖 |
| FR-BAK-003 | 备份进度查询 | M10 | DD-06 | 3.6.1、3.6.3 | 覆盖 |
| FR-BAK-004 | 数据恢复 | M10 | DD-06 | 3.5.5、3.6.3 | DD 承接 |
| FR-COM-001 | 国际化 | M11 | DD-11 | 3.8.2 | 覆盖 |
| FR-COM-002 | 任务中心 | M11 | DD-06 | 3.6.1 | 覆盖 |
| FR-COM-003 | 子模块操作日志上报 | M11 | DD-05 | 3.3.2、8.6 | 覆盖 |
| FR-COM-004 | Logo 修改 | M11 | DD-11 | 3.8.4、3.8.5 | 覆盖 |
| FR-INSP-001 | 证书巡检 | M12 | DD-07 | 3.4.4、3.6.2 | DD 承接 |
| FR-CERT-001 | 查看 Nginx 证书 | M13 | DD-07 | 3.4.4 | 覆盖（W-02） |
| FR-CERT-002 | 更新/导入 Nginx 证书 | M13 | DD-07 | 3.4.2、3.4.3 | 覆盖 |
| FR-CERT-003 | 服务间通信证书生成 | M13 | DD-07 | 3.4.1、4.7、AR-10 | 冲突 C-03 |
| FR-CERT-004 | 生成 CSR 文件 | M13 | DD-07 | 3.4.2、3.5.4 | 覆盖 |
| FR-CERT-005 | 配置证书过期预警 | M13 | DD-07 | 3.4.4 | 覆盖 |
| FR-3RD-001 | SNMP 告警上报接入 | M14 | DD-09 | 3.7.4、2.6 | 冲突 C-04 |
| FR-3RD-002 | SFTP 文件服务器接入 | M14 | DD-09 | 2.6、3.6.3、4.6 | 覆盖 |
| FR-3RD-003 | CA 服务器接入 | M14 | DD-09 | 3.4.2 | 冲突 C-11 |
| FR-3RD-004 | SMTP 邮件服务器接入 | M14 | DD-09 | 3.7.5、2.6 | 覆盖 |
| FR-SEC-001 | 配置账户策略 | M15 | DD-02 | 3.2.3 | 缺失 G-03 |
| FR-SEC-002 | 配置密码策略 | M15 | DD-02 | 4.11、3.2.5 | DD 承接 |
| FR-SEC-003 | 配置会话策略 | M15 | DD-02 | 3.2.2、3.8.4 | 覆盖 |
| FR-PERM-001 | 接口权限控制 | M16 | DD-04 | 3.1.2、3.1.3、3.8.3 | 覆盖 |
| FR-PERM-002 | 菜单可见性控制 | M16 | DD-04/DD-11 | 2.5、3.8.3 | 冲突 C-02 |
| FR-PERM-003 | 按钮可见性控制 | M16 | DD-04/DD-11 | 3.1.3、3.8.3 | 冲突 C-01 |
| FR-PERM-004 | 角色配置同步 | M16 | DD-04 | 3.1.7、8.6 | 覆盖（W-10） |
| FR-ALM-001 | 接收告警 | M17 | DD-09 | 3.7.1 | 冲突 C-04 |
| FR-ALM-002 | 告警展示 | M17 | DD-09 | 3.7.3、8.2 | DD 承接 |
| FR-ALM-003 | 告警屏蔽 | M17 | DD-09 | 3.7.2 | 覆盖 |
| FR-ALM-004 | 告警 SNMP 上报 | M17 | DD-09 | 3.7.4 | 冲突 C-04 |
| FR-ALM-005 | 告警清除 | M17 | DD-09 | 3.7.3、3.3.1 | 覆盖 |
| FR-ALM-006 | 告警统计 | M17 | DD-09 | 3.7.2、8.2 | DD 承接 |
| FR-ALM-007 | 告警邮件通知 | M17 | DD-09 | 3.7.5 | 覆盖 |
| FR-CRYP-001 | KMC 加解密 | M18 | DD-10 | 3.5.1–3.5.8 | 覆盖（ADR-024） |
| FR-CRYP-002 | 上层业务加解密 SDK | M18 | DD-10 | 3.4.3、3.5.3–3.5.5 | 覆盖（ADR-024） |

### 1.3 冲突清单

主文档的结论与需求**相反**。每条只能三选一：改设计、改需求（登回写单）、两者都改。

> **进度**：C-06 / C-07 / C-09 / C-10 已在主文档 V0.93 改设计闭环；C-12 已在主文档 V1.26 裁决闭环。C-05 的资源组范围问题已回写需求规格 §5。C-01 / C-02 / C-03 / C-04 / C-08 / C-11 待裁决。

| 编号 | FR | 需求要求 | 主文档现状 | 处置建议 |
| --- | --- | --- | --- | --- |
| C-01 | FR-PERM-003、FR-ACC-007 | 批量中部分数据无权限时，原规则为仅处理有权限的数据 | 3.1.3：批量含部分越权整体拒绝 | 账户批量删除已确认整批拒绝并保留勾选。其他批量操作待裁决 |
| C-02 | FR-PERM-002 | 前置条件含「**菜单已归属到相应资源组**」，按范围过滤菜单 | 2.5：`fn.*` 只有能力维度，**没有资源组可判**；3.8.3 的 menu 只绑权限点 | **改需求**。菜单挂资源组会让所有 OMS 页面都必须先关联资源组，逻辑上不成立 |
| C-03 | FR-CERT-003 | 服务间证书**颁发给各微服务**，未被冒名接入 | 3.4.1：全命名空间**共享一张证书**，只做准入不做身份（AR-04 / AR-10） | **改需求**。已登记为接受风险；若坚持每服务一证，需改 3.4 与 7.2 的证书模型 |
| C-04 | FR-ALM-001 / 004 / 3RD-001 | 上报**开关 + 按级别/来源配置范围 + 可查上报结果**；告警风暴按来源**限流与合并**，关键级别不得丢弃 | 3.7.4：**全部级别都上报**，不做合并、不做速率抑制，无总开关，无上报结果查询 | **需裁决**。保真与抑噪不可兼得；建议保留保真为默认，但补「上报范围配置」与「开关」，把合并做成可选 |
| C-05 | FR-ACC-003 | 原需求按未定义的账户数据范围收敛 | 账户管理按系统角色和操作目的授权。系统管理员可查所有未删除账户，系统安全管理员办理激活、锁定时仅查四项字段 | 已确认，见需求规格 §5 和 M01 §3.3 |
| C-06 | FR-ACC-007 | 删除账户时**解除其用户组归属** | 8.4：逻辑删除不级联 | **已闭环（主文档 V0.93）**：8.4 增「账户是唯一例外」 |
| C-07 | FR-LIC-002 | 上传后**保存该文件并置为待激活**，可追溯导入失败 | 3.8.5：证书、许可这类小文件用完即弃、不落盘 | **已闭环（主文档 V0.93）**：3.8.5 增「许可文件是例外，必须落盘」 |
| C-08 | FR-LIC-005 | 管理员填原因、二次确认，**本地作废当前授权** | 3.8.1：状态只能由文件驱动，**不提供本地改状态的接口** | **需裁决**。本地吊销是可运营性需求，与「状态不可本地篡改」冲突；建议允许「本地标记吊销但不可回退」 |
| C-09 | FR-LIC-008 | 阈值走**后台配置（ConfigMap）**，不开放界面修改（OI-M07-004） | 3.8.4：把「预警天数」列入界面可改 | **已闭环（主文档 V0.93）**：3.8.4 的预警天数限定为证书预警；License 阈值改为后台配置（3.8.1） |
| C-10 | FR-BAK-001 | 备份文件**必须加密** | 6 章写「可加密」；3.6.3 流程无加密步骤 | **已闭环（主文档 V0.93）**：3.6.3 增加密步骤（主密钥派生密钥流式加密、密钥不进包），第 6 章改为「产物加密」 |
| C-11 | FR-3RD-003 | 定时**自动续期**，提前天数 7–180 可配（M14） | 3.4：**没有自动续签**；W-08 记的理由是「需求未规定」 | **需裁决 + 修正 W-08**。需求确实规定了自动续期，W-08 的理由是错的 |
| C-12 | FR-CRYP-001 / 002 | 需求原文要 OMS **提供加解密接口**并约束调用方权限；本轮裁决改为上层业务集成 `oms-crypto-client` 薄 SDK | 3.4.3 / 3.5.4–3.5.7：SDK 进程内调 KMC；`kid` 挂载即授权边界；信封 v1 带 `alg` / `kid`；轮换与国密新增 kid 双挂载，不再停机覆盖旧钥 | **已裁决（V1.26 / ADR-024）**：需求回写 M18 V0.4；残余授权边界见 AR-15 |

### 1.4 缺口清单

主文档没有任何承载机制，属于「该写没写」。

| 编号 | FR | 缺什么 | 影响 | 建议 |
| --- | --- | --- | --- | --- |
| G-01 | FR-ACC-002 / 004 / 005 / 006 | **账户状态机**：待激活 → 激活 → 锁定 → 重置凭据，整条链不存在 | 3.1.1 的归属链从「账户」直接开始，DD-01 会自己发明一套状态 | 在 3.1 补一个账户状态小节（状态、迁移、谁能迁），04/05/06 三条 FR 全部依赖它 |
| G-02 | FR-LIC-006 | **失效信息台账**：导入失败、失效原因、历史授权 | 只能看到当前四态，无法追溯「为什么失效」 | 在 3.8.1 补一张失效记录表与查询口径 |
| G-03 | FR-SEC-001 | **账户策略三项**：用户名规则、账户有效期、长期未登录处理 | 四项策略只有失败锁定有落点；3.8.4 的「界面可改」清单也只列了会话策略 | 在 3.2 或 4.11 补「账户策略」一节，与密码/会话策略并列 |
| G-04 | FR-ACC-005、FR-ACC-007、FR-SSOC-003 | **外部账号的生命周期边界**。导入后暂定由系统安全管理员在 OMS 审核并激活 | 影响 DD-01 的激活流程与 DD-03 的 SSO 登录准入 | 外部账号可按 FR-ACC-007 在 OMS 删除。开发时与用户再次确认是否保留导入后的审核步骤 |

### 1.5 需求回写单

需要改需求的条目已在主文档 **9.3**（W-01…W-12）登记。本矩阵新增的待回写项，评审确认后追加 W 编号：

| 待编号 | 关联 | 回写内容 |
| --- | --- | --- |
| 待定 | C-02 | 菜单不挂资源组，只绑权限点 |
| 待定 | C-03 | 服务间证书为共享证书，不区分服务身份 |
| 待定 | C-04 | 上报范围与开关的取舍结论 |
| 已回写 | C-05 | 账户查询按系统角色和操作目的授权，详见需求规格 §5 |
| 待定 | C-08 | 本地吊销是否存在 |
| 待定 | C-10 | 备份加密是强制还是可选 |
| 待定 | C-11 | 证书是否自动续期（并修正 W-08 的理由） |
| W-11 | 外部应用内嵌 | 补「客户自有应用跨源内嵌 + 免密进入」的呈现变体与验收口径（`postMessage` 广播 `X-Auth-Token` + 一次性 token）；明确不共享 OMS 会话 |
| W-12 | C-12 | **已回写（M18 V0.4 / SRS V0.5）**：上层业务集成 `oms-crypto-client` 薄 SDK，不提供 OMS 集中 HTTP 接口；`kid` 挂载即授权边界 |

---

## 2. 接口登记

> 只登记「有哪些、归谁、叫什么」；**路径、方法、报文、权限点**由各 DD 在接口设计章节回填。暴露面按主文档 8.1 的路径前缀划分：UI / 机机 / 子请求 / 回调。

**对账口径**：旧稿 74 条；`IF-AUTHZ-SYNC`（角色配置推送）被 V0.91 的拉取式快照取代，新增 `IF-AUTHZ-SNAPSHOT`、`IF-AUTHZ-SCOPE`、`IF-METERING-REPORT` 三条 → 76 条；再增 `IF-INT-SMTP` → 77 条；再增 `IF-BACKUP-EXEC` → 78 条；再增 `IF-EXTAPP-CRUD` / `IF-EXTAPP-LEGACY` → 80 条；再增 `IF-RES-DEPENDENCIES` → **81 条**。

| 接口标识 | 域 | 所属 DD | 提供方 | 消费方 | 说明 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| `IF-AUTH-LOGIN` | auth | DD-02 | oms-authn | Web | 本地登录（含验证码判定） | 待实现 |
| `IF-AUTH-CAPTCHA` | auth | DD-02 | oms-authn | Web | 验证码生成 | 待实现 |
| `IF-AUTH-LOGOUT` | auth | DD-02 | oms-authn | Web | 本地登出 | 待实现 |
| `IF-AUTH-RENEW` | auth | DD-02 | oms-authn | Web | 会话续期 | 待实现 |
| `IF-AUTH-CHPWD` | auth | DD-02 | oms-authn | Web | 首登/自助改密 | 待实现 |
| `IF-AUTH-AGREEMENT` | auth | DD-02 | oms-authn | Web | 协议查询与确认 | 待实现 |
| `IF-SESSION-LIST` | auth | DD-02 | oms-authn | Web | 在线会话列表 | 待实现 |
| `IF-SESSION-KICK` | auth | DD-02 | oms-authn | Web | 剔除会话（批量） | 待实现 |
| `IF-POLICY-READ` | auth | DD-02 | oms-authn | Web | 三类策略读取 | 待实现 |
| `IF-POLICY-WRITE` | auth | DD-02 | oms-authn | Web | 三类策略保存 | 待实现 |
| `IF-ACC-LIST` | account | DD-01 | oms-identity | Web | 账户列表（筛选、分页和按系统角色及操作目的限制响应字段，见 M01 §3.3） | 待实现 |
| `IF-ACC-CREATE` | account | DD-01 | oms-identity | Web | 创建本地账户 | 待实现 |
| `IF-ACC-UPDATE` | account | DD-01 | oms-identity | Web | 修改邮箱及用户组，账户名只读。换组立即使旧会话失效。三个默认内置管理员账号只读 | 待实现 |
| `IF-ACC-DELETE` | account | DD-01 | oms-identity | Web | 删除本地或外部账号（单个/批量）。任一目标无法删除时整批拒绝，返回对应项和原因 | 待实现 |
| `IF-ACC-LOCK` | account | DD-01 | oms-identity | Web | 手动锁定，服务端按 M01 §3.4 检查资格 | 待实现 |
| `IF-ACC-ACTIVATE` | account | DD-01 | oms-identity | Web | 激活。外部账号暂纳入安全管理员审核范围，开发时待确认（G-04） | 待实现 |
| `IF-ACC-RESETPWD` | account | DD-01 | oms-identity | Web | 系统管理员填写普通本地账号的新密码。重置成功后立即终止既有会话并设置下次登录强制改密 | 待实现 |
| `IF-ACC-IMPORT` | sso | DD-03 | oms-sso | Web | 外部账号导入 | 待实现 |
| `IF-UG-CRUD` | authz | DD-04 | oms-authz | Web | 用户组增删改查 | 待实现 |
| `IF-UG-MEMBER` | authz | DD-04 | oms-authz | Web | 成员添加/移除/迁移 | 待实现 |
| `IF-UG-ROLES` | authz | DD-04 | oms-authz | Web | 绑定/解绑角色 | 待实现 |
| `IF-UG-RGS` | authz | DD-04 | oms-authz | Web | 关联/解除资源组 | 待实现 |
| `IF-RG-CRUD` | authz | DD-04 | oms-authz | Web | 资源组增删改查 | 待实现 |
| `IF-RG-RES` | authz | DD-04 | oms-authz | Web | 资源清单（只读） | 待实现 |
| `IF-RG-GRANT` | authz | DD-04 | oms-authz | Web | 授权用户组 | 待实现 |
| `IF-ROLE-READ` | authz | DD-04 | oms-authz | Web | 角色清单与权限范围（只读） | 待实现 |
| `IF-AUTHZ-PROFILE` | authz | DD-04 | oms-authz | Web | 当前用户权限与菜单 | 待实现 |
| `IF-AUTHZ-CHECK` | authz | DD-04 | oms-authz | Nginx（子请求） | 接口级权限判定（/_authz） | 待实现 |
| `IF-AUTHZ-SCOPE` | authz | DD-04 | oms-authz | 上层业务 | 可见范围查询（fail-closed） | 待实现 |
| `IF-AUTHZ-SNAPSHOT` | authz | DD-04 | oms-authz | 上层业务 | 授权快照拉取（since=版本；只做展示映射，不做判定） | 待实现 |
| `IF-RES-REGISTER` | registry | DD-11 | oms-common | 上层业务 | 模块与资源类型注册 | 待实现 |
| `IF-RES-QUERY` | authz | DD-04 | **上层业务** | oms-authz | **OMS 回调资源查询**（由上层实现；失败标记清单陈旧，不删归属） | 契约已定 |
| `IF-RES-DEPENDENCIES` | authz | DD-04 | **上层业务** | oms-authz | **OMS 回调依赖查询**（按 target 反查入边；失败拒绝变更） | 契约已定 |
| `IF-BACKUP-EXEC` | task | DD-06 | **上层业务** | oms-task | **OMS 调用模块备份接口**（由上层实现；返回 tar.gz 备份产物流） | 契约已定 |
| `IF-SSO-AUTHORIZE` | sso | DD-03 | oms-sso | 下游客户端 | 单点登录授权 | 待实现 |
| `IF-SSO-TICKET` | sso | DD-03 | oms-sso | 下游客户端 | ticket 校验 | 待实现 |
| `IF-SSO-SLO` | sso | DD-03 | oms-sso | 下游客户端 | 单点登出通知 | 待实现 |
| `IF-SSO-CALLBACK` | sso | DD-03 | oms-sso | 上游认证 | 上游回调 | 待实现 |
| `IF-EXTAPP-CRUD` | sso | DD-11 | oms-sso | Web | 外部应用登记、启停、侧边栏顺序（运行期） | 待实现 |
| `IF-EXTAPP-LEGACY` | sso | DD-03 | oms-sso | 外部应用后端 | 旧版 token 对接（`temporary/session` + `token/session`；header `X-Auth-Token`；响应 4 字段 `id` / `userName` / `roleName` / `clientIp`，O-20） | 契约已定，待实现 |
| `IF-OPLOG-REPORT` | audit | DD-05 | oms-audit | 子模块/上层 | 操作日志上报 | 待实现 |
| `IF-OPLOG-QUERY` | audit | DD-05 | oms-audit | Web | 操作日志查询 | 待实现 |
| `IF-OPLOG-EXPORT` | audit | DD-05 | oms-audit | Web | 导出 CSV（异步） | 待实现 |
| `IF-RTLOG-COLLECT` | audit | DD-05 | oms-audit | Web | 发起日志收集 | 待实现 |
| `IF-RTLOG-DOWNLOAD` | audit | DD-05 | oms-audit | Web | 下载日志包 | 待实现 |
| `IF-TASK-LIST` | task | DD-06 | oms-task | Web | 任务列表与详情 | 待实现 |
| `IF-TASK-CANCEL` | task | DD-06 | oms-task | Web | 取消任务 | 待实现 |
| `IF-BAK-PLAN` | task | DD-06 | oms-task | Web | 备份计划读写 | 待实现 |
| `IF-BAK-RUN` | task | DD-06 | oms-task | Web | 立即备份 | 待实现 |
| `IF-BAK-COPY` | task | DD-06 | oms-task | Web | 备份副本清单 | 待实现 |
| `IF-CERT-READ` | cert | DD-07 | oms-cert | Web | 证书列表与详情 | 待实现 |
| `IF-CERT-IMPORT` | cert | DD-07 | oms-cert | Web | 导入/覆盖证书 | 待实现 |
| `IF-CERT-CSR` | cert | DD-07 | oms-cert | Web | 生成 CSR | 待实现 |
| `IF-CERT-WARN` | cert | DD-07 | oms-cert | Web | 过期预警配置 | 待实现 |
| `IF-INSP-QUERY` | cert | DD-07 | oms-cert | Web | 巡检结果查询 | 待实现 |
| `IF-LIC-ESN` | license | DD-08 | oms-license | Web | ESN 查询/导出 | 待实现 |
| `IF-LIC-IMPORT` | license | DD-08 | oms-license | Web | 导入 License | 待实现 |
| `IF-LIC-ACTIVATE` | license | DD-08 | oms-license | Web | 激活 | 待实现 |
| `IF-LIC-REVOKE` | license | DD-08 | oms-license | Web | 吊销 | 待实现 |
| `IF-LIC-INFO` | license | DD-08 | oms-license | Web | 授权与消耗信息 | 待实现 |
| `IF-LIC-INVALID` | license | DD-08 | oms-license | Web | 失效信息查询 | 待实现 |
| `IF-METERING-REPORT` | metering | DD-08 | oms-license | 上层业务 | 计量登记（失败重试，不阻断业务） | 待实现 |
| `IF-ALM-LIST` | alarm | DD-09 | oms-alarm | Web | 告警列表（当前/历史） | 待实现 |
| `IF-ALM-CLEAR` | alarm | DD-09 | oms-alarm | Web | 清除（单个/批量） | 待实现 |
| `IF-ALM-REPORT` | alarm | DD-09 | oms-alarm | 子模块/上层 | 告警上报与清除上报 | 待实现 |
| `IF-ALM-RULE` | alarm | DD-09 | oms-alarm | Web | 屏蔽规则 CRUD | 待实现 |
| `IF-ALM-STAT` | alarm | DD-09 | oms-alarm | Web | 告警统计 | 待实现 |
| `IF-INT-SNMP` | integration | DD-09 | oms-integration | Web | SNMP 通道 CRUD/测试 | 待实现 |
| `IF-INT-SFTP` | integration | DD-09 | oms-integration | Web | SFTP 配置/测试 | 待实现 |
| `IF-INT-CA` | integration | DD-09 | oms-integration | Web | CA 配置/申请 | 待实现 |
| `IF-INT-SMTP` | integration | DD-09 | oms-integration | Web | SMTP 配置、测试与启停 | 待实现 |
| `IF-CRY-ENC` | crypto | DD-10 | oms-crypto | 内部/上层（SDK） | 加密（进程内方法，不暴露 HTTP） | 待实现 |
| `IF-CRY-DEC` | crypto | DD-10 | oms-crypto | 内部/上层（SDK） | 解密（进程内方法，不暴露 HTTP） | 待实现 |
| `IF-COM-I18N` | common | DD-11 | oms-common | Web | 语言包与切换 | 待实现 |
| `IF-COM-LOGO` | common | DD-11 | oms-common | Web | Logo 上传/恢复默认 | 待实现 |
| `IF-COM-CONFIG` | common | DD-11 | oms-common | Web | 系统配置读写 | 待实现 |
| `IF-STATIC-PUBLISH` | common | DD-11 | oms-common | Web / 上层业务 CI | 上层页面静态资源发布（跨命名空间**只能走该接口**，不直接挂载 PVC） | 待实现 |
| `IF-ARCHIVE-RUN` | task | DD-06 | oms-task | Web | 触发转储（按月/超量/手动，**共用入口**，`type=OPLOG/ALARM`） | 待实现 |
| `IF-ARCHIVE-LIST` | task | DD-06 | oms-task | Web | 转储包列表与下载 | 待实现 |
| `IF-ARCHIVE-CONFIG` | task | DD-06 | oms-task | Web | 转储配置（周期、数量阈值、保留数、SFTP 上传开关） | 待实现 |
| `IF-HEALTH` | platform | 平台 | oms-common | K8s | 探针 | 待实现 |

> `/oms/internal/**` 与 `/_authz` 在 Nginx 上对外屏蔽，只允许集群内调用（主文档 8.1）；`IF-RES-QUERY` 的方向相反，由 OMS 回调上层业务。
> `IF-CRY-ENC` / `IF-CRY-DEC` 是 `oms-crypto-client` 的进程内方法契约，不是 HTTP 端点；不参与 8.1 的路径前缀，也不形成对外暴露面。

**八个上下层契约 ↔ 接口标识**（契约语义见主文档 8.6）：

| 契约 | 接口标识 | 方向 |
| --- | --- | --- |
| 模块注册 | `IF-RES-REGISTER` | 业务 → OMS |
| 资源查询 | `IF-RES-QUERY` | OMS → 业务（回调） |
| 资源依赖 | `IF-RES-DEPENDENCIES` | OMS → 业务（回调，fail-closed） |
| 备份执行 | `IF-BACKUP-EXEC` | OMS → 业务（回调） |
| 可见范围 | `IF-AUTHZ-SCOPE` | 业务 → OMS（fail-closed） |
| 授权快照 | `IF-AUTHZ-SNAPSHOT` | 业务 → OMS（拉取） |
| 计量登记 | `IF-METERING-REPORT` | 业务 → OMS（失败重试） |
| 审计上报 | `IF-OPLOG-REPORT` | 业务 → OMS（失败重试） |

---

## 3. 表清单与表属主

> 每张表**唯一属主**；跨域只可引用，不得定义。字段级说明归各 DD，建表前先在本表登记。

**对账口径**：旧稿 44 张；补入主文档 3.8.3 注册模型新增的 `menu`、`api_permission` → 46 张；再增 `smtp_config` → 47 张；再增 `external_app` → **48 张**。`menu` 归 DD-11（前端信息架构），`api_permission` 归 DD-04（接口判定）；两者数据域记「授权」，命名沿用 3.8.3，不带域前缀。

| 表名 | 数据域 | 属主 DD | 被哪些 DD 引用 | 关键关系 | 增长特征 |
| --- | --- | --- | --- | --- | --- |
| `account` | 身份 | DD-01 | 02、03、04、05、06、09、11 | → `user_group` | 平稳 |
| `account_credential` | 身份 | DD-01 | 02 | 1–1 `account`（仅本地账号有） | 平稳 |
| `agreement` | 身份 | DD-02 | 01、05 | N–1 `account` | 平稳 |
| `user_group` | 授权 | DD-04 | 01、03、05、11 | 1–N `account` | 平稳 |
| `user_group_role` | 授权 | DD-04 | 03、11 | N–N `user_group`×`role` | 平稳 |
| `user_group_resource_group` | 授权 | DD-04 | 03、11 | N–N | 平稳 |
| `role` | 授权 | DD-04 | 01、02、03、11 | 1–N `role_permission` | 极平稳（随版本） |
| `permission` | 授权 | DD-04 | 全部 | 树形 | 极平稳（随版本） |
| `role_permission` | 授权 | DD-04 | 全部 | N–N | 极平稳（随版本） |
| `menu` | 授权 | DD-11 | 04 | → `permission`；一个菜单一个权限点 | 极平稳（随版本） |
| `api_permission` | 授权 | DD-04 | 11 | → `permission`；注册方写、判定方读 | 极平稳（随版本） |
| `resource_type` | 授权 | DD-04 | 11 | 1–N `resource` | 平稳 |
| `resource` | 授权 | DD-04 | 11 | → `resource_group`、`resource_type` | 随上层业务 |
| `resource_group` | 授权 | DD-04 | 01、03、11 | 1–N `resource` | 平稳 |
| `auth_session` | 会话 | DD-02 | 05、06 | → `account` | 有界（在线数） |
| `login_attempt` | 会话 | DD-02 | 05 | → `account`/来源 | 中频 |
| `policy_config` | 策略 | DD-02 | 01、03 | 键值 | 极平稳 |
| `policy_change` | 策略 | DD-02 | 05 | → `policy_config` | 低频（不可变） |
| `sso_client` | 单点 | DD-03 | 11 | 1–N `ticket` | 平稳 |
| `external_app` | 单点 | DD-03 | 04、11 | → `sso_client`、`menu`；iframe 地址 / 源白名单 / 启停 | 平稳 |
| `ticket` | 单点 | DD-03 | 05 | → `account`、`sso_client` | 中频 |
| `ticket_usage` | 单点 | DD-03 | 05 | N–N | 中频 |
| `operation_log` | 审计 | DD-05 | 全部（只读） | → `account`（弱引用） | **持续增长**（分区） |
| `log_package` | 审计 | DD-05 | 06 | → `task` | 中频 |
| `task` | 任务 | DD-06 | 05、07、08、09 | — | 平稳 |
| `outbox_event` | 任务 | DD-06 | 全部（写入方） | — | 中频（短保留） |
| `backup_plan` | 备份 | DD-06 | 05 | 1–1 | 极平稳 |
| `backup_copy` | 备份 | DD-06 | 05、09 | → `task` | 有界（副本上限） |
| `certificate` | 证书 | DD-07 | 05、09、11 | — | 极平稳 |
| `inspection_record` | 证书 | DD-07 | 05、09 | → `certificate` | 低频（不可变） |
| `license` | 许可 | DD-08 | 05、09 | 1–N `license_metric` | 极平稳（不可变追加） |
| `license_metric` | 许可 | DD-08 | 05、09 | → `license` | 极平稳 |
| `license_invalid` | 许可 | DD-08 | 05 | → `license` | 低频（不可删） |
| `alarm` | 告警 | DD-09 | 05、06、07、08 | — | **持续增长**（分区） |
| `alarm_rule` | 告警 | DD-09 | 05 | — | 平稳 |
| `alarm_clear_log` | 告警 | DD-09 | 05 | → `alarm` | 中频 |
| `snmp_channel` | 集成 | DD-09 | 05、07 | — | 平稳 |
| `sftp_config` | 集成 | DD-09 | 06 | —（全局唯一） | 极平稳 |
| `ca_config` | 集成 | DD-09 | 07 | —（全局唯一） | 极平稳 |
| `smtp_config` | 集成 | DD-09 | 05 | —（全局唯一）；发件人密码为 KMC 密文 | 极平稳 |
| `secret_ref` | 密钥 | DD-10 | 01、02、03、07、09 | — | 平稳 |
| `key_version` | 密钥 | DD-10 | 07、09 | → `secret_ref` | 低频 |
| `system_config` | 平台 | DD-11 | 全部 | — | 平稳 |
| `system_identity` | 平台 | DD-08 | 05、11 | 单行 | 不变 |
| `module_registry` | 平台 | DD-11 | 04 | 1–N `resource_type` | 平稳 |
| `schema_change_log` | 平台 | DD-11 | 部署 | — | 极低频 |
| `archive_package` | 任务 | DD-06 | 05、09、11 | → `task`；按类型/时间检索 | 有界（每类型 10 个） |
| `shedlock` | 平台 | DD-11 | 调度 | — | 极平稳 |

> **合计 48 张**（不含分区子表）。审查要点：不存在 `account_role`、`account_resource_group`（R-02）；告警表无删除入口（R-07）。

---

## 4. 错误码登记

> 格式 `<域>_<三位数字>`（主文档 8.2）：`000–099` 参数与通用、`100–199` 认证与会话、`200–299` 授权、`300–399` 资源与状态、`400–499` 业务规则、`500–599` 依赖与内部。**同一域只能有一个属主**，新码在本表登记后再写代码。

> 旧稿的 `AUTHN-BAD-CREDENTIAL` 风格（连字符可读码）已废弃，**不迁移**。全表随 DD 编写逐行沉淀；下表先固定域与属主。

| 域 | 属主 DD | 已登记示例 | 备注 |
| --- | --- | --- | --- |
| `COMMON` | DD-11 | `COMMON_001` | 参数与通用 |
| `AUTH` | DD-02 | `AUTH_101` | 认证与会话 |
| `ACCOUNT` | DD-01 | `ACCOUNT_301` | 账户资源与状态 |
| `AUTHZ` | DD-04 | `AUTHZ_201` | 授权、范围、三权分立 |
| `SSO` | DD-03 | — | 单点登录与 ticket |
| `AUDIT` | DD-05 | — | 操作日志与运行日志 |
| `TASK` | DD-06 | — | 任务、备份、转储 |
| `CERT` | DD-07 | `CERT_401` | 证书与巡检 |
| `LICENSE` | DD-08 | — | 许可、ESN、计量 |
| `ALARM` | DD-09 | `ALARM_501` | 告警与上报 |
| `INTEGRATION` | DD-09 | — | SNMP / SFTP / CA 通道 |
| `CRYPTO` | DD-10 | `CRYPTO_401` / `CRYPTO_501` | 加解密；401 信封/算法不支持，501 kid/主密钥或 KMC 不可用 |
| `METERING` | DD-08 | — | 计量登记（归 license 模块） |
| `REGISTRY` | DD-11 | — | 模块与路由注册 |

---

## 5. 枚举与字典全表

> 唯一来源。同一枚举只能有一个定义处，值一经发布不复用（主文档 8.5）。**对账**：旧稿 28 组，新增「密文算法」1 组 → 29 组；`角色来源` 按主文档 3.1.1 改为 `BUILTIN` / `MODULE`，`CUSTOM` 已废弃。

| 字典 | 取值 |
| --- | --- |
| 账户状态 | `PENDING_ACTIVATION` / `ACTIVE` / `LOCKED` / `DELETED` |
| 认证类型 | `LOCAL` / `EXTERNAL` |
| 会话状态 | `ACTIVE` / `EXPIRED` / `LOGGED_OUT` / `KICKED` |
| 会话失效原因 | `IDLE_TIMEOUT` / `MAX_LIFETIME` / `LOGOUT` / `KICKED` / `ACCOUNT_DISABLED` / `PWD_RESET` / `AUTHZ_CHANGED` / `AGREEMENT_REJECTED` |
| 任务类型 | `BACKUP` / `LOG_COLLECT` / `OPLOG_EXPORT` / `LICENSE_CHECK` / `CERT_INSPECT` / `CLEANUP` |
| 任务状态 | `QUEUED` / `RUNNING` / `SUCCEEDED` / `FAILED` / `CANCELLED` |
| 备份类型 | `MANUAL` / `AUTO` |
| 备份组件 | `OMS` / `MODEL_ENGINE` / `TERABASE` |
| 备份频率 | `DAILY` / `WEEKLY` |
| 证书状态 | `VALID` / `EXPIRING` / `EXPIRED` / `INVALID` |
| License 状态 | `PENDING` / `ACTIVE` / `EXPIRING` / `EXPIRED` / `REVOKED` |
| 失效类型 | `EXPIRED` / `REVOKED` / `IMPORT_FAILED` |
| 告警级别 | `ADVISORY` / `MINOR` / `MAJOR` / `CRITICAL` |
| 告警清除方式 | `AUTO` / `MANUAL` |
| 告警来源 | `cert` / `license` / `backup` / `log` / `thirdparty` / `platform` |
| 日志类型 | `SECURITY` / `OPERATION` |
| 日志状态 | `SUCCESS` / `FAILURE` |
| 屏蔽日期类型 | `PERMANENT` / `RANGE` |
| 屏蔽时间段类型 | `ALL_DAY` / `RANGE` |
| SNMP 版本 | `V2C` / `V3` |
| SNMP 鉴权算法 | `SHA-512` / `SHA-384` / `SHA-256` / `SHA` / `MD5` |
| SNMP 加密算法 | `AES-256` / `AES-128` / `DES` |
| SNMP 上报数据类型 | `ALARM` |
| 通道状态 | `ENABLED` / `DISABLED` / `UNREACHABLE` |
| 权限点类型 | `MENU` / `BUTTON` / `API` / `CAPABILITY` |
| 角色来源 | `BUILTIN` / `MODULE` |
| 配置来源 | `CONFIGMAP` / `DB` / `SECRET` / `DEFAULT` |
| 密文算法 | `A256GCM` / `SM4GCM`（本期仅 `A256GCM`，`SM4GCM` 预留） |
| Outbox 状态 | `PENDING` / `SENDING` / `DONE` / `DEAD` |

---

## 6. 权限点与角色矩阵

> 本节登记权限点。系统级与资源组级的业务边界见[需求规格 §5](../docs/requirements/OMS-需求规格说明书.md#5-角色-权限矩阵)。组管理员、组审计员的权限点编码及细化映射在对应 DD 中确认后登记。编码规则 `<域>.<对象>.<动作>[.<限定>]`，`fn.*` 为 OMS 自身功能，`cap.*` 为业务资源能力（主文档 3.1.2）。

### 6.1 功能权限点（`fn.*`）

| 权限点 | 类型 | 说明 | 系统管理员 | 安全管理员 | 审计管理员 |
| --- | --- | --- | --- | --- | --- |
| `fn.home.view` | MENU | 首页 | ✅ | ✅ | ✅ |
| `fn.account.view` | MENU | 系统管理员查询所有未删除账户及只读详情（含完整邮箱）。激活、锁定简表按对应操作权限返回四项字段，见 M01 §3.3 | ✅ | — | — |
| `fn.account.create` | BUTTON | 创建账户 | ✅ | — | — |
| `fn.account.edit` | BUTTON | 修改非默认账号的邮箱及用户组，换组后需重新登录 | ✅ | — | — |
| `fn.account.delete` | BUTTON | 删除符合条件的本地账号及 OMS 外部账号。批量删除按 FR-ACC-007 校验 | ✅ | — | — |
| `fn.account.resetPwd` | BUTTON | 重置密码，三个默认内置管理员账号仅允许首登改密 | ✅ | — | — |
| `fn.account.lock` | BUTTON | 手动锁定符合规则的账户，参见 M01 §3.4 | — | ✅ | — |
| `fn.account.activate` | BUTTON | 激活。外部账号暂按审核通过后激活，开发时待确认（G-04） | — | ✅ | — |
| `fn.account.import` | BUTTON | 导入外部账号 | ✅ | — | — |
| `fn.session.view` | MENU | 会话列表 | ✅ | — | — |
| `fn.session.kick` | BUTTON | 剔除会话 | ✅ | — | — |
| `fn.ug.view` | MENU | 用户组列表 | ✅ | — | ✅ |
| `fn.ug.manage` | BUTTON | 创建/修改/删除用户组 | ✅ | — | — |
| `fn.ug.member` | BUTTON | 成员添加/移除/迁移 | ✅ | — | — |
| `fn.ug.perm` | BUTTON | 绑定角色/关联资源组 | ✅ | — | — |
| `fn.rg.view` | MENU | 资源组列表/资源清单 | ✅ | — | ✅ |
| `fn.rg.manage` | BUTTON | 创建/修改/删除资源组 | ✅ | — | — |
| `fn.rg.grant` | BUTTON | 授权用户组 | ✅ | — | — |
| `fn.role.view` | API | 角色清单与权限范围（只读） | ✅ | ✅ | ✅ |
| `fn.security.policy.view` | MENU | 安全策略页 | — | ✅ | — |
| `fn.security.policy.edit` | BUTTON | 修改三类策略 | — | ✅ | — |
| `fn.cert.view` | MENU | 证书列表/详情 | ✅ | — | ✅ |
| `fn.cert.write` | BUTTON | 导入证书/修改预警 | ✅ | — | — |
| `fn.cert.csr` | BUTTON | 生成 CSR | ✅ | — | — |
| `fn.cert.download` | BUTTON | 下载证书 | ✅ | — | ✅ |
| `fn.license.view` | MENU | License 页面/ESN | ✅ | ✅ | ✅ |
| `fn.license.manage` | BUTTON | 导入/激活/吊销 | ✅ | — | — |
| `fn.backup.view` | MENU | 备份页与副本清单 | ✅ | — | — |
| `fn.backup.execute` | BUTTON | 立即备份 | ✅ | — | — |
| `fn.backup.config` | BUTTON | 修改备份计划 | ✅ | — | — |
| `fn.oplog.view` | MENU | 操作日志查询，按事件类型和目标资源组判定 | 用户增删改、资源日志 | — | 用户增删改、组及授权变更、资源日志 |
| `fn.oplog.export` | BUTTON | 导出 CSV，范围不超出角色可查记录 | 资源日志；用户增删改日志导出待确认 | — | 用户增删改、组及授权变更、资源日志 |
| `fn.runlog.view` | MENU | 运行日志列表 | ✅ | — | — |
| `fn.runlog.collect` | BUTTON | 发起/一键收集 | ✅ | — | — |
| `fn.runlog.download` | BUTTON | 下载日志包 | ✅ | — | — |
| `fn.alarm.view` | MENU | 告警列表（当前/历史） | ✅ | ✅ | ✅ |
| `fn.alarm.clear` | BUTTON | 清除/批量清除 | ✅ | — | — |
| `fn.alarm.mask` | BUTTON | 设置屏蔽规则 | ✅ | — | — |
| `fn.alarm.export` | BUTTON | 导出告警 | ✅ | — | — |
| `fn.alarm.rule.view` | MENU | 屏蔽规则列表 | ✅ | — | — |
| `fn.alarm.rule.manage` | BUTTON | 规则 CRUD/启停 | ✅ | — | — |
| `fn.alarm.stat.view` | MENU | 告警统计 | ✅ | ✅ | ✅ |
| `fn.alarm.stat.export` | BUTTON | 导出统计 | ✅ | — | — |
| `fn.integration.view` | MENU | 第三方接入页 | ✅ | — | — |
| `fn.integration.snmp.manage` | BUTTON | SNMP 通道 CRUD/测试 | ✅ | — | — |
| `fn.integration.sftp.manage` | BUTTON | SFTP 配置/测试/启停 | ✅ | — | — |
| `fn.integration.ca.manage` | BUTTON | CA 配置/申请 | ✅ | — | — |
| `fn.integration.smtp.manage` | BUTTON | SMTP 配置/测试/启停 | ✅ | — | — |
| `fn.task.view` | MENU | 任务中心 | ✅ | ✅ | ✅ |
| `fn.task.cancel` | BUTTON | 取消任务 | ✅ | — | — |
| `fn.self.profile` | BUTTON | 查看/修改个人信息 | ✅ | ✅ | ✅ |
| `fn.self.pwd` | BUTTON | 自助改密 | ✅ | ✅ | ✅ |
| `fn.auth.login.web` | API | 页面登录通道（humanAccess 持有） | — | — | — |
| `fn.auth.token.api` | API | 机机 token 端点（m2mAccess 持有） | — | — | — |
| `fn.audit.trace` | MENU | 越权/屏蔽告警追溯入口 | — | — | ✅ |
| `fn.extapp.access` | MENU | 外部应用入口（侧边栏与包装页） | ✅ | ✅ | ✅ |
| `fn.extapp.manage` | BUTTON | 外部应用登记/启停/排序 | ✅ | — | — |
| `fn.module.*` | MENU | 上层业务注册的菜单（由注册方声明，OMS 只校验） | 按授权 | 按授权 | 按授权 |

### 6.2 资源能力点（`cap.*`）

| 权限点 | 说明 | 系统管理员 | 安全管理员 | 审计管理员 | 业务运维 |
| --- | --- | --- | --- | --- | --- |
| `cap.*.view` | 查看任意类型资源，检查资源组范围 | ✅ | — | 待确认 | 按角色 |
| `cap.*.operate` | 操作任意类型资源 | ✅ | — | — | 按角色 |
| `cap.model-infer.invoke` | 调用模型推理资源 | — | — | — | 按角色（示例） |
| `cap.model-train.submit` | 提交模型训练任务 | — | — | — | 按角色（示例） |

> `cap.*` 的完整清单由上层业务注册（`IF-RES-REGISTER`），OMS 只做通配匹配与判定；上表为三个内置角色与业务运维的默认能力示例。

### 6.3 内置角色与准入角色

| 角色编码 | 类型 | 权限来源 | 说明 |
| --- | --- | --- | --- |
| `systemAdmin` | 系统管理员 | 账户与授权管理、资源操作、用户增删改日志及资源日志，运维权限按 §6.1 | 系统管理员组固定绑定 |
| `securityAdmin` | 系统安全管理员 | 所有用户组账户的激活、符合规则的账户锁定、三类安全策略 | 系统安全管理员组固定绑定 |
| `auditAdmin` | 系统审计员 | 用户增删改、组及授权变更日志和所有资源组的业务资源日志 | 系统审计员组固定绑定，额外权限待确认 |
| 待登记 | 组管理员 | 获授权的业务资源操作及资源日志查询 | 普通用户组绑定，受关联资源组限制 |
| 待登记 | 组审计员 | 获授权资源组内的资源日志审计 | 普通用户组绑定，额外权限待确认 |
| `m2mAccess` | 准入角色 | `fn.auth.token.api` | 只决定 token 通道，不承载业务权限 |
| `humanAccess` | 准入角色 | `fn.auth.login.web` | 只决定页面通道；管理员组由初始化预置 |
| 模块服务角色 | 权限角色 | 模块安装时注册（仅自有前缀） | 不得占用三个管理员编码与两个准入角色编码（R-06） |

> **三权分立按三个管理员角色编码判定**，不依赖权限点哨兵；旧稿 `cap.__sys_admin` 等三个哨兵权限点已在 V0.83 废弃，未迁移。每个用户组至少绑定一个准入角色（3.1.5）。

---

## 7. ADR 全表

> ADR 只增不改：被取代的条目**保留原文**，在状态列标注，并在 7.2 给出当前结论。新增决策追加编号，不复用旧号。

### 7.1 主表

> **影响范围**列保留旧稿章节号，只表示影响面，**不要按编号跳转**。现行章节见精炼版同名主题：证书 → 3.4，加解密 → 3.5，部署 → 7.2，数据库变更 → 7.4，转储 → 3.3.4。表内 `ODI-xx` 属旧稿编号，处置见 8.7；现行待决项以主文档 9.1 为准。

| 编号 | 决策 | 备选方案 | 结论 | 理由 | 影响范围 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| ADR-001 | 调度方案 | ①`@Scheduled`+ShedLock ②Quartz 集群 ③XXL-Job ④K8s CronJob | **①**，封装 `SchedulerPort`；Quartz 为升级路径 | 现有 20 处任务中无一项需要运行期改 cron 或错过补跑；ShedLock 已覆盖「单节点执行」；引入 Quartz 增加集群状态同步复杂度 | 3.2、4.8、6.4、DD-06 | 已定 |
| ADR-002 | 文档族拆分 | ①四份（总/接口/库/部署）②一份大文档 ③1 HLD + 11 DD + 部署 | **③** | 接口与表跟着特性走，避免「一份接口文档 200 页无人维护」；HLD 只留约定与登记中心 | 全文 | 已定（现行族：精炼版 + 本册 + MIG-001） |
| ADR-003 | 无状态化与状态外置 | ①进程内会话 ②Redis 权威 ③PG 权威 + Redis 加速 | **③** | Redis 权威会带来「Redis 重启 = 全员掉线」，与「会话不丢」冲突；故 PG 为唯一权威，Redis 仅作加速层，其失效只影响性能不影响正确性（验证码除外，失效按明确失败处理）；多副本天然就绪 | 3.3.3、3.7、10.2 | 已定 |
| ADR-004 | 文件产物存储 | ①本地磁盘 ②PVC ③对象存储 ④抽象 + 可切换 | **④**，默认 PVC | 当前单副本 PVC 足够；抽象后多副本可切对象存储 | 3.8、10.2、DD-11 | 已定（实现可后置） |
| ADR-005 | ESN 持久化 | ①仅数据库 ②仅文件 ③表 + Secret 副本 | **③** | 需求要求 ESN 不随重装/恢复备份变化；表丢失（空库恢复）时 Secret 可兜底；两者不一致以表为准 | 10.5、DD-08 | 已定 |
| ADR-006 | 证书到 Nginx 的传导 | ①挂载 Secret + sidecar reload ②Nginx API ③重写配置文件 | **①** | 证书是文件形态，挂载最直接；`nginx -t` 后再 reload 可避免坏配置生效。由 **nginx 容器内的 wrapper**（`tini` + SCC CLI + shell）承担「解密口令 → 写 `ssl_password_file` → `nginx -t` → reload」；**不引入边车**，因为 Pod 内各容器默认不共享 PID 命名空间，边车既看不到也发不了信号给 nginx（发信号还需同 UID 或 `CAP_KILL`，与 PSA restricted 冲突），详见 12.5.2 | 3.4、10.6、12.5.2、DD-07 | 已定（需验证挂载更新延迟） |
| ADR-007 | SCC 集成与算法可插拔 | ①直接调用 SCC ②自实现算法 ③`CryptoPort` 适配层 | **③** | SCC（seccomponent）是**进程内 SDK**；`CryptoPort` 隔离其 API，便于测试替身、SCC 版本切换与等价实现替换（**不用于国密**，SM2 不做，见 ADR-018） | 3.8、4.6、12.4 | **已被 V0.95 取代**（KMC） |
| ADR-008 | 数据库选型 | ①PostgreSQL ②MySQL | **PG 15.12** | 部分唯一索引、`ON CONFLICT`、`NULLS NOT DISTINCT`、分区、`SKIP LOCKED` 均原生支持，正好覆盖设计需求 | 4.2、8.4 | 已定 |
| ADR-009 | 迁移工具归属 | ①OMS 侧 Job ②复用既有平台 ③独立成册 | **①**，是否独立成册待定 | 迁移逻辑与 OMS 数据模型强耦合，外部平台难理解两维授权映射 | 11.12 | 已定（独立成册 MIG-001） |
| ADR-010 | 平台自监控与 M17 边界 | ①合并 ②完全分离 ③分离 + 可选 webhook 接入 | **③** | M17 是业务告警台账（可清除/屏蔽/上报），Prometheus 是指标监控；合并会让两类语义互相污染 | 3.4、DD-09 | 已定 |
| ADR-011 | 数据库变更管理 | ①Flyway ②Liquibase ③SQL 脚本 + 自建执行器 | **③** | 已确认决策；代价是自研 8 项能力（4.9），换取对启动模型与脚本执行顺序的完全控制 | 4.9、11.2、11.3 | 已定 |
| ADR-012 | 跨文档一致性 | ①靠评审 ②靠工具 ③约定 + 唯一属主 + CI 检查 | **③** | 表/接口/错误码/枚举/权限点五类标识各设唯一属主；CI 校验引用与定义一致 | 7.1、8.1、8.5 | 已定 |
| ADR-013 | 密码算法基线 | ①本期国密 ②本期国际算法 + **保留 SM2 可扩展** ③双栈 | **②** | 本期确认无国密合规要求、无 SM2 使用场景，故不实施；但**后续要能扩展**，因此保留 `CryptoPort` 算法可插拔、`Certificate`/CSR 算法枚举与 Nginx 国密版替换点。代价是本期需维护一层适配与枚举预留（成本低），收益是后续国密有明确扩展路径；但按 ADR-024 仍需升级 SDK、重加密存量、换 TLS/证书，不是零改动 | 4.2、4.6、12.2、12.4、12.5、DD-10 | 已定（扩展性结论由 ADR-024 收窄） |
| ADR-014 | 口令哈希选型 | ①Argon2id（BC） ②PBKDF2-HMAC-SHA256（SCC） ③bcrypt | **②** | M18 要求敏感数据保护统一经 SCC，而 **SCC 未提供 Argon2id**；PBKDF2-HMAC-SHA256 用高迭代（≥600k）补偿，登录 P95 需压测校准；后续若 SCC 支持更强 KDF 或允许 BC 例外，可平滑迁移（登录成功即重哈希） | 4.2、12.2、DD-01/02/10 | 已定（参数以 V0.95 为准） |
| ADR-015 | 同集群多实例与命名空间隔离 | ①一集群一实例 ②每命名空间一套（多命名空间并存） ③跨命名空间共享 DB/缓存 | **②** | 客户需在同一集群部署多套 OMS 做环境/租户隔离；命名空间是 K8s 原生的隔离与配额边界；共享有状态资源会导致故障域、权限域与 License/ESN 串号 | 10.9、10.1、12.9、7.6.6 | 已定 |
| ADR-016 | 日志/告警转储机制 | ①按保留期直接删 ②转储为 zip 后移出主表 ③外部冷存储 | **②** | 审计要求可追溯：出包带 manifest（条数 + SHA-256），既控制主表体积又保留可核对副本；本地保留 10 个，SFTP 可选上传。**转储时不做逐条 MAC 校验**——百万级记录逐条验签的耗时与收益不成比例，记录级 `record_mac` 仍在写入时计算并随包保留，供事后按需抽查 | 5.8、6.4、DD-05、DD-06、DD-09 | 已定（口径见 7.2） |
| ADR-017 | 证书与 CSR 技术栈 | ①纯 BC（软件密钥）②BC + BCPKCS11 密码令牌 ③OpenSSL CLI | **本期 ①，②为预留** | **本期无硬件密码设备**，用 BC 1.86 完成 X.509/PKCS#10 编解码、证书链校验与软件密钥签名；私钥加密入库、写 Secret 挂载给 Nginx（12.5.1）。**BCPKCS11 与 openssl-pkcs11 的选型结论保留但不启用**：一旦要求「私钥不出硬件」，接入 HSM 时按 ② 实施（Java 侧 BCPKCS11 与 BC 同版本线、API 不跨栈；不采用 SunPKCS11）。启用清单见 4.6，native 交付见 ODI-031 | 4.2、4.3、4.6、12.5、DD-07 | 已定（KMC 体系下保留 HSM 位） |
| ADR-018 | 私钥不可导出 | ①允许导出（便于搬迁）②不可导出（密码令牌内签名）③导入即托管可导出 | **②** | 私钥可导出等于把系统安全等级降到「文件保护」；本期实现为**接口层承诺**（不提供任何导出入口，只输出 CSR）。备选①的代价是私钥可被复制、无法证明未泄露；备选③与客户自带 PFX 的兼容性最好但违背安全目标。**该约束与算法无关**，将来启用 SM2 时同样适用；SM2 的可扩展性由 ADR-013 / ADR-024 承担 | 4.2、4.6、12.5、DD-07 | 已定（目标不变，实现改为接口层承诺） |
| ADR-019 | Nginx 私钥与口令的存储分发 | ①明文 PEM 进 Secret ②加密 PEM + 口令经瞬时文件送入 ③HSM/PKCS#11 ④NGINX Plus 内存加载 | **②** | Nginx OSS 的口令只有「终端提示」与 `ssl_password_file` 两条来源，容器内无 TTY 故只能用文件；明文 Secret 属长期静态暴露；HSM 本期无硬件；NGINX Plus 需商业授权。②把口令暴露压到**毫秒级窗口且不落节点磁盘**，是当前约束下的最优解 | 12.5.2、10.1、DD-07 | 已定（口令加密改 KMC） |
| ADR-020 | Nginx 热加载的执行者 | ①边车 + `shareProcessNamespace` ②容器内 wrapper ③initContainer + 重启 ④换证即滚动重启 | **②** | Pod 内各容器默认**不共享 PID 命名空间**，边车看不到也发不了信号给 nginx；即便共享命名空间，发信号还需同 UID 或 `CAP_KILL`，与 PSA restricted 的 `drop: ALL` 冲突。解密口令与 reload 必须与 nginx 同命名空间完成，放进同一容器是代价最小的实现；`tini --`（不带 `-g`）负责信号与僵尸回收，避免 TERM 广播导致 nginx fast shutdown | 12.5.2、10.1、10.6、DD-07 | 已定 |
| ADR-021 | 静态资源与路由的载体与生效 | ①都打进镜像/重建 Pod ②静态走 PVC + 路由走 ConfigMap ③拆独立 frontend 服务 | **②** | **静态资源不需 reload**：通配 location + 每请求读文件，Job 写完即生效，避免为发布页面而重建 Pod。**路由变更只需 reload**：`nginx -s reload` 由 master 起新 worker、旧 worker 处理完存量请求再退，连接不断；仅 `listen`/`load_module`/镜像/环境变量变更才需重建 Pod。**上游必须 `resolver` + 变量**：直写域名会在配置加载期解析，任一模块后端未就绪即导致整体 `nginx -t` 失败、拖垮全部模块的变更能力。**ConfigMap 由 Helm 预置、模块自维护**：OMS 运行期无需 K8s API 写权限；片段正确性由模块自负，兜底是 `nginx -t` 失败即不 reload。**不拆独立 frontend**：同一信任域下不提升安全性，反而引入跨域、双证书与多一条发布链路 | 7.6.6、7.6.7、10.1 | 已定 |
| ADR-022 | 数据库可移植性策略 | ①只用 SQL 标准子集 ②允许 PG 特性 + 登记等价路径 ③锁定 PG 不做可移植 | **②** | ①会禁用 `SKIP LOCKED`、`ON CONFLICT`、部分唯一索引、`JSONB`、声明式分区等设计已依赖的能力，代价过大；③与「后续可能换库」冲突。②以**极低成本**保留可替换性：只维护一张登记表、把专有语法收敛到少数 Mapper/端口；**不预先维护多套方言脚本**，换库时再按表改写 | 4.2、8.4、DD-08 | 已定 |
| ADR-023 | 内嵌外部应用的身份传递 | ①同源代理 ②共享 Cookie ③`postMessage` 广播 `X-Auth-Token`，客户后端换取一次性 token 并解析用户信息 | **③** | ①要求客户应用同源改造，边界模糊；②跨域 Cookie 不可行；③不共享 OMS Cookie，客户后端只拿 4 字段，链路最短 | 3.2.7、7.3、DD-03、DD-11 | 已定 |
| ADR-024 | 上层业务加解密接入形态 | ①OMS 集中 HTTP 接口 ②各业务直接集成 KMC SDK ③OMS 薄 SDK（内部调 KMC）+ 密文信封 v1 | **③** | ①把密钥与调用集中到 OMS，增加网络单点与全量密文暴露面；②业务各自拼 KMC API、密文无算法/密钥标识，无法双读与灰度；③业务只依赖稳定方法，密钥仍按 KSUser 隔离，信封带 `alg`/`kid`，轮换与国密用新 kid 双挂载。代价是业务需升级 SDK、共享 kid 下无逐调用授权（AR-15） | 3.4.3、3.5.4–3.5.7、4.6、DD-10 | 已定 |
| ADR-025 | 资源依赖的归属 | ①OMS 建中心边表 ②模块拥有、OMS 查询 ③不检查 | **②** | 边表让 OMS 写业务关系、违反 R-06，且漏报会误放行；查询模型以模块为真相源，代价是变更时 N 次扇出与 fail-closed；③会让删除/换组断链 | 3.1.8、8.6、DD-01 | 已定 |

### 7.2 已被取代、修订或闭环的条目

| 编号 | 现行结论 | 依据 |
| --- | --- | --- |
| ADR-006 | 机制不变（容器内 wrapper + `tini` 托管、`nginx -t` 后 reload）；**解密后端由 SCC 改为 KMC**，口令仍经 `emptyDir{medium: Memory}` 瞬时落地 | 主文档 3.4.3、4.7 |
| ADR-007 | 加解密后端由 SCC 改为 **KMC**：`KmcCryptoPort` 实现 `CryptoPort`，主密钥按 KSUser 隔离 | 主文档 3.5（V0.95） |
| ADR-014 | 口令哈希参数以 **PBKDF2-HMAC-SHA256 / 10000 轮 / 512 bit** 为准，兼容旧哈希原样搬运；理由中的「≥600k」不再适用 | 主文档 4.11（V0.95） |
| ADR-016 | 一次转储产出**单个 zip**，操作日志与告警同包；配置 SFTP 时整包上传；保留 10 个包 | 主文档 3.3.4、R-07 |
| ADR-017 / 019 | 证书技术栈仍为 BC 1.86 软件密钥、加密 PEM + 瞬时口令文件；**加密后端改 KMC**；HSM 预留保留 | 主文档 3.4、3.5 |
| ADR-009 | 已闭环：迁移工具归 OMS 侧，独立成册 `OMS-MIG-001` | 主文档 9.1、MIG-001 |
| ADR-018 | 目标不变（不提供任何私钥导出）；实现由「密码令牌内生成」改为「接口层承诺 + 密文存储」，集群运维的残余还原能力见主文档 1.2、3.4 | 主文档 1.2、R-08 |
| ADR-013 | 本期国际算法 + 保留扩展的结论不变；原结论「后续国密改造不改业务代码」收窄为「业务调用点不变，但 SDK、密钥、存量重加密、TLS/证书均需升级」，由 ADR-024 承担 | 主文档 3.5.7 |

---

## 8. 遗留问题台账

> 汇总所有**已知未闭环**的问题，一处可查。设计冲突与缺口来自第 1 章的审计；待决项与回写单与主文档 9.1 / 9.3 同源，这里只做索引，不重复正文。

### 8.1 设计冲突（C，12 项，1 项已裁决）

| 编号 | 关联 FR | 问题 | 建议处置 | 状态 |
| --- | --- | --- | --- | --- |
| C-01 | FR-PERM-003、FR-ACC-007 | 批量部分越权：需求原写跳过越权项，总体设计写整体拒绝 | 账户批量删除整批拒绝并保留勾选，已回写 M01、M16 与总体设计 §3.9.1 | 其他批量操作待裁决 |
| C-02 | FR-PERM-002 | 需求要求菜单归属资源组并按范围过滤；主文档明确 `fn.*` 无范围维度 | 改需求（菜单挂资源组会让所有 OMS 页面都需先关联资源组） | 待裁决 |
| C-03 | FR-CERT-003 | 需求要求服务间证书按微服务颁发；主文档为全命名空间共享一张证书（AR-04/AR-10） | 改需求；若坚持每服务一证，需改 3.4 与 7.2 的证书模型 | 待裁决 |
| C-04 | FR-ALM-001/004、FR-3RD-001 | 需求要上报开关 + 按级别/来源的范围配置 + 可查上报结果，且风暴时限流合并；主文档为全级别、不合并、不限速、无开关 | 补开关与范围配置，保留保真（不合并不限速） | 待裁决 |
| C-05 | FR-ACC-003 | 原需求按未定义的账户数据范围收敛 | 账户管理按系统角色和操作目的授权，查询与详情字段见 M01 §3.3 | 已确认并回写 |
| C-06 | FR-ACC-007 | 删除账户须解除用户组归属；8.4 原写「逻辑删除不级联」 | 8.4 增「账户是唯一例外」 | **已闭环（V0.93）** |
| C-07 | FR-LIC-002 | 许可文件需保存为待激活并可追溯导入失败；3.8.5 原写「用完即弃、不落盘」 | 3.8.5 改为「许可文件必须落盘」 | **已改（V0.93）待确认** |
| C-08 | FR-LIC-005 | 需求要管理员本地吊销；主文档为「状态只由文件驱动，不提供本地改状态接口」 | 支持本地吊销（独立字段 + 原因 + 操作者），解除只能重导文件 | 待裁决 |
| C-09 | FR-LIC-008 | License 阈值应走后台配置（OI-M07-004）；3.8.4 原把「预警天数」列为界面可改 | 3.8.4 的预警天数限定为证书预警；License 阈值改后台配置 | **已改（V0.93）待确认** |
| C-10 | FR-BAK-001 | 需求要求备份文件必须加密；主文档写「可加密」且流程无加密步骤 | 3.6.3 增加密步骤（主密钥派生密钥、密钥不进包） | **已改（V0.93）待确认** |
| C-11 | FR-3RD-003 | 需求要求证书到期自动续期（提前 7–180 天可配）；主文档为「不自动续签」，且 W-08 误记「需求未规定」 | 默认告警人工续、接通 CA 时自动；**同时修正 W-08 的理由** | 待裁决 |
| C-12 | FR-CRYP-001/002 | 需求原文要 OMS 提供加解密接口并约束调用方权限；主文档为「业务集成 SDK + 挂主密钥」，与 AR-02 同源 | **已裁决（V1.26 / ADR-024）**：上层业务集成 `oms-crypto-client` 薄 SDK，不建 OMS 集中接口；`kid` 挂载即授权边界；新增 kid 轮换，不覆盖旧钥；需求回写 M18 V0.4 | **已裁决** |

### 8.2 设计缺口（G，4 项）

| 编号 | 关联 FR | 缺什么 | 建议 | 状态 |
| --- | --- | --- | --- | --- |
| G-01 | FR-ACC-002/004/005/006 | 账户状态机及写入校验 | 3.9.1 已确认创建后待激活、内置账号临时锁定到期恢复、重置后设置强制改密并立即撤销会话。DD-01/DD-02 补齐接口校验及凭据状态细节 | 部分已补 |
| G-02 | FR-LIC-006 | 失效信息台账：导入失败、失效原因、历史授权 | 3.8.1 补失效记录表与查询口径 | **暂挂（License 模块暂不设计）** |
| G-03 | FR-SEC-001 | 账户策略三项：用户名规则、账户有效期、长期未登录处理 | 已补主文档 3.2.6：只保留用户名规则；明确不设有效期、不做长期未登录锁定 | **已补** |
| G-04 | FR-ACC-005、FR-ACC-007、FR-SSOC-003 | 外部 SSO 账号导入后暂置为「待激活」，系统安全管理员审核通过后才放行 SSO 登录 | 已确认系统管理员可删除 OMS 中的外部账号。开发时复核导入后的审核步骤 | 审核步骤开发时待确认 |

### 8.3 待决输入（O，索引主文档 9.1）

| 编号 | 事项 | 阻塞 |
| --- | --- | --- |
| O-03 | 存量系统信息、迁移范围、停机窗口 | `OMS-MIG-001` 全文 |
| O-05 | 容量目标与资源配额 | 部署清单与压测 |
| O-06 | 是否要求 PSA `restricted` | 镜像与安全上下文 |
| O-07 | 是否启用 SNMP / SFTP / CA 通道 | 部署配置与联调（**直接影响 C-11**） |
| O-08 | 上层业务模块清单及权限点 | 模块注册与联调 |
| O-09 | 客户是否已有公共 CA 证书 | 迁移时证书处置 |
| O-10 | 是否需要邮件 / 短信通知 | 通知通道实现 |
| O-11 | 转储后清理主表的执行主体与凭据 | 清理实现与 4.9 的 SA 清单 |
| O-12 | 用户协议条文缺失时的行为（放行 + 告警 / 阻断登录） | DD-02 协议确认关 |
| O-13 | 内置账户是否受单账户会话上限约束 | DD-02 登录判定 |
| O-16 | 告警统计的时间粒度与预聚合策略 | DD-09 统计 |
| O-18 | 上层应用作为被备份组件的接入边界 | DD-06、`OMS-INT-001` |
| O-19 | 多实例对外暴露方式与域名规划 | 部署 |

> O-02 已闭环（2026-11-05）：CAS 2.0 / 3.0 双版本，身份键为用户名，用户 ID 辅助。
> O-01 随 License 模块暂挂；O-04、O-15 已闭环（见主文档 3.6.3）。
> O-14 已闭环（2026-12-03）：重置密码后立即终止目标账号全部既有会话，下次登录须改密。见主文档 3.2.2、3.9.1。
> O-17 已闭环（2026-11-09）：内部模块同源互信；客户自有外部应用跨源 + 一次性 token 换取，见主文档 3.2.7。
> O-20 已闭环（2026-11-09，成功路径）：`temporary/session` 带 `X-Auth-Token`、无 body，返回 `{token}`；`token/session` 带 `X-Auth-Token` + body `{token}`，返回 4 字段裸 JSON；一次性 token 60 秒、解析即消费；`roleName` 只要求 `List<String>`；`clientIp` 取 session 登录 IP，不做 IP 绑定（AR-14）。错误响应暂不定义，联调时再补。

### 8.4 需求回写（W，索引主文档 9.3）

W-01…W-11 已在主文档 9.3 登记。本次审计新增的待回写项见 1.5，评审确认后追加编号。

### 8.5 迁移侧待决（MO）

旧底座团队《旧系统迁移文档》自带 `O-01…O-14` 编号，与本册 8.3 的 `O-01…O-20` 撞车。**迁移侧统一记 `MO-xx`**，对应关系如下。

| 编号 | 事项 | 责任方 | 状态 |
| --- | --- | --- | --- |
| MO-13 | KSUser 划分 | 架构（本团队） | **已定（2026-10-30）**：常驻三个 `oms`（新增，新密文全归它）/ `nginx` / `modelenginepublic`；迁移期临时 `gaussdba` / `kms` / `tomcat`（不挂载）与 `root`（保留不挂载）；下线 `consul` / `fusioncube`；不新建 `framework`。初始化分 `generate` / `adopt` 两模式（主文档 3.5.2），Secret 统一复刻为 `kmc-<user>` |
| MO-14 | 资源创建归属语义：旧 `public_group` 只读共享、`admin_group` 固定创建到 admin_group；新底座是「关联了几个组就能在几个组创建」 | 产品 | **待决** |
| MO-15 | ESN 与 License 迁移 | 产品 / 架构 | **已定（2026-10-30）：ESN 沿用旧值**，迁移时写入新 `system_identity` 与 Secret 副本，已购许可继续有效 |
| MO-16 | 旧操作日志与告警迁入 | 产品 / 安全 | **已定（2026-10-30）：迁入**。需处理 i18n key、账户 ID、分区与保留期，`OMS-MIG-001` 第 6 章 |
| MO-17 | 新建 `oms` 用户的校验文件格式 | 旧底座团队 | **已定（2026-10-30）：`.sha`**；KMC SDK 未到手前，实现层留接口 + mock，内部环境再换真实实现 |
| MO-18 | 全面去 Nacos（`consul` 下线的唯一前提） | 业务侧 | **已定（2026-10-30）：全面去 Nacos**，改造进 `OMS-INT-001` |
| MO-19 | `root` 旧主密钥用途 | 旧底座团队 | **已定（2026-10-30）：保留不挂载**；若日后发现新底座有它的密文，再补挂 |
| MO-20 | 旧 ESN 的存放表与格式（旧底座文档未涉及） | 旧底座团队 | **待确认**——阻塞 `OMS-MIG-001` 2.3 |
| MO-21 | 旧操作日志与告警的数据量 | 旧底座团队 / 交付 | **待确认**——影响迁移耗时与磁盘容量 |
| MO-22 | 旧日志的 `user_id` 存的是账户 ID 还是用户名 | 旧底座团队 | **待确认**——决定历史日志的操作者能否对上 |
| MO-01…MO-12 | 旧底座团队已确认（2026-10-28）：非 admin 管理员权限不扩大、内置角色未手工调整、旧表不加字段、未启用国密、`internal_admin` 未跑业务、Nginx 证书不动、停机 30–70 分钟、不灰度全量切、不用 USBKey/双因子、历史密码只迁数据、忽略 `iam_user_resource_t`、gateway 不路由 OMS | 旧底座团队 | 已确认 |

> 本册 8.3 的 **O-03（存量系统信息、迁移范围、停机窗口）与 O-09（客户是否已有公共 CA 证书）已被迁移文档回答**：范围为三套上层业务、停机 30–70 分钟、不灰度；Nginx 对外证书维持原状不动。主文档 9.1 保留条目但可标注「已由迁移侧确认」。

### 8.6 已落地的设计变更

> 章节号均指主文档（精炼版）；版本号为当时的主文档版本。

| 变更 | 版本 | 说明 |
| --- | --- | --- |
| 上层业务加解密改薄 SDK | V1.26 | 3.5.4–3.5.7 新增信封 v1；3.5.5 轮换改新增 kid；3.4.3/4.6 统一入口；C-12 闭环；M18/SRS 回写 |
| 加解密后端 SCC → KMC | V0.95 | 3.5 整节重写；主密钥由一把改为按 KSUser 隔离的一组；4.15 由「KMC→SCC 重加密」改为「密文原样搬运 + 证书三类处理」 |
| 授权快照（拉取） | V0.91 | 补 FR-PERM-004，主文档 8.6 的契约由五个改为六个 |
| 转储后清理主体 | V0.90 | 改为待决项 O-11 |
| 旧产物卷永久保留 | MIG-001 V0.2 | 转储包等旧 PVC 打 `retention=permanent`，任何升级/卸载不得删除；交付附保留卷清单 |
| `admin_group` 迁移规则 | MIG-001 V0.3 | 具备 `systemAdmin` 者直迁内置系统管理员组并补全资源组；非管理员混入者才建 `UG_ADMIN_FULL` |
| 密钥体系两场景通用 | V0.96 | 常驻三个 KSUser（新增 `oms`）；`generate` / `adopt` 两模式；Secret 统一 `kmc-<user>` |
| C-06 / C-07 / C-09 / C-10 | V0.93 | 按追踪矩阵闭环 4 项冲突 |
| 内嵌外部应用兼容 | V1.18 | 3.2.7 新增：`postMessage` 广播 `X-Auth-Token`，客户后端换取一次性 token；O-17 闭环，新增 O-20 |
| 旧版 token 反查契约回收 | V1.19 | O-20 回收路径、`TokenRequest`、`SessionVo`、`04040183`；明确旧实现是 Redis 查会话、不验 JWT；剩余 `ResultVo`、调用方鉴权、`roleName` / 时间字段 / token TTL |
| 旧版 token 反查报文与鉴权 | V1.20 | 回收成功 / 401 / 500 报文、`04040183` 与 `04050003` 的区别、`X-Auth-Token` 与 body.token 相同、`/internal` 仅内部直连；剩余实际调用链路、角色 / IP、`roleName` / 时间 / TTL |
| 旧版一次性 token 对接 | V1.21 | 按客户文档改为 `temporary/session` 获取一次性 token → `token/session` 解析；移除 `/internal`、Redis 反查、header==body 假设；记录 `id` / `ClientIP` / 字段超集冲突 |
| 旧版 token 4 字段契约 | V1.22 | 确认 `id`=用户 ID、`clientIp` 小写且为请求来源 IP、`data` 仅 4 字段、`roleName` 取用户组关联角色；删除 `SessionVo` 全量字段与大小写冲突 |
| 旧版 token 成功路径闭环 | V1.23 | `temporary/session`：header `X-Auth-Token`、无 body、裸 `{token}`；`token/session`：header + body token、裸 4 字段；一次性 60 秒；错误响应暂不定义 |

### 8.7 旧稿 ODI 处置（34 条）

> 旧稿 `ODI-xxx` 已停止新增，处置一次结清：**闭环**的不再跟踪，**转 O-xx** 的进主文档 9.1，**挂起**的在启用 HSM 时重开，**失效/归档**的不再引用。ADR 表内出现的 `ODI-xx` 以本表为准。落点列中 `3.x`/`7.x`/`8.x`/`R-xx`/`0.x` 均指**主文档**（精炼版），`本册 §x` 指本册。

| 编号 | 事项 | 处置 | 落点 / 依据 |
| --- | --- | --- | --- |
| ODI-001 | SRS 索引 74 条 vs 分册 77 条 | 闭环 | §1（77 条全覆盖） |
| ODI-002 | 原型 82 张 vs 实际 101 张 | 闭环 | 0.2（101 张） |
| ODI-003 | M03 提到角色管理页面，原型无此菜单 | 闭环 | 3.1.5（不单设页面，只读展示） |
| ODI-004 | 一键收集文案含 ModelEngine | 闭环 | 3.8.2（文案键位化 + 品牌配置） |
| ODI-005 | 截图 45/46 重号 | 归档 | 原型问题，不影响设计 |
| ODI-006 | 三权分立是否要求 SYS ∩ SEC 互斥 | 闭环 | 3.1.4（三者两两互斥） |
| ODI-007 | 用户协议条文缺失时的行为 | 转 O-12 | 9.1 |
| ODI-008 | 内置账户是否受单账户会话上限约束 | 转 O-13 | 9.1 |
| ODI-009 | 重置密码后是否同时要求改密与失效会话 | O-14 已闭环，两项均执行 | 3.2.2、3.9.1 |
| ODI-010 | 告警屏蔽是否影响统计 | 闭环 | 3.7.2（既不入统计也不上报） |
| ODI-011 | 证书巡检周期配置在哪里 | 闭环 | 主文档 3.4.4 + 本册 §9（ConfigMap） |
| ODI-012 | 服务间证书在页面上是否可见 | 闭环 | 3.4.4（页面只展示 Nginx，共享证书在巡检结果） |
| ODI-013 | 运行日志「节点范围」在 K8s 下如何映射 | 闭环 | 3.3.5（按组件维度收集） |
| ODI-014 | 备份恢复脚本的交付形态与执行者 | 转 O-15 | 9.1 |
| ODI-015 | License 失效信息是否可删 | 闭环 | 3.8.1（不可删，只查/导出） |
| ODI-016 | 告警统计的时间粒度与预聚合 | 转 O-16 | 9.1 |
| ODI-017 | 操作日志保留期到期后销毁还是归档 | 闭环 | 主文档 8.7（保留至转储，无销毁） |
| ODI-018 | 上层业务同步校验的调用量级 | 闭环 | 3.1.3（`/_authz` 缓存）+ 7.6（容量） |
| ODI-019 | 安全管理员是否可见第三方接入页 | 闭环 | 评审已定「不可见」，SRS M14 §1 与原型已回写 |
| ODI-020 | SCC 是否需要支持国密 | 闭环 | T-4 / 3.5（本期国际算法，无 SM2） |
| ODI-021 | SCC 的密钥管理与轮换能力 | 失效 | 已被 KMC 体系取代（3.5） |
| ODI-022 | 上层页面与 OMS 同源托管的安全边界 | 转 O-17（已闭环） | 9.1、3.2.7 |
| ODI-023 | 上层应用与 OMS 的证书如何打通 | 闭环 | 3.4.1（共享服务证书，50 年） |
| ODI-024 | 上层应用作为被备份组件的接入边界 | 转 O-18 | 9.1 |
| ODI-025 | 多实例对外暴露方式与域名规划 | 转 O-19 | 9.1 |
| ODI-026 | 转储后是否从主表删除 | 闭环 | R-07、3.3.4（执行主体见 O-11） |
| ODI-027 | SFTP 上传范围 | 闭环 | R-07（单 zip 整包上传） |
| ODI-028 | 保留 10 个的计数口径 | 闭环 | 3.3.4（单 zip，共 10 个） |
| ODI-029 | HMAC 是否链式 | 闭环 | 3.3.4（包级 manifest，不逐条验签） |
| ODI-030 | 密码令牌形态 | 挂起 | 本期不启用 HSM（1.2、3.4） |
| ODI-031 | BCPKCS11 native 库交付 | 挂起 | 同上；启用 HSM 时重开 |
| ODI-032 | 主密钥（KEK）保管与备份分离 | 闭环 | 3.4.4（主密钥与备份分离存放） |
| ODI-033 | 证书口令密文放在哪 | 闭环 | 3.4.3（Secret，主密钥保护） |
| ODI-034 | 瞬时口令文件的残余风险 | 闭环 | 3.4.3（emptyDir tmpfs，已接受） |

---

## 9. 关键配置项

> 只登记**跨域、有默认值、需要评审**的项；完整清单元数据归各 DD 的配置项章节。四类来源优先级：`Secret` > `ConfigMap` > `DB` > `内置默认值`（主文档 3.8.4）。

**对账口径**：旧稿 22 项，删除 4 个与现行设计冲突的项 → 18 项；新增 SMTP 发送周期默认值 → 19 项；再增上游登出开关 → 20 项；再增 CAS 协议版本 → 21 项；再增用户名长度上限 → 22 项；内嵌 token 未新增配置项，维持 **22 项**。废弃项见本节末尾。

| 键 | 默认 | 范围 | 来源 | 生效 | 属主 |
| --- | --- | --- | --- | --- | --- |
| `oms.session.idle-timeout-min` | 10 | 5–120 | DB（会话策略） | 新会话立即，既有会话下次判定 | DD-02 |
| `oms.session.max-per-user` | 10 | 1–50 | DB | 立即（拒绝新登录） | DD-02 |
| `oms.login.fail-threshold` | 5 | 3–5 | DB（账户策略） | 立即 | DD-02 |
| `oms.login.lock-minutes` | 10 | 10–30 | DB | 立即 | DD-02 |
| `oms.pwd.max-age-days` | 90 | 30–999 | DB（密码策略） | 立即 | DD-02 |
| `oms.pwd.history-count` | 5 | 0–5 | DB | 立即 | DD-02 |
| `oms.license.check-interval-min` | 60 | ≥5 | **ConfigMap** | 下一轮 | DD-08 |
| `oms.license.expire-warn-days` | 30 | 1–365 | ConfigMap | 下一轮 | DD-08 |
| `oms.license.metric-warn-percent` | 90 | 50–100 | ConfigMap | 下一轮 | DD-08 |
| `oms.backup.retain-count` | 5 | 1–10 | DB（备份计划） | 下次执行 | DD-06 |
| `oms.cert.expire-warn-days` | 30 | 30–90 | DB（证书） | 立即 | DD-07 |
| `oms.cert.inspect-interval-min` | 60 | ≥5 | ConfigMap | 下一轮 | DD-07 |
| `oms.runlog.package-retain-days` | 30 | ≥7 | ConfigMap | 下一轮 | DD-05 |
| `oms.task.retain-days` | 90 | ≥30 | ConfigMap | 下一轮 | DD-06 |
| `oms.ratelimit.login-per-account` | 5/min | — | ConfigMap | 下一轮 | DD-02 |
| `oms.i18n.default-lang` | zh-CN | — | ConfigMap | 重启（或热加载） | DD-11 |
| `oms.i18n.default-tz` | Asia/Shanghai | — | ConfigMap | 重启 | DD-11 |
| `oms.logo.max-bytes` | 512KB | — | ConfigMap | 立即 | DD-11 |
| `oms.smtp.send-period-min` | 30 | 1–1440 | DB（SMTP 配置） | 保存即生效 | DD-09 |
| `oms.sso.upstream-logout` | global | global / local | ConfigMap | 下一次登出 | DD-03 |
| `oms.sso.cas.protocol` | 2.0 | 2.0 / 3.0 | ConfigMap | 重启（或下一次认证） | DD-03 |
| `oms.account.username-max-len` | 64 | 32–64 | DB（账户策略） | 立即（新建与改名） | DD-02 |

> **已废弃并移除**：`oms.ca.auto-renew-days`（证书不自动续签，主文档 3.4）；`oms.oplog.retain-days`（操作日志保留至转储，主文档 8.7）；`oms.alarm.report.enabled`、`oms.alarm.report.min-level`（当前设计为全级别上报、无总开关，C-04 未裁决前不登记）。

> 启动时校验 DB 中的界面可配项是否落在合法范围，越界拒绝启动（主文档 3.8.4）。

## 10. DD 统一骨架（强制章节）

> 每份 DD 必须按这 12 章组织，缺章不进入评审。**先登记再写正文**：本 DD 新增的表、接口、权限点、错误码、配置项，必须先在附录册对应章节有行，否则 CI 与评审都会打回。

| 序 | 章节 | 内容要求 |
| --- | --- | --- |
| ① | 目标与范围 | 覆盖什么、不覆盖什么、与其他 DD 的边界 |
| ② | 需求来源 | FR 清单（逐条编号与名称）、对应 SRS 的异常规则 |
| ③ | 领域模型与数据设计 | 类图 / ER、**表结构（字段/类型/约束）**、**索引**、枚举引用（只引用附录册 §5） |
| ④ | 接口设计 | **路径、方法、请求/响应报文、字段、错误码、鉴权要求**、幂等键、分页约定 |
| ⑤ | 关键流程 | 时序图、状态机（引用或新增 `FIG-DDnn-*`） |
| ⑥ | 异常与不降级规则 | 逐条对应 SRS 的「异常与规则」表，标注实现位置 |
| ⑦ | 权限点与菜单/按钮映射 | 本 DD 新增/消费的权限点，引用附录册 §6 |
| ⑧ | 配置项 | 本 DD 的 ConfigMap / DB 配置项、默认值、取值范围、生效时机；跨域项登记在本册 §9 |
| ⑨ | 依赖的其他特性 | 依赖的接口与表（与主文档 2.8 一致） |
| ⑩ | 测试要点 | 正向、边界、异常、权限、并发、幂等 |
| ⑪ | 待决问题 | `O-xx` 与本 DD 相关条目的对应 |
| ⑫ | 需求追踪 | FR → 本文章节 → 接口 → 表，双向可查 |

**三条写作约束**：

- **引用而非重定义**：表名与属主以 §3 为准，字段与索引写在 DD；权限点只引用 §6，不另起编码。
- **接口与错误码**：接口标识在 §2 有行，错误码域在 §4 有属主；DD 里补路径、报文与具体编码。
- **跨域依赖**：只引用他域 `api`，表只读；写跨越两个 DD 时，走 outbox（3.3.2），不做分布式事务。

---

## 11. 图清单（随 DD 交付）

> HLD 不再编号出图：跨特性视图以精炼版的内联 mermaid 表达（2.1、2.4、3.x、7.2），部署拓扑并入 7.2。本表只登记**随各 DD 交付**的 29 张，编号按文档命名空间化，避免拆册后撞号。

| 图编号 | 所属 DD | 内容 |
| --- | --- | --- |
| FIG-DD01-ST-01 | DD-01 | 账户状态机 |
| FIG-DD01-CLS-01 | DD-01 | 账户与身份模型类图 |
| FIG-DD02-SEQ-01 | DD-02 | 本地登录（失败锁定/验证码/首登改密/协议） |
| FIG-DD02-SEQ-02 | DD-02 | 会话续期、过期、剔除与失效 |
| FIG-DD02-ST-01 | DD-02 | 会话状态机 |
| FIG-DD03-SEQ-01 | DD-03 | 单点登录（本地会话有效/无效） |
| FIG-DD03-SEQ-02 | DD-03 | 单点登出（SLO 广播与重试） |
| FIG-DD03-SEQ-03 | DD-03 | 级联登录与级联登出 |
| FIG-DD03-SEQ-04 | DD-03 | 外部账号导入 |
| FIG-DD04-CLS-01 | DD-04 | 授权模型类图 |
| FIG-DD04-ACT-01 | DD-04 | 权限判定（能力 × 范围） |
| FIG-DD04-SEQ-01 | DD-04 | 授权变更 → 会话强制过期 |
| FIG-DD05-SEQ-01 | DD-05 | 操作日志上报（失败暂存补报） |
| FIG-DD05-SEQ-02 | DD-05 | 运行日志收集任务 |
| FIG-DD06-CLS-01 | DD-06 | 任务与备份模型 |
| FIG-DD06-ST-01 | DD-06 | 任务状态机 |
| FIG-DD06-SEQ-01 | DD-06 | 备份执行与 SFTP 同步 |
| FIG-DD06-ACT-01 | DD-06 | 数据恢复流程与前置校验 |
| FIG-DD07-SEQ-01 | DD-07 | 证书导入/覆盖与 CSR |
| FIG-DD07-SEQ-02 | DD-07 | CA 签发/续期与巡检 |
| FIG-DD07-ST-01 | DD-07 | 证书状态机 |
| FIG-DD08-ST-01 | DD-08 | License 状态机 |
| FIG-DD08-SEQ-01 | DD-08 | License 导入激活与定时检查 |
| FIG-DD09-CLS-01 | DD-09 | 告警与屏蔽规则模型 |
| FIG-DD09-ST-01 | DD-09 | 告警状态机 |
| FIG-DD09-SEQ-01 | DD-09 | 告警接收 → 判级 → 去重 → 屏蔽 → 清除 |
| FIG-DD09-SEQ-02 | DD-09 | SNMP Trap 上报与重试 |
| FIG-DD10-SEQ-01 | DD-10 | 加解密调用与密钥轮换 |
| FIG-DD11-ACT-01 | DD-11 | 菜单/按钮可见性渲染 |

> 合计 **29 张**。DD 可裁剪，但编号不复用；新增图沿用 `FIG-DD<nn>-<类型>-<序号>`。

---

## 12. PostgreSQL 15 能力登记

> 全局定一次，避免各 DD 各写一套。**新增 PG 专有能力时在本表补一行**，写清等价路径（ADR-022）；不预先维护多套方言脚本。

| 能力 | 用途 | 约定 | 注意事项 |
| --- | --- | --- | --- |
| 部分唯一索引 | 逻辑删除下的名称唯一 | `CREATE UNIQUE INDEX uk_account_name ON account(name) WHERE deleted_at IS NULL` | 所有「名称可复用」的表统一此写法 |
| `NULLS NOT DISTINCT`（PG 15+） | 可空列的唯一约束 | `UNIQUE NULLS NOT DISTINCT (group_id, role_id, scope)` | 旧版本需用 `COALESCE` 表达式索引 |
| `JSONB` | 计量项、可扩展配置、告警详情、outbox 载荷 | `payload jsonb NOT NULL`；查询用 `->>`/`@>`；GIN 索引按需 | 禁止把高频筛选字段塞进 JSONB |
| `ON CONFLICT` | 幂等写入（预置数据、outbox、计数） | `INSERT ... ON CONFLICT (k) DO UPDATE SET ...` | 幂等脚本的核心手段（主文档 7.4） |
| `MERGE`（PG 15+） | 复杂幂等同步 | 资源同步、策略批量更新 | 并发下仍需唯一索引兜底 |
| 声明式分区 | 操作日志、告警 | `PARTITION BY RANGE (occurred_at)`，按月 | 分区键必须在主键中；跨分区唯一约束不可用 |
| `CREATE INDEX CONCURRENTLY` | 大表加索引 | **不能放在事务里**；执行器须识别并单独提交 | 大表索引脚本用文件名后缀标记（如 `__concurrent.sql`） |
| `pg_advisory_lock` | 迁移串行化、任务互斥 | `SELECT pg_advisory_lock(hashtext(?))` | 会话级锁，连接池下须同连接加解锁 |
| `FOR UPDATE SKIP LOCKED` | 任务队列领取 | 主文档 3.6.1 | 高并发下的标准模式 |
| `timestamptz` | 所有时间列 | 主文档 8.3 | 不用 `timestamp` |
| `text` + CHECK | 枚举列 | `status text NOT NULL CHECK (status IN (...))` | 不用 PG 原生 ENUM（改值需 DDL） |
| 行级安全（RLS） | **不使用** | 授权在应用层判定 | RLS 会让 SQL 难以调试，且与「范围下推」重复 |

**数据库可移植性（ADR-022）**：上表能力全部是 PostgreSQL 特性，因此按「**能力登记**」而非「只用标准 SQL」保留可替换性：

| PG 能力 | 其他库的等价路径 | 换库时的工作 |
| --- | --- | --- |
| 部分唯一索引 | MySQL 用「生成列 + 唯一索引」；GaussDB 原生支持 | 改写为等价 DDL |
| `NULLS NOT DISTINCT` | MySQL 8 默认 NULL 不参与唯一；其余库用 `COALESCE` 表达式索引 | 改写为等价 DDL |
| `JSONB` | MySQL `JSON`、GaussDB `jsonb` | 统一经 MyBatis `TypeHandler` 访问，SQL 中不直接写 `jsonb` 函数 |
| `ON CONFLICT` / `MERGE` | MySQL `ON DUPLICATE KEY`、Oracle/GaussDB `MERGE` | 换 `UpsertMapper` 的 SQL 实现 |
| 声明式分区 | MySQL 分区限制多；GaussDB 支持 | 改写分区 DDL；不可用时降级为普通表 + 归档 |
| `CREATE INDEX CONCURRENTLY` | MySQL `ALGORITHM=INPLACE`；Oracle `ONLINE` | 改写索引 DDL |
| `pg_advisory_lock` | MySQL `GET_LOCK`、GaussDB 同类函数 | 换 `DbLock` 端口实现 |
| `FOR UPDATE SKIP LOCKED` | MySQL 8 支持；无支持时用「状态机 + 乐观锁」抢占 | 换任务队列取单 SQL |
| `timestamptz`、`text + CHECK` | 通用 | 无需处理 |

**约定**（只做低成本的部分）：

- 所有 PG 专有能力**集中在少数 Mapper / 端口**后面，业务代码不直接拼这些语法；
- 上表是**登记表**：新增能力补行、写等价路径；
- **不为其他库预先维护方言脚本**——换库时再按本表改写，届时工作量可估算。

---

## 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| V1.15 | 2026-11-11 | C-12 闭环：上层业务改集成 `oms-crypto-client` 薄 SDK；新增密文信封 v1 与「密文算法」枚举；轮换改新增 kid；ADR-024；接口 80、表 48、枚举 29、权限点 58+4、ADR 24、配置 22 |
| V1.16 | 2026-11-12 | 同步主文档 V1.27 的 3.5 重写：按调用路径、密钥、SDK/KMC、信封、轮换、国密、迁移边界组织；FR-CRYP-001 引用扩到 3.5.1–3.5.8；无接口/表/枚举计数变化 |
| V1.17 | 2026-11-19 | 同步主文档 V1.28：新增第 8 个上下层契约 `IF-RES-DEPENDENCIES`（接口 81）与 ADR-025；补资源依赖查询语义 |
| V1.14 | 2026-11-09 | 明确 `clientIp` 取 session 登录 IP，不取客户后端 TCP 源 IP；兼容接口不做 IP 绑定，新增 AR-14 |
| V1.13 | 2026-11-09 | 按客户实际场景重写 3.2.7：删除 CAS 前提与早期误设的模式/改进项、预留接口/枚举/配置；明确 `postMessage` 广播 `X-Auth-Token`，客户后端 header 调 `temporary/session` 与 `token/session`；接口 80、枚举 28、配置 22 |
| V1.12 | 2026-11-09 | O-20 成功路径闭环：`temporary/session` header `X-Auth-Token` 无 body 返回 `{token}`；`token/session` header + body token 返回 4 字段裸 JSON；一次性 60 秒；错误响应暂不定义 |
| V1.11 | 2026-11-09 | 确认旧版 token 响应仅 4 字段：`id`=用户 ID、`userName`、`roleName`、`clientIp`（小写）；`roleName` 取用户组关联角色；O-20 剩余调用方鉴权、roleName 旧 code 映射、token TTL 与真实报文 |
| V1.10 | 2026-11-09 | 按客户对接文档更正：`temporary/session` 获取一次性 token，`token/session` 解析；没有 `/internal`；不再假设 header==body；登记 `id` / `ClientIP` / 响应字段超集冲突；O-20 部分回收 |
| V1.9 | 2026-11-09 | （已被 V1.10 按客户文档更正）O-20 报文与鉴权回收：成功 `code=0` / 200；header token 无效 401 `04040183`；body token 查不到 500 `04050003`；调用方 `X-Auth-Token` 与 body.token 相同；`/internal` 被 InternalFilter 拦截；剩余实际调用链路、角色 / IP、`roleName` / 时间 / TTL |
| V1.8 | 2026-11-09 | （已被 V1.10 更正）O-20 部分回收：补旧底座 token 反查接口的路径、`TokenRequest`、`SessionVo`、`04040183`；明确旧实现按 Redis `token_<hash>_*_*` 查会话、不验 JWT；剩余 `ResultVo`、调用方鉴权、`roleName` / 时间字段 / token TTL |
| V1.7 | 2026-11-09 | 同步内嵌外部应用：新增 3.2.7 与 7.3 的信任边界；`postMessage` 广播 `X-Auth-Token`，客户后端换取一次性 token；O-17 闭环、O-20 登记；新增 `external_app` 表、2 个接口、2 个权限点、ADR-023、AR-12/AR-13、W-11；接口 78→80、表 47→48、枚举 28、权限点 56→58、ADR 22→23、配置 22 |
| V1.1 | 2026-11-03 | P2 完成：新增 §8.7 旧稿 ODI 处置（34 条，8 条转 O-12…O-19）、§10 DD 骨架（12 章）、§11 图清单（29 张）、§12 PostgreSQL 能力登记（12 项 + 9 条等价路径）；8.3 待决输入扩到 O-19；P4：旧稿删除，来源行改为「已删除」；配套精炼版 V1.12 |
| V1.2 | 2026-11-03 | 同步需求 M18 V0.3：FR-CRYP-001 由「SCC 加解密」更名「KMC 加解密」；C-12（上层业务接口 vs SDK 集成）仍待裁决 |
| V1.3 | 2026-11-05 | 同步 SMTP 邮件通知（FR-3RD-004 / FR-ALM-007）：追踪矩阵 79 条（覆盖 42）、接口 77（+`IF-INT-SMTP`）、表 47（+`smtp_config`）、权限点 56（+`fn.integration.smtp.manage`）、配置项 19（+`oms.smtp.send-period-min`） |
| V1.4 | 2026-11-05 | 同步 CAS 登出定案：O-02 收窄为身份属性映射；新增 `oms.sso.upstream-logout`（默认 global，可配 local），配置项 19→20 |
| V1.5 | 2026-11-05 | 上游 CAS 兼容 2.0 / 3.0：O-02 闭环；新增 `oms.sso.cas.protocol`（默认 2.0），配置项 20→21 |
| V1.6 | 2026-11-05 | 备份组件改为可选 + 注册制：新增 `IF-BACKUP-EXEC`（契约六→七，接口 77→78）；O-04 闭环；O-01/G-02 随 License 暂挂；O-15 闭环；G-03 已补（3.2.6），配置项 21→22 |
| V1.0 | 2026-11-03 | 清单齐备：接口 76、表 46、错误码域、枚举 28、权限点 55 fn + 4 cap、ADR 22、配置项 18；按主文档 V1.10 对账（删 1 增 3 接口、增 2 表、改角色来源、删哨兵点、8 条 ADR 状态标注、删 4 个配置项） |
| V0.10 | 2026-10-30 | 补记两项落地决策（旧产物卷保留、admin_group 条件式迁移）；主文档 V0.98 澄清 `builtin_locked` 边界 |
| V0.9 | 2026-10-30 | `OMS-MIG-001` V0.1 建册；MO-20…MO-22 登记（ESN 存放位置、历史数据量、日志 user_id 语义） |
| V0.8 | 2026-10-30 | MO-15…MO-19 全部定稿：ESN 沿用、历史日志与告警迁入、校验文件用 `.sha`、全面去 Nacos、`root` 保留不挂载 |
| V0.7 | 2026-10-30 | MO-15…MO-19 补登记（ESN/License、历史日志、校验格式、去 Nacos、root 用途）；8.6 补密钥体系收敛 |
| V0.6 | 2026-10-30 | MO-13 改为两场景通用体系：新增 `oms` 用户承载新密文，`root` 降为保留不挂载；Secret 复刻改名为 `kmc-<user>`（同步主文档 V0.96） |
| V0.5 | 2026-10-30 | MO-13 定稿（KSUser 由 9–10 把收敛为常驻 3 把）；`consul` 下线前提是全面去 Nacos |
| V0.4 | 2026-10-27 | 新增 8.5 迁移侧待决（MO，含编号撞车说明）、8.6 已落地的设计变更 |
| V0.3 | 2026-10-27 | 新增第 8 章遗留问题台账：设计冲突 12、设计缺口 4、待决输入 11、需求回写索引 |
| V0.2 | 2026-10-27 | 同步主文档 V0.93：C-06 / C-07 / C-09 / C-10 标记为已闭环 |
| V0.1 | 2026-10-27 | 建册：完成第 1 章需求追踪矩阵：77 条全覆盖（覆盖 40 / DD 承接 15 / 冲突 15 / 缺失 7），第 2–7 章占位 |
