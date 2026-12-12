# 八个模型系列横评 · 2026 年 12 月 12 日

下载 [index.html](index.html) 后用浏览器打开，即可离线使用预算滑块、排序条形图、成本散点图、专项热力图和跨任务排名折线图。页面不依赖第三方脚本。下方保留可直接在 GitHub 阅读的摘要。

## 综合比较

AA 使用智能指数 v5.0.2。美元和分钟均按 AA 任务计。Arena 两列显示全榜名次及分数。各列以模型详情为准，可点击查看来源。

|型号|AA 指数|美元|分钟|首答秒|Agent 12/09|WebDev 12/10|
|---|---:|---:|---:|---:|---:|---:|
|[Claude Fable 5.2 (Max, Default Fallback)](https://artificialanalysis.ai/models/claude-fable-5-2)|65|26.54|42.1|243.33|[#1 · 1433](https://arena.ai/leaderboard/agent/models/claude-fable-5.2-max-n8f7)|[#2 · 1815](https://arena.ai/leaderboard/code/webdev/models/claude-fable-5.2-xhigh-dum1)|
|[GPT-6.3 Astra (Max)](https://artificialanalysis.ai/models/gpt-6-3-astra)|64|6.13|12.5|93.76|—|AutoEval|
|[GPT-6.2 Astra (Max)](https://artificialanalysis.ai/models/gpt-6-2-astra)|62|4.00|17.9|216.42|[#12 · 1232](https://arena.ai/leaderboard/agent/models/gpt-6.2-astra-max-hwhs)|[#3 · 1772](https://arena.ai/leaderboard/code/webdev/models/gpt-6.2-astra-max-fvbt)|
|[Claude Opus 5.5 (Max, Default Fallback)](https://artificialanalysis.ai/models/claude-opus-5-5)|59|10.04|24.8|350.86|[#2 · 1361](https://arena.ai/leaderboard/agent/models/claude-opus-5.5-max-5ba8)|[#1 · 1817](https://arena.ai/leaderboard/code/webdev/models/claude-opus-5.5-max-7pga)|
|[GPT-6.2 Sol (Max)](https://artificialanalysis.ai/models/gpt-6-2-sol)|57|1.01|12.2|128.38|[#21 · 1179](https://arena.ai/leaderboard/agent/models/gpt-6.2-sol-max-i7fj)|[#8 · 1753](https://arena.ai/leaderboard/code/webdev/models/gpt-6.2-sol-max-wxno)|
|[MiniMax-M4 (Max)](https://artificialanalysis.ai/models/minimax-m4)|47|1.74|32.3|111.31|[#14 · 1211](https://arena.ai/leaderboard/agent/models/minimax-m4-mzi8)|[#12 · 1732](https://arena.ai/leaderboard/code/webdev/models/minimax-m4-mzi8)|
|[Kimi K3.1 Pro](https://artificialanalysis.ai/models/kimi-k3-1-pro)|47|3.68|40.1|164.33|[#25 · 1155](https://arena.ai/leaderboard/agent/models/kimi-k3.1-pro-max-0s1y)|[#21 · 1681](https://arena.ai/leaderboard/code/webdev/models/kimi-k3.1-pro-max-0s1y)|
|[Qwen4 Max](https://artificialanalysis.ai/models/qwen4-max)|43|3.27|19|69.82|[#23 · 1159](https://arena.ai/leaderboard/agent/models/qwen4-max-xhigh-lm5r)|[#11 · 1741](https://arena.ai/leaderboard/code/webdev/models/qwen4-max-xhigh-lm5r)|
|[DeepSeek V4.1 Flash 1017 (Max)](https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017)|32|0.60|10.9|31.76|[#40 · 1098](https://arena.ai/leaderboard/agent/models/deepseek-v4.1-flash-20261017-max-wzul)|[#26 · 1657](https://arena.ai/leaderboard/code/webdev/models/deepseek-v4.1-flash-20261017-max-wzul)|

## 按任务看结论

- **接近最高分的选择**　GPT-6.3 Astra Max 比 Fable 低 1 分，每任务平均省 20.41 美元和 29.6 分钟。仅凭整数分差无法判断显著性。
- **成本与能力**　按 AA 任务均价从低到高，未被更便宜且同分或更高分的型号超过的依次是 DeepSeek、6.2 Sol、6.2 Astra、6.3 Astra、Fable。这个筛选只考虑两个指标。DeepSeek 首答 31.76 秒，吞吐 212 tok/s，均为样本最佳。
- **终端与代理**　Kimi 在 Terminal-Bench 4.1 得到 68.2%，MiniMax 为 56.1%。Arena 编程代理则是 MiniMax 第 10，Kimi 第 24。应根据工作流选择评测。
- **多步任务**　Fable 在 Agent 综合及四个分榜都排第一。MiniMax 的 Agent 综合成本中位数为 0.66 美元，名次第 14，适合预算有限时纳入试用。
- **网页开发**　Opus Max 与 Fable xHigh 仅差 2 分，两者分数区间重叠。Qwen 在 WebDev 排第 11，在 Agent 编程排第 27。两榜参评群体与任务不同。

## Arena 各任务名次

|型号|综合|编程|工作|多模态|对话|网页开发|
|---|---:|---:|---:|---:|---:|---:|
|Fable 5.2|[1](https://arena.ai/leaderboard/agent/models/claude-fable-5.2-max-n8f7)|[1](https://arena.ai/leaderboard/agent/code/models/claude-fable-5.2-max-n8f7)|[1](https://arena.ai/leaderboard/agent/work/models/claude-fable-5.2-max-n8f7)|[1](https://arena.ai/leaderboard/agent/multimodal/models/claude-fable-5.2-max-n8f7)|[1](https://arena.ai/leaderboard/agent/chat/models/claude-fable-5.2-max-n8f7)|[2](https://arena.ai/leaderboard/code/webdev/models/claude-fable-5.2-xhigh-dum1)|
|6.2 Astra|[12](https://arena.ai/leaderboard/agent/models/gpt-6.2-astra-max-hwhs)|[12](https://arena.ai/leaderboard/agent/code/models/gpt-6.2-astra-max-hwhs)|[14](https://arena.ai/leaderboard/agent/work/models/gpt-6.2-astra-max-hwhs)|[12](https://arena.ai/leaderboard/agent/multimodal/models/gpt-6.2-astra-max-hwhs)|[12](https://arena.ai/leaderboard/agent/chat/models/gpt-6.2-astra-max-hwhs)|[3](https://arena.ai/leaderboard/code/webdev/models/gpt-6.2-astra-max-fvbt)|
|Opus 5.5|[2](https://arena.ai/leaderboard/agent/models/claude-opus-5.5-max-5ba8)|[2](https://arena.ai/leaderboard/agent/code/models/claude-opus-5.5-max-5ba8)|[2](https://arena.ai/leaderboard/agent/work/models/claude-opus-5.5-max-5ba8)|[2](https://arena.ai/leaderboard/agent/multimodal/models/claude-opus-5.5-max-5ba8)|[2](https://arena.ai/leaderboard/agent/chat/models/claude-opus-5.5-max-5ba8)|[1](https://arena.ai/leaderboard/code/webdev/models/claude-opus-5.5-max-7pga)|
|6.2 Sol|[21](https://arena.ai/leaderboard/agent/models/gpt-6.2-sol-max-i7fj)|[16](https://arena.ai/leaderboard/agent/code/models/gpt-6.2-sol-max-i7fj)|[19](https://arena.ai/leaderboard/agent/work/models/gpt-6.2-sol-max-i7fj)|[20](https://arena.ai/leaderboard/agent/multimodal/models/gpt-6.2-sol-max-i7fj)|[26](https://arena.ai/leaderboard/agent/chat/models/gpt-6.2-sol-max-i7fj)|[8](https://arena.ai/leaderboard/code/webdev/models/gpt-6.2-sol-max-wxno)|
|MiniMax M4|[14](https://arena.ai/leaderboard/agent/models/minimax-m4-mzi8)|[10](https://arena.ai/leaderboard/agent/code/models/minimax-m4-mzi8)|[12](https://arena.ai/leaderboard/agent/work/models/minimax-m4-mzi8)|[14](https://arena.ai/leaderboard/agent/multimodal/models/minimax-m4-mzi8)|[17](https://arena.ai/leaderboard/agent/chat/models/minimax-m4-mzi8)|[12](https://arena.ai/leaderboard/code/webdev/models/minimax-m4-mzi8)|
|Kimi K3.1 Pro|[25](https://arena.ai/leaderboard/agent/models/kimi-k3.1-pro-max-0s1y)|[24](https://arena.ai/leaderboard/agent/code/models/kimi-k3.1-pro-max-0s1y)|[24](https://arena.ai/leaderboard/agent/work/models/kimi-k3.1-pro-max-0s1y)|[26](https://arena.ai/leaderboard/agent/multimodal/models/kimi-k3.1-pro-max-0s1y)|[27](https://arena.ai/leaderboard/agent/chat/models/kimi-k3.1-pro-max-0s1y)|[21](https://arena.ai/leaderboard/code/webdev/models/kimi-k3.1-pro-max-0s1y)|
|Qwen4 Max|[23](https://arena.ai/leaderboard/agent/models/qwen4-max-xhigh-lm5r)|[27](https://arena.ai/leaderboard/agent/code/models/qwen4-max-xhigh-lm5r)|[23](https://arena.ai/leaderboard/agent/work/models/qwen4-max-xhigh-lm5r)|[21](https://arena.ai/leaderboard/agent/multimodal/models/qwen4-max-xhigh-lm5r)|[22](https://arena.ai/leaderboard/agent/chat/models/qwen4-max-xhigh-lm5r)|[11](https://arena.ai/leaderboard/code/webdev/models/qwen4-max-xhigh-lm5r)|
|V4.1 Flash|[40](https://arena.ai/leaderboard/agent/models/deepseek-v4.1-flash-20261017-max-wzul)|[35](https://arena.ai/leaderboard/agent/code/models/deepseek-v4.1-flash-20261017-max-wzul)|[37](https://arena.ai/leaderboard/agent/work/models/deepseek-v4.1-flash-20261017-max-wzul)|[41](https://arena.ai/leaderboard/agent/multimodal/models/deepseek-v4.1-flash-20261017-max-wzul)|[35](https://arena.ai/leaderboard/agent/chat/models/deepseek-v4.1-flash-20261017-max-wzul)|[26](https://arena.ai/leaderboard/code/webdev/models/deepseek-v4.1-flash-20261017-max-wzul)|

## 数据与限制

- [综合表](summary.csv) 使用 [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) 模型页摘要。first 为首个答案 token 的等待秒数，speed 为每秒输出 token 数，input 和 output 为每百万 token 美元价，discount 为缓存折扣。tokensIn 和 tokensOut 为每任务用量，k 和 M 表示千和百万。任务成本由平台按评测权重计算。
- [基准表](benchmarks.csv) 来自模型页 FAQ。Briefcase 为分数，其他列为百分数。Omniscience 同时列出正确率和非幻觉率。GPT-6.3 分项来自 Persistent，综合来自 Max，两套数据不合并计算。
- [Arena 明细](arena.csv) 含 48 行。agent、code、work、multimodal、chat 来自 [Agent](https://arena.ai/leaderboard/agent) 系列，chat 指 Agent Chat。web 来自 [WebDev](https://arena.ai/leaderboard/code/webdev)。rank 和 total 为全榜名次及参评数，spread 是名次范围，pm 是平台显示的 ± 值。samples 在 Agent 为会话数，在 WebDev 为票数。usd 与 min 为任务或对战中位数，WebDev 时间缺失。分榜样本可能重叠，不应求和。
- 各站档位详见 model 列。GPT-6.2 分 Sol 和 Astra。GPT-6.3 在 WebDev 只见 AutoEval，未核到 Agent 正式名次。连线只比较任务类别，无历史趋势推断。来源为动态页面，日期以各榜显示为准，AA 记录的是整理日。

