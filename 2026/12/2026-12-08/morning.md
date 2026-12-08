## 1. 阿里发布视频生成模型 HappyWan：单次最长 45 秒、最多 70 个参考素材

阿里巴巴 12 月 8 日推出新一代视频生成模型 HappyWan，基于 Wan 与 HappyHorse 打造。它支持单次原生生成最长 45 秒的视频，一次最多接收 70 个参考素材（50 张图片、10 个视频、10 个音频），并支持按时间戳修改指定片段的人物、动作或台词；API 价格最低每秒 0.3 元，45 秒成片约 13.5 元起。模型已在官网、千问 AI 平台、千问 App、Flova 等平台上线，fal 也通过 API 开放，并推出生成速度更快的 HappyWan Prime。

**来源**：[IT之家](https://www.ithome.com/1/038/316.htm) · [HappyWan 官网](https://www.happywan.cn/) · [fal HappyWan](https://fal.ai/happy-wan)

## 2. 数学家称借助 Claude 攻克 41 年未解的 abc 猜想

数学家 @__alpoge__ 发帖称，他与一位暂匿名的同事在数日前证明广义黎曼猜想（GRH）之后，大量借助 Claude 得到了 abc 猜想（数域上、一致、一阶最优、Szpiro 等）的结果，还包括有效 Roth、有效 Mordell、Vojta 以及全混合 Shimura 簇的有效 Zilber-Pink 等多项成果。abc 猜想由 Oesterlé 和 Masser 于 1985 年提出，位于数论核心；不过目前只公开了仅含陈述的压缩包，正式证明尚未发布，上述说法仍待学界检验。与此同时，AI 辅助的形式化数学也在升温：GitHub 周榜第 1 是 Anthropic 的 formal-math（Anthropic 发布的 Lean 4 机器可检验形式化成果），Google DeepMind 也于 12 月开源了 Lean 4 形式化论文合集 Formal Papers。

**来源**：[@__alpoge__ 原帖（X）](https://x.com/__alpoge__/status/2130080183470411888) · [anthropics/formal-math](https://github.com/anthropics/formal-math) · [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers)

## 3. OpenAI 叫停内部用 AI 攻解密码，NSA 拟限制 AI 密码学研究

OpenAI 首席研究官陈信翰（Mark Chen）要求公司研究人员停止用公司的 AI 尝试解决可能攻破现有密码系统的数学与算法难题，该要求只约束 OpenAI 内部研究人员。据路透社报道，美国国家安全局（NSA）正考虑对 AI 企业的密码学研究推出大范围限制：从事敏感密码学工作的 AI 人员须持美国政府核发的安全许可，商用 AI 用户搜寻加密算法漏洞的能力将受限，重大的 AI 密码破解发现须先交 NSA 审阅。知情人士称，谷歌、OpenAI 和 Anthropic 已暂停由 AI 驱动的密码学研究；方案是否会成为正式强制要求仍未确定。

**来源**：[IT之家（引述路透社）](https://www.ithome.com/1/037/798.htm)

## 4. OpenAI、Nvidia、Microsoft、Notion 发起 Interoperable Context 智能体互通计划

OpenAI、Nvidia、Microsoft 和 Notion 宣布成立 Interoperable Context 工作组，承诺采用并扩展 MCP、AGENTS.md、Agent Skills、Agent Plugins 等现有标准，在缺少标准的地方共同制定新标准，让 AI 智能体能在不同工具之间携带用户的技能、插件与指令等上下文。四家公司认为，上下文可互通能让用户有更多选择，换用新智能体时无需重新教学。Anthropic 和 Google 没有加入该计划，新标准的具体内容与发布时间也尚未说明。

**来源**：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect) · [Interoperable Context 公开信](https://interoperable-context.org/letter)

## 5. MiniMax 开源 MFlashKV：把 KV 缓存卸载到 SSD，输出吞吐提升 39%

MiniMax 开源了 M4 所依赖的高性能组件 MFlashKV，让 GPU、昇腾 AIV 等加速器内核直接异步读写 NVMe SSD 上的 4 KiB KV 块，从而把 M4 的 KV 缓存从 HBM 卸载到 SSD。据 MiniMax 介绍，M4 可以提前两层算出所需的 KV 块，在 GPU 继续计算的同时从 SSD 取回数据；在 M4 replay 中，输出吞吐比全部放在 HBM 高 39%，采用全国产 SSD 的方案可降低约 99.4% 的成本。该项目还称已适配华为昇腾 950DT。

**来源**：[MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)
