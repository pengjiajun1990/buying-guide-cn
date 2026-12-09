# 品类包机制

## 位置与命名

- `packs/<slug>.md`，slug 为小写连字符（如 `mouse`、`gas-boiler`）
- 品类别名写在包内 aliases 字段，用于命中判断

## 包格式（完整示例见 packs/_example.md）

必含字段：

- 元信息：category / slug / aliases / scenarios / confidence / created_at / last_refreshed / ttl_days / sources
- 校准（v1.1 新增）：calibrated_at（最近一次搜索校准日期）、sources（来源数量或简述）
- parameters：id、name、每场景评分、note
- price_bands：tier、range、brands、premium、note
- platform_hint：品类对应的平台倾向（一句话）
- pitfalls：该品类高频坑点清单

## 生命周期（TTL = 30 天，包边界校准）

1. 不存在 → 生成参数与价位带后，**执行一次校准搜索**（≤3 查询），写入 price_bands、calibrated_at、sources，落盘
2. 命中且 `last_refreshed` 距今 ≤30 天 → 直接复用，**零搜索**，不改写
3. 过期 → 首次使用时静默重生成 + 校准；成功则替换旧包
4. 用户说"刷新" → **立即**重搜校准并回写包（更新 calibrated_at / sources / confidence）
5. 重新生成失败 → 继续用旧包，输出强制标注"品类包生成于 <日期>，已过期"
6. 目录不可写 → 仅本会话内存使用，不落盘、不报错

## 兼容（v1.0 旧包）

- 无 calibrated_at / sources 字段 → 视为"未校准"，按知识口径输出并在头部注明，不报错
- 旧包被命中但未过期时不做强制补校准；只在过期重生成或用户说刷新时补

## 手动资料（RAG 投放）

- 用户可把参考文档放入 `references/rag/<slug>/`，无 TTL、永不自动删除
- 生成/刷新品类包时，手动资料优先于模型知识，也优先于搜索校准结果
- 手动资料与模型知识冲突时，保留手动资料结论并在输出中注明分歧
- 一期不自动读取 git 仓库外路径，避免隐私与权限问题

## 置信度

- high：包内数据经搜索校准（calibrated_at 在 30 天内）
- medium：知识新鲜但校准失败，或包无校准字段（v1.0 旧包）
- low：超过 30 天且重生成失败

置信度写入包内与输出头部，两者保持一致。
