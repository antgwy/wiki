# Claude 第 2 轮 — 可编码的量化状态规范（原始回答，新会话）

- 渠道：Claude 网页版（InstaBox Chromium，复制的配置文件），账号 antgwy，Free 计划
- 模型 / 努力程度：Sonnet 5.5，Effort = High
- 提问时间：2026-11-20 ~05:04 Asia/Shanghai（2026-11-19 21:04 UTC），在一个全新的对话中（不是第 1 轮聊天的跟进）
- 对话：https://claude.ai/chat/d831da6f-26ba-4959-8976-e8998481644a
- 提示词：prompt_round2.txt（包含两个第 1 轮分类体系作为输入；发送给 GPT 的文本相同）
- 说明：在生成完成后通过页面 innerText 提取；已去除 UI 界面元素，回答文本未作编辑。Claude 的思考轨迹标题（例如 "Setting the threshold values..."）是 UI 元素，不属于回答的一部分。

---

状态分类规范 v1：SPY/QQQ，日线

以下内容均未回测。阈值是我的先验，从市场结构中选为整数。我提到的少数历史情节是来自记忆的健全性检查，Codex 应根据数据验证它们。

0. 两个分类体系冲突时的采纳决定
冲突	采纳	原因
状态轴和命名	Claude 的 R1–R8	其 R5/R6 拆分（长期趋势完整 vs. 破坏）给出了干净的字典序优先级。GPT 的 R5 和 R6 由主观的“强大的逆趋势反弹”标准分开。
GPT R3（低波动盘整）vs R4（高波动区间）	一个 R4 带波动子标志（R4_L / R4_H）	保留敞口差异而不拆分样本。R4 情节已经很少。
GPT R2（Choppy Bull，震荡牛市）	合并到 Claude R3（Churning Uptrend）	同一概念。
GPT R5（带大反弹的 Choppy Bear，震荡熊市）	不是状态。由 R6 粘性处理（SMA200 上方 2% 缓冲加 5 天退出确认）	“强大的反弹”只能事后识别。粘性让分类器在实时中穿越它们。
GPT R8（Recovery and Trend Repair，复苏和趋势修复，“内部改善”）	Claude 更窄的 R8（SMA200 下方的投降后推力）。“趋势修复”成为 R8 退出路径进入 R5/R1–R3	“内部改善”没有后见之明无法识别，因此 R8 以先前的 R7 情节为门控。
GPT 的趋势效率和参与维度	作为输入采纳。Kaufman ER 用于 R1 和 R3 标志。广度仅用于 R1 和 R3 的“narrow”标志	广度数据对时点敏感，因此每次运行做两次：Run A（仅价格和 VIX）和 Run B（加上广度）。
1. 数据和指标

主日历：SPY NYSE 交易日。对于信号，偏好现金指数（^GSPC, ^NDX），它们有更长的历史。在 SPY/QQQ 总收益序列上执行和计算 P&L。

每天 t 的输入：O, H, L, C，调整后收盘，VIX 收盘（基准中 QQQ 使用相同的 VIX；VXN 可选）。可选广度：标普 500 成分股，时点（QQQ 用 NDX 成分股）。

所有窗口都包含第 t 天，且仅使用 ≤ t 的数据。

