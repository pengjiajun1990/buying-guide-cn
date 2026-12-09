# 品类包机制

## 位置与命名

- `packs/<slug>.md`，slug 为小写连字符（如 `mouse`、`gas-boiler`）
- 品类别名写在包内 aliases 字段，用于命中判断

## 包格式（完整示例见 packs/_example.md）

必含字段：

- 元信息：category / slug / aliases / scenarios / confidence / created_at / last_refreshed / ttl_days / sources
- parameters：id、name、每场景评分、note
- price_bands：tier、range、brands、premium、note
- platform_hint：品类对应的平台倾向（一句话）
- pitfalls：该品类高频坑点清单

## 生命周期（TTL = 30 天）

1. 命中且 `last_refreshed` 距今 ≤30 天 → 直接复用，不改写
2. 过期 → 首次使用时静默重新生成；成功则替换旧包
3. 重新生成失败 → 继续用旧包，输出强制标注"品类包生成于 <日期>，已过期"
4. 目录不可写 → 仅本会话内存使用，不落盘、不报错

## 手动资料（RAG 投放）

- 用户可把参考文档放入 `references/rag/<slug>/`，无 TTL、永不自动删除
- 生成/刷新品类包时，手动资料优先于模型知识
- 手动资料与模型知识冲突时，保留手动资料结论并在输出中注明分歧
- 一期不自动读取 git 仓库外路径，避免隐私与权限问题

## 置信度

- high：≤30 天且经过"刷新"（WebSearch 校准）
- medium：≤30 天知识生成
- low：超过 30 天或校准失败

置信度写入包内与输出头部，两者保持一致。
