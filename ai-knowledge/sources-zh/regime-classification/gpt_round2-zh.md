# GPT 第 2 轮 — 可编码的量化状态规格（原始回答，新会话）

- 渠道：ChatGPT 网页版（InstaBox Chromium，复制的配置文件），账号 wt yang，Plus
- 模型 / 努力程度：Thinking effort = High（3 of 3，最高）
- 提问时间：2026-11-20 ~05:03 Asia/Shanghai（2026-11-19 21:03 UTC），在一个全新的对话中（不是第 1 轮聊天的后续）。界面显示 "Worked for 9m 56s"。
- 对话：https://chatgpt.com/c/6aff6425-6354-83ea-ba8d-ded4843b24e8
- 提示词：prompt_round2.txt（包含两套第 1 轮分类法作为输入；发送给 Claude 的文本相同）
- 说明：生成完成后通过页面 innerText 提取；已删除提示词块和界面外壳行，回答文本未经编辑。模型在第 1 轮中使用了网页搜索；第 2 轮的回答是其自身的规格 v1.0。

---

美国股票市场状态分类器 — 量化规格 v1.0

我建议实现一个使用确定性有限状态机的八状态状态分类器，同时实现一个更简单的四状态分类器用于基准比较。

目标不是预测市场的确切顶部和底部。而是仅使用可观察的信息，识别当前存在哪种市场环境，以及哪种交易行为具有最合适的风险回报特征。

系统应分离为四个层：

特征引擎：计算客观的市场指标。

状态引擎：对市场进行分类并管理状态转换。

策略引擎：确定敞口和允许的交易行为。

回测引擎：评估收益、风险、执行成本和分类有效性。

这种分离很重要。一个分类器可以相当好地描述市场条件，但不一定产生跑赢买入并持有的投资策略。

下面所有门槛都是拟议的、可实现的起始参数，不是经过实证优化的值。它们应在第一次回测之前冻结。

## 1. 精炼后的市场状态分类法

### 1.1 八种主要状态

我的建议是保留 GPT 对安静横盘市场和波动横盘市场的区分，同时纳入 Claude 对回调和结构性破位熊市的区分。

示意性价格路径 — 不是历史市场数据

R1 — Directional Bull（方向性牛市）

R2 — Churning Bull（震荡牛市）

R3 — Quiet Consolidation（安静盘整）

R4 — Volatile Range（波动区间）

R5 — Volatile Correction（波动回调）

R6 — Structural Bear（结构性熊市）

R7 — Panic Liquidation（恐慌性抛售）

R8 — Recovery / Trend Repair（复苏 / 趋势修复）

| 状态 | 定义 | 主要市场特征 |
|---|---|---|
| R1 | Directional Bull | 高效的上升趋势 |
| R2 | Churning Bull | 看涨结构但运动低效 |
| R3 | Quiet Consolidation | 无方向、波动率压缩 |
| R4 | Volatile / Mixed Range | 宽幅震荡或方向模糊 |
| R5 | Volatile Correction | 活跃恶化，但未确认结构性破位 |
| R6 | Structural Bear | 长期趋势结构持续破位 |
| R7 | Panic Liquidation | 极端的下行速度和压力 |
| R8 | Recovery and Trend Repair | 熊市或恐慌阶段之后的反弹 |

### 1.2 两套分类法之间冲突的解决

| 分歧 | 采用的解决方案 | 理由 |
|---|---|---|
| Impulse advance vs. steady grind | 合并为 R1 | 两者一般都奖励维持多头敞口 |
| Churning uptrend | 保留为 R2 | 需要不同的入场和仓位管理 |
| One range regime vs. two | 保留 R3 和 R4 | 波动率压缩和剧烈的均值回归需要不同的策略 |
| Choppy bear vs. volatile correction | 采用 Claude 的结构性区分 | 牛市中的回调不同于破位的长期趋势 |
| Persistent bear | 拓宽为 structural bear | 熊市尽管有剧烈反弹，仍可保持结构性看跌 |
| Recovery thrust | 拓宽为 trend repair | 要求每次复苏前都有投降式抛售，会排除许多普通回调 |

Claude 的 impulse advance 和 steady grind 仍可记录为次级标签，而不把它们设为单独的主要状态。

### 1.3 四状态基准

| 粗状态 | 对应的细状态 |
|---|---|
| UPTREND | R1, R2 |
| RANGE | R3, R4 |
| DOWNTREND | R5, R6, R7 |
| RECOVERY | R8 |

八状态版本最终应通过在成本后于未见数据上跑赢四状态版本，或通过在风险管理上提供有意义的改善，来证明其额外复杂性的合理性。

## 2. 量化特征引擎

### 2.1 市场范围

分别为 SPY 和 QQQ 实现分类器。

SPY 代表广泛的美国大盘股市场。

QQQ 代表 Nasdaq-100，它更集中于成长和科技公司。

频率：日线柱。

允许敞口：0–100%。

工具：相应的 ETF 和现金。

基准实现中无杠杆、无卖空、无期权。

允许 SPY 和 QQQ 同时处于不同的状态。不要强迫它们一致。

### 2.2 所需指标

使用一致的拆股和股息调整后的 OHLC 价格。所有窗口都以交易日衡量，并包括第 𝑡 天，除非另有说明。

A. 趋势方向和结构

简单移动平均：

𝑆𝑀𝐴𝑛(𝑡) = 1𝑛 ∑𝑖=0𝑛−1 𝐶𝑡−𝑖

即 \\(SMA_n(t) = (1/n) \sum_{i=0}^{n-1} C_{t-i}\\)

指数移动平均：

𝐸𝑀𝐴𝑛(𝑡) = 𝛼𝐶𝑡 + (1−𝛼)𝐸𝑀𝐴𝑛(𝑡−1)，𝛼 = 2/(𝑛+1)

即 EMA_n(t) = αC_t + (1−α)EMA_n(t−1)，α = 2/(n+1)

用其前 𝑛 个观测值的 SMA 初始化 EMA。

移动平均斜率：

𝑆𝑛,𝑘(𝑡) = 𝑆𝑀𝐴𝑛(𝑡)/𝑆𝑀𝐴𝑛(𝑡−𝑘) − 1

即 \\(S_{n,k}(t) = SMA_n(t)/SMA_n(t-k) - 1\\)

这是 𝑘 个交易日内的百分比变化，不是年化斜率。

| 特征 | 定义 | 目的 |
|---|---|---|
| sma20 | SMA(20) | 短期结构 |
| sma50 | SMA(50) | 中期趋势 |
| sma200 | SMA(200) | 长期趋势 |
| ema10 | EMA(10) | 快速复苏检测 |
| slope50 | 𝑆50,20 | 中期趋势方向 |
| slope200 | 𝑆200,20 | 长期趋势方向 |
| ret1 | 𝐶𝑡/𝐶𝑡−1 −1 | 每日冲击 |
| ret5 | 𝐶𝑡/𝐶𝑡−5 −1 | 周动量 |
| ret20 | 𝐶𝑡/𝐶𝑡−20 −1 | 月动量 |
| ret60 | 𝐶𝑡/𝐶𝑡−60 −1 | 季度动量 |

B. 趋势效率 — Kaufman Efficiency Ratio

仅靠移动平均线无法区分稳定趋势与一个在剧烈震荡的同时逐渐走高的市场。

𝐸𝑅20(𝑡) = ∣𝐶𝑡 − 𝐶𝑡−20∣ / ∑𝑖=0^19 ∣𝐶𝑡−𝑖 − 𝐶𝑡−𝑖−1∣

即 \\(ER_20(t) = |C_t - C_{t-20}| / \sum_{i=0}^{19} |C_{t-i} - C_{t-i-1}|\\)

我建议使用带符号的版本作为主要分类器输入：

𝑆𝐸𝑅20(𝑡) = (𝐶𝑡 − 𝐶𝑡−20) / ∑𝑖=0^19 ∣𝐶𝑡−𝑖 − 𝐶𝑡−𝑖−1∣

即 \\(SER_20(t) = (C_t - C_{t-20}) / \sum_{i=0}^{19} |C_{t-i} - C_{t-i-1}|\\)

如果分母等于零，返回零。

理解趋势效率
市场路径

震荡趋势

效率比
0.30
更多震荡
更平滑的趋势
两条路径可以带来相似的收益，同时呈现非常不同的交易环境。

初始解释是：

| Signed ER(20) | 解释 |
|---|---|
| ≥ 0.30 | 高效的上行运动 |
| 0.15 to 0.30 | 弱上行运动 |
| −0.15 to 0.15 | 无方向运动 |
| −0.30 to −0.15 | 弱下行运动 |
| ≤ −0.30 | 高效的下行运动 |

实际的状态决策门槛在第 3 节中规定。

C. 波动率

定义每日对数收益：

𝑟𝑡 = ln(𝐶𝑡/𝐶𝑡−1)

即 \\(r_t = ln(C_t / C_{t-1})\\)

年化已实现波动率：

𝑅𝑉20(𝑡) = √252 ⋅ Std_sample(𝑟𝑡−19, …, 𝑟𝑡)