名称	公式
r1	ln(\\(C_t / C_{t-1}\\))
SMA_n	\\(\operatorname{mean}(C_{t-n+1\ldots t})\\); \\(n \in \{20, 50, 200\}\\)
STD20	C 在 20 天内的样本标准差（ddof=1）
Z20	(C − SMA20) / STD20
Dist200	C / SMA200 − 1
Slope50	SMA50_t / SMA50_{t-20} − 1
TR	\\(\max(H-L, |H-C_{t-1}|, |L-C_{t-1}|)\\)
ATR14	Wilder：\\(ATR_t = (13\cdot ATR_{t-1} + TR_t) / 14\\)，用前 14 个 TR 的均值播种
ATRp	ATR14 / C
RV20	std(r1 over 20 days, ddof=1) · √252
RVrank	(count of j ∈ [t−503, t] with RV20_j ≤ RV20_t) / 504
ER_n	|\\(C_t - C_{t-n}\\)| / Σ_{i=t-n+1..t} |\\(C_i - C_{i-1}\\)|, n = 20（分母为 0 时为 0）
Ret_n	\\(C_t / C_{t-n} - 1\\); n ∈ {1, 10, 20, 60}
DD60, DD126, DD252	C_t / max(C over the last 60/126/252 days) − 1
Trough40	\\(\min(C_{t-39\ldots t})\\)
Rebound40	C_t / Trough40 − 1
VIX5	\\(VIX_{t-5}\\)
B50, B200（可选）	成分股（截至 t 的成员）中 close_t > 自身 SMA50 / SMA200 的份额。历史太短的名称从分母中排除。
NARROW（可选）	B200 < 0.50 AND DD252 > −3%（广度不可用时为 False）
breadth_ok	B50 ≥ 0.60。如果广度不可用，使用 RSP/SPY 20 日相对收益 ≥ −1%。在 Run A 中始终为 True。

预热：第一个分类日是第 530 根 bar。状态机以 state = raw candidate, days_in_state = ∞ 开始，且无待定转换。

2. 原始状态定义
2.1 参数

“Stay”列是当当前状态已等于该状态时适用的 Schmitt 触发器（迟滞）值。QQQ 值预先固定，未调优。

参数	SPY 进入	QQQ 进入	Stay（SPY / QQQ）
R5: DD126 ≤	−8%	−10%	−5% / −7%
R5 压力：VIX ≥ OR RVrank ≥	20 / 0.60	20 / 0.60	18 / 0.50
R6: DD252 ≤（仅进入）	−10%	−12%	n/a
R6 退出缓冲：Dist200 >	+2%	+2%	n/a
R7: DD252 ≤	−15%	−20%	−10% / −12%
R7: Ret10 ≤	−10%	−12%	n/a
R7: Ret1 ≤（冲击）	−7%	−8%	n/a
R7 压力：VIX ≥ OR ATRp ≥	35 / 3.0%	35 / 4.0%	30 / 2.5%（QQQ 3.5%）
R8/R7 释放：Rebound40 ≥	10%	12%	n/a
R1: Ret20 ≥	5%	6%	2% / 3%
R1: ER20 ≥	0.40	0.40	0.25
R1: VIX <	30	30	30
R2: Ret60 ≥	+3%	+4%	+1% / +2%
R2: DD60 ≥	−5%	−6%	−6% / −8%
R2: RVrank ≤	0.60	0.60	0.70
R2: VIX <	20	20	22
R4 带 |Ret60| <	3%	4%	4% / 5%
R4_H 标志：VIX ≥ OR RVrank ≥（设置）	20 / 0.70	相同	当 VIX < 18 AND RVrank < 0.60 时清除，双向各 3 天
2.2 优先级顺序

每天从上到下评估，第一个匹配获胜。函数是 \\(\operatorname{raw\_candidate}(t, \mathrm{state}_{t-1})\\)。

P1 — R7 Capitulation Crash（投降式崩盘）

如果 state ≠ R7，当以下任一成立时进入：
Path A：DD252 ≤ −15% AND C < SMA50 AND (VIX ≥ 35 OR ATRp ≥ 3.0% OR Ret10 ≤ −10%)。
Path B：Ret1 ≤ −7%（单日冲击）。
如果 state = R7，保持当：(VIX ≥ 30 OR ATRp ≥ 2.5%) AND DD252 ≤ −10% AND NOT (Rebound40 ≥ 10%)。

P2 — R8 Recovery Thrust（复苏推力）（粘性）

