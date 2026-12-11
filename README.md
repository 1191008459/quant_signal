# 每日信号文件

`signals/YYYY-MM-DD.csv` 按信号日期归档；`latest.csv` 对应最近日期。
同名 JSON 文件记录日期、行数、编码、字段及 CSV 的 SHA-256。

CSV 编码为 UTF-8 BOM，按 `signal` 降序排列。

| 字段 | 格式说明 |
|---|---|
| rank_all | 全量排名，从 1 开始 |
| date | 信号日期，YYYY-MM-DD |
| code | 六位股票代码；读取时使用文本类型，保留前导零 |
| signal | 最终分数，数值越大排名越靠前 |
| close_limit_up | 当日收盘涨停标记，True / False |
| rank_ex_limit_up | 剔除收盘涨停后的排名；被剔除行为空 |

<!-- PUBLIC_PERFORMANCE_START -->
## 已发布信号的历史表现

仅统计本仓库 `signals/YYYY-MM-DD.csv` 已上传且买卖两日行情均完整的信号；截至 **2026-12-09**，共有 **50** 个已完成信号日，另有 **2** 个待结算或数据未齐。

| 组合 | 已完成信号日 | 组合累计收益 | 000985同期收益 | 累计超额 |
|---|---:|---:|---:|---:|
| TOP30 | 50 | -16.37% | -16.58% | +0.25% |
| TOP100 | 50 | -13.06% | -16.58% | +4.22% |
| TOP200 | 50 | -13.06% | -16.58% | +4.22% |

![TOP30、TOP100、TOP200 累计超额净值](performance/excess_nav.png)

### 逐日超额（bp）

下表展示最近 10 个已结算信号日；1 bp = 0.01 个百分点。

| 信号日 | 卖出日 | TOP30 | TOP100 | TOP200 |
|---|---|---:|---:|---:|
| 2026-11-24 | 2026-11-26 | -105.27 | -125.35 | -169.33 |
| 2026-11-25 | 2026-11-27 | +192.05 | +271.68 | +299.71 |
| 2026-11-26 | 2026-11-30 | +519.35 | +490.32 | +475.55 |
| 2026-11-27 | 2026-12-01 | +29.01 | +91.97 | +96.05 |
| 2026-11-30 | 2026-12-02 | +53.13 | +77.85 | +77.37 |
| 2026-12-01 | 2026-12-03 | +20.08 | +51.06 | +75.89 |
| 2026-12-02 | 2026-12-04 | -142.26 | -161.04 | -165.57 |
| 2026-12-03 | 2026-12-07 | -305.17 | -235.03 | -229.67 |
| 2026-12-04 | 2026-12-08 | +126.20 | +112.07 | +99.75 |
| 2026-12-07 | 2026-12-09 | -105.14 | -6.22 | +22.92 |

![TOP30、TOP100、TOP200 逐日超额](performance/daily_excess.png)

[完整逐日超额序列](performance/daily_excess.csv) · [逐日收益与完整明细](performance/daily.csv) · [待结算日期](performance/pending.csv) · [000985 指数分钟均价代理](performance/index_000985_vwap_proxy.csv) · [统计摘要](performance/summary.json)

**口径：** 信号日按 `rank_ex_limit_up` 选 TOP30/100/200，等权；下一交易日以个股复权 VWAP 买入，再下一交易日以复权 VWAP 卖出。VWAP 为日成交额÷成交量；只在对应 TOP200 全部有有效买卖价时计入该信号日。000985.XSHG 使用相同买卖日期的**分钟指数点位按分钟成交额加权均价**作为 VWAP 代理；指数自身不可交易，指数汇总成交额÷成交量是成分股平均价格，不是指数点位。逐日超额为组合收益减指数收益；累计超额为组合复利净值÷指数复利净值−1。以上为假设 VWAP 均可成交的税费、冲击前表现；未处理涨跌停、停牌带来的实际成交约束。仓库没有使用本地模型回测或未上传的历史信号补齐。
<!-- PUBLIC_PERFORMANCE_END -->

<!-- PUBLIC_EXPOSURE_START -->
## TOP200 风格与行业暴露

只使用本仓库已发布的 `signals/YYYY-MM-DD.csv`，按剔除当日收盘涨停后的排名取 TOP200；每只股票等权。对比基准是同一信号日风险快照中全部股票的等权均值。截至 **2026-12-07** 共 **50** 个信号日，每日 TOP200 风险覆盖均为 **200/200**。

风格暴露 = TOP200 风格原始值均值 − 全市场均值。SIZE、midsize、btop、mom、resvol 分别对应规模、中市值、账面市值比、动量、残差波动；各风格原始尺度不同，不直接比较数值大小。

| SIZE | midsize |
|---|---|
| ![SIZE 暴露](exposure/style_SIZE.png) | ![midsize 暴露](exposure/style_midsize.png) |

| btop | mom |
|---|---|
| ![btop 暴露](exposure/style_btop.png) | ![mom 暴露](exposure/style_mom.png) |

![resvol 暴露](exposure/style_resvol.png)

行业暴露 = TOP200 行业占比 − 全市场行业占比，单位为**百分点**。热力图展示全部 30 个行业及其逐日变化，条形图突出最新一期的偏离两端。

![全部行业时序热力图](exposure/industry_heatmap.png)

![最新行业偏离](exposure/industry_latest.png)

[单页图表总览](exposure/index.html) · [风格逐日数据](exposure/styles_daily.csv) · [行业逐日数据](exposure/industries_daily.csv) · [覆盖核对](exposure/coverage.csv) · [来源摘要](exposure/manifest.json)

当前样本期较短，图表仅描述已发布信号的风险暴露，不代表长期稳定性或未来收益。
<!-- PUBLIC_EXPOSURE_END -->

<!-- CSI1000_ENHANCEMENT_START -->
## 中证1000指数增强回测 · 40%成分股

日频VWAP调仓 · 目标成分股≥40% · 单票目标≤2% · **单边千一、双边千二，收益已扣费**。更新至 **2026-12-07**。

| 区间 | 年化净超额 | 超额夏普（IR） | 跟踪误差 | 相对净值最大回撤 | 日均单边换手 |
|---|---:|---:|---:|---:|---:|
| 全部 | 21.90% | 5.83 | 3.76% | -4.87% | 6.23% |
| 2024 | 16.28% | 3.96 | 4.11% | -4.87% | 6.12% |
| 2025 | 28.48% | 9.00 | 3.16% | -1.16% | 6.68% |
| 2026 | 20.80% | 5.30 | 3.93% | -1.48% | 5.85% |

![中证1000指数增强超额绩效](csi1000_enhancement/excess.png)

[策略绩效与口径](csi1000_enhancement/README.md) · [最新持仓](csi1000_enhancement/latest_holdings.csv) · [每日持仓](csi1000_enhancement/holdings/) · [最新调仓](csi1000_enhancement/latest_trades.csv)
<!-- CSI1000_ENHANCEMENT_END -->
