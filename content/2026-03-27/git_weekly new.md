# GitHub 本周新发布项目 Star 增速 Top 10

**报告日期：2026年3月27日｜覆盖周期：3月21日–27日｜数据来源：GitHub Trending Weekly + Trendshift + 各项目仓库**

> **筛选标准**：项目在本周（3月21日–27日）期间首次公开发布、首次进入 GitHub Trending、或因重大版本/事件首次获得大规模社区关注。排除早已存在且持续增长的老项目（如 superpowers、deer-flow、langextract、claude-mem、qmd、prompt-optimizer 等）。
>
> **方法论说明**：GitHub Trending 不提供项目创建日期筛选。"本周新发布"的判定基于以下综合信号：首次出现在 Trending 的时间、首个 commit / release 日期、项目 README 中标注的发布日期、媒体报道时间。

---

## 一、本周新发布项目 Star 增速 Top 10

| 排名 | 项目 | 语言 | 当前 Star | 本周增 Star | 新发布的性质 |
|:---:|------|------|--------:|----------:|------------|
| 1 | KeygraphHQ/shannon | TS | 21K | ~16,800 | RSAC 2026 大会后首次大规模爆发 |
| 2 | mvanhorn/last30days-skill | Python | 8.4K | ~5,500 | v2.9.5 本周发布（新增 Bluesky + 比较模式） |
| 3 | virattt/dexter | TS | 15K | ~4,200 | 本周首次进入 Trending |
| 4 | badlogic/pi-mono | TS | 11K | ~4,200 | 本周新开源 |
| 5 | openai/skills | Python | 8.2K | ~4,100 | 本周正式开放公共 Skills catalog |
| 6 | hsliuping/TradingAgents-CN | Python | 17K | ~1,500 | 本周新发布（中文增强版） |
| 7 | EveryInc/compound-engineering-plugin | TS | 8.7K | ~1,450 | 本周首次进入 Trending |
| 8 | Jeffallan/claude-skills | Python | 1.7K | ~1,100 | 本周新发布 |
| 9 | disler/claude-code-hooks-mastery | Python | 3K | ~470 | 本周新发布 |
| 10 | chenyme/grok2api | Python | 1.4K | ~340 | 本周新发布 |

---

## 二、逐项详解

### 1. KeygraphHQ/shannon — AI 自动渗透测试 ｜ 本周 +16,800 ⭐

**新发布性质**：Shannon repo 存在于 2025 年末，但此前 Star 仅数千。本周因 RSAC 2026 安全大会（3月23-26日，旧金山）期间 Keygraph 团队的现场展示和推广，单周暴增 16,800 stars，首次进入 GitHub Trending 前三。

**是什么**：全自动白盒 AI 渗透测试工具。通过源代码分析 + 浏览器自动化，执行真实漏洞利用（SQL 注入、认证绕过、SSRF、XSS），只报告能实际复现的漏洞。在 XBOW Benchmark 上达到 96.15% 成功率。

**核心价值**：
- 一条命令启动完整渗透测试，全程无需人工干预
- 一次测试约 1.5 小时、成本约 $50（传统人工：一周 + 数万美元）
- 生成带可复现 PoC 的专业渗透测试报告
- Shannon Pro 版本集成 SAST、SCA、密钥扫描，对标企业级安全合规
- 基于 Anthropic Claude Agent SDK 构建，支持实验性接入 GPT-5.2 / Gemini 3

**对营销集团的价值**：⭐⭐ 中等
- 电商代运营涉及大量 Web 平台和 API 接口，Shannon 可自动化安全扫描
- 防止客户数据泄露和业务中断
- 但安全测试不是集团核心营销业务

---

### 2. mvanhorn/last30days-skill — 多平台舆情研究 ｜ 本周 +5,500 ⭐

**新发布性质**：项目始于 2026 年 1 月，但本周发布 v2.9.5 重大更新（新增 Bluesky/AT Protocol 支持 + 比较模式 + 配置优化），触发新一轮关注爆发。

**是什么**：AI Agent 技能插件，自动从 Reddit、X/Twitter、Bluesky、YouTube、TikTok、Instagram、Hacker News、Polymarket、Truth Social 和 Web 等 10+ 个来源采集过去 30 天的信息，按热度评分、去重、生成带引用的综合叙述报告。