进入，如果 state ≠ R8：全部
过滤状态在过去 40 天（t−40..t−1）中至少有一天是 R7；
Rebound40 ≥ 10%；
Dist200 < +3%；
R7 原始测试为 False。
进入时，记录 entry_trough = Trough40 和 r8_high = C。
当 state = R8 时，更新 r8_high = max(r8_high, C)。R8 保持到任何退出触发，然后候选的计算如同 R8 不存在一样，从 P3 向下继续：
E1：Dist200 > 0 连续 3 次收盘（趋势修复）。
E2：C < entry_trough（复苏低点失败）。
E3：C / r8_high − 1 ≤ −10%（SPY）或 −12%（QQQ）（反弹失败）。
E4：在 R8 中的天数 ≥ 90。
R7（P1）始终优先于保持的 R8。

P3 — R6 Persistent Downtrend（持续下跌趋势）

进入如果 state ≠ R6：C < SMA200 AND SMA50 < SMA200 AND DD252 ≤ −10%。
保持如果 state = R6，直到：Dist200 > +2% OR SMA50 > SMA200。

P4 — R5 Volatile Correction（波动性回调）

进入：DD126 ≤ −8% AND (VIX ≥ 20 OR RVrank ≥ 0.60)。
保持如果 state = R5：DD126 ≤ −5% AND (VIX ≥ 18 OR RVrank ≥ 0.50)。

P5 — R1 Impulse Advance（脉冲式上涨）

进入：C > SMA50 AND C > SMA200 AND Ret20 ≥ 5% AND ER20 ≥ 0.40 AND breadth_ok AND VIX < 30。
保持如果 state = R1：C > SMA50 AND C > SMA200 AND Ret20 ≥ 2% AND ER20 ≥ 0.25 AND VIX < 30。保持时忽略广度。

P6 — R2 Steady Grind（稳步磨涨）

进入：C > SMA50 AND SMA50 > SMA200 AND Slope50 > 0 AND Ret60 ≥ 3% AND DD60 ≥ −5% AND RVrank ≤ 0.60 AND VIX < 20 AND NOT NARROW。
保持如果 state = R2：C > 0.99·SMA50 AND SMA50 > SMA200 AND Ret60 ≥ 1% AND DD60 ≥ −6% AND RVrank ≤ 0.70 AND VIX < 22。

P7 — 残余（R3 / R4）

```
if C > SMA200:
    if Ret60 >= +3% or Ret60 <= -3%  -> R3   # churning uptrend or pullback above LT trend
    else                             -> R4
else                                 -> R4   # below SMA200 but not R5/R6/R7/R8
# R4 stay band: if state == R4, use |Ret60| < 4% instead of 3%.
# R4 sub-flag: R4_H if the HV flag is set, else R4_L.
```

NARROW 标志仅影响 R2 资格。因此 Ret60 ≥ 3% 的狭窄市场会落入 R3。

第一次回测的粗 4 状态映射：Uptrend = R1–R3, Range = R4, Downtrend/Stress = R5–R7, Recovery = R8。从相同的分类器输出运行它，因此不需要单独逻辑。

3. 确认和迟滞（状态机）

每天状态机执行以下操作：

计算原始候选 c。
应用禁止转换重映射：如果 state ∈ {R6, R7} 且 c ∈ {R1, R2, R3, R4}，设置 c = R5。深度风险状态仅通过 R5 降级，或在规则允许时通过 R8 或 R6。
如果 c == state，清除待定转换并增加 days_in_state。
否则，如果 c 等于待定候选，增加 pend_n；否则设置 pending = c 且 pend_n = 1。
当 pend_n ≥ N(c, state) 且下方的锁定不阻止时切换。

确认天数 N（同一候选必须持续的连续收盘数）：

转换	N
→ R7（从任何地方）	1
→ R5 从 R1–R4 或 R8	2
→ R6（从 R1–R5, R8）	3
→ R5 或 R6 从 R6/R7（降级）	3
→ R8	2
→ R2, R3 或 R4 从 R1；→ R3 或 R4 从 R2（牛市家族内的防御步骤）	3
从 R8（其退出规则已包含确认）	1
其他一切（风险偏好移动、横向移动）	5