即 \\(RV_{20}(t) = \sqrt{252} \cdot \operatorname{Std}\_{\mathrm{sample}}(r_{t-19}, \ldots, r_t)\\)

相对波动率：

𝑉𝑅(𝑡) = 𝑅𝑉20(𝑡) / Median(𝑅𝑉20(𝑡−252), …, 𝑅𝑉20(𝑡−1))

即 VR(t) = RV_20(t) / Median(RV_20(t−252), …, RV_20(t−1))

参考窗口排除当前观测值。

这特别有用，因为 QQQ 自然倾向于具有与 SPY 不同的波动率特征。

相对波动率门槛

还要计算 ATR：

𝑇𝑅𝑡 = max(𝐻𝑡 − 𝐿𝑡, ∣𝐻𝑡 − 𝐶𝑡−1∣, ∣𝐿𝑡 − 𝐶𝑡−1∣)

𝐴𝑇𝑅14(𝑡) = (13·𝐴𝑇𝑅14(𝑡−1) + 𝑇𝑅𝑡) / 14

即 TR_t = max(H_t − L_t, |\\(H_t - C_{t-1}\\)|, |\\(L_t - C_{t-1}\\)|)；ATR_14(t) = (13·ATR_14(t−1) + TR_t)/14

用前 14 个有效真实波幅的算术平均值作为 ATR 的种子。

𝑁𝐴𝑇𝑅14(𝑡) = 𝐴𝑇𝑅14(𝑡) / 𝐶𝑡

即 NATR_14(t) = ATR_14(t) / C_t

ATR 主要用于止损计算和诊断，而不是核心分类。

D. 回撤和复苏

滚动回撤：

\\(DD_n(t) = C_t / \max_{0\le i<n} C_{t-i} - 1\\)

即 \\(DD_n(t) = C_t / max_{0\le i<n} C_{t-i} - 1\\)

从近期低点反弹：

\\(RB_n(t) = C_t / \min_{0\le i<n} C_{t-i} - 1\\)

即 \\(RB_n(t) = C_t / min_{0\le i<n} C_{t-i} - 1\\)

| 特征 | 定义 |
|---|---|
| dd63 | 距 63 个交易日收盘高点的回撤 |
| dd252 | 距 252 个交易日收盘高点的回撤 |
| rb20 | 距 20 个交易日收盘低点的反弹 |
| high20_prev | 前 20 个交易日的最高收盘价，不包括今天 |
| low20_prev | 前 20 个交易日的最低收盘价，不包括今天 |
| low10_prev | 前 10 个交易日的最低收盘价，不包括今天 |

回撤本身永远不应独立决定市场是否处于熊市状态。一个下跌 20% 并开始持续复苏的市场，可能需要与一个仍在下跌的市场非常不同的策略。

E. 成交量

𝑉𝑂𝐿𝑅20(𝑡) = 𝑉𝑡 / Median(𝑉𝑡−20, …, 𝑉𝑡−1)

即 \\(VOLR_{20}(t) = V_t / \operatorname{Median}(V_{t-20}, \ldots, V_{t-1})\\)

| 成交量比 | 解释 |
|---|---|
| ≤ 0.75 | 相对成交量低 |
| 0.75–1.50 | 正常成交量 |
| ≥ 1.50 | 异常高的成交量 |

使用拆股一致的成交量数据。ETF 成交量作为压力诊断有用，但不一定代表标的成分股的买卖压力。

### 2.3 市场广度与隐含波动率

我会构建分类器的两个版本：

V1-Core：ETF 价格、趋势效率、已实现波动率和回撤。这些是具有约束力的分类输入。

V1-Breadth：同一分类器加上额外的广度确认。

这是一个刻意的设计选择。可靠的历史时点广度比 ETF 价格更难获得。把它设为强制依赖会降低第一次回测的可复现性。

对于一个历史成分股集合为 𝑈𝑡 的指数，计算：

𝐵50𝑡 = (1/∣𝑈𝑡∗∣) ∑_{𝑖∈𝑈𝑡∗} 1[𝐶𝑖,𝑡 > 𝑆𝑀𝐴50,𝑖(𝑡)]

即 \\(B50_t = (1/|U_t^\*|) \sum_{i\in U_t^\*} 1[C_{i,t} > SMA_{50,i}(t)]\\)

这里，𝑈𝑡∗ 只包括具有足够有效价格历史的成分股。类似地计算 𝐵200。

| 指标 | Bullish | Neutral | Bearish |
|---|---|---|---|
| Constituents above SMA50 | ≥ 60% | 40–60% | ≤ 40% |
| Constituents above SMA200 | ≥ 60% | 40–60% | ≤ 40% |
| Five-day change in B50 | ≥ +10 pp | −10 to +10 pp | ≤ −10 pp |

此外，在可获得时记录 SPY 的 VIX 和 QQQ 的 VXN。不要直接把 SPY 的隐含波动率门槛应用于 QQQ。

在 V1-Core 中，把广度、成交量和隐含波动率用作诊断证据。它们可选的约束性规则在后面定义。

## 3. 确切的量化分类规则

### 3.1 共享的布尔条件

实现中的所有百分比都是小数：0.05 = 5%。

首先在每个交易日计算以下布尔变量。

```python
# U0: confirmed bullish structure
U0 = (
    close >= 1.01 * sma200
    and sma50 >= sma200
    and slope50 >= 0.0
)


# UH: relaxed bullish structure, for existing bull states
UH = (
    close >= 0.99 * sma200
    and sma50 >= 0.99 * sma200
    and slope50 >= -0.005
)


# D0: structural bearish breakdown
D0 = (
    close <= 0.99 * sma200
    and (
        sma50 <= sma200
        or slope50 <= -0.01
    )
)


# DH: relaxed bearish structure, for an existing bear state
DH = (
    close <= 1.01 * sma200
    and (
        sma50 <= 1.01 * sma200
        or slope50 < 0.0
    )
)


# K0: active correction
K0 = (
    close < 0.99 * sma50
    and (
```

（原文代码块标注为 Python / Run；注：原文中 K0 定义在此处截断，KH 定义亦未在原文提取文本中完整出现，按原文保留。）

进入条件与放宽的持有条件之间的分离，在移动平均线周围创造了迟滞。

例子：SMA200 迟滞带
SMA200 周围的小幅震荡不会自动触发状态变化。完整的结构和确认条件仍必须满足。

### 3.2 R1 — Directional Bull

进入条件 — 全部必需：

```python
R1_entry = (
    U0
    and close >= sma50
    and ret20 >= 0.01
    and ser20 >= 0.30
)
```

持有条件 — 全部必需：

```python
R1_hold = (
    UH
    and close >= 0.99 * sma50
    and ret20 >= 0.0
    and ser20 >= 0.15
)
```

预期特征：正动量、高效的上行运动、上行的移动平均线，以及一般而言正在改善的广度。

出于诊断报告的目的，通过次级标签加入 Claude 的区分：

| 子类型 | 确切条件，在已确认的 R1 内 |
|---|---|
| Impulse advance | ret20 >= 0.06 |
| Steady grind | ret20 < 0.06 and vr <= 1.0 |
| Normal directional bull | 以上条件均不满足 |

这些标签在 V1 中不改变组合敞口。

### 3.3 R2 — Churning Bull

```python
R2_condition = (
    U0
    or (
        previous_state in ("R1", "R2")
        and UH
    )
)
```

当看涨结构完好，但 R1 和所有更高优先级的状态都不符合时，指定为 R2。

预期特征包括效率较弱、轮动性的市场行为、频繁回调，以及参与度可能收窄。

重要的是，R2 不要求短期收益为正。牛市可以经历轻微的负月度动量，而不进入有意义的回调。

### 3.4 R3 — Quiet Consolidation

进入：

```python
R3_entry = (
    abs(ret20) <= 0.03
    and abs(ser20) <= 0.20
    and vr <= 0.85
)
```

持有：

```python
R3_hold = (
    abs(ret20) <= 0.04
    and abs(ser20) <= 0.30
    and vr <= 1.00
)
```

只在看涨、看跌、恐慌和复苏条件之后评估。

这种状态代表均衡和压缩，不一定是吸筹。随后的突破可以朝任一方向发生。

### 3.5 R4 — Volatile / Mixed Range

```python
R4_condition = (
    not matched_by_any_higher_priority_rule
)
```

R4 被刻意设为穷尽性的兜底状态。

常见的量化特征包括：

```python
abs(ser20) <= 0.25
vr >= 1.25
```

然而，这些不是强制性的。否则，一些有效的交易日将无法分类。

次级标签：

| 子类型 | 条件 |
|---|---|
| High-volatility range | vr >= 1.25 |
| Mixed or transitional market | vr < 1.25 |

这避免了把每一个结构上模糊的市场都错误地描述为高波动区间。

### 3.6 R5 — Volatile Correction

```python
R5_condition = (
    K0
    or (
        previous_state == "R5"
        and KH
    )
)
```