**核心价值**：
- 30 秒完成一个话题的全平台调研
- 内置 Watchlist + 定时 cron → 周期性品牌/竞品自动监控
- 本地 SQLite 存储历史研究数据，支持自然语言查询
- 跨平台信号交叉验证（同一话题在多个平台出现获得更高权重）
- 支持 Claude Code 和 OpenAI Codex 双平台
- v2.9.5 新增：Bluesky 源、比较模式（对比多个话题/品牌）

**对营销集团的价值**：⭐⭐⭐⭐⭐ 极高，可直接投入使用
- **品牌舆情管理**：设置品牌名/竞品加入 Watchlist，每周/每天自动出简报
- **导购内容生成**：研究某品类近 30 天社媒讨论热点，指导选品和内容方向
- **GEO**：监控品牌在各平台的提及频次、讨论语境
- **电商运营**：追踪竞品新品上市后的社媒反应
- **落地成本极低**：安装后直接运行 `/last30days 品牌名` 即可

---

### 3. virattt/dexter — AI 金融深度研究 Agent ｜ 本周 +4,200 ⭐

**新发布性质**：本周首次进入 GitHub Trending 榜单。

**是什么**：自主运行的 AI Agent，专门用于深度金融研究。自动收集和分析财报数据、市场情报、行业趋势，生成结构化研究报告。

**核心价值**：自动化金融分析流程，从数据收集到报告生成一站式完成。多 Agent 协作模式。

**对营销集团的价值**：⭐⭐ 中等
- 如果集团有金融类客户，可用于自动化行业研究
- 其"自主 Agent 收集数据 → 分析 → 生成报告"的架构模式可迁移到营销调研场景

---

### 4. badlogic/pi-mono — 编码 Agent 工具包 ｜ 本周 +4,200 ⭐

**新发布性质**：本周新开源，首次进入 Trending。

**是什么**：由 libGDX（知名游戏开发框架）作者 Mario Zechner 开发的完整 AI Agent 工具包。包含编码 Agent CLI、统一 LLM API（对接多个模型提供商）、TUI 和 Web UI 库、Slack 机器人、vLLM pods。

**核心价值**：从 LLM 接口到 Agent 运行时的全套开发基础设施，一个 monorepo 涵盖所有组件。

**对营销集团的价值**：⭐ 低。面向 AI 基础设施开发者，非营销场景。

---

### 5. openai/skills — Codex 官方 Skills 目录 ｜ 本周 +4,100 ⭐

**新发布性质**：Skills 机制始于 2025 年 12 月，但本周 OpenAI 正式开放公共 catalog 并大力推广，触发社区关注爆发。

**是什么**：OpenAI 为 Codex CLI 发布的官方 Skills 目录，包含 35+ 经审核的技能模块。覆盖部署（Vercel、Netlify、Cloudflare、Render）、设计（Figma）、Git 工作流、测试框架、ASP.NET Core、WinUI、Jupyter 等场景。内置 skill-creator 向导可一键创建自定义 Skill。

**核心价值**：Skills 作为开放标准正在被 Claude Code 和 Codex 同时采纳，意味着"技能插件"正在成为 AI 编码工具的通用扩展模式。

**对营销集团的价值**：⭐ 低（间接）。面向开发者。但标志着 Skills 生态正在主流化——未来可能出现面向营销领域的 Skill。

---

### 6. hsliuping/TradingAgents-CN — 中文量化交易框架 ｜ 本周 +1,500 ⭐

**新发布性质**：本周新发布，是 TradingAgents 项目的中文增强版。

**是什么**：基于多智能体 LLM 的中文金融交易框架。多个 AI Agent 分工协作完成市场分析（基本面 Agent、技术面 Agent、新闻情感 Agent）、策略制定和交易执行。

**核心价值**：中文友好的多 Agent 协作交易系统。展示了"多 Agent 各司其职"这一架构模式在垂直领域的落地。

**对营销集团的价值**：⭐ 低。与营销业务无直接关系。但其多 Agent 协作架构可借鉴——例如"品牌舆情 Agent + 内容生成 Agent + 渠道分发 Agent"的协作模式。

---

### 7. EveryInc/compound-engineering-plugin — 复合工程插件 ｜ 本周 +1,450 ⭐

**新发布性质**：本周首次进入 Trending。

**是什么**：由 Every Inc（科技媒体/产品公司）开发的 Claude Code 官方插件。实现"复合工程"（Compound Engineering）工作流——多个 AI Agent 协同完成复杂工程任务，包括规划、实现、测试、审查的全流程自动化。

**核心价值**：把单人 + AI 的开发模式升级为多 Agent 协同开发，适合大型项目的并行工程。

