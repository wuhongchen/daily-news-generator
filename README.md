# 📰 Daily News Generator | OpenClaw 行业日报生成器

[![Version](https://img.shields.io/badge/version-v2.0-orange.svg)](https://github.com/openclaw/daily-news-generator)
[![OpenClaw](https://img.shields.io/badge/Skill-OpenClaw-FF4500.svg)](https://openclaw.io)

**Daily News Generator** 是一款专为 OpenClaw 社区设计的自动化日报系统。它能自动采集全球 AIGC 与 AI 编程领域的最新资讯，通过 AI 进行深度解读，生成精美的飞书日报文档，并一键分发至多个社群。

---

## ✨ 核心亮点 (v2.0)

### 1. 多源智能采集 (Hybrid Collection)
- **RSS 矩阵**：整合 NewsNow 与 RSSHub，覆盖 GitHub、机器之心、Hugging Face 等顶级信源。
- **智能降级**：当 RSS 信号不足时，自动触发 `kimi_search` 进行全网定向补充。
- **去重清洗**：内置语义去重逻辑，确保每一条新闻都是新鲜且不重复的。

### 2. 从“信息”到“洞察” (Insight Driven)
- **💡 一句话解读**：利用 AI 提炼新闻背后的深层价值，拒绝简单的标题搬运。
- **🎯 行动建议**：针对每一项热点，为开发者/用户提供明确的可执行建议。
- **🔗 原文追踪**：所有条目均附带原始 URL，方便深度溯源。

### 3. 昨日对比分析 (Trend Tracking)
- 自动分析昨日与今日的话题变化。
- 识别“新增热点”、“延续话题”与“重大进展”，让日报具备时间维度的连贯性。

### 4. 独立运行 (Independent)
- 该技能为完全独立插件，不依赖于其他复杂的系统组件，通过 `memory` 实现状态管理。

---

## 🛠️ 工作流程

```mermaid
graph TD
    A[定时触发/手动触发] --> B{素材采集}
    B -->|RSS| C1[NewsNow/RSSHub]
    B -->|搜索| C2[Kimi/Web Search]
    C1 & C2 --> D[内容加工]
    D -->|AI解读| E[生成飞书文档]
    E -->|生成对比表| F[写入历史记忆]
    F --> G[飞书多群群发]
    G --> H[管理员报告]
```

---

## ⚙️ 配置指南

本技能采用 **Native OpenClaw** 驱动，无需修改代码。请在你的 `MEMORY.md` 中添加以下配置块，以便助手读取：

```markdown
## Daily News Generator Config
- **默认订阅群组**: [群ID1], [群ID2]
- **RSS订阅源**:
  - NewsNow: github, 36kr
  - RSSHub: https://rsshub.app/jiqizhixin/topics/AIGC
- **飞书存档位置**: 用户云文档根目录
```

1. **飞书环境**：
    - `默认订阅群组`: 填入需要接收日报的飞书群聊 ID（建议使用 `[ID]` 格式）。

2. **素材信源**：
    - 在 `RSS订阅源` 中按需添加你关注的 RSSHub 路由或 NewsNow 关键词。

---

## 🚀 快速开始

### 触发指令
- 对助手说：`"生成今日日报"`
- 对助手说：`"发一下早报"`

### 自动运行
- 默认配置为每天 **09:00** 自动执行一次完整的工作流。

---

## 📋 输出示例

> **OpenClaw日报 | 2026-03-09**
>
> 🔥 **今日热点**
> • OpenClaw v2026.3.7 发布 (🔗: https://github.com/...)
> • 深圳龙岗发布“龙虾十条”政策 (🔗: https://www.lg.gov...)
>
> 📖 **完整日报（含解读与行动建议）：**
> https://www.feishu.cn/wiki/xxxxx

---

## ⚠️ 注意事项
- **API 频控**：连续发送多个群聊时会有 2-3 秒的内置延迟。
- **数据存储**：所有对比数据存储在 OpenClaw 的 `memory` 中，请确保技能拥有读取权限。

---

*Powered by [OpenClaw](https://openclaw.io)*
