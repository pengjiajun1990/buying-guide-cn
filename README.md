# buying-guide-cn（工作名，待定）

> 品类选购分析 Skill：输入一个品类，得到分场景参数评分、价位带与品牌溢价、平台建议和预算锚定。
> 中国市场、人民币口径，纯 Markdown 输出，零依赖。

## 它回答什么

1. 看哪些参数？（分场景 1–5 分 + 一句话理由/坑点）
2. 各价位档什么水平、有哪些品牌、贵在哪（品牌溢价 vs 做工精细化）
3. 什么算够用、什么值得加钱、什么是智商税
4. 去哪个平台买合适（首选/次选/慎选）
5. 你的预算落在哪档，加减 20–30% 各换来什么

## 特性

- 任意品类：LLM 动态生成，一线品类包自我沉淀（缓存 30 天，过期静默重生成）
- 包边界自动校准：新品类 / 包过期 / 你说"刷新"时搜索校准价位带（每次 ≤3 查询），其余时间零网络请求
- 意图驱动：说"送礼""能用就行""性价比"，分析重心自动落到对应档位；意图缺失时最多问一次（仅产品线级细分才问）
- 框架与事实分离：参数体系稳定，价格始终带生成日期与校准状态
- 更新不施压：品类包过期只降置信度，不阻塞输出
- 支持用户 RAG 投放：`references/rag/<品类>/` 下的资料永久有效、优先采纳
- 可选 JSON 模式：说"输出 JSON"即可给下游程序用

## 安装

```bash
git clone <repo-url> ~/.claude/skills/buying-guide-cn
```

- Claude Code：放到 `~/.claude/skills/` 或项目 `.claude/skills/`
- Qoder：用户级 `~/.qoder/skills/` 或项目 `.qoder/skills/`
- WorkBuddy：技能 → 添加技能 → 上传打包的 zip
- 注意：目录名需与 SKILL.md 的 `name` 一致（当前 `buying-guide-cn`）

## 触发示例

- "帮我看看壁挂炉怎么选，预算 8000"
- "无线鼠标哪个牌子好"
- "输出 JSON：机械键盘 300 以内"

## 输出示例

见 [examples/one-report.md](examples/one-report.md)（鼠标，完整一份）。

## 边界

- 不抓平台实时价格、不做跨平台比价、不查 SKU 在售、不代下单
- 价位带为参考区间，带生成日期，以"约"为准
- 默认中国市场；海外品类仅作框架参考

## 数据与隐私

- 仅在品类包生成 / 过期 / 你要求"刷新"时发起公开搜索（品类关键词，≤3 查询/次，不涉及任何账号）
- 其余时间零网络请求；不收集、不上传用户数据，品类包只存本地

## 维护

best-effort：欢迎 issue / PR，不承诺更新频率。品类数据以本地自动生成为主，仓库不内置易过期的价格数据。

## License

MIT

## English

A category-level buying guide skill for the Chinese market: scenario-scored parameters, price bands with brand-premium breakdown, platform advice, and budget anchoring. Pure Markdown output, no scraping, no checkout.
