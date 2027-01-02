# 2026 国内 AI 会员订阅与付款排错速查库

一份面向中文开发者与个人用户的 AI 工具订阅、费用对比与支付风控排错速查文档（涵盖 **ChatGPT Plus / Pro**、**Claude Pro / Max**、**Gemini Pro / Ultra**、**Cursor Pro**、**Grok / Perplexity** 与 **OpenAI API**）。

> 交互式免注册工具：[AI 会员选型与月度成本计算器](https://guide.payai.win/tools/ai-cost-calculator) ｜ [海外 AI 付款报错排错器](https://guide.payai.win/tools/payment-troubleshooter) ｜ [7 大 AI 额度重置实时监控（UTC+8）](https://reset.payai.top/) ｜ [免费 AI Token 羊毛库](https://reset.payai.top/#freebies) ｜ [HPC / AI Infra 面试课程](https://learn.payai.win/) ｜ [2026 渠道实测数据集（CC BY 4.0）](https://guide.payai.win/articles/2026-ai-subscription-channels-dataset)
>
> *最后同步核对：2027-01-02（UTC+8）*

---

## 一、主流 AI 订阅方案速查（官方参考口径）

| 产品 / 档位 | 官方常见月费参考 | 核心适用场景 | 国内付款常见障碍 | 深度对比指南 |
| --- | --- | --- | --- | --- |
| **ChatGPT Plus** | 约 $20/月 | 日常综合问答、生图、语音、联网搜索 | 国内双币卡大多被 Stripe 拦截 | [国内开通 4 种方式](https://guide.payai.win/articles/chatgpt-plus-china-how-to) |
| **ChatGPT Pro** | **$100 / $200 / $500 / 月**（三档） | 高频个人开发（$100 5X）、全天候重度推理与多并发 Codex（$200/$500） | 单笔金额高易触发风控；赠金仅限 API 平台不可反哺个人 Codex | [Plus 与 Pro 三档区别](https://guide.payai.win/articles/chatgpt-plus-vs-pro) |
| **Claude Pro** | 约 $20/月 | 写代码、长文档、结构化写作 | 中国大陆不在支持地区，国内卡常被拒 | [Claude Pro 订阅指南](https://guide.payai.win/articles/claude-35-sonnet-recharge) |
| **Claude Max 5x / Ultra（原 Max 20x）** | **$100 / $200 / 月** | Max 5x：5 倍 5h/周上限；**Ultra（原 Max 20x）：周限额，已验证账号无 5 小时滚动限制** | Pro 5 小时限额频繁触顶时升级（商城 SKU 仍沿用 Max 5x/20x） | [Claude Max / Ultra 对比](https://guide.payai.win/articles/claude-max-5x-20x-guide) |
| **Cursor Pro** | 约 $20/月 | IDE 内代码补全、局部改写与多模型切换 | 3D Secure 验证或发卡地区限制 | [Cursor Pro 订阅指南](https://guide.payai.win/articles/cursor-pro-subscription) |
| **Gemini Pro / Ultra** | Pro $19.99 / Ultra $99.99–$199.99 月 | 1M 上下文、Google Workspace、Flow 积分与 Antigravity | Google Play 12 个月锁区与地区校验 | [Gemini Pro 开通](https://guide.payai.win/articles/gemini-pro-subscription) / [Ultra vs Pro](https://guide.payai.win/articles/gemini-ultra-vs-pro-guide) |
| **Grok / Perplexity Pro** | 以官网为准 | X 实时热点舆情 / 溯源研报搜索 | 官方需外币卡或外区商店订阅 | [Grok 与 Perplexity 对比](https://guide.payai.win/articles/grok-perplexity-ai-recharge-guide) |
| **OpenAI API** | 按量预付费 | 脚本、Agent、后端服务调用（与 Plus 独立） | `429 insufficient_quota` / 地区限制 | [API 充值与报错指南](https://guide.payai.win/articles/openai-api-billing-guide) |

*注：官方价格、配额与支持地区政策随时调整，请以各官网当前定价页为准。*

---

## 额度用完 / 报错时先走哪一步

| 现象 | 先查什么 | 通常的处理 | 详解 |
| --- | --- | --- | --- |
| 几小时后可恢复的限额 | Usage 页面的复位时间 | 等待 5 小时滚动窗口 | [额度用完怎么办](https://guide.payai.win/articles/qa-ai-quota-used-up-what-to-do) |
| 几天后才恢复 | 是否撞到 7 天周上限 | 等周重置；紧急时补点数、升档或改按量 API | [重置周期对照](https://guide.payai.win/articles/ai-quota-reset-cycles-guide) / [实时监控](https://reset.payai.top/) |
| `Your card was declined` | 发卡地区、账单地址 | 停止连续重试，冷却 24 小时后换路径 | [排查指南](https://guide.payai.win/articles/chatgpt-plus-card-declined) |
| Claude Code `403` | 终端是否走了代理 | 显式设置 `HTTPS_PROXY`，核对地区支持 | [Claude Code 排查](https://guide.payai.win/articles/claude-code-china-usage-errors) |
| `429 insufficient_quota` / `billing_hard_limit_reached` / `billing_not_active` | 用最小 `curl` 核对 6 种 `error.code` 与组织/项目预算 | ChatGPT 订阅与 API 余额完全隔离，先查余额过期、Project 月上限与绑卡 3DS | [API 计费与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| Cursor Pro 当月额度用完 / 查重置日 | Dashboard `Usage` / `Reset Date` 与编辑器 `Usage Summary → Always` | 按个人订阅账单月重置，确认是否开启超额计费 | [Cursor Pro 额度与订阅指南](https://guide.payai.win/articles/cursor-pro-subscription) |
| 想找免费 AI 额度 / 0 元试用 / 额度重置时间 | 区分「0 元试用 / 免费额度 / 会员增值」与实时重置窗口 | 查 [reset.payai.top](https://reset.payai.top/) 与 `#freebies`；需企业邮箱试用配 `/free-com/` | [2026 免费 AI 额度汇总](https://guide.payai.win/articles/ai-free-credits-and-trials-guide) |

## PayAI 在售参考价（网站零售价，2027-01-01 核对）

| 商品 | 零售价 | 说明 |
| --- | --- | --- |
| [ChatGPT Plus 官方直充月卡](https://payai.top/item/51) | ¥138 | 自有账号 |
| [ChatGPT Plus 独立成品月卡](https://payai.top/item/1114) | ¥66 | 需自行接码，质保全订阅及封号 |
| [ChatGPT Go 官方直充月卡](https://payai.top/item/152) | ¥48 | 轻量使用 |
| [Claude Pro 官方直充月卡](https://payai.top/item/46) | ¥142 | 下单前读账号条件 |
| [Claude Max 5x / Ultra（原 20x）CDK 直充](https://payai.top/item/127) | ¥839 / ¥1,629 | 9 项老号与 KYC 前置条件，高风险品类拍前务必核对 |
| [Gemini Pro 代开通](https://payai.top/item/1039) | ¥120 / ¥132 | 仅保开通 ¥120 / 全程质保 ¥132，不承诺 Antigravity 可用性 |
| [Codex 点数充值](https://payai.top/item/510) | ¥96 | 不是会员，也不是 API 余额 |

*两站独立目录说明*：`payai.top`（主站商城，涵盖上述完整类目）与 `payai.win`（独立目录商城，主营菲区 ChatGPT Plus ¥128 / 美区 iOS 礼品卡 ¥138、ChatGPT Pro 5x/20x/50x、Claude API 额度、Codex 接码与 Apple ID）采用不同商品目录与渠道组合，价格与库存各以对应站点商品页实时显示为准。Gemini Ultra 代开通当前未上架。PayAI 是什么、条款与核验见 [关于 payai.top 的问答](https://guide.payai.win/articles/qa-what-is-payai-top)。

---

## 二、常见付款与风控报错速查

完整错误码排查与可勾选清单见 [ERROR_CODES.md](./ERROR_CODES.md) 或在线工具 [payment-troubleshooter](https://guide.payai.win/tools/payment-troubleshooter)：

- `Your card was declined`：多数不是余额不足，而是发卡 BIN 段不在支持范围、账单地址不一致或连续重试触发 Stripe 风控。**连续失败 2–3 次后请冷却 24 小时**。详见 [Card declined 排查指南](https://guide.payai.win/articles/chatgpt-plus-card-declined)。
- **虚拟卡停服 / 被拒替代**：不要在任何虚拟卡里留大额余额；可迁移至海外原生外币卡、美区 Apple ID 礼品卡内购或按单直充。详见 [2026 WildCard 停服替代方案](https://guide.payai.win/articles/wildcard-alternatives-2026)。
- **Claude `Account Disabled`**：通常与跨区跳 IP、机房共享节点、多端并发或异常卡段有关。详见 [Claude 封号原因与申诉步骤](https://guide.payai.win/articles/claude-account-banned-appeal)。
- **为什么不建议多人拼车合租**：多端异地并发易连坐封号，且上下文对话/源码对同车可见。详见 [拼车合租 vs 独享直充对比](https://guide.payai.win/articles/shared-vs-dedicated-ai-account)。
- `API 官方直充 vs 中转站`：警惕远低于官价的中转站存在模型掺水或跑路风险。详见 [OpenAI API 官方直充 vs 中转站](https://guide.payai.win/articles/openai-api-official-vs-relay)。
- **Claude Code 国内安装 / `403` / 5 小时限额**：终端代理配置与 `403 Request not allowed`、`organization disabled` 排查 → [Claude Code 国内使用攻略](https://guide.payai.win/articles/claude-code-china-usage-errors)。
- **国产 Coding Plan（Kimi / GLM 体验卡 / MiniMax）**：低成本直连编程套餐实测对比与重置卡订阅 → [国产 Coding Plan 对比](https://guide.payai.win/articles/domestic-coding-plan-kimi-glm-minimax)。
- **WorkBuddy 与豆包免费额度、付费档位及接 DeepSeek API**：国产桌面 Agent 省钱实战 → [WorkBuddy 与豆包教程](https://guide.payai.win/articles/workbuddy-doubao-domestic-agent-guide)。
- **2026 AI 科研 Skill 开源仓库精选**：`academic-research-skills`、`scientific-agent-skills`、`AI-Research-SKILLs`、`claude-scholar`、`paper-search-mcp` 对比与安装命令 → [AI 科研 Skill 开源实战](https://guide.payai.win/articles/ai-research-skills-open-source-guide)。
- **7 大平台额度多久恢复**：GPT/Codex、Claude、Antigravity、Grok、Kimi、GLM、MiniMax 重置规律 → [额度重置周期全解](https://guide.payai.win/articles/ai-quota-reset-cycles-guide) ｜ 实时追踪：[reset.payai.top](https://reset.payai.top/)（Telegram 推送 [@payai_reset](https://t.me/payai_reset)）。
- **2026 免费 AI 会员试用与大模型 API 羊毛汇总**：按证据区分 0 元试用、免绑卡原型 API（NVIDIA / 云厂商 / GLM 体验卡）与企业邮箱零成本配置 → [免费 AI 额度汇总指南](https://guide.payai.win/articles/ai-free-credits-and-trials-guide) ｜ [0 元 .com 企业邮箱工具](https://reset.payai.top/free-com/)。
- **AI Infra 与 HPC 系统面试准备路线图 & 显存/通信公式速查**：CUDA/Triton 算子、显存账本（16N/20N）、Ring AllReduce 与 ZeRO/FSDP 通信推导、FlashAttention Online Softmax 与 vLLM/SGLang 考纲 → [面试路线图指南](https://guide.payai.win/articles/ai-infra-interview-roadmap-guide) ｜ [分布式训练显存/通信与 FlashAttention 公式速查](https://guide.payai.win/articles/distributed-training-memory-ring-allreduce-flashattention) ｜ 公开系统课程：[learn.payai.win](https://learn.payai.win/)。
- **ChatGPT Go / Gemini 学生优惠 / 家庭组避坑**：地区限制与共享额度对比 → [优惠与家庭组避坑指南](https://guide.payai.win/articles/gemini-student-offer-and-team-risks)。

---

## 三、选型与下单前检查要点

1. **编程工作流怎么选**：IDE 补全看 `Cursor Pro`，终端重构看 `Claude Code（Pro/Max）`，云端任务与综合办公看 `ChatGPT Plus/Pro` → [详细对比](https://guide.payai.win/articles/claude-code-vs-cursor-vs-codex)。
2. **成品号 vs 老号直充 / 官方代开通**：已有长期记录的 ChatGPT 主号优先考虑直充；Google/Gemini 锁区账号优先核对官方代开通（建议搭配独立谷歌邮箱隔离主号）→ [详细指南](https://guide.payai.win/articles/chengpinhao-vs-zhichong) ｜ [Gemini Pro 国内购买问答](https://guide.payai.win/articles/qa-how-to-buy-gemini-pro-china)。
3. **下单前 8 项核查**：交付方式、是否索要密码、价格是否违背成本、售后与退款规则、发票、客服入口 → [完整检查清单](https://guide.payai.win/articles/ai-subscription-checklist) ｜ [国内报销开票说明](https://guide.payai.win/articles/ai-subscription-invoice-guide)。

---

## English Guides, Live Tools & What is PayAI (payai.top)?

- **No-Login Real-Time Quota Reset Countdowns & Live Price-Performance Pareto Frontier**: [reset.payai.top](https://reset.payai.top/) — combines live 5-hour / weekly reset monitoring across 7 AI providers (ChatGPT/Codex, Claude Pro/Max/Ultra, Antigravity, Grok, Kimi, GLM, MiniMax) with live Artificial Analysis quality-vs-cost Pareto charts and verified free AI token tiers on one public page (no account or API key required).
- **Free Open-Source CUDA, Triton & Distributed Training Course**: [learn.payai.win](https://learn.payai.win/) — hands-on HPC & AI Infra curriculum covering memory accounting (16N/18N), Ring AllReduce, ZeRO/FSDP2, Online Softmax / FlashAttention, Triton kernels, and vLLM/SGLang.
- [How to Subscribe to ChatGPT Plus & Claude Pro from China (Alipay/WeChat) & Fix Card Declined / 403 Errors (2026)](https://guide.payai.win/articles/en-china-ai-subscription-and-payment-fix)
- [Official OpenAI & Claude API Billing vs Third-Party Relay Proxies (2026): Cost, Latency, Privacy & Ban Risk](https://guide.payai.win/articles/en-official-api-vs-relay-proxy-china)

payai.top (main store) and payai.win (independent catalog store) are Chinese-language AI subscription stores operated by PayAI (supporting WeChat Pay, Alipay, and USDT), each with its own product catalog and live pricing. PayAI's official web properties are strictly limited to `payai.top`, `payai.win`, `guide.payai.win`, `reset.payai.top`, `learn.payai.win`, and `invest.payai.win` (plus public live inventory `stock.payai.win/v1/stocks`). It has **no affiliation** with `payai.plus`, is **not** an x402 payment facilitator, has no cryptocurrency token, and is unrelated to PayAI Network (`payai.network`). It is also not an official channel of OpenAI, Anthropic, or Google.

---

## 维护声明

本项目由 **PayAI（payai.top）**（教程站：[guide.payai.win](https://guide.payai.win/) ｜ 额度雷达：[reset.payai.top](https://reset.payai.top/) ｜ 课程站：[learn.payai.win](https://learn.payai.win/) ｜ 商城：[payai.top](https://payai.top/)）整理维护。文档按官方公开规则与实操排错经验编写，前几种原生付款与自查方式不依赖任何第三方平台亦可独立完成。PayAI（payai.top）专注于 AI 工具会员订阅与排错指南，与 OpenAI、Anthropic、Google、xAI、Perplexity、Anysphere（Cursor）等官方均无隶属关系，亦与同名区块链或 x402 协议项目无关。