只有当更高优先级的结构性熊市、复苏和恐慌条件不适用时，才指定 R5。

市场正在经历有意义的恶化，但结构性看跌条件尚未占据优先地位。

与最初的 GPT 分类法不同，R5 不仅仅是一个效率比低的下行趋势。它的定义性特征是在确认的结构性熊市分类之前的恶化。

### 3.7 R6 — Structural Bear

```python
R6_condition = (
    D0
    or (
        previous_state == "R6"
        and DH
    )
)
```

这种状态优先于 R5。

它不要求高的负带符号效率比，因为结构性看跌市场可能包括大幅的逆势反弹。

可选的诊断子类型：

```python
if ser20 <= -0.30:
    subtype = "persistent_decline"
elif ret20 > 0:
    subtype = "bear_market_rally"
else:
    subtype = "choppy_bear"
```

这些子类型允许更详细的归因，而不增加主要状态的数量。

### 3.8 R7 — Panic Liquidation

进入 — 三个条件中的任何一个：

```python
R7_entry = (
    ret1 <= -0.05
    or (
        ret5 <= -0.09
        and vr >= 1.50
    )
    or (
        ret20 <= -0.15
        and ret5 <= -0.03
        and vr >= 1.75
    )
)
```

持有 — 任一条件：

```python
R7_hold = (
    ret1 <= -0.025
    or (
        ret5 <= -0.04
        and vr >= 1.20
    )
)
```

三个进入分支识别不同形式的抛售：

| 触发 | 意图检测 |
|---|---|
| One-day return ≤ −5% | 突然的市场冲击 |
| Five-day return ≤ −9% with elevated volatility | 加速抛售 |
| Twenty-day return ≤ −15% with continuing losses and extreme volatility | 持续崩盘 |

R7 是一个紧急覆盖。它不要求普通的多日确认。

大幅回撤本身不一定是恐慌。恐慌要求极端的当前下行速度，或其与波动率的结合。

### 3.9 R8 — Recovery and Trend Repair

R8 与其他状态不同，因为它的定义取决于之前的市场状态。

定义：

```python
# Evidence of a meaningful recovery thrust
F0 = (
    close >= ema10
    and ret5 >= 0.02
    and rb20 >= 0.04
)


# Evidence that the recovery has failed
F_fail = (
    close < 0.98 * ema10
    or ret5 <= -0.04
    or close < low10_prev
)


# Evidence that normal bullish structure has been restored
bull_ready = (
    U0
    and close >= sma50
    and ret20 > 0.0
)
```

进入条件：

```python
R8_entry = (
    previous_state in ("R5", "R6", "R7")
    and recovery_armed
    and F0
    and not F_fail
    and not bull_ready
)
```

持有条件：

```python
R8_hold = (
    previous_state == "R8"
    and state_age < 20
    and not F_fail
    and not bull_ready
)
```

R8 暂时优先于普通的结构性看跌条件。没有这个例外，一次复苏可能在等待长期移动平均线赶上的同时，被分类为 R6 数月之久。

recovery_armed 防止反复的人为复苏片段，其定义在第 4 节。

### 3.10 完整的分类优先级

按以下顺序应用条件。第一个匹配的条件胜出。

| 优先级 | 候选状态 | 理由 |
|---|---|---|
| 1 | R7 — Panic | 紧急风险覆盖 |
| 2 | R8 — Recovery | 在长期趋势转向之前识别修复 |
| 3 | R6 — Structural Bear | 长期破位 |
| 4 | R5 — Correction | 活跃的中期恶化 |
| 5 | R1 — Directional Bull | 高效的上行运动 |
| 6 | R2 — Churning Bull | 其余看涨环境 |
| 7 | R3 — Quiet Consolidation | 压缩的均衡 |
| 8 | R4 — Mixed Range | 穷尽性兜底 |

由此产生的实现：

```python
def classify_candidate(f, prev, age, recovery_armed):
    if f.R7_entry or (prev == "R7" and f.R7_hold):
        return "R7"


    if prev == "R8":
        if age < 20 and not f.F_fail and not f.bull_ready:
            return "R8"


    if (
        prev in ("R5", "R6", "R7")
        and recovery_armed
        and f.F0
        and not f.F_fail
        and not f.bull_ready
    ):
        return "R8"


    if f.D0 or (prev == "R6" and f.DH):
        return "R6"


    if f.K0 or (prev == "R5" and f.KH):
        return "R5"


    if f.R1_entry or (prev == "R1" and f.R1_hold):
        return "R1"


    if f.U0 or (prev in ("R1", "R2") and f.UH):
        return "R2"


    if f.R3_entry or (prev == "R3" and f.R3_hold):
        return "R3"


    return "R4"
```

注意，这产生的是一个候选状态，不一定是最终确认的状态。

## 4. 确认、迟滞与状态转换

一个没有状态记忆的分类系统通常会产生过多的切换。使用三种独立的反假信号机制：

不同的进入和持有门槛。

连续日确认。

最短状态持续时间。

### 4.1 确认要求

| 目标状态 | 连续符合条件的交易日 |
|---|---|
| R1 — Directional Bull | 3 |
| R2 — Churning Bull | 3 |
| R3 — Quiet Consolidation | 3 |
| R4 — Mixed Range | 3 |
| R5 — Volatile Correction | 2 |
| R6 — Structural Bear | 2 |
| R7 — Panic Liquidation | 1 |
| R8 — Recovery | 2 |

这种不对称是刻意的：识别重大恶化的速度要快于普通的看涨改善。

### 4.2 最短状态持续时间

默认：在当前已确认状态中停留 5 个交易日，然后才允许正常转换。

例外：

进入 R7 是立即的。

进入 R6 绕过最短持续时间，但离开 R7 时除外，R7 已有其自己的例外。

从 R1、R2、R3 或 R8 进入 R5 绕过最短持续时间。

离开 R7 绕过最短持续时间。

进入 R8 绕过最短持续时间，但仍要求连续两个符合条件的交易日。

R8 复苏失败绕过最短持续时间。

R8 在 20 个已确认交易日后到期；在随后的交易日立即选择当前的非 R8 候选状态。

除 R7 进入和 R8 到期外，普通的目标确认要求仍然适用。

### 4.3 状态机实现

维护以下持久变量：

```python
state = None
state_age = 0
pending_state = None
pending_count = 0
recovery_armed = True


MIN_DURATION = 5


CONFIRM = {
    "R1": 3,
    "R2": 3,
    "R3": 3,
    "R4": 3,
    "R5": 2,
    "R6": 2,
    "R7": 1,
    "R8": 2,
}
```

参考转换逻辑：

```python
def update_state(f, ctx):
    prev = ctx.state


    candidate = classify_candidate(
        f, prev, ctx.state_age, ctx.recovery_armed
    )


    if prev is None:
        # Initialization on the first fully valid observation
        commit(ctx, candidate)


    elif candidate == prev:
        ctx.state_age += 1
        ctx.pending_state = None
        ctx.pending_count = 0


    else:
        if candidate == ctx.pending_state:
            ctx.pending_count += 1
        else:
            ctx.pending_state = candidate
            ctx.pending_count = 1


        emergency = candidate == "R7"


        recovery_expired = (
            prev == "R8"
            and ctx.state_age >= 20
        )


        bypass_minimum = (
            candidate == "R6"
            or (
                candidate == "R5"
                and prev in ("R1", "R2", "R3", "R8")
            )
```

（原文中 update_state 的后续部分在提取文本中未完整出现，按原文保留。）

commit() 函数是：

```python
def commit(ctx, new_state):
    ctx.state = new_state
    ctx.state_age = 1
    ctx.pending_state = None
    ctx.pending_count = 0


    if new_state == "R8":
        ctx.recovery_armed = False
```

这确保一次复苏不会仅仅因为同样的复苏条件仍然成立，就反复到期并重启。

### 4.4 迟滞实际作用的例子

状态确认模拟器
示意性的预计算候选状态，使用统一的确认门槛来隔离迟滞的效果。
1 day
2 days
3 days
R1 Bull
R2 Churning
R5 Correction
R8 Recovery
原始候选变化
8
已确认变化
2

### 4.5 常见的转换路径

常见的路径，不是强制性的转换。只要所有适用规则都满足，实现允许状态之间的直接转换。R7 可以覆盖任何状态。

典型的市场序列包括：

| 市场事件 | 可能的状态序列 |
|---|---|
| Healthy bull market | R1 → R2 → R1 |
| Consolidation breakout | R3 → R1 |
| Ordinary correction | R2 → R5 → R8 → R1 |
| Extended bear market | R2 → R5 → R6 |
| Crash and recovery | R6 → R7 → R8 → R1 |
| Failed bear-market rally | R6 → R8 → R6 |

## 5. 策略映射

初始策略应是一个指数敞口配置器，而不是八个独立优化的交易算法。

这使得确定状态分类器本身是否增加价值成为可能。

一个单独的选股或入场时机策略随后可以把已确认的状态作为风险控制输入来消费。

### 5.1 默认敞口

按状态划分的目标股票敞口
只做多

R1

