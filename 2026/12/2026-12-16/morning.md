## 1. Google DeepMind 发布音乐模型 Lyria 4，主打协作式共同制作

Google DeepMind 于 12 月 15 日发布音乐生成模型 Lyria 4，把它定位为录音室里的协作者。模型在生成音频前先制定带时间戳的歌曲结构规划，曲目时长从 45 秒到最长 5 分钟，并以 48kHz 渲染。它支持用用户自己的录音作为参考，单独修改某个段落或乐器，切换曲风，以及在保留演唱者音色、旋律和节奏的情况下做跨语言歌词翻译。

Lyria 4 已在 Google Flow Music、Gemini API 和 Google AI Studio 推出，Gemini 应用面向符合条件的 Google AI Ultra 订阅用户以早期预览形式开放，企业版 Gemini 则通过 API 提供私有预览。Google 称每首生成或编辑的曲目都带有不可感知的 SynthID 音频水印，可在 Gemini 应用或 SynthID 检测门户核验。

**来源**：[Google Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

## 2. Google 发布决策模型 Gemini Decision 2，Decision Index 并列第一

Google DeepMind 发布决策模型 Gemini Decision 2。与逐字生成文本的模型不同，它接收文本、图像、音频、视频或 PDF，以及固定问题，一步返回各选项的概率分数，可在一次请求中对同一输入回答大量判断题、选择题或量表打分题。

官方称该模型在 Artificial Analysis Decision Index 上以 79 分并列第一，较上代提升 13 分，端到端 API 延迟降至 120–170 毫秒。它已通过 Google AI Studio 的 Gemini Decisions API 提供，并在 Gemini for business 公开预览；输入价格仍为每百万 token 0.10 美元，输出不计费。

**来源**：[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

## 3. Claude 推出手机主屏小组件 beta，可用自然语言生成

Anthropic 在 Claude 的 iPhone、iPad 和 Android 应用中推出主屏幕小组件 beta，面向 Pro、Max 和 Ultra 套餐。用户在对话里描述想看的内容和样式，Claude 即可生成会议准备、发布倒计时等组件；每个组件可连接一个已授权应用，或使用经批准的网站。

该功能要求 iOS 26.4 或更高版本，或 Android 12 或更高版本。组件在应用关闭时通常每 15 至 60 分钟刷新一次；连续七天未打开应用，更新会暂停。创建组件以及组件向 Claude 发起的请求都计入套餐用量。Anthropic 称目前无法分享组件，多数健康与金融连接器不受支持。

**来源**：[Claude 更新日志](https://claude.com/changelog/home-screen-widgets-from-claude)、[Claude](https://claude.com/resources/articles/make-widgets)

## 4. 可灵发布 Kling 4.5 Preview，单次最长生成 45 秒视频

快手可灵于 12 月 14 日发布视频模型 Kling 4.5 Preview，面向订阅用户开放抢先体验，并向部分企业客户和开发者提供 API，支持 MCP 与 CLI。官方称单次生成最长 45 秒，提示词最多 16,000 token，可同时规定镜头顺序、画面细节、人物动作和叙事节奏。

新版本改进了高速运动、复杂运镜和人物表演，并升级对白、音乐和音效。新增 Draft Mode：先用较低成本的 480p 样片验证创意，再生成 1080p 成片。可灵称这是预览版，正式版仍在继续打磨。

**来源**：[Kling AI](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)

## 5. NVIDIA 发布开放的 8B 决策模型 Nemotron 3.5 Decision

NVIDIA 于 12 月 15 日发布首个决策模型 Nemotron 3.5 Decision，这是一个开放、可定制的 8B 模型。它接收状态、问题和选项，直接为每个选项返回概率，不生成文本，可用于智能体的工具选择、安全检查和路由。

官方称，在 Decision Index 上，该模型在单张 NVIDIA RTX PRO 6000 上每次决策的中位延迟约 18 毫秒，是 50 亿至 100 亿参数规模中最低的。模型提供 fast 和 accurate 两种模式，并可用 NVIDIA NeMo AutoModel 和 PyTorch 的开放配方，在自有样本上继续训练。

**来源**：[NVIDIA Technical Blog](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)

## 6. Anthropic 发布智能体规模化研究：内部约 4.3 万个智能体同时运行

Anthropic Institute 于 12 月 15 日发布报告《Evidence from scaling agents at Anthropic》。报告称，截至 2026 年 10 月，其最常用的内部智能体平台上约有 4.3 万个智能体同时运行，而员工约 5300 人；约四分之三的智能体以 10 个及以上的团队协作。

从 3 月到 10 月，相当于一个人一周或更久工作量的任务，在智能体产出中的占比从 4% 升至约 70%。报告用“team scaling factor”衡量更大的智能体团队能多快达到同一表现水平，并称更大的团队能以略多的算力更快达到该水平；若时间足够，较小团队最终也能达到相近表现。

**来源**：[Anthropic](https://www.anthropic.com/institute/scaling-agents)
