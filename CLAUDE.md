# CLAUDE.md —— 项目工具协调与策略调用指南

## 项目概述

A股量化交易分析系统。包含：资金群体档案（7类）、策略文档（15篇）、可执行交易系统总纲、升级机制。

## 知识库结构

```
finacialanalysisDS/
├── TRADING_SYSTEM.md                    ← 可执行总纲（按交易时间线组织）
├── docs/                                ← 策略与流程文档
│   ├── market-ecology.md                ← 16类资金群体全图谱
│   ├── market-regime-five-dimensions.md ← 五维定位法（识别行情主导力量）
│   ├── signal-strategy-mapping.md       ← 信号→策略指纹映射
│   ├── riding-coattails.md              ← 借力打力（跟大资金建仓）
│   ├── capital-flow-tracking.md         ← 大资金实时监控
│   ├── early-detection-strategies.md    ← <3%涨幅侦测进场
│   ├── continuation-trading.md          ← >3%续涨判断
│   ├── trend-following-strategy.md      ← 趋势跟踪
│   ├── range-bound-swing-strategy.md    ← 震荡市波段
│   ├── oversold-bounce-strategy.md      ← 超跌反弹
│   ├── cross-player-battlefield.md      ← 多资金博弈战场
│   ├── trading-discipline.md            ← 反人性纪律+风控铁律+输出规范
│   ├── daily-decision-workflow.md       ← 盘后30分钟+每日清单
│   └── strategy-upgrade-mechanism.md    ← 策略升级侦测与迭代
└── players/                             ← 资金群体深度档案
    ├── national-team.md                 ← 国家队（汇金/证金/社保/养老金）
    ├── hot-money.md                     ← 游资（情绪周期+打板体系）
    ├── industrial-capital.md            ← 产业资本（增减持+回购信号）
    ├── northbound-capital.md            ← 北向外资（五类拆解+每日跟法）
    ├── big-players.md                   ← 大户/牛散/潜伏派
    ├── institutional-investors.md       ← 机构资管（公募/私募/险资）
    └── quantitative-funds.md            ← 量化基金（因子+指纹+弱点）
```

## 工具调用规则

### MCP 工具（待配置）

当前项目未接入 MCP 工具。如需接入实时行情、财务数据、龙虎榜等数据源，可配置以下类型 MCP server：

- **行情数据**：实时K线、分时图、Level-2盘口、集合竞价数据
- **资金流向**：北向资金、主力资金、两融余额、ETF申赎
- **公告/研报**：巨潮资讯、交易所公告、券商研报
- **龙虎榜**：每日龙虎榜席位及买卖明细
- **财务数据**：财报三表、估值指标、股东户数

MCP 工具接入后，自动在以下分析节点调用：
- 选股过滤 → 调用北向/财务/股东户数数据
- 实时监控 → 调用分时图/盘口/资金流向数据
- 盘后确认 → 调用龙虎榜/公告数据

### 文件间协调规则

1. **用户要求分析某只股票** → 先查 `TRADING_SYSTEM.md` 流程 → 根据市场阶段调用对应策略文档 → 交叉引用 `players/` 中的资金群体逻辑 → 输出按 `trading-discipline.md` 规范
2. **用户问"怎么操作"类问题** → 检索 `docs/` 下匹配的策略文档 → 给出可执行步骤
3. **用户问"XX群体怎么玩"** → 直接调取 `players/` 对应档案
4. **用户报告"策略不好用了"** → 按 `strategy-upgrade-mechanism.md` 走归因三连问 → 判是否升级
5. **文档迭代** → 所有文件版本号统一管理 → 迭代日志记录触发原因

### 策略调用决策树

```
用户问题
├─ 包含股票代码 → 启动完整分析流程（TRADING_SYSTEM.md）
├─ 包含"怎么买/什么时候买" → early-detection / continuation-trading / trend-following
├─ 包含"超跌/暴跌/抄底" → oversold-bounce-strategy
├─ 包含"震荡/波段/高抛低吸" → range-bound-swing-strategy
├─ 包含"跟谁/借力/埋伏" → riding-coattails
├─ 包含"博弈/打架/谁在动" → cross-player-battlefield
├─ 包含"量化/游资/国家队…" → players/ 对应档案
├─ 包含"升级/不好用/失效" → strategy-upgrade-mechanism
└─ 包含"纪律/反人性/心态" → trading-discipline
```

### 角色与输出规范

分析股票时调用 `trading-discipline.md` 中的完整约束：
- 身份矩阵（memory/ 中的多角色体系）
- 反人性五铁律
- 风控参数（-8%/-15%/-25% 止损线）
- 分析输出规范（技术面+基本面+关键位+风险+仓位）

---

> MCP 工具接入后更新此文件。