**对营销集团的价值**：⭐ 低。面向工程团队。

---

### 8. Jeffallan/claude-skills — 66 个全栈开发技能 ｜ 本周 +1,100 ⭐

**新发布性质**：本周新发布。

**是什么**：为 Claude Code 定制的 66 个专业技能集，覆盖前端（React、Vue、Angular）、后端（Node.js、Python、Go）、数据库（PostgreSQL、MongoDB）、DevOps（Docker、K8s、CI/CD）等全栈领域。

**核心价值**：将 Claude Code 从通用助手变为"懂你技术栈"的专业配对程序员，减少每次会话重复解释技术约定的成本。

**对营销集团的价值**：⭐ 低。面向开发者。

---

### 9. disler/claude-code-hooks-mastery — Hooks 教程 ｜ 本周 +470 ⭐

**新发布性质**：本周新发布。

**是什么**：Claude Code Hooks（钩子系统）的完整教程和示例项目。Hooks 允许在 Claude Code 的不同生命周期阶段（会话开始、工具调用前后、消息发送前后）注入自定义逻辑，例如自动注入上下文、过滤敏感信息、触发外部工具。

**核心价值**：掌握 Claude Code 的高级自定义能力，是开发自定义 Agent 工作流的基础技能。

**对营销集团的价值**：⭐ 低。纯开发者工具。

---

### 10. chenyme/grok2api — Grok API 适配代理 ｜ 本周 +340 ⭐

**新发布性质**：本周新发布。

**是什么**：基于 FastAPI 构建的 Grok（xAI 大模型）Web 调用适配代理。支持流式/非流式对话、图像生成/编辑、深度思考模式，以及多账号池并发和自动负载均衡。中文开发者项目。

**核心价值**：将 Grok 的 Web 能力以 OpenAI 兼容 API 格式暴露，降低接入门槛。支持号池管理适合团队共用。

**对营销集团的价值**：⭐ 低。纯技术基础设施。但如果集团未来评估 Grok 作为 LLM 供应商之一，此工具可降低技术接入成本。

---

## 三、对营销集团的商业价值评估

基于集团四大业务线（导购、电商店铺代运营、GEO、品牌舆情管理）综合评估。

### 🔴 可直接创造商业价值

| 项目 | 适用业务线 | 商业应用场景 | 落地难度 |
|------|----------|------------|---------|
| **last30days-skill v2.9.5** | 舆情、导购、GEO、电商 | 自动化品牌/竞品舆情监控；社媒热点追踪指导选品；多平台声量分析；竞品新品反应追踪 | ⭐ 极低（直接安装使用） |

### 🟡 间接/潜在价值

| 项目 | 适用场景 | 价值说明 |
|------|---------|---------|
| **shannon** | 安全防护 | 保障电商平台和代运营系统安全性 |
| **dexter** | 客户研究 | 架构模式可迁移到营销调研（如有金融类客户则直接适用） |
| **openai/skills** | 生态信号 | Skills 生态主流化意味着未来可能出现营销专用 Skill |
| **TradingAgents-CN** | 架构参考 | 多 Agent 协作模式可借鉴到营销自动化 |

### 🟢 建议行动

1. **本周立即试用 last30days-skill v2.9.5**：零开发成本。安装后运行 `/last30days 你的品牌名`，看看 30 天全平台舆情报告的质量。如果满意，设置 Watchlist 做自动化周报。
2. **关注 Skills 生态动向**：本周新项目中超过半数是 Skills/Plugin 类型，这是一个明确的行业趋势。建议安排团队成员关注是否出现面向营销/舆情/电商的专用 Skill。
3. **评估 dexter 的架构模式**：其"自主收集 → 分析 → 出报告"的 Agent 模式可复用到竞品分析、行业洞察等营销场景。

---

## 四、本周新项目趋势总结

**核心观察：本周 10 个新发布项目中，7 个是 Claude Code / Codex 生态的 Skills 或 Plugin。**

这说明 AI 编码工具的"技能插件"市场正在经历类似早期 App Store 的爆发期。对营销集团的启示是：当这个生态足够成熟时，很可能出现面向营销自动化的专用 Skill（如自动生成竞品分析、批量产出社媒内容、自动化 SEO/GEO 审计等）。**现在关注这个生态 = 提前占位**。

---

*报告生成时间：2026年3月27日*
*数据来源：GitHub Trending Weekly、Trendshift、各项目官方仓库、RSAC 2026、TechTarget、Medium*
