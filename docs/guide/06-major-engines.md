# 主流海外 AI 引擎画像

> 每个引擎的信源偏好不同，GEO 策略要按引擎分轨。

## 定义

**主流海外 AI 引擎** 是指面向英文与全球用户、自带检索能力的生成式搜索产品，如 ChatGPT Search、Google AI Overviews、Perplexity、Gemini。它们共用相似的 RAG 管线，但信源偏好不同，所以 GEO 要按引擎分轨。

同一个页面，在 Perplexity 上可能被引用三次，在 AI Overviews 上一次都进不去。原因不在内容质量，在引擎各自的检索池与排序规则。

## 引擎对比表

| 引擎 | 检索机制 | 信源偏好 | GEO 重点 |
|------|---------|---------|---------|
| **ChatGPT Search** | OAI-SearchBot 实时检索 + Bing 索引历史依赖 | 权威媒体、Wikipedia、Reddit；2025-02 起全用户可用 | 放行 OAI-SearchBot；被 Bing 收录仍重要；Reddit 声量 |
| **Google AI Overviews / AI Mode** | Gemini + Google 搜索索引 RAG | 强依赖自然排名（97% 引用来自 top 20）；FAQ/列表结构 | SEO 地基优先；答案片段化；Schema |
| **Perplexity** | 自有爬虫 PerplexityBot + 实时检索 | 新鲜内容容忍度高、论坛/评测站友好、引用透明 | 放行爬虫；被评测/对比文章收录；llms.txt 采纳较早 |
| **Gemini** | Google 索引 + 训练知识混合 | 与 AI Overviews 高度重叠，多模态权重 | 同 AI Overviews 打法 |
| **Grok** | 深度绑定 X.com 实时数据 | X 上的讨论、发帖、长文 Article | 在 X 建立品牌讨论阵地是 Grok 独有入口 |
| **Copilot** | Bing 索引 + ChatGPT | Bing Webmaster 体系 | Bing 收录、IndexNow 提交 |

## 数字事实：五个可引用的锚点

引擎画像要靠数据支撑，不靠印象。

- **97%**：AI Overviews 的引用来自自然排名前 20 的页面（Shadow 研究，2026，置信中等）。排名第一的页面约 12% 被引用。
- **2025 年 2 月**：ChatGPT Search 对所有用户开放的时间点，此前只对付费用户开放。
- **10 亿**：Google AI Mode 的月活量级（awesome-geo 汇编口径，中等置信）。
- **29% 到 37.7%**：baidu.com 在百度 AI 中文引用中的占比（CN-GEO 数据集，187,818 条去重引用），可以对比看出中文引擎的池化程度。
- **6 家**：做一次完整监测建议覆盖的引擎数量（ChatGPT、AI Overviews、Perplexity、Gemini、Copilot、Grok），核心四家占绝大多数查询量。

## 值得记住的差异

1. **X 是 Grok 的护城河**：品牌在 X 上的真实讨论会直接影响 Grok 的回答。这是唯一以社交平台为第一信源的主流引擎。
2. **Perplexity 是小站最大机会**：对新鲜、小众、深度内容最友好，引用格式清晰，适合新站冷启动验证 GEO 效果。
3. **AI Overviews 是 SEO 的延长线**：没有自然排名基本没有引用资格，先做好传统 SEO。
4. **Gemini 与 AI Overviews 高度重叠**：同一套动作能覆盖两家，别重复投入。
5. **Copilot 走 Bing 体系**：很多站点只提交了 Google，Bing 索引缺内容，Copilot 自然不引你。

## 怎么判断某个引擎用哪个索引

判断方法不需要读源码，做三个观察就够。

- 查 robots 日志。看这个引擎的爬虫有没有来过，来的频率是多少。没来过，说明你不在它的抓取范围。
- 用 site: 或检索限定做对照。同一段独有文字，在两个引擎里检索，谁能搜到，就说明谁索引了你。
- 看引用域名分布。同一个问题在多个引擎各问一遍，记录引用域名，重叠高的说明共用索引。

三个观察做完，就能排出「先修哪家」的顺序。顺序本身比工具重要，修错引擎等于白做半个月。

## 按引擎排优先级的三步

第一步，**锁核心四家**。ChatGPT、AI Overviews、Perplexity、Gemini。这四家覆盖绝大多数查询，先保证能被抓取、被索引。

第二步，**查门禁**。用各家爬虫的 User-Agent 实测一次首页，确认返回 200 而不是 403。放行 robots 不等于放行 WAF，很多站在 CDN 层就把 AI 爬虫挡了，站长自己看不出来。

第三步，**按短板补**。B2B 品牌加 Claude（长文档与研究报告场景多）；社交驱动品牌加 Grok（X 讨论直接影响答案）；企业内网导向的加 Copilot（Bing 体系）。

## 一个常见误判

很多人把「引擎」当成一个整体优化，做完 SEO 就以为 GEO 也做完了。

实际差别在生成层。同一个检索结果，不同引擎的合成策略不同：Perplexity 倾向逐条引用并给链接，AI Overviews 倾向摘一段话不给链接，ChatGPT Search 会在答案里点名但链接收起。

这意味着同一段内容要有两种写法：一段能独立成句（供无链接场景摘用），一段带明确数据与出处（供有链接场景引用）。只写一种，另一半场景就浪费了。

对比一下两种写法的差别：独立成句那段通常 30 到 60 字，含一个判断；带出处的段通常 80 到 150 字，含数字与来源链接。两种都写，覆盖才完整。

## 常见问题

**问：只做 Google 系够不够？**

答：不够。Perplexity 与 ChatGPT 有各自爬虫和检索池，Google 排名好不等于它们会引你。至少四家要分别验证。

**问：为什么我的站 robots 放行了 AI 爬虫，还是不被引用？**

答：robots 只是第一道门。CDN 或 WAF 可能按 User-Agent 拦截，返回 403 或空页。要用真实爬虫 UA 实测一次响应码。

**问：llms.txt 有用吗？**

答：有用但要看清阶段。Perplexity 等少数引擎较早采纳，多数引擎尚未公开承诺使用。它的成本低，值得放；但不能替代页面本身的可抓取与可引用。

**问：新站先优化哪个引擎？**

答：先 Perplexity。对新鲜内容容忍度高、引用透明，能最快看到有没有效果。AI Overviews 需要自然排名，新站短期内拿不到。

## 延伸阅读

- 引擎对比（B2B 视角）：https://mydigipal.com/en/blog/geo-vs-seo-2026-rank-chatgpt-perplexity-ai-overviews
- 完整平台指南：https://rankscope.ai/blog/complete-guide-generative-engine-optimization-2026
- 三框架实测对比（GEO/AEO/LLM-SEO）：https://wetheflywheel.com/en/ai-search/generative-engine-optimization/
- AI Overviews 引用研究：https://www.shadow.inc/resources/cited-google-ai-overviews
- CXL 引用位置研究：https://cxl.com/blog/google-ai-overview-citation-sources/
- CN-GEO 数据集（中文侧对照）：https://github.com/yaojingang/GEOLab

---
*上一篇：[AI 引用机制](05-how-ai-engines-cite.md) ｜ 下一篇：[中文 AI 引擎生态](07-chinese-ai-engines.md)*
