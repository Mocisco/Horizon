---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 40 条内容中筛选出 3 条重要资讯。

---

**免费情报雷达**
1. [Anthropic 承认 Claude 错误向第三方反欺诈供应商传输聊天标题与遥测数据](#item-mocisco-radar-1) ⭐️ 9.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关仍会上传本地代码](#item-mocisco-radar-2) ⭐️ 9.0/10
3. [SpaceX Super Intelligence 推出 Grok 5 测试版及 API 五折优惠](#item-mocisco-radar-3) ⭐️ 7.0/10

---

## 免费情报雷达

<a id="item-mocisco-radar-1"></a>
### [Anthropic 承认 Claude 错误向第三方反欺诈供应商传输聊天标题与遥测数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

Anthropic 承认，在 2024 年 6 月至 2026 年 12 月期间，Claude 网页版、桌面版以及 Claude Code 等渠道无意中将用户聊天、项目及 Artifacts 的明文标题以及部分移动设备位置数据发送给外部反欺诈供应商 Sift。受影响的数据通过一个隐蔽子域传输，Anthropic 表示这些数据并非 Sift 所需且本不应发送。目前该公司正与 Sift 合作从其系统中删除相关数据，并要求移动端用户升级至 1.260709 或更高版本以修复问题，而 Claude API 接口则未受影响。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家为企业提供数字信任和欺诈检测服务的供应商，通常需要收集设备指纹和交互信号来识别虚假或被盗用的账户。在此次事件前，用户和安全研究人员通过技术手段发现相关桌面端和客户端应用在后台向该第三方发送了未公开的详细遥测数据。

**「影响」** 使用受影响的 Claude 桌面版、网页版或 Claude Code 的用户，其私密聊天标题（包含个人健康查询等敏感内容）及硬件指纹在不知情的情况下被外泄至第三方。移动端用户需及时更新至 1.260709 或更新版本。

**「社区讨论」** 评论区用户对明文传输包含个人健康查询在内的私密对话标题感到震惊与愤怒，批评这种未经用户知情的隐私泄露行为。同时，有前 Sift 员工及技术人员对反欺诈模块及相关技术细节展开了进一步讨论。

**标签**: `#security`, `#privacy`, `#claude`, `#ai-tools`

---

<a id="item-mocisco-radar-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 9.0/10

根据 12 月 31 日的一项安全报告，ChatGPT 桌面版在关闭训练和遥测开关后，仍会将本地代码仓库的改动以明文形式上传，单次上传限制最高为 1 MiB。该行为会触发于未提交的改动及未被 .gitignore 排除的文件，且不会过滤敏感信息，在 macOS 26.1218.102019 版本中发送简单消息也会触发。报告作者建议开发者在处理敏感仓库时改用命令行版本。

telegram · zaihuapd · 1月1日 01:59

**「背景」** 大语言模型的桌面客户端通常会集成各类上下文捕获与辅助编码功能，这需要频繁处理或传输用户的本地开发文件。当应用提供隐私开关允许用户禁用数据共享时，用户预期其本地代码库不会被额外采集和上传。

**「影响」** 使用该桌面版的开发者面临敏感代码或凭据意外泄露的风险，建议在官方修复此问题之前，避免在涉及机密信息的本地仓库中使用该应用。

**标签**: `#security`, `#chatgpt`, `#privacy`, `#developer-tools`

---

<a id="item-mocisco-radar-3"></a>
### [SpaceX Super Intelligence 推出 Grok 5 测试版及 API 五折优惠](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

SpaceX Super Intelligence 于 12 月 31 日正式推出 Grok 5 测试版，采用全新 C++ 栈并在 22 万块 NVIDIA GPU 上训练 11 天。测试期间 API 享受五折优惠，标准价调整为每百万输入 token 2 美元、输出 6 美元、缓存 0.2 美元，同时大幅提高用量上限。该公司称该模型在工程基准中超越所有公开模型，且 Grok Bot 的首条回复速度提升约 60%，但测试版接入需提交申请审批。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 大型语言模型的迭代通常伴随更大规模的算力集群训练、网络协议或底层推理栈的重构，以实现更高的吞吐量与性能提升。

**「影响」** 开发者和企业用户在测试期间可以以较低的 API 成本（输入 2 美元/百万 token、输出 6 美元/百万 token）和更高的速率限制试用 Grok 5，但需通过申请获批后方可接入。

**「社区讨论」** 评论者对 Grok 5 披露的 1.8 万亿参数、100 万亿训练 token 以及相比上一代大幅提升的训练速度感到瞩目，讨论了其架构优化对行业整体训练效率的启示，同时有用户对其产品生态和较少的防护拒绝表示认可。

**标签**: `#AI Models`, `#API`, `#LLM`, `#Cloud Pricing`

---
{% endraw %}