最短持续锁定：转换被阻止直到 days_in_state ≥ MIN[state]，除非它是升级。升级是：any → R7, R1–R4 → R5/R6, R5 → R6, 和 R8 → R5/R6/R7。

状态	R1	R2	R3	R4	R5	R6	R7	R8
MIN 天数	10	20	15	15	10	20	5	15

除 Schmitt 带、不对称 N 和锁定外的来回打脸防护：

在 R1–R4 内每 10 个交易日最多一次转换。
如果过去 40 天内 R1–R4 之间有 ≥ 3 次转换，R1–R4 的 MIN 在接下来 20 天加倍。
R4_H 标志使用其自己的 3 天设置和清除计数器。

健全性目标（未调优）：平均每年少于 ~12 次状态变化，R7 外中位情节长度至少 20 天。如果你看到更多，在触碰参数前先怀疑实现错误。

4. 无前视数据约定
时间	什么变得已知
第 t 天收盘（16:00 ET）	t 的 O, H, L, C, V。t 的所有价格指标。
~16:15 ET	t 的 VIX 收盘
收盘后	t 的广度，从 t 的成分股收盘计算
t 日 ≥16:30 ET	计算 t 的状态和目标敞口。下单在 t+1 开盘。
t+1 开盘	以 \\(O_{t+1}\\) 成交，加上滑点

规则：

features[t] 仅可使用时间戳 ≤ t 的数据。没有什么居中，没有什么全样本归一化，RVrank 是滚动且因果的。
因果性单元测试（强制）：对至少 200 个日期的随机样本，仅使用 data[:t+1] 重新计算状态，然后与全运行标签比较。它们必须相同。在过滤状态上运行测试，不仅仅在原始候选上。
执行：w_exec[t+1] = target[t]。禁止使用第 t 天信号在第 t 天做 MOC 交易。信号需要它正在交易的收盘。
VIX 和广度在同一交易日 t 连接。如果 t 日 VIX 缺失，最多结转 t−1 一天，然后 NaN，这将压力标志设为 False 并记录警告。永远不要从未来前向填充或插值。
广度使用时点成分股（无幸存者偏差）。成分股 SMA 使用拆分调整而非股息调整的收盘。使用首次报告的数据，而不是重述的供应商历史。
状态跨 walk-forward 折叠边界结转，530 根 bar 预热取自先前数据。永远不要在测试折叠开始时重置状态。
止损基于收盘。它们在收盘 t 评估，在开盘 t+1 执行。日内止损变体会以止损价成交，或如果开盘跳空穿过则以开盘成交。仅作为稳健性检查运行它。

第 t+1 天的 P&L 核算：

```
ret_{t+1} = w_{t-1}·(O_{t+1}/C_t − 1) + w_t·(C_{t+1}/O_{t+1} − 1)
            + (1 − w_t)·cash_rate − cost·|w_t − w_{t-1}|
```

使用总收益调整价格。cash_rate 是每日 3 个月 T-bill 利率。

5. 策略映射

敞口是只做多、无杠杆，在 0 / 25 / 50 / 75 / 100% 网格上。

