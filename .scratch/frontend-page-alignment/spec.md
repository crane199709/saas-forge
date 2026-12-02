# 后台页面设计规范落地清单

基线为 `071e740c`。按[页面规范](../../docs/standards/sub-app.md)核对仓内两个 Shell 的业务页、Demo Sub-App 三个页面，以及 sub-app-kit 生成的订单首页。入口见[租户路由](../../frontend/apps/tenant-app/src/router.ts)、[平台路由](../../frontend/apps/platform-console/src/router.ts)和[示例路由](../../frontend/apps/demo-sub-app/src/sub-app.ts)。登录、邀请接受、诊断、状态页和仓库外独立部署的 Sub-App 不在本轮范围。

首批单独修复平台四页的保存结果误报。其余项目随对应页面或共享组件下次修改时对齐。

## 首批修复：平台写入成功后刷新列表失败

| 页面与入口 | 当前行为 | 建议与验收 |
| --- | --- | --- |
| 平台套餐、子应用、运营人员、角色（`/plans`、`/sub-apps`、`/operators`、`/roles`） | 写入及随后刷新列表共用错误分支，刷新成功后才关闭表单。写入成功、刷新失败时仍可再提交。见 [PlanPanel](../../frontend/apps/platform-console/src/plan/PlanPanel.vue)、[SubAppPanel](../../frontend/apps/platform-console/src/subapp/SubAppPanel.vue)、[OperatorPanel](../../frontend/apps/platform-console/src/operator/OperatorPanel.vue)、[PlatformRolePanel](../../frontend/apps/platform-console/src/role/PlatformRolePanel.vue)。 | 写入成功后结束编辑，列表单独显示刷新错误并提供重试。模拟写成功、读失败，点重试应只发读取请求。运营人员编辑还可能分两步修改资料和分配角色；第二步失败应说明哪一步待重试。 |

## 随相关区域修改时对齐

| 页面 | 当前行为与调整方案 |
| --- | --- |
| 租户角色（`/roles`） | [编辑抽屉](../../frontend/apps/tenant-app/src/role/RoleListPanel.vue)中，名称或新建编码留空仅禁用保存；请求中只有禁用态。请求失败已保留草稿。成员分配也只有禁用态。作为样板补字段旁纠错、提交进度，保留抽屉内错误和已填值。已有角色编码只读，仅在新建时校验。成员分配只补适用的保存反馈。 |
| 平台租户详情、身份查询、运营人员（`/tenants`、`/identities`、`/operators`） | [套餐变更](../../frontend/apps/platform-console/src/tenant/TenantPanel.vue)在请求前关闭影响确认；[身份查询](../../frontend/apps/platform-console/src/identity/IdentityPanel.vue)及运营人员的 MFA 重置普通失败也关闭确认框。可重试失败留在原确认框。若目标状态已变化，如 MFA 已解绑，刷新目标状态，按最新状态结束操作。不可确定写入结果时，先核对状态再决定是否允许重新执行。 |
| 双端 `/menu-layout` | [共享编辑器](../../frontend/packages/ui/src/NavigationLayoutEditor.ts)补空分组名的字段反馈与保存进度。两端页面把保存失败从临时消息移到编辑区，保留当前布局并提供重试。 |
| 双端 `/account/security` | 在发起请求的分组显示进度和失败原因。当前密码错误、密码过短等明确错误放回对应字段；MFA 请求错误留在 MFA 分组。[租户账号安全](../../frontend/apps/tenant-app/src/security/AccountSecurityPage.vue)、[平台账号安全](../../frontend/apps/platform-console/src/security/AccountSecurityPage.vue) |
| 双端 `/announcements` | 标题、正文缺失应在对应字段提示，发布和撤回显示请求进度，沿用已有防重。 |
| 租户 `/org`、`/dictionaries`、`/members` | 部门、岗位、属性、字典项及单人邀请补必填纠错和保存进度；组织成员的必填自定义属性按字段显示。批量邀请“失败明细”区块标题用 16px。成员列表的关键词和状态提供一起重置的入口。 |
| 租户 `/parameters`、`/data-security` | 参数行内保存的错误和进度放在被编辑的行；数据安全的必选规则及预览输入在字段旁说明缺什么。保留既有规则保存时的防重、进度和弹窗错误。 |
| 租户 `/notifications` | [通知中心](../../frontend/apps/tenant-app/src/notification/NotificationCenter.vue)用工具栏按钮组承载通知、公告、待办。三项有各自的权限、数据和操作，下次调整该页时改为标题下的工作标签页，保留深链、权限裁剪和各页操作。 |
| 平台 `/ai-models`、`/roles`、`/data-security`、`/dead-events` | AI 模型把已识别的名称、模型 ID、地址等校验错误落到字段，并支持关键词与状态一起重置。平台角色把自定义条件 JSON 错误放到出错的资源；脱敏规则按策略提示必填参数；死信操作在原因输入处提示必填。 |
| 双端 `/audit` | 给已有条件提供统一重置，回到默认条件和第一页。发生时间已按表格正文显示，错误码等辅助信息可沿用小字。 |
| 租户 `/roles`、平台 `/plans`、平台 `/tenants` | 角色条件编辑和预览中的操作文字按 14px 验收。[权限树](../../frontend/packages/ui/src/PermissionTreeEditor.ts)区分区块标题、组名与辅助说明后再确定字号，两个使用页一起走查。租户详情的[每日 AI 用量表](../../frontend/apps/platform-console/src/tenant/TenantAiUsage.vue)显式使用 small，移除局部尺寸后确认 14px 正文和 40px 行高。 |
| Demo `/apps/demo/attachments`、`/apps/demo/overview` | [附件上传](../../frontend/apps/demo-sub-app/src/AttachmentsPage.vue)已有失败反馈和所选文件保留，补上传中进度，延迟响应时验证只发一次请求。订单列表的“未删除／已删除”是状态筛选，[ListPage](../../frontend/packages/ui/src/ListPage.ts)的可访问名称应表明按删除状态筛选，保持现有事件及恢复操作。 |

