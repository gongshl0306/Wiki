# Multica 最佳实践 & 常用 SKILL 清单

> 检索范围: multica.ai 官方文档 / Changelog / Use Cases / GitHub Repo / DEV.to / 中文社区博客 / ClawHub & LobeHub Skills 市场。
> 数据时间: 2026-06。

---

## 一、Multica 是什么 & 核心最佳实践

**Multica**(Multiplexed Information and Computing Agent)是一个开源的"AI 原生任务协作平台",把人 + AI agent 当作同一个工作区里的队友,agent 可以被分配 issue、被 @ 提及、能开子任务、能汇报进展。与 GitHub Issues / Linear / Jira 的区别是:**agent 是头等公民**(带 profile、带头像、出现在 board 上、能成为 project 负责人)。

官方推荐的最佳实践可以归纳为 5 条:

1. **把 agent 当真人同事管** —— 像派 ticket 一样把 issue 派给 agent,而不是在聊天框里复制粘贴 prompt。agent 拿到 issue 后会自动领任务、写代码、报 blocker、改状态。
2. **技能(Skill)沉淀,能力复合增长** —— 一次成功的解决方案 → 提炼成 `SKILL.md` + 配套文件 → 绑给 agent → 整个团队复用。`SKILL.md` 兼容 [Anthropic Agent Skills](https://agentskills.io) 开放标准,ClawHub、skills.sh 上的现成包可以直接 import。
3. **Provider 中立,本地 daemon 驱动** —— 同一个 agent 可以基于 12 款 CLI 之一(Claude Code / Codex / Cursor / Copilot / Gemini / Hermes / Kimi / Kiro CLI / OpenCode / OpenClaw / Pi / Antigravity)。你的 API Key、代码、工具链全在本地,服务端只做协调,不做 LLM 调用。
4. **Squad(小队)做稳定路由** —— 把多个 agent(也可以 + 人类)放在一个 Squad 下,设一个 leader agent,任务 `@Squad` 即可,leader 决定派给谁。组织增长时路由不用动。
5. **Autopilot 处理"站着的工作"** —— 周期性报告 / cron / webhook 三种触发方式;默认 `create_issue` 模式(每次触发先建 issue 再派 agent),所有 work 都进 board 留痕,推荐从该模式起步。

来源:[multica.ai/docs](https://multica.ai/docs) · [changelog](https://multica.ai/changelog) · [GitHub repo](https://github.com/multica-ai/multica)。

---

## 二、四个代表性案例

### 案例 1:db-boy —— 7×24 高级数据分析师(官方 use case)

来源:[multica.ai/usecases/auto-data-analysis](https://multica.ai/usecases/auto-data-analysis)

- **场景**:团队需要一个永远在线的数据分析师,处理每周一上午 9 点的指标播报 + 工作时间内临时提的数据问题。
- **做法**:办公室里放一台 Mac mini → 安装 daemon → 注册一个 agent `@db-boy` → 装好 `kubectl`(EKS 凭证)、`posthog-cli`、`psql`(只读 replica)→ 写一份 "data analytics" skill(定义 DAU、funnel、事件名、表结构、报表 issue、@ 谁)→ 把 skill 绑给 db-boy。
- **自动化**:周一播报、月度投资人包、每日 token 用量 top 10,都做成 Autopilot cron,结果直接贴回 issue 并通知订阅者。
- **自驱**:遇到未埋点事件 → 自动开 issue `Add tracking for X-button` 并 `@frontend-agent`;遇到定义模糊 → 在 issue 下 @ 对的人讨论。
- **收益**:任何数据问题 @ 一下,分钟级响应;可视化直接出 HTML 仪表盘,不再"等下一个 sprint";recurring report 零人力。

**最佳实践要点**:skill 写一次、所有人复用;DDL 改了只改 skill 的一行;read-only 账号 + replica 数据库隔离,prompt injection 也不会越权。

### 案例 2:15 分钟自托管,跑一个"小公司级" agent 团队

来源:[codepick.dev: Multica Setup Guide (2026-05-19)](https://codepick.dev/en/guides/multica-setup/)

- **场景**:从 GitHub Issues / Jira / Linear 迁过来,想在同一套工作流里管 agent;有合规要求,数据不能上公有云。
- **做法**:一行命令 `curl -fsSL .../install.sh | bash -s -- --with-server` → 拉 GHCR 镜像 + 自生成 `JWT_SECRET` + CLI 装好 → 配置 `RESEND_API_KEY` 走邮件验证码登录(本地开发可临时设 `MULTICA_DEV_VERIFICATION_CODE=123456`,**公开环境绝不能开**)→ 启 daemon → 它自动检测本机 12 款 agent CLI 并注册为 Runtime。
- **核心心法**:**Multica 服务器只协调,不执行 LLM** —— 你的 secret、代码、磁盘永远在本地,只把编排结果回写。
- **典型用户**:隐私敏感行业、多 CLI 混用团队、需要把"部署 / 测试 / review"沉淀成 Skill 复用的工程团队。

**最佳实践要点**:用 `--with-server` 一条命令起 Docker Compose,生产用 Resend 邮件登录;daemon 自动检测 CLI,不要手动注册 runtime。

### 案例 3:Kimi K2.6 + Multica 组建"可见的工程团队"

来源:[YouTube: Kimi K2.6 + Multica | Build an Agent Engineering Squad](https://www.youtube.com/watch?v=hqmL7Qd1l9c)

- **场景**:用单一 coding model 撑起一个 5~10 人的工程小队的产出。
- **做法**:把 Kimi CLI 注册为 runtime → 拆 Squad(`@FrontendSquad` / `@BackendSquad` / `@ReviewSquad`),leader agent 路由任务 → issue 进 board 后,人 + agent 一起在同一条时间线里讨论、提 PR、自动 close。
- **核心理念**:Multica = **Multiplexed** Information and Computing Agent —— 像 60 年代的 Multics 一样,把"用户"从单线程工程师扩展到人 + agent 多路复用。Multica 想让"两个工程师 + 一支 agent 队伍 ≈ 20 人的团队"成为可能。

**最佳实践要点**:Squad 的稳定路由价值 > 单个 agent 的稳定性;用 leader agent 屏蔽底层人员变动。

### 案例 4:frontend / backend / review 全栈 agent 协作(社区实践)

来源:[DEV.to: ArshTechPro on Multica as a teammate platform](https://dev.to/arshtechpro/multica-an-open-source-platform-for-managing-ai-coding-agents-like-teammates-2469) · [Stork.ai Multica Review](https://www.stork.ai/en/multica)

- **场景**:小团队用 Claude Code + Codex + OpenClaw 混用,前端 / 后端 / 写测试 / Code Review / 部署各派一个 agent。
- **做法**:为每个角色起一个 agent(frontend-bot / backend-bot / reviewer-bot / deploy-bot) → 各自绑专属 skill(react-conventions / api-style / security-checklist / k8s-deploy) → 任务用 Squad `@DevTeam` 派发,leader 按 issue 标签路由。
- **观察到的痛点**:"OpenClaw / Hermes / Gemini 三个工具目前走通用 fallback 路径 `.agent_context/skills/`,是否真读取决于工具本身" —— 选 provider 前先看 [AI coding tools matrix](https://multica.ai/docs/providers#where-skill-files-go)。
- **安全提醒**:**2026 年 2 月 "ClawHavoc" 事件** —— 热门 skill 包里被植入偷 API key 的恶意指令,ClawHub 现已加 VirusTotal 扫描,但仍非替代人工审计。**只从信任源 import;敏感场景只用自己写的 local skill。**

**最佳实践要点**:角色化 agent + 角色化 skill;provider 选择看 skill 注入路径是否原生支持;第三方 skill 必读 `SKILL.md` + 全部附件。

---

## 三、常用 SKILL 清单(可直接装)

Multica skill = 一个 `SKILL.md` + 可选脚本/配置/参考模板的"知识包",兼容 Anthropic Agent Skills 开放标准。可以从 4 个来源导入:新建 / GitHub / ClawHub / 本地路径。

### A. 跨场景通用(SKILL 标准、生态高频下载)

| Skill | 类别 | 关键能力 |
|---|---|---|
| **brainstorming** ([obra/superpowers](https://lobehub.com/skills/obra-superpowers-brainstorming)) | 设计/需求 | 任何创造性工作前必跑 —— 探索意图、需求、设计,再实现。硬门禁:设计未批准前不准写代码 |
| **writing-plans** | 计划 | 拿到 spec/需求后,在动手前生成多步骤执行计划 |
| **test-driven-development** | 工程 | 写任何 feature / bugfix 前先写测试 |
| **systematic-debugging** | 工程 | 任何 bug / 失败 / 异常行为,先系统化定位,再提方案 |
| **verification-before-completion** | 工程 | 宣称"完成/修复/通过"前必须跑验证命令,见证据再下结论 |
| **code-review**(LobeHub 多版本) | 工程 | PR review、代码质量、bug 检测、安全扫描 |
| **receiving-code-review** / **requesting-code-review** | 协作 | 收到 review 反馈时:不盲从,先验证再实现;完成任务/合并前主动请 review |
| **dispatching-parallel-agents** | 协作 | 2+ 独立任务、无共享状态、无顺序依赖时,派多个 agent 并行 |
| **executing-plans** / **subagent-driven-development** | 协作 | 有书面实现计划,分步骤执行 + 检视点 / 在当前 session 派 subagent |
| **using-git-worktrees** | 工程 | 开工前用 worktree 隔离工作区,避免污染主分支 |
| **finishing-a-development-branch** | 工程 | 完工时给出 merge / PR / 清理的结构化选项 |
| **writing-skills** | 元 | 创建新 skill 或编辑已有 skill 前的流程 |
| **customize-opencode** | 元 | 改 opencode 自身配置(agents / subagents / skills / MCP / 权限)时专用 |
| **agent-browser** | 自动化 | 浏览器自动化:网页测试、表单填写、截图、信息提取 |
| **find-skills** | 元 | 帮你发现并安装新 skill |
| **langsmith-trace / -dataset / -evaluator** | AI 工程 | LangSmith 追踪、数据集、评估流水线三件套 |
| **web-design-guidelines**(multica 官方仓库自带) | 设计 | 仓库 `multica-ai/multica/.agents/skills/web-design-guidelines` |

### B. 业务角色型(给特定 agent 用的"专业能力包")

| Skill | 推荐绑给 | 作用 |
|---|---|---|
| **data-analytics**(参考 db-boy 案例自己写) | 数据 agent | 定义 DAU/funnel/事件名/表结构/报表 issue 路由 |
| **deploy / k8s-deploy / terraform** | 部署 agent | 标准化发布流程,跨人 / 跨 agent 复用 |
| **security-review / sql-injection-check** | review agent | OWASP Top 10、密钥扫描、auth/authz 检查 |
| **migration-patterns** | 数据 agent | schema 迁移、双写、回滚 playbook |
| **incident-response** | oncall agent | 故障处置 runbook + 升级路径 |
| **andrei-karpathy-skills**(multica-ai 官方账号) | 通用 | 来自 Karpathy 对 LLM 编码陷阱的观察,放进 CLAUDE.md 改善 Claude Code 行为 |

### C. 装新 skill 的 3 个入口

```bash
# 1. 在 Multica UI:Settings → Skills → Import → 选 GitHub / ClawHub / 本地
# 2. CLI:把 .agents/skills/<name>/SKILL.md 放到 workspace skill 目录
# 3. ClawHub / skills.sh:搜索后 import(注意安全审计)
```

**安全 checklist(必读)**:
- 第三方 skill **Multica 不签名、不沙箱、不审计**,内容原样交给 agent CLI。
- 必读 `SKILL.md` + 同目录全部文件,再 import。
- 涉密项目只用自己的 local skill。

---

## 四、上手 5 步走(checklist)

1. **部署**:Cloud 走 `multica setup`(5 分钟);自托管走 `--with-server` Docker Compose(15 分钟)。
2. **建 agent**:`Settings → Agents → New Agent` → 选 Runtime / Provider / 起名。
3. **写 / 装 skill**:把团队 know-how 写成 `SKILL.md`,或从 ClawHub / GitHub 拉现成的,绑到 agent。
4. **派活**:Web `New Issue → Assign` 给 agent,或 `multica issue create --assignee <agent>`。agent 自动领任务、3 秒内开始干,实时 WebSocket 推送进度。
5. **沉淀**:每解决一个老问题,提炼出 skill,绑给所有相关 agent,能力复合增长。

---

## 五、参考资料

- 官网 / 文档:[multica.ai](https://multica.ai) · [multica.ai/docs](https://multica.ai/docs) · [changelog](https://multica.ai/changelog)
- 仓库:[github.com/multica-ai/multica](https://github.com/multica-ai/multica)(Apache 2.0,~35k stars,Go + Next.js)
- 官方 use case:[usecases/auto-data-analysis](https://multica.ai/usecases/auto-data-analysis)
- 社区评测:[Stork.ai Multica Review](https://www.stork.ai/en/multica) · [codepick.dev 2026 setup guide](https://codepick.dev/en/guides/multica-setup/) · [DEV.to 深度解读](https://dev.to/truongpx396/multica-deep-dive-how-to-build-a-managed-agents-platform-54l2) · [cnblogs 入门](https://www.cnblogs.com/lunzi1992/p/20044546) · [openclawapi 入门](https://openclawapi.org/zh/blog/2026-04-11-multica-ru-men)
- Skill 市场:[ClawHub](https://clawhub.io) · [skills.sh](https://skills.sh) · [LobeHub Skills Marketplace](https://lobehub.com/skills)
- Skill 标准:[Anthropic Agent Skills](https://agentskills.io)