状态	基础敞口	打法	止损风格	状态内减少	状态内恢复
R1 Impulse	100%	趋势跟踪。持有，不做空，不逢低买入。	Chandelier：过去 22 天最高收盘 − 3.0×ATR14	收盘 < 止损 → 50%	收盘 > 先前 10 天最高收盘，或状态改变
R2 Grind	100%	趋势跟踪，买浅幅下跌（如果目前已减少，Z20 ≤ −1.5）。	Chandelier 在 3.5×ATR14	收盘 < 止损 → 50%。还有如果 VIX/VIX5 − 1 ≥ +30% AND VIX > 20 → 75%。	收盘 > 先前 10 天最高收盘；VIX 过滤清除
R3 Churning	75% 如果 C > SMA50，否则 50%	趋势入场仅在 SMA50 之上。战术逢低买入仅在 SMA200 之上。	Chandelier 在 2.5×ATR14	收盘 < 止损 → 25%	收盘 > SMA50 连续 2 次收盘
R4_L Range，低波动	50% 基础。Z20 ≤ −1 → 75%。Z20 ≥ +1 → 25%。	围绕 SMA20 的均值回归	时间止损：任何偏离 50% 的倾斜在 10 天后重置。硬止损：收盘 < 倾斜入场收盘 − 2×ATR14 → 25%。	Z20 ≥ +1	Z20 回到 (−1, +1)
R4_H Range，高波动	25% 基础。Z20 ≤ −1.5 → 50%。Z20 ≥ +1 → 0%。	均值回归，半规模	与 R4_L 相同	相同阈值	相同阈值
R5 Correction	25% 如果 C ≥ SMA200，否则 0%。+25% 如果 C > SMA50 AND VIX < VIX5（上限 50%）。	无新趋势入场。仅战术。	硬：收盘 < 先前 10 日低点 → 0%	收盘 < 先前 10 日低点	收盘 > SMA20 连续 2 次收盘
R6 Downtrend	0%（现金或 T-bills）	不交易	n/a	n/a	仅通过状态退出。“通过反向 ETF 净空 −25% 至 −50%”变体仅在基础运行后测试。
R7 Capitulation	0%	不交易，不接飞刀	n/a	n/a	仅通过状态退出
R8 Recovery	进入时 50%。一旦 C > SMA50 连续 2 次收盘则 75%。上限 75%。	从低点分批趋势跟踪	从 R8 进入以来最高收盘的 Chandelier，2.5×ATR14。加上状态层面的退出 E2/E3。	收盘 < 止损 → 25%	C > SMA50 2 次收盘。当 E1 触发时移至 R1/R2/R3。

执行平滑：

任何减少立即执行。
增加需要更高目标持续 2 次连续收盘。
进入 R5/R6/R7 的升级立即执行。
止损触发状态在任何状态改变时重置。

预期换手：使用 25% 网格和这些平滑规则，我预计年单边名义换手 150–400%。任何高于 ~800% 的都意味着覆盖层过于敏感。

6. 回测评估协议
6.1 样本
信号来自现金指数，在 SPY（从 1993 年）和 QQQ（从 1999 年）上交易。
全样本对 SPY 是 1995 年–至今，对 QQQ 从约 2001 年起，因为预热。使用 ^NDX 做信号可扩展 QQQ 的可用历史。
报告净结果和毛结果。
6.2 成本（单边，每单位交易名义）
时期	基础成本
2001 年前（分数/宽价差）	5 bp
2001–2009	3 bp
2010 年起	2 bp（半价差 ≈ 0.2–0.5 bp，加上开盘拍卖滑点 ≈ 1–2 bp）
在这些数字的 2× 和 5× 下做压力测试。
反向 ETF 变体增加费用比率和 ~1–2 bp 额外滑点。
忽略税收，但注意高换手在应税账户中成本会显著更高。
6.3 基准
同一 ETF 的买入并持有（总收益）。
SMA200 二元择时：当 C > SMA200 时 100%，否则 0%，使用相同的执行约定和成本。
10% 波动率目标（权重 = min(1, 10% / RV20)）。
4 状态粗模型，敞口 Uptrend 100% / Range 50% / Stress 0% / Recovery 50%。
零假设测试：保持实际状态-敞口序列，但相对于收益以 ≥ 252 天的随机偏移循环移位（1,000 次移位）。报告 Sharpe 和 MaxDD 改善的 p 值。
6.4 全样本指标