Directional Bull

100%

R2

Churning Bull

75%

R3

Quiet Consolidation

50%

R4

Mixed Range

25%

R5

Volatile Correction

25%

R6

Structural Bear

0%

R7

Panic Liquidation

0%

R8

Recovery

50%

减少的敞口
额外的正常敞口

### 5.2 允许的交易手册

| 状态 | 正常 / 减少敞口 | 首选策略 | 止损风格 |
|---|---|---|---|
| R1 | 100% / 75% | Trend following, breakout, dip buying | Wide structural stop |
| R2 | 75% / 50% | Pullback entries, selective breakout | Intermediate MA-based reduction |
| R3 | 50% / 25% | Range mean-reversion, breakout preparation | Range boundary |
| R4 | 25% / 0% | Selective mean-reversion; otherwise cash | Range breakdown |
| R5 | 25% / 0% | Defensive holding; avoid aggressive dip buying | Recent-low breakdown |
| R6 | 0% | Cash, observe trend repair | Not applicable |
| R7 | 0% | No new long positions | Emergency exit |
| R8 | 50% / 25% | Staged recovery participation | Fast trend invalidation |

允许的手册描述了一个单独的交易系统应如何行为。不要把它们作为额外的自由裁量交易实现到基准敞口回测中。

### 5.3 减少和恢复敞口的确切规则

对于每个已确认的状态，维护一个独立的布尔标志 risk_reduced。

| 状态 | 当任何指定测试为真时减少敞口 | 当所有指定测试为真时恢复正常敞口 |
|---|---|---|
| R1 | close < sma50 | close >= sma50 |
| R2 | close < sma50 | close >= sma50 |
| R3 | close < low20_prev | close >= sma20 |
| R4 | close < low20_prev | close >= sma20 |
| R5 | close < low20_prev or D0 | close >= ema10 and not D0 |
| R6 | Already zero | Regime change only |
| R7 | Already zero | Regime change only |
| R8 | close < ema10 or F_fail | close >= ema10 and not F_fail |

执行规则：

在一个符合条件的收盘后减少敞口。

只有在同一已确认状态内连续两个符合条件的收盘后，才恢复敞口。

如果减少和恢复条件都为真，减少胜出。

进入一个新状态时，重置风险标志和恢复计数器，然后在新状态下评估当天的条件。

```python
BASE_EXPOSURE = {
    "R1": 1.00,
    "R2": 0.75,
    "R3": 0.50,
    "R4": 0.25,
    "R5": 0.25,
    "R6": 0.00,
    "R7": 0.00,
    "R8": 0.50,
}


REDUCED_EXPOSURE = {
    "R1": 0.75,
    "R2": 0.50,
    "R3": 0.25,
    "R4": 0.00,
    "R5": 0.00,
    "R6": 0.00,
    "R7": 0.00,
    "R8": 0.25,
}
```

```python
def update_exposure(f, ctx, state_changed):
    if state_changed:
        ctx.risk_reduced = False
        ctx.restore_count = 0


    reduce_now, restore_now = risk_conditions(f, ctx.state)


    if reduce_now:
        ctx.risk_reduced = True
        ctx.restore_count = 0


    elif ctx.risk_reduced:
        if restore_now:
            ctx.restore_count += 1
        else:
            ctx.restore_count = 0


        if ctx.restore_count >= 2:
            ctx.risk_reduced = False
            ctx.restore_count = 0


    if ctx.risk_reduced:
        return REDUCED_EXPOSURE[ctx.state]


    return BASE_EXPOSURE[ctx.state]
```

对于 R6 和 R7，risk_conditions() 返回 (False, False)。

一个重要的限制是，普通的看跌转换仍可能有一天的确认滞后。只有 R7 紧急信号会立即改变已确认状态。

### 5.4 ATR 移动止损实验

我不会在主要基准中使用单独的指数层面 ATR 止损。状态转换和敞口减少规则本身已经构成了一种系统性风险管理形式。

然而，实现一个可选变体，使用基于收盘价的 Chandelier Exit：

\\(Exit_t = \max_{0\le i<22} H_{t-i} - k \cdot ATR_{14}(t)\\)

即 \\(Exit_t = max_{0\le i<22} H_{t-i} - k\cdot ATR_14(t)\\)

使用以下乘数：

| 状态 | ATR 乘数 |
|---|---|
| R1 | 4.0 |
| R2 | 3.0 |
| R3 | 2.5 |
| R4 | 2.5 |
| R5 | 2.5 |
| R8 | 3.0 |

对于这个变体，把 close < Exit_t 与现有的减少条件做 OR 运算，并把 close >= Exit_t 与现有的恢复条件做 AND 运算。

每天重新计算退出水平；不要独立地棘轮式调整它。这是一个滚动的 Chandelier 门槛。

这个变体应单独评估。不要假设更多的止损规则会自动改善策略。

### 5.5 为什么 R6 或 R7 中没有做空敞口？

看跌状态分类不一定意味着下一笔交易应该是做空。

最强劲的单日反弹往往发生在已经陷入困境的市场中。一个分类器可以正确识别熊市，但仍提供糟糕的做空入场时机。

对于一个零售的、只做多的组合，我最初会使用现金作为对冲：

它没有期权时间衰减。

它不需要杠杆。

它避免了反向 ETF 的复利复杂性。

它为 R8 和随后的看涨阶段保存资本。

做空或期权对冲应是一个不同的策略实验。

## 6. 严格的无前视数据和执行约定

### 6.1 每日事件序列

第 t 天 — 常规市场收盘

观察最终确定的 ETF 开盘价、最高价、最低价、收盘价和成交量。

第 t 天 — Eastern Time 下午 6:00

处理可获得的广度和波动率数据。计算特征，更新状态状态机，并确定目标敞口。

第 t+1 天 — 市场开盘

在开盘价执行敞口调整，包括建模的交易成本。

第 t+1 天 — 市场收盘

观察下一个完成的每日柱，并重复决策过程。

从周二收盘价生成的信号不能在周二收盘价执行。

它在周三开盘执行，包括任何隔夜跳空。这同样适用于恐慌退出和看涨入场。

### 6.2 数据约定

| 输入 | 所需的对齐 |
|---|---|
| ETF OHLCV | 第 t 天常规时段完成的柱 |
| SMA, EMA, ATR, ER | 只使用截至第 t 天的观测值 |
| Relative volatility | 当前 RV20 除以尾随历史参考 |
| Rolling support/resistance | 测试新突破时排除当前柱 |
| Index breadth | 第 t 天有效的时点成分股 |
| VIX/VXN | 在决策截止时间之前可获得的第 t 天收盘观测值 |
| Cash yield | 在决策截止时间之前可获得的最近公布值 |
| Execution price | 第 t+1 天常规时段开盘价 |

决策截止时间被刻意设为晚于股票市场收盘。例如，Cboe 的常规时段 VIX 计算延长到 Eastern Time 下午 4:15。
Cboe Global Markets
+1

### 6.3 历史数据要求

指标预热至少使用 300 个有效的每日柱。

SPY 始于 1993 年 1 月，QQQ 始于 1999 年 3 月，这使得使用实际 ETF 历史研究几个差异显著的市场周期成为可能。
SSGA
+1

额外要求：

无居中滚动窗口。

无向后填充缺失观测值。

广度计算不使用事后修订的成分股名单。

每日特征中不使用全样本均值、标准差或百分位。

不使用次日的高、低或收盘价执行。

在评估门槛之前不四舍五入指标。

在所有强制特征有效之前不进行组合交易。

使用交易所交易日历，而不是把周末和假日当作缺失观测值。

如果一个交易日缺失强制观测值，研究回测应使数据验证失败，而不是悄悄插值。在实盘运行中，保留现有组合并标记数据失败。

### 6.4 调整价格处理

对于基准研究实现：

特征计算使用一致调整的 OHLC 柱。

合成总回报组合会计使用股息调整的开盘价。

策略和基准使用相同的调整约定。

当已经使用总回报调整价格时，不要单独再加股息支付。

组合随后持有的是合成的调整价格单位，而不是字面上的经纪账户股份。

对于更严格的执行模拟，在一个单独的会计模块中使用原始可执行价格、实际股份、拆股事件和明确的股息现金流。

历史上调整的价格数据可能纳入在观测日期之后发生的公司行动。基准的基于比率的特征对历史窗口的统一缩放是不变的，但 Codex 仍应验证这一性质，或使用生效日期的公司行动构建一个因果调整的序列。

### 6.5 广度增强变体

对于 V1-Breadth，只修改以下条件：

```python
R1_entry = R1_entry_core and breadth50 >= 0.55


R1_hold = R1_hold_core and breadth50 >= 0.45


F0 = (
    F0_core
    and breadth50 - breadth50_lag5 >= 0.10
)
```

修改后的 F0 在状态机中到处使用，包括复苏的重新武装（recovery rearming）。

所有其余规则保持不变。

每个所需的广度观测值要求至少 95% 的有效成分股覆盖率。历史指数成分股必须按相关日期当时存在的样子重建，包括随后退市的公司。

