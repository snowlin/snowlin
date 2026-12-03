# snowlin

**AI 应用 / Agent 工程师** · 2011 年入行做 Web，2025 年起专注 AI Agent 工程化

🔍 目前在看 **AI 应用工程 / Agent 平台** 方向的机会　·　📮 lingxr28@163.com

---

## 我在解决什么问题

大部分 AI 项目卡在同一个地方：demo 跑得通，但进不了生产。

原因通常不是模型不行，而是**看不见、管不住、交付不了**——你不知道 Agent 到底执行了什么、上下文为什么突然爆掉、Token 花在哪，也就没法优化，更没法对结果负责。

过去一年我做的事都围绕这三个词：**可观测、可约束、可交付**。

---

## 能力与对应项目

### ① 把 AI 产品从 0 做到 1

**[AI-Era-Signals](https://github.com/snowlin/AI-Era-Signals)** — 独立完成全栈。抓取全球 AI 从业者的公开观点，抽成结构化的职业 / 工作 / 学习信号。FastAPI + Next.js，带人工复核闭环和日报产出。

**[phonic-platform](https://github.com/snowlin/phonic-platform)** — 英语口语练习平台。TypeScript 全栈，AI 辅助纠音与对话，从产品定义到界面完整落地。

### ② 写能上生产的 Agent，而不是玩具

**[job-hunter-agent](https://github.com/snowlin/job-hunter-agent)** — 求职 Agent，几处设计我认为值得一看：

- **两级排雷漏斗**：Python 规则零成本秒杀外包 / 驻场 / 996，再交给大模型做深度匹配，省掉大量无效 token
- **零造假事实锚定**：Pydantic 运行时强校验，强制每条定制简历亮点绑定本地真实履历的 `source_fact_id`，从结构上堵死编造
- **KV Cache 稳定设计**：静态 System Prompt 与事实库置顶，动态进度从尾部注入，不污染缓存前缀
- **防间接提示词注入**：外部不可信 JD 严格包裹于 `<untrusted_jd>` 标签并剥离控制指令

### ③ Agent 的可观测与调度

**[trace-probe](https://github.com/snowlin/trace-probe)** — 不改宿主代码的旁路探针。用同一套 Trace Schema 同时打通两件原本割裂的事：本机异构 Coding Agent 的日志（Claude Code / Codex CLI / Antigravity），和网页版 AI 的 SSE 流式请求。持续回答四个问题：AI 到底执行了什么、上下文为什么变大、时间和 Token 花在哪、这些判断的原始证据是什么。

**[tianshu-orchestrator](https://github.com/snowlin/tianshu-orchestrator)** — 多模型专家调度。主脑负责拆解与收敛，专家按角色派发，评审强制跨厂家交叉，一旦选定占位就零改派、无隐式漂移。

### ④ 有工程方法论，不靠感觉写

**[ai-development](https://github.com/snowlin/ai-development)** — 跨工具的 AI 开发协议。`AGENTS.md` / `CLAUDE.md` / `GEMINI.md` 统一入口，用 Gate 卡住两个最容易出事的节点：产品没定义就开写，和没验证就上线。

---

## 技术栈

**语言**　Python · TypeScript · JavaScript
**后端 / 前端**　FastAPI · Next.js · Vue · Node
**Agent**　Claude Code · Codex CLI · Antigravity · MCP · 多 Agent 编排
**工程**　Pydantic 契约校验 · pytest 边界测试 · PRD 驱动开发 · CI

---

## 时间线

| 时间 | 方向 |
|---|---|
| 2011 – 2020 | 前端工程：企业前端规范、Vue 组件体系、移动端 Web、PWA |
| 2025 – 至今 | AI 应用与 Agent 工程化 |

早期仓库（`css`、`html5-css3-`、`cetc-*`）都还在，是职业早期的记录，没有删。

---

## 联系

📮 **lingxr28@163.com**

有 AI 应用工程 / Agent 平台相关的机会，欢迎直接邮件。简历可另发。
