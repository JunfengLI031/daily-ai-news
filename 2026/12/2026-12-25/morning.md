

## 1. 腾讯混元开源 Hy4.1 flash 模型：220B 总参数、12B 激活，支持 1M 上下文

腾讯混元团队正式发布并开源 Hy4.1 flash 及其 INT4 量化版，权重已上线 Hugging Face、ModelScope 和 AtomGit。该模型采用 MoE 架构，总参数 220B（含约 64B Engram 参数）、每 token 激活 12B，原生支持文本与图像输入及最高 1M tokens 上下文窗口，在 OSWorld 2.1 上任务成功率达 74.9%。API 维持原有低价（每百万 tokens 输入 0.5 元、输出 2 元），并已接入元宝、ima、WorkBuddy 等产品与多个推理框架。

**来源**：[Hugging Face - tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | [AI Model DB](https://aimodeldb.com/news/2026-12-tencent-hy4-1-flash-open-weight)

## 2. OpenAI 为 ChatGPT 与 Codex 升级专用声音生成能力，支持高保真分层立体声

OpenAI 宣布为 ChatGPT 和 Codex 接入专为声音生成构建的新模型，可根据文本提示生成并叠加逼真的音效、环境声、器乐与人声，输出高保真立体声，适用于游戏、视频与动画等创作场景。该能力支持多款推理模型，与 GPT-6.3 Astra 搭配时更能结合视觉线索同步声音并精细调整声景。该功能正面向全球所有付费 ChatGPT 套餐的网页端与桌面端逐步推出，暂不支持独立歌曲生成、特定艺人风格或声音克隆。

**来源**：[OpenAI Developers (X)](https://x.com/OpenAIDevs/status/2135893542556123305) | [Neowin](https://www.neowin.net/news/openai-brings-sound-generation-to-chatgpt-and-codex-for-all-paid-users/)

## 3. xAI 确认 Grok 4.8 采用 1.8T Looped 架构模型，3.6T 版本已启动训练

Elon Musk 在 X 发文透露，xAI 已决定在 Grok 4.8 中采用 1.8T Looped 架构模型，因其在评测中表现大幅超越 1.7T 非循环（unlooped）版本。目前该 1.8T 模型正处于强化学习（RL）阶段且性能持续提升，xAI 计划在圣诞节后不久发布至少一个 Beta 版本。同时，参数规模更大的 3.6T Looped 模型已正式开训，融入了更多独特训练数据，预计约 20 天后完成训练。

**来源**：[Elon Musk (X)](https://x.com/elonmusk/status/2136222634945790377) | [Neural Daily News](https://neuraldailynews.com/xai-grok-4-8-1-8t-looped-model-3-6t-training.html)

## 4. Google 发布 Gemini 4 医学能力评估报告：12 项基准领先 10 项，成本大幅下降

Google 研究团队与多家临床合作机构在 arXiv 发布《Capabilities of Gemini 4 in Medicine》研究报告，在未经定制微调的情况下对 Gemini 4 系列模型进行了系统医学评测。结果显示，Gemini 4 在 12 项医学基准测试中领先 10 项；其中 Gemini 4 Neon 综合均分最高，预估 API 成本比表现最佳的外部对比模型 Claude Opus 5.5 低 2.6 倍，而 Gemini 4 Helium 在成本低 6.1 倍的条件下追平了 Opus 5.5 的准确率。报告同时验证了模型在多轮工具调用、急诊场景避免无端拒答以及多智能体验证下的进一步增益。

**来源**：[arXiv:2612.38225](https://arxiv.org/abs/2612.38225)

## 5. 快手可灵 Kling 4.5 Preview 登顶 Artificial Analysis 文生视频与图生视频双榜单

快手可灵（Kling）视频模型 Kling 4.5 Preview 在 Artificial Analysis 权威评测中同时拿下 Text-to-Video 与 Image-to-Video 双榜第一。该模型单次可生成最长 45 秒的视频，原生支持口型同步对白、配乐与双声道立体声效，并接受长达 16,000 tokens 的提示词。此外，Kling 4.5 Preview 提供低成本 480p Draft Mode 供创作者先预览镜头调度，确认后再渲染 1080p 成片。

**来源**：[AlphaSignal](https://alphasignal.ai/news/kuaishou-s-kling-4-5-preview-tops-every-video-benchmark-with-45-second-scenes)

## 6. 字节跳动 Seed 大模型团队原“一号位”吴永辉被曝将离职，返回美国硅谷

据澎湃新闻从多个信源确认，字节跳动核心大模型团队 Seed 原负责人、前 Google Fellow 及 DeepMind 研究副总裁吴永辉即将从字节跳动离职，出于个人和家庭考量将返回美国硅谷工作生活。吴永辉曾在谷歌任职近 17 年，是谷歌神经机器翻译（GNMT）等项目的核心贡献者，于 2025 年 2 月高调加盟字节并执掌 Seed 团队，在任约 22 个月。截至报道发布，字节跳动尚未对此事作出公开回应。

**来源**：[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34780711)