如果可靠的时点广度不可获得，运行 V1-Core。不要在单次回测中悄悄在两个模型之间切换。

一个额外的隐含波动率实验可以修改恐慌进入：

```python
iv_threshold = 35 if ticker == "SPY" else 40


R7_entry = (
    R7_entry_core
    or (
        implied_volatility >= iv_threshold
        and ret5 <= -0.06
    )
)
```

VIX 和 VXN 以波动率指数点表示，不是以小数表示。这些门槛是研究假设，不是已确立的最优值。

Cboe 发布历史每日 VIX 收盘观测值。
Cboe Global Markets

## 7. 组合执行模型

### 7.1 再平衡规则

不要每天自动再平衡回到确切的目标权重。

这会因正常的价格运动造成不必要的换手。

在第 t 天收盘时，如果任一条件为真，为下一个开盘安排一笔交易：

```python
should_rebalance = (
    target_weight != previous_target_weight
    or abs(actual_close_weight - target_weight) >= 0.05
)
```

在组合初始化时，强制第一次再平衡。

5% 门槛意味着组合权重的五个百分点。如果没有安排交易，允许敞口自然漂移。

### 7.2 交易成本模型

在没有实际历史执行记录的情况下，我建议对 SPY 和 QQQ 使用以下起始假设：

| 情景 | 单向交易成本 |
|---|---|
| Optimistic | 1 basis point |
| Baseline | 3 basis points |
| Conservative | 5 basis points |
| Stress test | 10 basis points |
| Severe stress | 25 basis points |

这些是旨在涵盖价差、佣金和执行滑点的建模假设 — 不是对历史 SPY 或 QQQ 执行成本的测量。

ETF 交易成本包括买卖价差以及执行价格与 NAV 之间的差异等考虑因素。
Investor.gov

交易成本计算器
组合价值 ($)
年单向换手率

400%

0%
1000%
2000%
每笔交易成本
1 bp
3 bp
5 bp
10 bp
25 bp
近似年成本
$24
年收益拖累
0.12%
假设平均组合价值恒定，成本按比例计算。

还要运行一个小账户敏感性测试，每笔已执行订单额外加 $1 固定成本，并加上一个整股执行变体。

不要从历史市场价格收益中单独扣除 ETF 的管理费率；它已经反映在基金表现中。

### 7.3 确切的会计

设：

𝑊𝑡−：再平衡前按开盘价计算的组合价值。

𝐴𝑡−：再平衡前的当前股票仓位价值。

𝑤𝑡：在前一收盘确定的目标敞口。

𝑐：按比例计算的单向交易成本。

𝑑𝑡：交易金额；买入为正，卖出为负。

对于一笔已安排的交易，求解：

𝑑𝑡 = (𝑤𝑡𝑊𝑡− − 𝐴𝑡−) / (1 + sign(𝑤𝑡𝑊𝑡− − 𝐴𝑡−) · 𝑤𝑡𝑐)

即 \\(d_t = (w_t W_{t-} - A_{t-}) / (1 + sign(w_t W_{t-} - A_{t-}) w_t c)\\)

交易成本：

𝐶𝑜𝑠𝑡𝑡 = 𝑐∣𝑑𝑡∣

即 Cost_t = c|d_t|

交易后数值：

𝐴𝑡+ = 𝐴𝑡− + 𝑑𝑡

𝑊𝑡+ = 𝑊𝑡− − 𝐶𝑜𝑠𝑡𝑡

𝐶𝑎𝑠ℎ𝑡+ = 𝑊𝑡+ − 𝐴𝑡+

即 \\(A_{t+} = A_{t-} + d_t\\)；\\(W_{t+} = W_{t-} - Cost_t\\)；\\(Cash_{t+} = W_{t+} - A_{t+}\\)

组合随后演变到下一个开盘：

𝑊𝑡+1− = 𝐴𝑡+ · (𝑂𝑡+1/𝑂𝑡) + 𝐶𝑎𝑠ℎ𝑡+ (1 + 𝑟𝑐𝑎𝑠ℎ,𝑡)

即 \\(W_{t+1-} = A_{t+} \cdot O_{t+1}/O_t + Cash_{t+} (1 + r_{cash,t})\\)

当没有安排交易时，设 𝑑𝑡 = 0。

这个模型在交易成本后达到期望的目标权重。它假设分数单位和理想化的开盘价规模确定。下一个开盘价用于成交和会计，绝不用于选择交易方向或目标。

一个更现实的执行变体应根据前一收盘或可观察的盘前报价计算所请求的股份数量，然后在下一个开盘以这些数量成交。

### 7.4 现金收益假设

运行两个现金收益率情景：

| 情景 | 现金收益率 |
|---|---|
| Baseline | 0% |
| Interest-bearing cash | Three-month Treasury yield proxy |

零收益率情景避免假设一个小经纪账户必然获得完整的无风险利率。

对于计息情景，使用 FRED 系列 DGS3MO，即三个月固定期限国债收益率。
FRED

把年收益率转换为近似的持有期收益：

𝑟𝑐𝑎𝑠ℎ,𝑡 = (1 + 𝑦𝑡)^{Δ𝑑𝑎𝑦𝑠/365} − 1

即 \\(r_{cash,t} = (1 + y_t)^{\Delta days/365} - 1\\)

这里 𝑦𝑡 是以小数表示的年收益率，且在前一个决策截止时间之前已知。使用开盘观测值之间的实际日历天数。

这是一个现金收益率代理，不是购买和滚动实际国债的模拟。

## 8. 回测评估协议

### 8.1 回测配置

Codex 不应立即优化完整的八状态策略。

相反，运行以下预定义的实验：

| ID | 策略 | 目的 |
|---|---|---|
| B0 | 100% buy-and-hold | 主要基准 |
| B1 | Static 60% equity / 40% cash | 较低敞口基准 |
| B2 | 200-day SMA timing | 简单趋势跟随基准 |
| B3 | Independent four-state model | 粗状态基准 |
| B4 | Eight-state fixed exposure | 隔离状态分类 |
| B5 | Eight-state dynamic exposure | 完整基准策略 |
| B6 | B5 + breadth confirmation | 衡量广度贡献 |
| B7 | B5 + ATR stop | 衡量止损贡献 |
| B8 | B5 + implied-volatility panic trigger | 衡量隐含波动率贡献 |

B5 指的是上面规定的完整八状态分类器和减少/恢复规则。

SMA 择时基准被刻意设得简单：

```python
target_weight = 1.0 if close >= sma200 else 0.0
```

在下一个开盘执行，使用相同的成本模型。

还要运行一个静态敞口基准，其股票配置等于 B5 从开发样本估计的平均敞口，在测试期之前冻结。

这把实际的择时价值与持有较少股票所带来的机械性波动率降低区分开来。

### 8.2 独立的四状态分类器

简单地合并已完成的八状态模型的标签对报告有用，但它不能提供对 Claude 更简单方法的独立测试。

实现这个额外的简化分类器：

```python
def classify_coarse(f, prev, age, recovery_armed):
    if f.R7_entry:
        return "DOWN"


    if prev == "RECOVERY":
        if age < 20 and not f.F_fail and not f.bull_ready:
            return "RECOVERY"


    if (
        prev == "DOWN"
        and recovery_armed
        and f.F0
        and not f.F_fail
        and not f.bull_ready
    ):
        return "RECOVERY"


    if (
        f.D0
        or f.K0
        or (
            prev == "DOWN"
            and (f.DH or f.KH or f.R7_hold)
        )
    ):
        return "DOWN"


    if f.U0 or (prev == "UP" and f.UH):
        return "UP"


    return "RANGE"
```

| 状态 | 敞口 | 确认 |
|---|---|---|
| UP | 100% | 3 days |
| RANGE | 50% | 3 days |
| DOWN | 0% | 2 days |
| RECOVERY | 50% | 2 days |

使用相同的五日最短持续时间和复苏重新武装机制。

对于这个模型，进入 DOWN、进入 RECOVERY 和复苏失败绕过最短持续时间。恐慌进入信号立即强制 DOWN，复苏到期立即强制当前候选状态。

使用固定敞口，不加额外的风险减少覆盖层。

还要把 B4 与第二个粗基准进行比较，该基准是通过把已确认的八状态标签映射到四个家族，并应用四个粗目标权重而获得的。这有助于隔离任何好处是来自分类，还是仅仅来自更细粒度的规模确定。

### 8.3 历史样本

主要共同样本：2000 年 7 月到 2025 年 12 月，2026 年单独报告到最后一个已验证的完整数据交易日。

还要在指标预热后，对 SPY 独立运行其更长的可用历史。

特别感兴趣的历史片段：

| 时期 | 要评估的市场环境 |
|---|---|
| 2000–2002 | Dot-com bear market |
| 2003–2007 | Multi-year bull market |
| 2007–2009 | Structural bear and financial crisis |
| 2010–2011 | Sharp corrections and European debt crisis |
| 2013–2017 | Persistent bull markets |
| 2018 | Correction, recovery and second liquidation |
| 2020 | Sudden crash and V-shaped recovery |
| 2021 | Strong bull followed by weakening internals |
| 2022 | Persistent rate-driven bear market |
| 2023–2025 | AI-led advance and concentrated market leadership |

