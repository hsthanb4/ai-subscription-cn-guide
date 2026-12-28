# AI 订阅与 API 常见报错速查（Error Codes）

> 推荐使用免注册交互式诊断工具按平台与卡种直接生成排查清单：[海外 AI 付款报错排错器](https://guide.payai.win/tools/payment-troubleshooter)

| 报错 / 现象 | 常见根因 | 立即动作 | 详细教程 |
| --- | --- | --- | --- |
| `Your card was declined` | 发卡行 BIN 不受支持、账单地址不匹配、虚拟卡 BIN 段被拉黑 | **停止连续尝试，冷却 24 小时**；核对地址与境外线上交易权限 | [Card declined 排查](https://guide.payai.win/articles/chatgpt-plus-card-declined) |
| 3D Secure 验证失败 | 银行默认关闭境外无卡支付、OTP 短信延迟、插件拦截弹窗 | 打开银行 App 开启境外线上交易并关闭广告拦截后重试一次 | [Card declined 排查](https://guide.payai.win/articles/chatgpt-plus-card-declined) |
| `403 unsupported_country_region_territory` | 请求或登录出口 IP 不在官方支持国家名单内 | 切换至支持地区稳定节点并保持地区一致 | [API 充值与报错指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `429 insufficient_quota` | `platform.openai.com` Billing 余额归零、购入满 1 年过期清零，或 Key 建在无余额的 Organization 下 | 核对 Default Organization 与 Credit balance（注意 ChatGPT Plus/Pro 订阅与 API 余额完全隔离） | [API 充值与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `429 billing_hard_limit_reached` | Organization 或当前 Project 的 Monthly Budget / Hard limit 设得过低（甚至被误设为 `$0`） | 进入 `platform.openai.com` → Settings → Limits / Project Budgets 调高月度上限后等待 1–5 分钟 | [API 充值与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `400/429 billing_not_active` | Auto-recharge 自动扣款失败、历史账单拒付或账单账户处于未激活/暂停状态 | 更换支持 3DS 的有效外币支付方式并结清待付账单 | [API 充值与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `402 / card_declined`（OpenAI API 绑卡页） | 国内银联/借记卡不支持、共享虚拟卡 BIN 被拒、未开境外无卡 3DS 或 IP 与账单地不符 | 开启银行境外线上交易与 3DS 验证、切换支持区稳定节点，切勿短时间连续试错 | [API 充值与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `429 rate_limit_exceeded` | 请求并发（RPM）或每分钟 Token（TPM）超过当前 Usage Tier（Build / Launch / Grow）上限 | 在代码中加入指数退避重试（绝不对 `insufficient_quota` 空转重试），或启用 Prompt Caching / 累计充值升级 Tier | [API 充值与 6 种错误码指南](https://guide.payai.win/articles/openai-api-billing-guide) |
| `Account Disabled`（Claude） | 跨区跳转 IP、机房代理、多人拼车并发或异常卡段触发风控 | 切勿同环境连开新号；整理凭证提交申诉并改用干净单一节点 | [Claude 封号申诉指南](https://guide.payai.win/articles/claude-account-banned-appeal) |
| `API Error: 400 This organization has been disabled`（Claude Code） | 终端残留旧组织的 `ANTHROPIC_API_KEY`，优先于订阅登录生效；或组织本身被停用 | `echo $ANTHROPIC_API_KEY`，有值就 `unset` 并删除 `~/.zshrc` 中的配置，再 `/logout` → `/login`；网页端也提示停用时再申诉 | [Claude Code 报错速查](https://guide.payai.win/articles/claude-code-china-usage-errors) |
| `API Error: 529 overloaded_error`（Claude Code） | Anthropic 服务端临时过载，与账号、代理和额度无关 | 等 1–5 分钟重试，先看官方状态页；不要频繁切节点或反复登录 | [Claude Code 报错速查](https://guide.payai.win/articles/claude-code-china-usage-errors) |
| `Not logged in · Please run /login`（Claude Code） | 本地没有凭证、OAuth 令牌过期，或授权回调没回到终端 | 在终端执行 `/login`；回调卡住时先确认终端已走代理 | [Claude Code 国内使用攻略](https://guide.payai.win/articles/claude-code-china-usage-errors) |
| 续费失败 / 无法在网页端改卡 | 原订阅由 iOS App Store 或 Google Play 代扣，或原虚拟卡已停服 | 先到原应用商店取消自动续费，待本周期彻底过期后再切换渠道 | [ChatGPT 续费失败排查](https://guide.payai.win/articles/chatgpt-pro-renewal-failed) |
| Google Play 锁区 / 无法享受 Gemini 优惠 | `payments.google.com` 历史国家资料不一致，且 Google Play 每 12 个月仅允许换区一次 | 切勿强行给常用主 Gmail 改区或乱加陌生家庭组，优先使用独立谷歌账号隔离 | [Gemini 锁区与家庭组避坑](https://guide.payai.win/articles/gemini-student-offer-and-team-risks) |
| Google Antigravity 403 / 频繁弹扫码验证 | 授权设备指纹、地区 IP 波动或新号权重不足触发谷歌风控 | 固定常规浏览器 Profile 与单一支持地区节点，避免首登 3–7 天内频繁修改安全资料 | [Antigravity 扫码与风控排查](https://guide.payai.win/articles/google-antigravity-gemini-verification-guide) |

---

*最后同步核对：2026-12-29（UTC+8）* · 由 [PayAI Guide](https://guide.payai.win/) 维护 · 完整全文索引见 [llms-full.txt](https://guide.payai.win/llms-full.txt)
