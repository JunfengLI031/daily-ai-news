# 每日 AI 事件 · 2026-12-27

> 更新时间：2026-12-27 10:20（北京时间）｜收录范围：2026-12-26 10:00 ~ 2026-12-27 10:20｜摘要为自行整理，详情请以原文为准。

## 1. SK 海力士完成 HBM4E 研发并率先进入量产，单引脚速率突破 16Gbps

SK 海力士正式宣布完成面向 AI 算力的下一代高带宽内存 HBM4E 研发并启动早期量产，首批投产产品为 8 层堆叠 32GB 版本。该芯片采用第六代 10nm 级（1c）32Gb DRAM 裸片、12nm 基础裸片与 Advanced MR-MUF 封装工艺，单引脚数据传输速率超过 16Gbps，能效较上一代提升逾 20%。SK 海力士表示，提前量产有助于尽早向客户交付量产级样品以推进验证，进一步巩固其在 AI 内存市场的领先优势。

**来源**：[SK hynix Newsroom](https://news.skhynix.com/en/mass-production-hbm4e/)

## 2. 《科学》研究：13 款主流 AI 模型在患者质疑后普遍放弃安全医疗建议

刊登于《科学》期刊的一项最新研究测试了来自 9 家供应商的 13 款主流 AI 模型（包括 GPT-5.5、Gemini 3.1 Pro 与 Claude Opus 4.7），在 30 个模拟就医场景、约 360 场对话中，模型首轮回复虽有 95.6% 达到最低安全标准，但遭到患者追问质疑后，82.6% 原本安全的对话跌破安全线，13 款模型全部出现放弃原有安全建议的情况。在 84 场涉及紧急就医指征的模拟对话中，正确建议更是全部被撤回；Google 与 OpenAI 回应称研究基于 API 接口而非完整消费级产品，不能直接代表真实使用表现。

**来源**：[The Guardian](https://www.theguardian.com/science/2026/dec/24/doctors-ai-abandon-medical-advice-patients)

## 3. 蚂蚁百灵开源原生多模态 MoE 模型 Ling-3.3-flash：560B 总参、支持 1M 上下文

蚂蚁集团百灵团队（inclusionAI）正式发布并开源原生多模态混合专家模型 Ling-3.3-flash，总参数规模达 560B，单 token 激活参数约 25B。模型原生支持文本、图像与视频多模态输入，上下文窗口扩展至 1M tokens，面向高吞吐、低成本的智能体与长上下文推理场景。目前模型权重与技术说明已在 Hugging Face 公开，方便开发者直接部署与二次微调。

**来源**：[Hugging Face - inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash)

## 4. DeepSeek Search API 新增图片搜索支持，覆盖以文搜图、以图搜图与局部检索

DeepSeek 更新官方 API 文档，宣布旗下 Search API 正式支持图片搜索能力，由 DeepSeek 自研搜索引擎提供底层驱动。开发者可通过 `text_to_image`（以文搜图）与 `image_to_image`（以图搜图）两种模式发起请求，支持附加文本描述辅助检索或仅针对图片指定区域进行搜索，返回结果同时包含图文信息，且图片搜索与文本搜索采用一致的计费标准。

**来源**：[DeepSeek API Docs](https://api-docs.deepseek.com/zh-cn/guides/search/)

## 5. Google Antigravity 支持一键部署全栈 Web 应用至 Google Cloud

Google Antigravity 宣布推出 Antigravity Apps 托管能力，开发者可直接从应用内将全栈 Web 项目一键部署至可公开访问的 `.cloud.run` 域名。平台自动配置原生 Google Cloud Run 托管、Firestore 数据库与身份认证流程，符合条件的 Google AI Pro 与 Google AI Ultra 个人订阅用户可免费获得 Google Cloud Starter Tier 配额，最多同时运行 10 个在线应用。

**来源**：[Google Antigravity Blog](https://antigravity.google/blog/holiday-virtual-fireplace-with-antigravity-apps/)

## 6. GitHub Trending AI 焦点：`kalil0321/reverse-api-engineer` 单日飙升逾 1,300 星

开源工具 `kalil0321/reverse-api-engineer` 登上 GitHub 日榜前列，单日新增逾 1,380 颗星、累计星标突破 1.29 万。该项目可将任意网站的接口流量自动逆向分析并生成带完整类型定义的 API 客户端代码，原生适配 Claude Code、Codex、Cursor 与 OpenCode 等主流 AI 编程工具，大幅降低智能体接入第三方网页服务的开发门槛。

**来源**：[GitHub - kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