上面的片段标签是用于评估的回顾性描述。它们绝不能作为输入提供给分类器。

### 8.4 组合层面的表现报告

为每个配置分别对 SPY 和 QQQ 生成以下指标：

| 指标 | 必需 |
|---|---|
| Initial and final portfolio value | Yes |
| Cumulative return | Yes |
| CAGR | Yes |
| Annualized volatility | Yes |
| Sharpe ratio | Yes |
| Sortino ratio | Yes |
| Maximum drawdown | Yes |
| Drawdown recovery duration | Yes |
| Calmar ratio | Yes |
| Worst daily, weekly and monthly return | Yes |
| Average equity exposure | Yes |
| Percentage of time fully invested | Yes |
| Percentage of time in cash | Yes |
| Annualized turnover | Yes |
| Number of trades | Yes |
| Total transaction costs | Yes |
| Upside and downside capture | Yes |

使用日历流逝时间计算年化收益：

𝐶𝐴𝐺𝑅 = (𝑊𝑇/𝑊0)^{1/𝑌} − 1

即 CAGR = (W_T / W_0)^{1/Y} − 1

年化波动率：

𝜎𝑎𝑛𝑛 = √252 ⋅ Std(𝑟𝑝,𝑡)

即 \\(\sigma_ann = \sqrt252 \cdot Std(r_{p,t})\\)

Sharpe ratio：

𝑆ℎ𝑎𝑟𝑝𝑒 = √252 · Mean(𝑟𝑝,𝑡 − 𝑟𝑓,𝑡) / Std(𝑟𝑝,𝑡 − 𝑟𝑓,𝑡)

即 Sharpe = √252 · Mean(\\(r_{p,t} - r_{f,t}\\)) / Std(\\(r_{p,t} - r_{f,t}\\))

在一次比较中，对所有策略使用相同的无风险系列，即使策略的现金赚取零利息。在历史收益率数据不完整时，还要报告一个零无风险利率的 Sharpe 以保证可复现性。

回撤：

\\(DD_{p,t} = W_t / \max_{s\le t} W_s - 1\\)；\\(MDD = \min_t DD_{p,t}\\)

即 \\(DD_{p,t} = W_t / \max_{s\le t} W_s - 1\\)；\\(MDD = \min_t DD_{p,t}\\)

Calmar ratio：

𝐶𝑎𝑙𝑚𝑎𝑟 = 𝐶𝐴𝐺𝑅 / ∣𝑀𝐷𝐷∣

即 Calmar = CAGR / |MDD|

最大回撤应基于实际按时间顺序的组合权益，并采用一致的每日标记约定。主要账本可以使用交易前的开盘权益；另外报告按收盘标记的每日权益回撤。

这两种衡量都不能捕捉最坏的可能日内回撤。

把年化单向换手率定义为：

𝑇𝑢𝑟𝑛𝑜𝑣𝑒𝑟𝑎𝑛𝑛 = (1/𝑌) ∑𝑡 ∣𝑑𝑡∣ / 𝑊𝑡−

即 \\(Turnover_ann = (1/Y) \sum_t |d_t| / W_{t-}\\)

按这个约定，买入整个组合并随后卖出它构成约 200% 的换手率。

### 8.5 状态层面的表现报告

对于每个已确认的状态，生成：

| 字段 | 定义 |
|---|---|
| Days | 分配给该状态的交易日数 |
| Occupancy | 天数除以总分类天数 |
| Episodes | 不同的连续状态时期的数量 |
| Mean duration | 天数除以片段数量 |
| Median duration | 已完成片段持续时间的中位数 |
| Mean equity exposure | 平均期初实际权重 |
| Market mean return | 标的每日 ETF 收益 |
| Strategy mean return | 每日组合收益 |
| Market volatility | 条件每日波动率 |
| Strategy volatility | 条件每日波动率 |
| Conditional Sharpe | 使用分配给该状态的观测值计算的 Sharpe |
| Return contribution | 可加的对数收益贡献 |
| Relative contribution | 相对于 B0 的可加超额对数收益贡献 |
| Worst episode drawdown | 片段内最大的峰到谷损失 |
| Median episode return | 片段复合收益的中位数 |
| Turnover | 归因于状态执行日的交易 |
| Directional hit rate | 前向收益验证 |

正确的状态对齐

假设分类器在周一晚上确认 R6，并在周二早上执行。

周二开盘到周三开盘的收益归因于周一的 R6 信号。

形式上：

𝐿𝑎𝑏𝑒𝑙(𝑂𝑡+1 → 𝑂𝑡+2) = 𝑆𝑡𝑎𝑡𝑒𝑡

即 \\(Label(O_{t+1} \to O_{t+2}) = State_t\\)

不要把周一已经观察到的市场损失归因于周一晚上新生成的卖出信号。

这在向量化回测中很容易出错，并且可能实质性地高估表现。

### 8.6 收益贡献

使用可加的对数收益归因：

𝐶𝑜𝑛𝑡𝑟𝑖𝑏𝑢𝑡𝑖𝑜𝑛𝑘 = ∑_{𝑡: 𝐿𝑎𝑏𝑒𝑙𝑡=𝑘} ln(1 + 𝑟𝑝,𝑡)

即 \\(Contribution_k = \sum_{t: Label_t = k} \ln(1 + r_{p,t})\\)

这保证了：

∑𝑘=1^8 𝐶𝑜𝑛𝑡𝑟𝑖𝑏𝑢𝑡𝑖𝑜𝑛𝑘 = ln(𝑊𝑇/𝑊0)

即 \\(\sum_{k=1}^{8} Contribution_k = ln(W_T / W_0)\\)

还要相对于买入并持有计算相对贡献：

𝐸𝑥𝑐𝑒𝑠𝑠𝐶𝑜𝑛𝑡𝑟𝑖𝑏𝑢𝑡𝑖𝑜𝑛𝑘 = ∑_{𝑡: 𝐿𝑎𝑏𝑒𝑙𝑡=𝑘} [ln(1 + 𝑟𝑝,𝑡) − ln(1 + 𝑟𝐵𝐻,𝑡)]

即 \\(ExcessContribution_k = \sum_{t: Label_t = k} [\ln(1 + r_{p,t}) - \ln(1 + r_{BH,t})]\\)

这回答了如下问题：

策略是否在 R1 期间因过早退出而损失表现？

它在 R6 和 R7 期间避免了多少下行？

R8 复苏配置是否补偿了错过的反弹？

R4 减少的敞口在成本后是否真的省钱？

### 8.7 如何衡量状态识别命中率

不存在客观观察到的、与前向无关的真实状态（ground-truth regime）。

因此，分类准确性不应像普通监督分类问题那样呈现。

相反，衡量所分配的状态是否与它声称代表的后续市场行为相关联。

定义可执行的前向收益：

𝐹ℎ(𝑡) = 𝑂𝑡+ℎ+1 / 𝑂𝑡+1 − 1

即 \\(F_h(t) = O_{t+h+1} / O_{t+1} - 1\\)

评估 5 个和 20 个交易日的跨度。

| 状态 | 前向验证标准 |
|---|---|
| R1 | Forward return > 0 |
| R2 | Forward return > 0 |
| R3 | Absolute forward return inside a volatility-scaled band |
| R4 | Absolute forward return inside a volatility-scaled band |
| R5 | Forward return below cash return |
| R6 | Forward return below cash return |
| R7 | Forward return below cash return; additionally evaluate subsequent stress |
| R8 | Forward return > 0 |

对于 R3 和 R4，把中性带定义为：

∣𝐹ℎ(𝑡)∣ ≤ 0.5 · 𝑅𝑉20(𝑡) · √(ℎ/252)

即 \\(|F_h(t)| \le 0.5 RV_20(t) \sqrt(h/252)\\)

以两种方式报告这些前向命中统计：

每一个已确认状态日。

只有每个状态片段的第一天。

第二种方法减少了长片段的主导地位，并提供了更清晰的转换质量衡量。

此外，按状态计算前向已实现波动率、前向最大不利偏移和前向最大有利偏移。

特别是对于 R7，一个有用的补充统计是：在五个交易日内，从下一个可执行开盘价进一步下跌至少 3% 的信号所占百分比。

R7 中低的前向看跌命中率不一定是分类失败。恐慌描述的是现有的压力，而压力之后可能跟着剧烈反弹。前向统计决定减少敞口是否有益。

### 8.8 按状态报告回撤和 Sharpe

这需要特别小心，因为属于每个状态的天数是不连续的。

条件 Sharpe：

只使用归因于该状态的观测值计算均值和标准差，并使用通常的 252 平方根约定年化。

把结果标记为条件年化 Sharpe，而不是一个可独立投资策略的已实现年 Sharpe。

如果该状态的观测值少于 60 个，或收益方差为零，报告为 N/A。还要显示片段数量。

状态回撤：