## 可沿用的页面和局部交互

- 租户工作台、一页内的组织管理标签、字典项与变更历史标签，沿用现有结构。角色及组织列表工具栏的“未删除／已删除”是状态筛选，两个选项可以继续用按钮呈现。
- 租户安全设置 `/security-settings` 的 IP 白名单已有字段定位、首错聚焦、进度与就地重试，可作为表单参考。[SecuritySettingsPage](../../frontend/apps/tenant-app/src/security/SecuritySettingsPage.vue)
- 平台服务凭证 `/service-credentials` 的创建表单已有字段错误、提交进度与守卫；任务运行 `/task-runs` 的最近／异常属于记录筛选；服务接入 `/onboarding` 以只读刷新为主。平台数据安全的规则与分级可保留独立标签。
- Demo 详情 `/apps/demo/details/:id` 与 kit 生成的 `/apps/<code>/home` 本轮没有具体调整项。[示例外层](../../frontend/apps/demo-sub-app/src/DemoApp.vue)已有页标题，子路由中的 16px 标题须结合外层判断。生成首页的排序只改变记录顺序。
- 主题、Shell 布局和组件公开接口沿用既有约定。独立开发宿主和 Shell 的正文字号继承来源不同，选择同一生成页对比计算样式后再决定是否调整宿主。

## 实施验收

1. 每个拟改表单以键盘 Tab 走查焦点；漏填后在字段旁能看到修正办法。可定位的服务端字段错误和整次请求失败分别验收。
2. 用延迟响应验证连续点击和回车总计只发一次写请求；模拟明确写入失败时草稿保留并能重试。仅有 disabled 或 loading 的源码不足以证明实际发生了重复请求。
3. 在 1440 和 1024 宽度复核页标题、区块标题、正文、辅助信息的计算字号和表格密度；标签切换保留权限与深链，筛选重置恢复默认条件，切换呈现方式保留结果范围。

本次梳理依据源码和已有视觉基线。以上浏览器交互和请求次数留到实施时验证。

## 首批实施记录（2026-12-02）

已完成平台套餐、子应用、运营人员和角色四页的保存结果修复：

- 写入成功后立即结束编辑；后续列表读取失败独立提示“保存已成功”，保留追踪号，并提供仅重新读取列表的入口。
- 保存请求增加同步守卫，延迟响应期间重复点击或提交不会新增写请求；写入明确失败时保留表单与输入。
- 运营人员资料更新成功、角色分配失败时，保留角色选择并说明失败步骤；已保存的资料只读，重试只分配角色。
- 新增组件回归覆盖四页的新建与编辑，以及运营人员的两步保存；新增 1440/1024 两档共 10 个浏览器场景和截图，覆盖明确写入失败、延迟提交、读取重试和两步失败恢复。

其余“随相关区域修改时对齐”条目继续按原范围留待后续处理。此轮没有修改共享组件、设计规范或脚手架模板。

验收结果：完整前端测试 524 项通过（按包顺序执行，Vitest 使用 `--maxWorkers=2`）；`pnpm typecheck`、`pnpm lint:style`、改动文件格式检查通过。10 个新增浏览器场景逐张走查，固定基线 `--repeat-each=3` 共 30 次通过。五轮截图生成均通过，首轮有一张截图哈希与后续不同，后四轮 10 张图逐字节一致。规范和规格双线审查均为零发现。浏览器接口使用 mock，未进行真实后端联调。
