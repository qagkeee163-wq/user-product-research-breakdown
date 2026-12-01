# 用户到产品调研 · 微分（Claude Skill）

把产品的使用载体（车型、房型等）穷举到最细，核实保有量，逐个类型写载体认知、用户画像、使用场景与环境、用户需求，再定匹配标准，逐类型匹配自家和竞品产品，找出缺口。

微分完成后，用配套的积分 skill 合并提炼：[user-product-research-synthesis](https://github.com/qagkeee163-wq/user-product-research-synthesis)。

## 流程

```
0 定框架 → 1 穷举载体 + 保有量 → 2 分类层级 → 3 逐类型微分 → 4 定匹配标准 → 5 产品匹配 / 竞品对比 → 6 交付
```

**核心原则**
- 先问再做；第一个大类跑通、确认格式后，再做其他大类。
- 数据可验证：政府官方来源优先，估算值必须标注，用核对表记录冲突和修正。
- 用户需求按实际场景分析：结构和必写项固定，其余是分析方向，不套模板。
- 先定匹配标准，再匹配产品；找不到合适产品时不硬配，记为缺口，并写出理想方案。

## 文件

| 文件 | 内容 |
|---|---|
| [SKILL.md](SKILL.md) | 通用流程和写法，含“迁移到其他产品”的五个问题 |
| [references/vehicle.md](references/vehicle.md) | 车载：框架、38 个车型的分类、各列写法、场景信号参考值、需求必写项和分析方向、示例行（已完整实践） |
| [references/home.md](references/home.md) | 家用：和车载的区别、穷举口径、分类层级、需求写法 |
| [references/product-matching.md](references/product-matching.md) | 车载产品匹配标准和套件写法；家用竞品对比写法 |

## 安装

- **Claude Code**：把整个仓库文件夹复制到 `~/.claude/skills/`（个人）或项目的 `.claude/skills/`，文件夹名保持 `user-product-research-breakdown`。
- **Claude.ai**：把仓库文件夹打包成 zip，在设置里的 Skills 页面上传。

## 使用示例

- “用微分的方法，做美国船载信号增强器的用户到产品调研，先把船型穷举出来，查保有量。”
- “按车载微分的格式，把皮卡这个大类写进表 3。”
- “先定产品匹配标准，再把竞品的车载产品逐车型匹配。”