为每个连续片段独立计算回撤，从其第一个归因收益区间之前的组合权益开始。

报告最坏、中位数和第 90 百分位的片段回撤幅度。

不要把来自不同年份的所有 R6 天数拼接成一条合成权益曲线，并把其最大回撤呈现为在 R6 中经历的实际组合回撤。

### 8.9 转换矩阵

使用已确认的状态变化生成一个观察到的转换矩阵。

𝑃𝑖𝑗 = 𝑁𝑖𝑗 / ∑_{𝑘≠𝑖} 𝑁𝑖𝑘 (𝑗≠𝑖)

即 \\(P_{ij} = N_{ij} / \sum_{k\ne i} N_{ik} (j\ne i)\\)

其中 𝑁𝑖𝑗 是从状态 𝑖 到状态 𝑗 的转换次数。

还要生成一个包括自转换的每日转换矩阵。

跟踪以下操作诊断：

| 诊断 | 目的 |
|---|---|
| Candidate-to-commit delay | 衡量确认滞后 |
| Number of rejected transitions | 衡量迟滞有效性 |
| Changes per year | 衡量分类稳定性 |
| Return to previous state within 10 sessions | 衡量假信号 |
| Pending-candidate resets | 识别模糊的市场条件 |
| Recovery failures within 10 sessions | 衡量虚假复苏信号 |
| Exposure change following each transition | 衡量组合影响 |

一个产生有吸引力的历史收益但状态变化过多的分类器，不应自动被认为适合实盘交易。

## 9. 参数敏感性和过拟合保护

八种状态的主要危险是，额外的灵活性可能制造出智能的表象，而实际上是在拟合历史噪声。

关于回测过拟合的研究表明，为什么从众多历史试验中选择表现最好的配置会产生误导性的样本外预期。
eScholarship
+1

### 9.1 参数敏感性测试

使用以下预定义的参数范围。

| 参数 | 基准 | 敏感性值 | 预期脆弱性 |
|---|---|---|---|
| Fast EMA | 10 | 5, 10, 15, 20 | Medium |
| Short SMA | 20 | 15, 20, 30 | Low |
| Intermediate SMA | 50 | 40, 50, 60 | Low |
| Long SMA | 200 | 150, 200, 250 | Medium |
| Slope lookback | 20 | 10, 20, 30 | Medium |
| Efficiency ratio window | 20 | 10, 20, 30, 40 | High |
| Directional ER threshold | 0.30 | 0.20, 0.30, 0.40 | High |
| Realized volatility window | 20 | 10, 20, 30 | Medium |
| Volatility reference window | 252 | 126, 252, 504 | Medium |
| Quiet volatility threshold | 0.85 | 0.75, 0.85, 0.95 | High |
| SMA200 hysteresis band | 1% | 0%, 0.5%, 1%, 2% | Medium |
| Correction drawdown | −7% | −5%, −7%, −10% | High |
| Panic daily decline | −5% | −4%, −5%, −6% | High |
| Panic weekly decline | −9% | −7%, −9%, −12% | High |
| Recovery five-day return | 2% | 1%, 2%, 3% | High |
| Rebound from recent low | 4% | 3%, 4%, 6% | High |
| Normal confirmation | 3 days | 1, 2, 3, 5 | High |
| Bearish confirmation | 2 days | 1, 2, 3 | High |
| Minimum duration | 5 days | 0, 3, 5, 10 | Medium |
| Maximum recovery duration | 20 days | 10, 20, 30, 40 | Medium |
| Rebalance band | 5 pp | 0, 2.5, 5, 10 pp | Low |

当改变一个回望参数时，一致地更新对相应特征的所有引用。例如，SMA200 在 250 个交易日的敏感性测试应把该长期移动平均线的每一次使用都替换为 SMA250。

为具有更长回望的配置增加预热要求。在相同的有效评估日期上比较替代配置。

不要运行笛卡尔积

测试这些参数的所有可能组合会产生一个巨大的搜索空间，且几乎没有经济上的合理性。

相反，执行：

一次一个参数的敏感性测试。

经济上相关参数的小型二维测试，例如 ER 门槛和 ER 窗口。

一组有限的组合稳健性配置。

最终的、未触碰的按时间顺序的评估。

记录尝试过的每一个配置，包括不成功的配置。

### 9.2 偏好稳健的参数平台

稳健性与历史优化
示意性敏感性曲线 — 不是实测的回测表现
稳健的参数区域
脆弱的历史最优

例如，如果 ER 门槛 0.30 产生的 Sharpe ratio 略低于 0.27，但从 0.20 到 0.40 都表现得相当好，我会偏好 0.30。

如果当 ER 门槛从 0.30 改为 0.32 时盈利能力消失，该策略可能太脆弱，不适合实盘部署。

### 9.3 按时间顺序的训练、验证和测试划分

对共同的 SPY/QQQ 样本使用以下初始划分：

开发与评估时间线
开发
验证
测试
2000–2012
特征和门槛开发
2013–2017
稳健性和模型选择
2018–2025
冻结模型评估

最终测试期包含多个环境，包括 2018 年的回调、COVID 崩盘、2022 年熊市和 AI 驱动的牛市。

然而，由于这些历史事件在设计分类器时已经为人所知，即使是此前未查询过的 2018–2025 数据集也只是一个回顾性留出集，而不是真正未见的未来经验。

使用 2026 年作为额外的回顾性检查点，随后前瞻性地评估冻结的模型。

### 9.4 前进式（Walk-forward）评估

使用扩展窗口开发和按时间顺序的测试块。

| 可用历史数据 | 下一个评估期 |
|---|---|
| 2000–2009 | 2010–2012 |
| 2000–2012 | 2013–2015 |
| 2000–2015 | 2016–2018 |
| 2000–2018 | 2019–2021 |
| 2000–2021 | 2022–2024 |
| 2000–2024 | 2025 onward |

先用相同的冻结 V1 参数运行每一个折（fold）。

如果随后引入参数选择，把选择限制在测试块之前可获得的历史数据。为整个下一个块冻结所有选定的参数。

跨评估边界携带指标历史和状态机上下文；不要在 1 月 1 日人为重置状态。

如果在任何模型选择中使用了 20 个交易日的前向收益，排除其前向评估区间与下一个测试期相交的训练观测值。

不要使用随机化的训练/测试划分或普通的洗牌交叉验证。

### 9.5 我会刻意保持粗粒度的参数

以下参数应保持简单，除非有强有力的证据表明并非如此：

| 参数 | 首选设计 |
|---|---|
| Equity exposure | Multiples of 25% |
| Long-term trend | Approximately 200 trading sessions |
| Confirmation | Small integers such as 2, 3 or 5 days |
| Panic thresholds | Round percentage declines |
| Recovery duration | Approximately one trading month |
| Hysteresis band | Approximately 1% |
| ER thresholds | Multiples of 0.10 where practical |

避免为 SPY 和 QQQ 分别独立优化全部八个敞口权重。

最初应对两个市场应用相同的分类器配置。它们的相对波动率指标已经提供了一些自然的适应。

## 10. 本框架最可能在哪里失败

没有任何基于价格的分类系统能消除响应性与稳定性之间的根本权衡。

系统响应越快，它误读噪声的频率就越高。它要求的确认越多，它识别真正变化的时间就越晚。

| 失败条件 | 可能的误分类 | 组合后果 |
|---|---|---|
| Sudden overnight crash | Remains R1 or R2 until next observation | Initial crash losses cannot be avoided |
| V-shaped recovery | Remains R6 or R7 too long | Misses early rebound |
| Repeated bear-market rallies | Frequent R6 ↔ R8 transitions | Whipsaw losses |
| Slow, low-volatility decline | R4 or R5 instead of R6 | Delayed capital protection |
| Melt-up market | R1 → R2 during normal volatility expansion | Premature underexposure |
| Narrow mega-cap leadership | Strong index but weak breadth | Breadth-enhanced model may exit too early |
| Volatility regime shift | Historical relative-volatility baseline becomes stale | Incorrect stress classification |
| Price oscillating around SMA200 | Repeated attempted bull/bear transitions | Delayed entries and transaction costs |
| Event-driven repricing | Technical indicators lag fundamental changes | Large execution gaps |

三个案例特别重要。

V 形复苏

模型可能只有在市场已经收复其损失的很大一部分之后，才识别出看涨反转。

虚假的复苏推力

复苏进入规则可能在一个 持续的结构性熊市中反复激活。

宽幅、无方向的区间

即使是五天的最短持续时间和不同的进入/退出门槛，也不能消除每一个虚假的趋势信号。

对这些限制的正确应对是受控的仓位敞口和稳健的策略设计 — 而不是无休止地添加指标，直到历史错误消失。

## 11. 给 Codex 的实现规格

### 11.1 建议的项目结构

Plain text

