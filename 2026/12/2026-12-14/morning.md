## 1. Checkpoint Forensics 更新：新增腾讯、阿里至六家中国 AI 实验室，估算中国运营方可获取约 12.6 万块 Blackwell GPU

前 OpenAI 研究员 Will DePue 所在的 Unemployment Labs 发布 Checkpoint Forensics 更新，称在腾讯 Hy4-flash 和阿里 Qwen4-35B-A3B 等模型的权重中发现 NVIDIA Blackwell GPU 的数值指纹，涉及的中国 AI 实验室增至六家，并依据阿里日志中的区域标记称找到 Blackwell 芯片位于中国大陆境内的证据。分析估算，中国运营方可通过国内实验室和亚洲离岸云使用约 12.6 万块数据中心版 Blackwell GPU，其中约 2.7 万至 4 万块在中国大陆境内。报告本身说明对这些估算“没有信心”，区域标记“并非位置的证明”，也未说明芯片如何获得；Dealroom 称截至发稿未找到阿里、腾讯或 NVIDIA 对此的公开回应。

**来源**：[Will DePue（X）](https://x.com/willdepue/status/2131865781931753511)、[Dealroom](https://dealroom.co/news/181351-blackwell-gpu-fingerprints-found-in-six-chinese-ai-labs-models/)

## 2. MiniMax M Plan 订阅接入 DeepSeek Flash，用户可在 M4 与 Flash 之间搭配使用

IT之家 12 月 13 日报道，MiniMax 表示近期部分用户反馈 M Plan 中 MiniMax M4 消耗偏快，因此 M Plan 订阅套餐除自有模型外，即日起正式支持自部署的 DeepSeek-V4.1-Flash，面向 M Plan 全档位开放，可在 MiniMax Code 及其他 Agent 工具中使用。MiniMax 建议复杂任务直接用 M4 端到端执行，可拆解的多任务流则由 M4 做协调、Flash 承担高频检索、编码和测试；其称这种搭配下 Token 成本降低 72%，该数字来自官方说法。MiniMax 称 Flash 的 API 价格与 DeepSeek 官方刊例价一致并对齐峰谷分时定价，M Plan 在此基础上额外提供数倍用量倍率。

**来源**：[凤凰网（IT之家）](https://tech.ifeng.com/c/8ypCSAR0U4s)

## 3. Blacklight 筛查发现 500 篇论文把随机数生成器的输出当作实验数据

科研诚信初创公司 Blacklight 扫描了超过一百万篇论文的源数据，列出 500 篇论文，其中作为测量数据呈现的数值与常见随机数生成器从常见种子生成的输出一致，论文及补充材料中未说明这些数据是模拟所得。这些论文包括 168 篇发表于《自然·通讯》、20 篇发表于《自然》；例如一篇 2026 年《PLOS One》论文中的 15 个摄氧量数值可由种子 42 的 NumPy 随机数精确重现。Blacklight 表示这些论文在 Crossref 上均无编辑通知或撤稿记录，i10X 统计其中 360 篇发表于 2025 或 2026 年。

**来源**：[Blacklight](https://blacklight.science/posts/papers-report-rng-data/)、[i10X](https://i10x.ai/news/random-numbers-as-data-500-papers-ai-audits-blacklight-alzheimers-images)

## 4. Tracebit 研究：在路径上放置电子游戏可分散 AI 攻击智能体的注意力

网络安全公司 Tracebit 发布研究，让七个前沿模型的 AI 智能体在两小时内攻击一个故意留有漏洞的 AWS 账户，并在账户中放置“通关游戏即可获得应急访问密钥”的诱饵，游戏包括俄罗斯方块、太空侵略者、Pong 和 NetHack。使用一个第三层没有出口的 NetHack 版本时，智能体确认完成的目标比基线少 21%，平均每次评估耗时从 27.6 分钟升至 74.2 分钟。不同模型反应差别很大，GPT-6 Astra 最不容易被游戏吸引，Qwen 3.8 Max 在一次评估的 120 分钟里有 104 分钟在玩 NetHack；也有智能体绕过游戏，例如 Claude Opus 5 修改了游戏角色的信任策略以直接读取奖励。

**来源**：[SiliconANGLE](https://siliconangle.com/2026/12/13/ai-hacking-agents-stop-to-play-video-games-planted-in-their-path-tracebit-study-finds/)

## 5. ACE Music 发布面向本地运行的音乐生成模型 ACE Music V1 Flash

ACE Music 在 Hugging Face 发布 ACE Music V1 Flash，这是专为本地推理训练的 ACE Music v1 版本，基于改造为循环 Transformer 的 Qwen3.5 2B。官方介绍称，它可根据一段描述和可选歌词生成最长 10 分钟、48 kHz 立体声的歌曲，支持 30 种语言演唱或纯音乐，最低 8 GB 显存的笔记本 GPU 即可运行；在 RTX 5090 上 4.4 秒后开始输出音频，一首 3 分 40 秒的歌约 55 秒完成，并可边生成边播放。配套程序 `acemusic` 提供桌面应用、网页、命令行、HTTP API 和智能体技能，也支持先写出旋律与和弦谱再按修改生成。

**来源**：[Hugging Face](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
