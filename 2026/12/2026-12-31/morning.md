# 每日 AI 事件 · 2026-12-31

> 更新时间：2026-12-31 10:25（北京时间）｜收录范围：2026-12-30 10:25 ~ 2026-12-31 10:25（北京时间）｜摘要为自行整理，详情请以原文为准。

## 1. 美国 NSA 点名四类加密算法易受 AI 辅助数学发现影响，敦促加快后量子迁移

美国国家安全局（NSA）联合多家联邦机构发布最新联合声明，点名 DSA 数字签名算法、已弃用的 Diffie-Hellman 群组、基于椭圆曲线配对的密码算法，以及除 P-384 和 P-521 之外的素域椭圆曲线算法（含广泛使用的 P-256 与 Ed25519）存在受 AI 辅助数学研究影响的风险。声明建议对前三类算法立即采取缓解措施，并加快淘汰 P-256 与 Ed25519 等机制，同时重申对 P-384 与 P-521 曲线的信心。此前 OpenAI 与 Anthropic 均披露在测试未发布模型期间独立发现了密码学薄弱环节并向政府通报，各方因此呼吁提速向后量子密码标准迁移。

**来源**：[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)

## 2. 甲骨文拟向博通借款至多 157 亿美元，用于采购 OpenAI 定制 AI 芯片 Jalapeño

据监管文件及 The Information 报道，甲骨文（Oracle）已安排向博通（Broadcom）借款至多 157 亿美元，提款期限延至 2029 年 3 月，用于采购数据中心硬件设备。知情人士称，这笔融资将用于采购 OpenAI 与博通联合设计的定制 AI 推理芯片 Jalapeño，随后由甲骨文持有并将算力回租给 OpenAI 用于内部工作负载。博通在此交易中同时扮演定制芯片合作供应商与资金提供方双重角色，凸显超大规模 AI 基础设施建设中供应链金融模式的深化。

**来源**：[SiliconANGLE](https://siliconangle.com/2026/12/30/oracle-reportedly-borrowing-up-to-15-7b-from-broadcom-to-buy-openai-chips/)

## 3. OpenAI 硬件副总裁称不排除自建晶圆厂，AI 模型正深度参与芯片与数据中心优化

OpenAI 硬件副总裁 Richard Ho 在接受 Semafor 采访时表示，面对训练与推理端持续攀升的算力需求，OpenAI 并不排除未来自建芯片晶圆厂、走向完全垂直整合的可能。他透露，OpenAI 现有 AI 模型已开始辅助优化定制芯片、机架网络与散热系统设计，并协助排查连接器、机架螺丝和激光器等供应链环节问题。此外，OpenAI 计划于 2028 年在俄亥俄州启用一座规划 IT 算力规模达 8 吉瓦的数据中心，用于部署其 Jalapeño 加速器，同时对与英伟达、谷歌及 AMD 的硬件合作保持开放。

**来源**：[Semafor](https://www.semafor.com/article/12/30/2026/openais-chip-guru-considers-going-full-vertical)

## 4. Meta 首席 AI 官汪滔闭门言论录音曝光并公开致歉

《纽约时报》曝光了 Meta 首席 AI 官汪滔（Alexandr Wang）今年夏季在投资机构 Greenoaks 闭门活动上的发言录音，他在讨论中称人类「愚蠢」并使用不当措辞，同时表示 AI 在创办和经营企业上终将胜过人类、可能替代大量人类工作并重塑经济格局。录音曝光后，汪滔在 X 平台公开致歉，承认相关措辞「完全愚蠢且错误」，同时辩称报道存在断章取义、当时是在被要求探讨极端未来假设场景的辩论环节发言。Greenoaks 方面随后也证实，该环节系刻意设计的假设性推演练习。

**来源**：[The Guardian](https://www.theguardian.com/technology/2026/dec/30/meta-chief-apologizes-ai-comments)

## 5. 微软 AI CEO Mustafa Suleyman 发布 2027 年 AI 十五项预测

微软 AI 负责人 Mustafa Suleyman 在 X 平台发布 2027 年 AI 十五项预测，认为 AI 能力有望在 2027 年底前全面超越人类个体，前沿实验室将凭借百倍级算力差距拉开与开放权重模型的距离，且前沿 API 访问可能引入基于风险的 KYC 审查。他在预测中还提到，AI 在医疗诊断上有望超越顶尖医生团队，蛋白质与抗体设计将出现论文层面的高频突破，同时人形机器人年出货量可能突破 10 万台。Suleyman 警告 2027 年可能出现局部失控或关键基础设施遇袭风险，呼吁各国加强安全协作并对自主递归自我改进（RSI）建立监管机制。

**来源**：[Business Insider](https://www.businessinsider.com/microsoft-ai-chief-mustafa-suleyman-ai-predictions-2027-2026-12)

## 6. 阿里通义千问发布 Qwen-Image-3.5，支持百轮连续编辑与原生 RGBA 透明输出

阿里巴巴通义千问团队正式发布新一代图像生成与编辑模型 Qwen-Image-3.5，覆盖文生图、图生图与多轮交互式编辑场景，在视觉理解、推理与指令遵循精度上较前代进一步提升。新模型主打在超过 100 轮连续编辑后仍能保持像素级主体一致性，单次请求最多支持融合 10 张参考图进行人物、物体与风格组合，并可直接输出四通道 RGBA 透明背景图像，便于海报设计与游戏引擎直接调用。模型已同步上线阿里云百炼（Model Studio）与 QwenCloud API，支持数十种语言的原生文字渲染。

**来源**：[MarkTechPost](https://www.marktechpost.com/2026/12/30/alibaba-qwen-image-3-5-image-editing-model/)

