# 变更日志

后端 Maven 制品与前端 npm 包使用同一语义版本。1.0 之前的次版本可包含不兼容变更，升级前请检查本节。

## 0.3.0（未发布）

- [后台业务页面规范](docs/standards/sub-app.md#后台业务页面的适用范围)明确四档文字用途、标签页与筛选及视图切换的选择依据，以及表单聚焦、字段报错、提交中和保存失败的验收条件。新页面及结构性改动直接执行，已有页面随相关区域调整对齐。平台内部增加[角色管理图例](docs/agents/frontend-design.md#租户端角色管理图例)。

## 0.2.0（2026-11-17）

- 新增 0.2.0 集中升级清单与本地/CI 统一入口，顺序验证实际发布旧服务、Sub-App、storage 和历史未发布 IO；Template smoke 验证 job 只读 Maven 包，失败保留脱敏诊断，原四个发布质量门继续生效。规范副本和两套脚手架增加升级文档指针，未新增编码规则、默认依赖或配置。发布准备在隔离版本树固定真实 0.2.0 制品，开发分支继续 SNAPSHOT；两个业务试点独立验收，目标仓库只读复验另行执行。

### 变更

- 修复前端质量门误收录真实模板独立宿主用例：普通 mock E2E 保留原有用例，真实独立宿主继续由模板质量门的专用配置执行。
- Sub-App 升级样例在改写依赖后显式更新锁文件，避免 CI 默认冻结锁文件而拒绝执行升级；正常工程的 frozen 安装门禁保持原样。

- 增加[storage 0.2.0 升级清单](docs/upgrades/storage-0.2.0.md)和真实发布 0.1.0 独立文件验收：保留旧文件、业务引用及迁移，按实际结构补用途/保留期增量，仅凭可信业务关联归类，未知文件继续拒绝普通用途下载；不增加编码规则、默认 starter 能力或升级运行时接口。

- 增加[历史 IO 工程升级清单](docs/upgrades/io-0.2.0.md)与独立验收入口：以可核对历史源码构建未发布基线，保留任务、业务数据、文件和已执行迁移，按实际结构追加快照/回滚及所需存储迁移；明确不存在已发布 IO 0.1.0，不新增编码规则、默认 starter 依赖或升级专用运行时接口。

- 增加 Business Service `0.1.0 → 0.2.0` 升级清单及真实发布制品消费入口：保留旧 V1—V7、业务实现/配置/版本，追加死信表与历史表字段注释，在同一隔离数据库通过旧/新服务 HTTP 验证数据及权限。明确合并 Ops/Validation、检查插件、Wrapper、测试骨架和规范副本；不新增编码规则或默认可选能力。
- 新增已发布 0.1.0 Sub-App 的固定升级验证入口及[前端升级清单](docs/upgrading-sub-app-v020.md)：消费真实 SDK/UI/kit 包、合入候选配套依赖和检查配置，保留业务页面、路由、版本与构建覆盖项，分别在真实 Shell 与独立宿主验证统一接口入口和主题。未新增页面设计规则或默认依赖，不自动改写业务工程。

- 新建工程的模板冒烟改为实际加载仓库外生成 Sub-App，分别验证配套 Shell 和独立开发宿主的真实 IAM/网关订单读取、权限及租户边界；新 archetype 的订单菜单路径由 `overview` 对齐 kit 默认路由 `home`，菜单编码不变，已有业务工程保留自有路由并核对 Manifest。生成提示、接入说明同步说明默认路由、CORS 与独立宿主登录回调源约束；默认 starter 不增加 IO/storage。
- 修复本地 SNAPSHOT 发布的版本校验参数顺序。新增固定候选构建与复用入口：留存 Maven 仓库、npm tarballs、源码提交/版本及 SHA-256 清单，后续消费先核对摘要，再重建绑定本机随机端口的临时 npm registry；不向目标制品仓库上传。

- 平台、租户 Shell、登录等入口与示例 Sub-App 统一为靛蓝 `#4F46E5` + Slate 浅色主题，三个 favicon 同步品牌色。默认配色集中在共享 UI，宿主调用 `applyTheme()` 并载入 `@crane199709/ui/theme.css`；保留 `light-*` 的混白语义，实心主按钮悬停改用主色混黑 10%，按下沿用混黑 20%，确保白字可读。成功、警告、危险不变，未新增深色模式、产品切色或租户自定义主题。
- 主题契约保留全部 token 名称与三层归属，布局尺寸、间距、字号、圆角不变；ADR-0029 与前端规范明确默认配色允许在说明变化并完成视觉验收后统一演进。Sub-App 规范、sub-app-kit 生成说明及规范分发、后端 archetype 配套指引和业务服务接入指南同步。独立开发宿主实际消费既有页面底色、内容面和正文色 token，保持原布局与业务页隔离边界。已有 Sub-App 在 Shell 继承宿主主题；升级步骤区分 Shell 部署与独立开发，后者须对齐配套 SDK/UI/kit 和共享依赖精确版本，重新安装、构建与启动验收，再从同版本 kit 临时工程复制规范并合入生成说明。写死的颜色不会自动变更，不自动重新生成或发布仓库外工程。

- Platform V10 增加 AI 每日累计用量投影：复用 forge-tenant 接收按版本幂等快照，校验租户信封、真实租户与业务时区；现有租户详情提供受 tenant:read 和 Data Policy 保护的月份只读查看，区分已知 Token、估计占额和未回报。Platform 现在要求配置 forge.business-zone，沿用共享 forge-common 配置；无需更新 SDK 或新增权限。见 docs/ai-usage.md。

- 表格密度统一为 40px 行高、正文 14px：`el-table` 单元格上下内边距改用 `--forge-space-2`（各 8px）并固定行高，规则由租户 Shell、运营端 Shell 与 sub-app-kit 开发宿主写入，Sub-App 页面不再逐表调整；行内状态标签统一 `size="small"`，避免默认 24px 标签把行撑到 41px。任务运行的「最近一次运行」由状态与时间两行改为单行并加溢出提示，平台任务页行高回到 40px。`docs/standards/sub-app.md` 的样式一节补「密度」小节并随 sub-app-kit 模板发布；`forge-service-archetype` 与 `docs/business-service-guide.md` 无前端设计章节，本次无需同步。

- `@crane199709/ui` 新增统一空状态组件 `EmptyState`（可选图标、必填标题、可选描述、默认插槽放主操作，不做按场景拆分的变体）；`ListPage` 的 `emptyText` 改为内部渲染该组件，调用方不需要改；租户端工作台三张卡、字典变更历史与运营端身份查询改用该组件，工作台空态给出进入对应列表的入口。三个应用新增极简 SVG favicon（主色块 + 产品名首字母），替换空占位图标。`docs/standards/sub-app.md` 新增「空状态」一节，说明组件用法与空数据、无结果、加载失败三者的区别，并随 sub-app-kit 模板发布；favicon 无自动化覆盖，需人工确认标签页显示。

- Shell 侧边菜单打通 Resource Manifest 的 `icon` 字段：`@crane199709/ui` 新增 `resolveMenuIcon`（白名单、kebab-case/PascalCase 归一化、未命中回退默认图标），菜单项与导航条目透传图标，租户端与运营端内置页补齐图标，导航布局编辑器改用同一白名单；`@crane199709/ui` 新增 `@element-plus/icons-vue` 依赖。`docs/standards/sub-app.md` 新增「图标」一节并随 sub-app-kit 模板发布；后端清单、下发与校验不变。`forge-service-archetype` 与 `docs/business-service-guide.md` 无前端设计章节，本次无需同步。

- 平台 Plan 增加可空的每月 `tokenQuota`，正整数或不限，V9 只追加字段；套餐 API、运营页与 `TenantPlanChanged` 同步支持，旧消息与旧构造器保持兼容。权限动作策略增加 `use`、`publish`、`rollback`，业务规范、Sub-App 规范、archetype/sub-app-kit 提示及接入指南同步使用、发布、回滚分别授权规则；AI 审计沿用 operation 分类并明确不记录内容与凭据。新增 Maven SDK 快照发布与每日仓库外契约消费工作流。

- 文件治理在每批事务内先锁定候选再批量检查引用并失效/删除；业务绑定在同一可写事务内先 `get(purpose, id)` 再写引用，避免成功绑定后被旧无引用结果失效。只读事务的 get 保持普通读取，completeUpload 的配额拒绝继续独立提交。业务规范、archetype 与 sub-app-kit 模板及接入指南同步这条绑定规则和数据库查询超时要求；demo 引用查询设置 3 秒超时。

- demo-service 的 `order-attachment` 用途声明 30 天保留期，新增真实上传、到期、七天宽限与配额释放验收；接入指南同步示例，明确有引用附件继续保留、IO/历史未覆盖用途安全跳过及 `HELD` 仅预留。未新增前端页面。

- `forge-sdk-storage` 新增每小时按 Tenant 执行的 `forge-storage-retention` 任务，按用途与稳定游标批量检查引用，到期失效、七天后物理删除；包含永久用途主动删除、未确认上传与 `PURGE_PENDING` 重试，S3 成功前保留记录和配额。purge 与 restore/extend 共用行锁，上传 URL 有效期内保留对象并核对租户/服务 key。新增 expire/purge/retentionExtend 的实际变更审计，沿用提交后独立 Outbox 契约。storage 直接引入 audit/scheduling，依赖白名单、业务规范、接入指南与 archetype/sub-app-kit 提示同步 MQ、Redis 和 IAM 目录必配项；默认脚手架不启用 storage。

- `forge-sdk-storage` 增加按用途显式覆盖的批量 `FileReferenceChecker` SPI 与安全检查入口；缺覆盖、异常、超时和不合法结果均跳过并告警。批量大小与总检查超时可配置，异步检查显式传播租户，工作线程最多两个且不排队。demo 附件实现包含逻辑删除行的引用查询；业务规范新增该查询包含 deleted、保留租户/RLS、不受成员 Data Policy 缩窄的窄例外。接入指南、根/archetype AGENTS 与 sub-app-kit 配套后端说明同步；默认脚手架不引入可选 storage/IO 表或配置。

- `forge-sdk-storage` 的 `StoragePurpose` 增加可选 `retentionDays`（必须大于零），四参用途与存量文件继续永久保留；文件登记增加保留截止与实际失效时间，生命周期支持失效与待删除。`ObjectStorage.delete` 改为先标记失效，七天宽限内保留 S3 与配额；失效后禁止新的读取与下载签名。已有 storage 服务新增迁移复制 `upgrade-retention.sql`（demo V18），不修改历史迁移。通用业务规范、接入指南与脚手架可选 storage 提示同步；默认 archetype/sub-app-kit 不启用 storage。

- `forge-sdk-io` 增加逐记录回滚执行与到期清理：数据库任务锁串行化重复调用，业务行与快照锁内重查，恢复和成功标记同事务，失败/中断可重试；默认冲突零恢复，显式跳过才处理其余记录。任务保留原导入状态并追加回滚结果与计数，独立审计 `io.importRollback` 按逐记录事务提交记录实际三项计数，拒绝/无操作调用另记零计数事件，外层中断不撤销已提交恢复的审计；90 天默认可配，正常及停用租户到期均清空旧值，保留任务历史与中断前已提交的恢复统计。Demo 新增独立权限的执行接口，冲突/不可用返回 409；已有服务新增迁移复制 `upgrade-import-rollback-execution.sql`（V17），新服务使用当前 `schema.sql`。通用业务规范、接入指南与 archetype 可选 IO 模板提示同步，默认 archetype/sub-app-kit 未启用 IO，不新增可选表、配置或页面。

- `forge-sdk-io` 新增 `ImportRollbacks` 只读冲突预览：按当前数据权限核对修改标记、按实际覆盖先后识别同模型同记录的后续导入，报告只含主键、原因和数量；冲突默认阻断，过期或无快照明确不可回滚。执行方须在业务行锁与同一事务内调用公开 `check` 重查，预览不能作为写入许可。已有 IO 服务新增迁移复制 `upgrade-import-rollback-preview.sql`（demo V16），新服务复制当前 `schema.sql`。Demo 新增独立 `order:importRollback` 与预览接口，清单升 9，保持本人任务访问边界。通用业务规范、archetype 可选 IO 接入提示与指南同步；默认 archetype/sub-app-kit 不使用 IO，不引入可选表、配置或页面。

- `forge-sdk-io` 覆盖导入确认支持 `ImportWriter`：同一事务内先保存实际覆盖字段旧值，再写入并登记写后修改标记；新增行无快照，失败共同回滚。任务新增持久导入模型与快照可用元数据，默认保留期 `forge.io.backup-retention=90d`，快照纳入租户删除清理。已有 IO 服务新增迁移复制 `upgrade-import-backup.sql`（demo V15），新服务复制当前 `schema.sql`。通用业务规范与接入指南同步补充快照写入器、迁移及模型路由约定；默认 archetype 与 sub-app-kit 不使用 IO，不添加可选能力所需的表或依赖。

- Java 的 `if`、`else`、`for`、`while`、`do-while` 语句体一律使用大括号（含单条语句与空循环体）。`forge-dependencies` 在 `validate` 阶段自动运行 Checkstyle `NeedBraces`，覆盖生产与测试代码，违规即失败；平台、SDK 与 archetype 生成的业务服务共用内联规则。同步根与业务服务模板的 `AGENTS.md`、业务服务编码规范、平台内部规范、接入指南，以及 Sub-App 规范与模板中的配套后端说明。已有服务升级父 POM 后须补齐大括号，并更新规范副本与 `AGENTS.md`；前端检查规则不变。
- 字段脱敏与权限目录、SDK 依赖门禁集成：将可选日志适配 `ch.qos.logback:logback-classic` 纳入 Security 模块直接依赖白名单，按独立授权和审计用途登记 `viewRaw` 动作，权限目录随当前源码更新；保留所有原有中间件禁用与白名单约束。

- `forge-dependencies` 新增 `validate` 阶段的中间件直引门禁，禁止 Spring Data Redis、Redisson、Lettuce、Jedis、RocketMQ/Nacos 原生客户端与 XXL-JOB；Boot Redis、Spring Cloud Nacos 及 Forge MQ / Scheduling starter 入口保留，传递依赖不受影响。仅 SDK MQ 与 Reference Data 按需显式豁免，平台三个服务与其他 SDK 模块继续受约束。业务服务规范新增「中间件依赖入口」，archetype、sub-app-kit 配套规范与接入指南同步。已有业务工程升级父 POM 后自动启用；直引原生客户端的工程先改用相应 starter，再按 CHANGELOG 重新复制 `docs/standards/`。

- 在线敏感字段接入统一 Jackson 3 模块，按注解与 IAM Manifest 路径/分级匹配，嵌套对象、集合与 null 都校验规则；整个 JSON 响应由实际转换器完成并缓冲后发送，保留其视图、过滤器、声明类型与 writer 定制，末尾字段失败也返回完整 500。demo 清单升 8，增加在线/Excel/日志共用的敏感字段示例，以及独立授权并审计的原文查看。新增 ArchUnit 规则拒绝业务自有在线 serializer 与常见手写掩码，普通字符串格式化仍允许；`docs/standards/`、archetype 配置提示、sub-app-kit 生成规则、业务接入指南及 E2E 配置同步。

- `ExcelIo.export` 按敏感列登记路径复用统一引擎，每任务一次不可变快照，零行也预检缺规则与 L4，失败以 `io.maskingFailed` 结束且不上传结果文件，导出成功与失败审计均省略可能含原文的查询摘要。`forge-sdk-security` 在 Boot 日志初始化前登记本地声明与 Logback `%m`/`%msg`/`%message`/`%kvp` converter，支持命名占位参数、结构化 key/value 与 `SensitiveLogValue.of`；包装对象字符串化始终安全。日志按事件 MDC 读取租户，独立一秒有效快照异步刷新，首次、过期、不可用或失败时丢值并写非递归 status 告警；不阻断业务，关闭应用释放线程和运行时。新增业务规范「敏感字段导出与日志」，同步 archetype、sub-app-kit 生成规则、子应用规范与服务指南；旧服务不新增必配项，SDK API 随未发布 `0.2.0-SNAPSHOT` 发布。

- Shell 新增租户端与运营端数据安全页面，IAM 新增数据安全：平台固定 L1–L4（L4 禁止导出）、九种预置策略规则及 CRUD/预览，租户可为 Manifest 敏感字段选择或恢复规则；按租户覆盖 > 字段默认 > 分级默认解析。新增独立读/管理权限码并升级 IAM 清单版本，规则和登记变更写不含原文的审计；强制租户 RLS 与全租户引用检查、统一事务锁防止并发删除被引用规则。`forge-sdk-security` 新增无缓存 IAM HTTP 策略提供方；业务规范新增可选运行时配置：显式启用 `forge.field-masking.enabled=true` 时必须提供 `iam-uri` 与 `token`，旧服务不新增必配项。archetype 配置说明、sub-app-kit 生成说明与配套规范、业务服务指南同步，前端不得持有服务凭证。API 随未发布 `0.2.0-SNAPSHOT` 发布。

- `forge-sdk-security` 新增固定 `MaskingRule`、纯 `MaskingEngine.validate/apply/preview`、安全预览结果与通道共用的生效字段策略端口。九种策略统一按 Unicode 码点保留字符，严格拒绝未知策略和无关参数；固定保留范围覆盖短值时全部掩码，`keepFirst` 保留整值及所有非空未改变结果失败，异常不包含原文。新增 API 保持现有调用兼容，随当前未发布 `0.2.0-SNAPSHOT` 发布；未新增配置、业务编码规则或脚手架必需项。

- Resource Manifest 新增可选 `sensitiveFields`（路径、L1–L4 分级、可选默认规则），SDK 提供 `@SensitiveField` 并在 CLI/启动生成时合并字段与 getter 声明，上报前再次校验；重复路径、非法路径与分级拒绝。业务规范新增「敏感字段登记」，声明变化须升 `forge.manifest.version`；空声明保持旧清单内容兼容，不增加必配项。archetype 带空声明与版本提示，sub-app-kit 配套规范新增服务端脱敏值展示规则，生成的 AGENTS 摘要与服务接入指南同步。SDK 保持当前 `0.2.0-SNAPSHOT` 开发版本。

- **破坏性**：IAM、Platform、Demo 服务端统一使用 `FORGE_OPS_TOKEN`，Platform/Demo 的清单及 IAM 目录访问统一使用 `FORGE_MANIFEST_TOKEN`，移除本地静态默认凭证。Platform 不再内置服务令牌列表，完整映射通过专属 `forge-platform.yaml` 提供。新增独立服务环境文件与映射样例；本地启动、隔离 E2E、业务服务规范、archetype、sub-app-kit 配套规范、中英文 README 同步。既有环境须保留原值迁移到各服务私有文件，不能共用通用变量文件；IAM 已弃用的静态引导 Map 仍保留兼容。

- SDK Manifest 上报改为异步初次 + 三次退避重试，之后每五分钟最多补报十二次，成功/关闭即停止；增加结构化失败分类及独立 Ops Token 保护的 `/internal/onboarding-status`。平台新增 `platform:onboarding:read` 与只读“服务接入诊断”：读取 Nacos 客户端配置、lb 实例状态及真实网关 OpenAPI 身份证据；新增必配网关 origin，应用配置与隔离 E2E 地址同步。SDK OpenAPI 输出 `x-forge-service`。`docs/standards/business-service.md` 新增启动上报与内部状态规则：Servlet 服务引入 manifest 也须配置独立 Ops Token（包括关闭上报时），脚手架已具备该配置；服务指南与 archetype 状态说明同步，archetype 构建携带更新后的业务服务规范。前端设计规则不变。
- 平台控制台新增服务凭证登记、一次性环境变量片段复制、平滑轮换引导与立即停用；新增 `platform:service-credential:manage`。平台经独立 IAM Ops Token 和服务发现访问内部管理接口，操作人从验证后的 Operator 上下文提供，IAM 统一记录生命周期审计。凭证业务错误码统一为 `service-credential.*`。

- **破坏性**：前端 SDK `api()` / `page()` 强制添加浏览器 `/api` 入口；Shell 开发 Vite、生产 Nginx 与 sub-app-kit 独立宿主固定代理 `/api`（剥离入口段）与 `/iam`（认证透传）。移除 `FORGE_API_PREFIXES` 与 `apiPrefixes`，不保留逐服务前缀兼容代理。升级时配套部署 Shell、SDK、sub-app-kit，已生成 Sub-App 删除 `apiPrefixes`；业务源码路径、网关路由、认证路径与 Cookie 语义保持原样。`docs/standards/sub-app.md` 新增「接口入口」，`business-service.md` 补充浏览器与直连网关路径区别；两套脚手架随构建携带新规范，Sub-App 模板与视觉用例同步。新增服务前端代理改动为 0 处。
- IAM 服务凭证改为数据库管理状态：支持同服务多凭证、逐条立即停用及原子紧急轮换，库内只存 SHA-256 摘要，生命周期与受限流保护的认证失败写 Platform Realm 审计；内部认证每请求查库，数据库不可用返回 503。`forge.iam.manifest.tokens` 降级为可空且已弃用的静态引导通道，移除应用自带默认凭证，已有本地环境需登记凭证或显式提供引导值。接入清单、服务指南和 archetype 的 `FORGE_MANIFEST_TOKEN` 说明同步更新；业务服务配置键不变。

- 发布后源码立即进入下一个 `-SNAPSHOT` 开发版本，同一正式版本号只对应一份发布内容：`version.py set` 接受 `-SNAPSHOT`，新增 `version.py dev` 由分支 CI（Backend quality）检查源码处于统一的 SNAPSHOT 版本；`check` 与正式发布仍拒绝 SNAPSHOT，只有 `publish.sh local`（模板冒烟）以 `--allow-snapshot` 部署当前源码到临时仓库。版本同步范围新增 `@crane199709/sdk` 的 `sdkRuntime` 版本。当前源码为 `0.2.0-SNAPSHOT`。
- 后端版本只维护在 `backend/.mvn/maven.config` 的 `revision`：POM 中的 Forge 坐标与 `forge.version` 改为 `${revision}`，由 `flatten-maven-plugin` 在安装与发布时解析为实际版本；发布的制品坐标不变，仓库外工程无需调整。
- archetype 生成的主类名由 `serviceName` 派生（`orders-service` → `OrdersApplication`），不再固定为 `DemoApplication`。
- archetype 生成的工程自带 Maven Wrapper（与平台仓库同一份，`mvnw` 可执行），`AGENTS.md` 与接入指南的命令统一为 `./mvnw`。
- archetype 迁移由八个演进版本合并为两份：`V1__forge_sdk.sql`（SDK 必需表）与 `V2__example_orders.sql`（示例业务表，删除示例时整体删除）。表结构与原八个迁移执行后的结果一致。
- `forge-create-sub-app` 在仓库外生成时提示 `pnpm dev` / `pnpm build`；只有 `--workspace` 模式提示 `pnpm --filter`。
- Sub-App 脚手架按应用编码和端口新增 `pnpm start:<应用编码>`：先构建，再以 `127.0.0.1:<端口>` 预览，供租户 Shell 加载；生成后的命令提示、`AGENTS.md` 与接入指南同步说明。已生成工程需自行将 `"start:<应用编码>": "pnpm build && pnpm preview --host 127.0.0.1 --port <端口>"` 加入 `package.json` 的 `scripts`。
- 规范 `business-service.md`「禁止」一节的 JDBC 规则新增例外：代 Tenant 连接不属于平台的外部数据库时可用原生 JDBC。`ForgeArchitectureTest` 新增可覆盖的 `externalJdbcClasses()`，`ForgeArchitectureRules` 新增 `persistence(Set<String>)`，只对列出的类（含内部类）放开 JDBC 依赖检查，SQL 注解、字符串 Wrapper 与 SQL 片段限制不变。已生成的工程如需此例外，重新复制 `docs/standards/` 并在 `ArchitectureTest` 中覆盖该方法。
- 脚手架带入代码格式化：Spotless 规则从 `forge-parent` 移入 `forge-dependencies` 的 pluginManagement（平台仓库生效配置不变），archetype 生成的工程声明 Spotless 插件并带 `spotless-xml.prefs`，`verify` 末尾检查格式；`forge-create-sub-app` 生成的工程复制平台的 `.prettierrc.json`，新增 `prettier` 依赖与 `pnpm format` / `pnpm format:check` 脚本，`.prettierignore` 排除 `docs/standards/`。模板已按默认示例排版，包名或应用编码较长时生成后执行一次 `./mvnw spotless:apply` / `pnpm format`。规范 `business-service.md` 与 `sub-app.md` 各新增「代码格式」一节。已生成的工程如需接入：后端在 POM `build/plugins` 加 `com.diffplug.spotless:spotless-maven-plugin`（不写版本与配置）并从新生成的工程复制 `spotless-xml.prefs`，执行一次 `./mvnw spotless:apply`；前端复制 `.prettierrc.json`、`.prettierignore`，合入 `prettier` 依赖与两个脚本后执行 `pnpm format`；两者都重新复制 `docs/standards/`。
- 已生成的工程：主类名、Wrapper 可按需自行调整或从新生成的临时工程复制；**不要**把合并后的迁移复制进已执行过旧迁移的工程，Flyway 历史以已执行的版本为准。

## 0.1.0

### 新增

- 脚手架带入规范：archetype 生成的 Business Service 与 `forge-create-sub-app` 生成的 Sub-App 新增 `AGENTS.md`（规则摘要、构建 / 测试 / lint 命令）和 `docs/standards/`（`business-service.md` 或 `sub-app.md`，头部注明平台版本）。规范只在平台仓库 `docs/standards/` 维护一份，生成时复制。
- archetype 模板请求体补 `@Valid` 校验，`business-service.md`「接口格式」新增规则：请求体加 `@Valid`，违反约束由 SDK 返回 400 `request.invalid`；`SchemaCommentTest` 检查 POM 中每个 SDK starter 自带 `schema.sql` 的表都已迁移。
- Sub-App 模板首页改为 `PageHeader → PageToolbar → ListPage` 列表原型，字段与工具栏排序只用 archetype 订单接口提供的字段和可排序字段；新增导出 `@crane199709/sub-app-kit/stylelint`，生成工程带 `pnpm lint:style`（接入 `build`）与 `playwright.visual.config.ts`、`e2e/visual/` 示例视觉用例（不带基线截图，首次运行 `pnpm test:visual:update` 生成并提交）。模板冒烟增加 `pnpm lint:style`，视觉测试不进冒烟。
- 已生成的工程不会自动更新，按需从新版本复制：用同版本 archetype 或 `forge-create-sub-app` 生成一个临时工程，把其中的 `AGENTS.md`、`docs/standards/` 复制到本工程（`AGENTS.md` 中的服务名、命令按本工程调整）。后端另把临时工程 `SchemaCommentTest` 与 `SchemaCommentMapper`（含 XML）的 SDK 表检查合入，并在 POM 加 `spring-boot-starter-validation`、请求体加 `@Valid`；前端另合入 `package.json` 的 `lint:style`、`test:visual`、`test:visual:update` 脚本及 `stylelint`、`postcss-html`、`@playwright/test` 依赖，复制 `stylelint.config.mjs`、`playwright.visual.config.ts` 与 `e2e/visual/`。以后通用规范有改动时，本节写明改了哪些规则，届时重新复制 `docs/standards/`。

- SDK 导入校验成功后进入 `AWAITING_CONFIRM`，显示将写入的行数；提交人通过 `ExcelIo.confirmImport` 确认后，任意实例从持久源文件完整重新校验并事务写入，失败提供新错误报告且零写入。待确认不占队列、不判中断，24 小时后失败并清理源文件。

- 对象存储支持 `StoragePurpose`：服务声明扩展名、大小与下载时长，SDK 统一校验并记录用途；IO 源文件、结果与订单附件分别限定用途，上传拒绝原因沿用前端 `userTip` 展示。

- SDK 新增资源恢复的共享错误码和中英文提示，`ListPage` 可选已删除视图及恢复事件；Business Service 接入指南补充恢复规则与验证要求。
- 角色、部门、岗位和 demo 订单支持查看已删除记录并恢复：保留角色配置，部门按当前父路径恢复，沿用原管理权限、租户与数据权限，以及现有唯一性规则。

- IAM 新增共享 Todo 状态索引与当前成员分页查询：按业务发生时间抵御重复、乱序事件，实时按数据库角色权限与 Plan 裁剪；demo-service 创建订单开启待办，关单、删单及超时关闭同步结束待办。
- IAM 新增按月分区的 Notification 收件箱，支持创建时 Permission 收件快照、分页、已读与未读计数，按 180 天整月清理；demo 订单创建事务发送真实站内通知。

- 新增 `forge-sdk-notification`：在业务事务内发送 Notification、开启和关闭 Todo，提供目标、站内链接与发生时间事件契约；经既有 Outbox 投递到 `forge-notification`，无需新增 SDK 表。

- 平台控制台新增任务运行入口，按服务查看规则、最近运行和问题运行；支持确认后手动触发与失败租户单独重跑，并提示历史留存边界、失败明细上限及运行冲突。

- 支持 Operator 按服务查看任务声明、调度规则和最近运行，异步手动触发或单租户重跑；复用运维令牌通道与读/管理权限，平台记录成功/失败审计。
- 定时任务自动在 Redis 保留最近运行与最近非成功运行，提供 `TaskRunHistory` 查询；记录租户结果、有界失败明细和安全错误摘要，并识别崩溃/失锁后的中断，无需数据库迁移。

- 新增 `forge-sdk-ops` 独立令牌运维通道，平台从 IAM 服务目录经负载均衡调用，并按服务标记运维能力可用状态。
- Dead Event 支持按服务分页查询、填写原因后直接重放或放弃；平台校验运维权限并记录成功/失败审计，接口只返回元数据。SDK 自动清理处置超过 90 天的记录，并随租户最终删除清理其死信。
- MQ 消费重试耗尽时独立事务捕获 Dead Event，按消费组与事件 ID 幂等保存；增加死信新增计数与 Outbox 未发送积压指标。已有服务升级时须添加 `forge_dead_event` 迁移，并保证 RocketMQ 消费组重试次数不小于 `forge.mq.max-delivery-attempts`（默认 16）。

- 首次交付 Forge BOM、按能力拆分的 SDK starter 与共享架构规则，Java 模块附带源码包。
- 发布 `@crane199709/sdk`、`@crane199709/ui`、`@crane199709/sub-app-kit`；提供类型声明与编译后的 CLI。
- 提供统一版本命令、标签发布质量门和临时 Maven/npm 仓库消费自检。
- 提供 Business Service archetype、接入指南和可在仓库外运行的 Sub-App 生成器；BOM 的 SDK 版本独立于业务工程版本。
- 提供四个后端服务与两个 Shell 的镜像构建入口，以及从临时发布到仓库外生成、启动和权限校验的模板冒烟质量门。

### 不兼容变更

- 前端 `IoTaskApi.list(page)` 现在接收从 1 开始的页码并返回 SDK `Page<IoTask>`；调用方须转发页码并保留分页元数据，不能只返回 `items`。导入与导出记录可翻页，避免较早待确认任务被最新十条记录遮蔽。

- `ExcelIo.importFile` 改为三参 `(model, source, validate)`，不再自动写入；Business Service 必须提供有权限控制的确认接口，重新传入模型、校验器与 writer 调用 `confirmImport(taskId, model, validate, writer)`。旧四参 `importFile` 签名删除。既有 IO 表无需新增迁移。

- `ObjectStorage.prepareUpload`、`write`、`prepareDownload` 删除无用途重载，须以 `StoragePurpose` 为首参；导入与业务绑定前使用 `get(purpose, id)` 校验用途。`forge.storage.download-url-ttl` 删除，下载时长改由用途声明。已有服务须新增 Flyway 迁移复制 SDK `upgrade-purpose.sql`（demo V14）：旧对象回填 `unspecified`、新登记显式提供用途；旧对象须按可信业务关联归类后才可按明确用途下载。

- 引入 `forge-sdk-ops` 的服务必须配置独立 `forge.ops.token`；平台须配置服务令牌映射，漏配启动失败。本仓库本地启动须显式提供 IAM、platform 与 demo-service 的三个运维令牌环境变量，详见接入指南。

- Maven 版本从 `0.1.0-SNAPSHOT` 切换至 `0.1.0`，使用旧坐标的工程需更新 BOM 版本。
- 本版尚未承诺与其他版本的 Shell/Sub-App 共享依赖兼容；两端应使用同一版本。