```text
market_regime/
├── config/
│   ├── regime_v1.yaml
│   └── experiments.yaml
├── data/
│   ├── loader.py
│   ├── validation.py
│   ├── corporate_actions.py
│   └── breadth.py
├── features/
│   ├── trend.py
│   ├── volatility.py
│   ├── efficiency.py
│   ├── drawdown.py
│   └── feature_engine.py
├── regimes/
│   ├── conditions.py
│   ├── classifier.py
│   ├── state_machine.py
│   └── coarse_classifier.py
├── strategies/
│   ├── exposure.py
│   ├── risk_overlay.py
│   └── benchmarks.py
├── backtest/
│   ├── engine.py
│   ├── execution.py
│   ├── portfolio.py
│   └── transaction_costs.py
├── evaluation/
│   ├── metrics.py
│   ├── attribution.py
│   ├── transitions.py
│   ├── sensitivity.py
│   └── walk_forward.py
├── tests/
└── main.py
```

### 11.2 默认配置

使用配置文件，而不是在整个实现中硬编码门槛。

YAML

```yaml
version: "1.0"
universe:
  - SPY
  - QQQ
frequency: daily
warmup: 300
decision_time: "18:00"
timezone: America/New_York
execution: next_open
features:
  ema_fast: 10
  sma_short: 20
  sma_medium: 50
  sma_long: 200
  slope_window: 20
  atr_window: 14
  efficiency_window: 20
  realized_vol_window: 20
  volatility_reference_window: 252
  drawdown_window: 63
  long_drawdown_window: 252
  rebound_window: 20
  volume_window: 20
thresholds:
  long_ma_band: 0.01
  bull_entry_slope: 0.00
  bull_hold_slope: -0.005
  bear_entry_slope: -0.01
  bull_entry_return: 0.01
  bull_hold_return: 0.00
  bull_entry_ser: 0.30
  bull_hold_ser: 0.15
  correction_entry_return: -0.03
  correction_entry_drawdown: -0.07
  correction_hold_drawdown: -0.05
  quiet_entry_return: 0.03
  quiet_entry_ser: 0.20
  quiet_entry_vol_ratio: 0.85
  quiet_hold_return: 0.04
  quiet_hold_ser: 0.30
  quiet_hold_vol_ratio: 1.00
  panic_ret1: -0.05
  panic_ret5: -0.09
  panic_ret20: -0.15
  panic_weekly_vol_ratio: 1.50
  panic_monthly_vol_ratio: 1.75
  panic_monthly_ret5: -0.03
  panic_hold_ret1: -0.025
  panic_hold_ret5: -0.04
  panic_hold_vol_ratio: 1.20
  recovery_ret5: 0.02
  recovery_rebound: 0.04
  recovery_fail_ret5: -0.04
  recovery_fail_ema_band: 0.02
state_machine:
  minimum_duration: 5
  maximum_recovery_duration: 20
  confirmation:
    R1: 3
    R2: 3
    R3: 3
    R4: 3
    R5: 2
    R6: 2
    R7: 1
    R8: 2
strategy:
  long_only: true
  leverage: 1.0
  rebalance_band: 0.05
  restore_confirmation: 2
  base_exposure:
    R1: 1.00
    R2: 0.75
    R3: 0.50
    R4: 0.25
    R5: 0.25
    R6: 0.00
    R7: 0.00
    R8: 0.50
  reduced_exposure:
    R1: 0.75
    R2: 0.50
    R3: 0.25
    R4: 0.00
    R5: 0.00
    R6: 0.00
    R7: 0.00
    R8: 0.25
execution_cost:
  one_way_bps: 3
  fixed_fee: 0
  fractional_units: true
cash:
  baseline_yield: 0.00
optional:
  breadth_enabled: false
  implied_volatility_enabled: false
  atr_stop_enabled: false
```

第 3 节中的布尔定义和第 4 节中的转换优先级是权威的。YAML 包含主要的研究参数；Codex 还应把这些节中其余的固定 MA 缓冲和诊断门槛暴露为命名的配置字段。

### 11.3 所需的每日输出模式

把以下字段存储在一个每日 Parquet 或 CSV 数据集中。

| 字段组 | 所需列 |
|---|---|
| Identification | date, ticker, model_version |
| Market data | open, high, low, close, volume |
| Trend | ema10, sma20, sma50, sma200, slope50, slope200 |
| Momentum | ret1, ret5, ret20, ret60 |
| Efficiency | er20, ser20 |
| Volatility | rv20, vr, atr14, natr14 |
| Drawdown | dd63, dd252, rb20 |
| Range | high20_prev, low20_prev, low10_prev |
| Participation | volume_ratio, breadth50, breadth200, implied_volatility |
| Conditions | U0, UH, D0, DH, K0, KH, F0, F_fail |
| Classification | candidate_regime, confirmed_regime, coarse_regime, subtype |
| State memory | previous_regime, state_age, pending_state, pending_count, recovery_armed |
| Decision | transition_reason, risk_reduced, restore_count, target_weight |
| Execution | execution_date, execution_price, traded_value, transaction_cost |
| Portfolio | actual_weight, cash, equity_value, portfolio_return, portfolio_value, drawdown |

对不可获得的可选特征使用空值，而不是代入任意的零值。

transition_reason 字段特别重要。每一个状态变化都应能由一条确定性规则解释，例如：

Plain text

```text
R2 -> R5
reason: correction_confirmed
conditions: K0=True, pending_count=2
minimum_duration_bypassed=True
```

这支持调试，以及以后集成到市场监测仪表板中。

### 11.4 强制性单元测试

| 测试 | 预期结果 |
|---|---|
| Constant prices | ER returns zero; no division-by-zero errors |
| Zero reference volatility | Mark VR undefined; do not classify until its reference is valid |
| Monotonically rising prices | Signed ER approaches +1 |
| Monotonically falling prices | Signed ER approaches −1 |
| Alternating range | Efficiency ratio remains low |
| One-day panic shock | R7 commits immediately |
| One-day ordinary bullish signal | No premature transition |
| Interrupted confirmation streak | Pending counter resets |
| Oscillation inside MA hysteresis band | No automatic state reversal |
| Panic during minimum holding period | Emergency override succeeds |
| Recovery extends beyond 20 sessions | R8 expires |
| Recovery fails and restarts without rearming | Re-entry blocked |
| Exposure reduction signal | Target decreases after one valid close |
| Exposure restoration signal | Requires two consecutive qualifying closes |
| Zero target exposure | Entire synthetic ETF position is liquidated after costs |
| Future price modification | Prior signals and decisions remain identical |
| Overnight price gap | Execution occurs at next open, not previous close |
| Corporate-action rescaling | Ratio-based historical features remain invariant |
| Return attribution | Sum of regime log contributions equals total log return |
| Missing mandatory data | Validation fails rather than silently imputing data |

未来价格修改测试特别有价值：计算分类器到日期 t，追加或更改日期 t 之后的所有观测值，并验证到 t 为止的历史输出保持不变。

## 12. 接受或拒绝八状态模型的标准

我会在查看回测结果之前确立实际的接受标准。

八状态模型只有在证明以下几点时，才应推进到研究阶段之外：

风险调整表现改善：样本外 Sharpe 至少比独立的四状态模型高约 0.10，或者最大回撤改善至少三个百分点。

合理的收益保留：对任一 ETF，CAGR 不比四状态模型低超过一个百分点。

风险稳定性：对任一 ETF，最大回撤幅度恶化不超过两个百分点。

跨市场稳健性：改善不完全依赖于 SPY 或 QQQ。

成本稳健性：在单向交易成本为十个基点时，风险调整的好处仍然明显。

参数稳定性：附近的参数选择产生大致相似的结果。

这些是拟议的研究接受门槛，不是保证，也不是已确立的统计显著性水平。

使用年度表现表、片段分析和块自助法（block-bootstrap）置信区间来评估表面的改善是否有意义，而不是噪声。

如果八状态分类器未通过这些标准，在资本配置上偏好四状态分类器，并仅把更详细的标签保留用于市场诊断。

## 13. 最终建议

我首选的开发顺序是：

V0 — SMA200 baseline
确立简单的趋势择时提供多少价值。

V1 — Four-state classifier
测试看涨、区间、看跌和复苏环境。

V2 — Eight-state classifier
引入额外的波动率和趋势质量区分。

V3 — Dynamic exposure management
加入状态内的减少和恢复规则。

V4 — Breadth and implied volatility
评估额外的市场信息是否改善决策。

V5 — Integration with trading strategies
使用已验证的状态来控制入场许可、仓位规模和组合风险。

本系统中最重要的区分是描述市场与决定冒多少资本风险之间的区分。

例如，我预计区分安静盘整与波动区间对交易决策有用。我不太确定区分 impulse advance 与稳定牛市会给指数配置策略增加有意义的价值。

这正是八状态模型必须与更简单的替代方案竞争的原因。

我首选的初始生产架构是一个八状态诊断分类器，以四状态配置模型为其基准。只有当回测证明额外的复杂性值得时，才推广更细粒度的配置规则。

本规格提供了确定性的分类、转换、敞口和执行规则。作为本回答的一部分，没有运行任何历史回测，因此这些门槛、敞口权重和接受标准仍然是研究假设，而不是已验证的盈利参数。
