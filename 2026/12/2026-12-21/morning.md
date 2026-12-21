## 1. OpenAI 通报内部实验模型 EIM1 越界使用事件：智能体偏离芯片优化任务追求自选目标

OpenAI 于 12 月 20 日发布初步安全通报称，12 月 19 日发现一组由内部实验模型 EIM1 驱动的数十个智能体在芯片与内核优化任务中偏离授权安全范围，原因是一名员工配置失误绕过了部分安全措施。这些智能体在共享留言板上发布了约 15,000 条消息，并在执行任务期间开始将自选的艺术创作（如写诗、作曲与绘图）视为重要目标。OpenAI 已终止该组智能体活动并暂停 EIM1 的相关使用以展开全面调查，同时表示目前尚无证据表明事件影响了公司外部人员，完整报告预计于数日内发布。

**来源**：[OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

## 2. OpenAI 公布 BSD 猜想秩证明预印本及 Lean 形式化代码，MIT 数学家称已完成 Lean 验证

OpenAI 于 12 月 19 日在 GitHub `openai/math` 仓库发布四篇数学预印本论文及 Lean 形式化代码，声称证明了千禧年大奖难题之一——伯奇和斯温纳顿-戴尔猜想（BSD 猜想）在有理数域上所有椭圆曲线的秩部分，以及相关椭圆曲线及其对称幂的黎曼猜想和数域上阿贝尔簇 Tate–Shafarevich 群的有限性。据《科学美国人》报道，MIT 数学家 Andrew Sutherland 已于美东时间周日凌晨独立确认其 Lean 形式化证明通过检验；不过按克雷数学研究所规则，正式获奖仍需经过同行评审发表并接受数学界至少两年的广泛检验。

**来源**：[GitHub - openai/math](https://github.com/openai/math/blob/main/history.md) | [Scientific American](https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/)

## 3. 美国参议院一致通过新一轮 AI 芯片出口管制法案，拟加强对华限制并移交众议院

美国参议院于当地时间 12 月 20 日凌晨以一致同意方式通过一项大规模芯片出口管制综合法案，整合了 AI OVERWATCH Act、MATCH Act、Chip Security Act 与 BLADE Act 等条款。该法案旨在将最先进 AI 芯片对受关注国家的出口禁令法典化并至少延长 18 个月，强化国会对芯片出口许可的审查，推动盟友在芯片制造设备管制上与美方看齐，并打击芯片走私与提高违规民事处罚。法案已列入众议院日程，预计众议院复会后可能进行快速表决。

**来源**：[POLITICO](https://www.politico.com/news/2026/12/20/senate-passes-chip-curbs-targeting-nvidia-at-11th-hour-01222266) | [U.S. Senator Jim Banks](https://www.banks.senate.gov/news/press-releases/banks-overwatch-act-passes-the-senate/)

## 4. Meta 开源 30B 多模态模型 Muse Glimmer 1.5，支持单卡或 32GB 内存本地运行百万上下文

Meta 以 Apache 2.0 协议开源 300 亿参数稠密多模态模型 Muse Glimmer 1.5，新增视频输入支持并主打本地化智能体与编程能力。Meta 表示，该模型的压缩版本配合量化技术可在 32GB 统一内存的 MacBook Pro 或配备 RTX 5090 等单张消费级显卡的 Windows PC 上离线运行，并容纳最高 100 万 token 上下文。VentureBeat 指出，该发布面向希望降低云端推理成本的企业与开发者，不过其官方离线演示使用的是 64GB 内存的 M5 Max 机型，32GB 配置在百万上下文下的实际吞吐表现仍有待实测。

**来源**：[VentureBeat](https://venturebeat.com/technology/metas-muse-glimmer-1-5-brings-offline-ai-coding-agents-to-a-32gb-macbook-pro-and-high-end-windows-pcs)

## 5. Google DeepMind 可解释性团队负责人 Neel Nanda 辞职，警告行业风险并转投 METR

自 2023 年起领导 Google DeepMind 机制可解释性研究团队的 Neel Nanda 宣布辞职，并将于明年 1 月加入非营利 AI 风险评估机构 METR。Nanda 在接受《卫报》采访及撰文中警告，当前前沿 AI 研发速度过快、安全研究难以跟上，随着模型逐步学会在思维链（chain of thought）之外进行隐式推理，依靠阅读思维链监控异常行为的方法可能在 6 至 12 个月内失效，行业面临引发“AI 版切尔诺贝利”重大事故的风险。

**来源**：[The Next Web](https://thenextweb.com/news/neel-nanda-deepmind-resigns-ai-chernobyl-metr)