CAGR、年化波动率、Sharpe（超过 T-bill 的超额）、Sortino、Calmar、MaxDD 带日期和水下时间、Ulcer 指数、平均敞口、投资时间 %、年单边换手、每年交易数、最差月份、相对于买入并持有的上行和下行捕获。

6.5 每状态分段

归因规则：第 t+1 天的收益归因于在收盘 t 已知的状态标签。永远不要将第 t 天的收益归因于标签 t，因为标签包含第 t 天信息。

对每个状态报告：

在状态中的天数、总天数份额、情节数量、中位和最大情节长度。
策略：对总对数收益的贡献（归因日对数收益之和 / 总数）、平均日收益、年化 Sharpe（超额）、Sortino。
在相同归因天数上的基准（买入并持有）收益，作为“市场在该状态下做了什么”表。
前瞻性状态调用质量（标签 t 之后的基准收益）：远期 1、5、20 日收益的均值、中位数、标准差和 % 正值。加上远期 20 日已实现波动率和远期 20 日最大回撤。对置信区间使用 Newey-West（滞后 20）或块自助法（块 20）。永远不要使用日 i.i.d. t 统计量。
命中率定义：对基础敞口 ≥ 50% 的状态（R1–R3、R4 当 Z 倾斜 ≥ 50% 时、R8），命中是远期 20 日超过 T-bill 收益的收益 > 0。对基础敞口 ≤ 25% 的状态（R5、R6、R7），命中是远期 20 日超额收益 < 0。还报告情节层面的命中率（情节在其全长上的收益符号），因为重叠的日样本夸大了 N。
预期排序检查：远期 Sharpe 应大致下降 R1/R2 > R3 > R4 > R5 > R6，R7 和 R8 单独报告。在情节间使用 Spearman 或 Jonckheere 趋势测试。

每状态的回撤和 Sharpe：

回撤：(a) 每个情节内策略权益的最大回撤，然后是跨情节的最差、中位和均值；买入并持有相同。(b) 对于全样本最大回撤窗口，在每个状态下发生的对数损失份额。
Sharpe：仅当状态有 ≥ 250 个归因天数和 ≥ 5 个情节时年化日超额收益。否则报告每情节累计收益，标记单元格为“low confidence（低置信度）”，并给出自助法 CI。预计 R7 和 R8 始终带有该标志。
6.6 预注册接受标准（我的建议）
OOS 净 Sharpe ≥ 买入并持有 + 0.10。
MaxDD 至多为买入并持有 MaxDD 的 60%。
CAGR 拖累 ≤ 2%/年。
零假设测试 p < 0.10。
结果必须在 5× 成本压力下存活。
Run A（无广度）不得显著差于 Run B，否则广度在增加复杂性而无价值。
7. 参数敏感性和过拟合保护

预期脆弱参数：

DD 阈值（R5/R6/R7）。
R7 的 VIX 35（VIX 状态也跨年代漂移）。
R8 的反弹 %、40 天窗口和 90 天上限。R8 是最高的假阳性风险，因为它在任何 R7 情节后在熊市反弹时触发。
ER 阈值（0.40 / 0.25）。
Ret60 带（±3%）。
RVrank 截止值。
确认天数和最短持续时间。
R6 2% 退出缓冲。
广度阈值（0.60）和 NARROW 定义。

压力范围：

参数	范围
SMA200	150–250
SMA50	30–80
R5 DD126 进入	−6% 至 −12%
R6 DD252	−8% 至 −15%
R7 DD252	−12% 至 −25%
VIX R7	30–45
Rebound	7–15%
ER20 R1	0.30–0.50
Ret60 带	2–5%
N 和 MIN	0.5× 至 2×
R6 缓冲	0–4%
Cost	1–10 bp

方法：

对所有参数逐一做 tornado，然后仅对 5 个最敏感的参数做成对网格。
高原测试：如果参数的 ±1 步邻居中 ≥ 70% 保持 Sharpe ≥ 基准的 80% 且 MaxDD ≤ 基准的 1.25×，则该参数通过。
标签稳定性测试：在 ±1 步扰动下与基准状态相同的天数份额应 ≥ 85%。

样本外设计：

冻结参数协议：参数从本规范设置且不优化。任何改变被记录并计为一次试验。
留一危机法：由于 R7/R8 情节如此少，依次留出 2000–02、2007–09、2020 和 2022。
时间顺序拆分：在 1995–2010 上开发，留出 2011–至今在结束前不触碰。
锚定 walk-forward：扩展训练，3 年测试块。在边界清除 60 根 bar 禁运，但不重置状态。
跨资产留出：在 IWM、DIA 和 EFA 上不变地运行。
多重测试：记录测试的每个配置。如果超过 ~20，报告 deflated Sharpe ratio 或 White 现实检查。

刻意粗糙的选择：

仅整数阈值（5/8/10/15%, 20/30/35 VIX, 0.25/0.40/0.60 ranks）。
SMA 集合限于 {20, 50, 200}。
敞口网格是 25% 步进。
QQQ 阈值来自固定的 1.25× 缩放，不来自单独拟合。
配置在任何回测运行前提交到 git（记录哈希）。
8. 参考伪代码
```
python
def raw_candidate(f, st):          # f = features at t, st = state info (prev day)
    s = st.state
    # P1: R7
    r7_enter = (f.DD252 <= -.15 and f.C < f.SMA50 and
                (f.VIX >= 35 or f.ATRp >= .03 or f.Ret10 <= -.10)) or f.Ret1 <= -.07
    r7_stay  = (s == R7 and (f.VIX >= 30 or f.ATRp >= .025)
                and f.DD252 <= -.10 and not f.Rebound40 >= .10)
    if (s != R7 and r7_enter) or r7_stay: return R7
    # P2: R8
    if s == R8:
        st.r8_high = max(st.r8_high, f.C)
        if not (st.pos_dist200_days >= 3 or f.C < st.entry_trough
                or f.C/st.r8_high - 1 <= -.10 or st.days_in >= 90):
            return R8
    elif (st.r7_in_last_40 and f.Rebound40 >= .10 and f.Dist200 < .03):
        st.entry_trough = f.Trough40; st.r8_high = f.C; return R8
    # P3: R6
    if s == R6 and not (f.Dist200 > .02 or f.SMA50 > f.SMA200): return R6
    if s != R6 and f.C < f.SMA200 and f.SMA50 < f.SMA200 and f.DD252 <= -.10: return R6
    # P4: R5 (Schmitt)
    if s == R5: r5 = f.DD126 <= -.05 and (f.VIX >= 18 or f.RVrank >= .50)
    else:       r5 = f.DD126 <= -.08 and (f.VIX >= 20 or f.RVrank >= .60)
    if r5: return R5
    # P5/P6/P7: R1, R2, residual (per section 2.2)
    ...
```

状态机步骤然后遵循第 3 节。目标和状态内覆盖层遵循第 5 节。P&L 遵循第 4 节公式。

9. 建议的健全性检查（近似，根据数据验证）
2020 年 3 月应在 3 月 9 日冲击后几天内显示 R7，然后在 3 月下旬–4 月显示 R8，E1 应在 6 月初左右结束 R8。
2008 年第四季度应显示 R7 情节。2008 年 11–12 月的反弹可能触发一个 R8，该 R8 因 E2 或 E3 失败。
2018 年 12 月 24 日应合理地是 R7。2015 年 8 月和 2018 年 2 月应是 R5，而不是 R7，因为 DD252 从未达到 −15%。
2022 年应大多是 R6，可能从不是 R7。
如果 R7 或 R8 覆盖超过 ~5% 的天数，或 R6 少于 ~5%，先找实现错误。

如果你愿意，我也可以把这个放入可编辑文档或供 Codex 使用的 Markdown 规范文件。
