# Learning Validation — v4 可运行切片

> 29 Sep 2026。对应 [Viva Plan](Viva-Plan)。Wiki 是文档权威入口，代码分支独立版本管理。**当前真人参与者为 0：交付的是可运行实验套件与软件验证，不是学习效果研究结果。**

## 1. 范围与状态

| 用户要求 | 实际交付 | 证据 | 状态与限制 |
|---|---|---|---|
| 修正标准答案与评分 | 行为 oracle、独立业务 oracle、Behavior/Requirement/Evidence 分项评分 | 已知 JPY/KWD 金额断言、正确预测错误输出的反例测试 | 本地通过；仅覆盖固定合成 fixture，不是通用沙箱 |
| 真实跨任务复查 | SQLite Gap 状态、纠正/反思、不同 artifact 复查、失败重新打开、重启后保留 | API 状态机测试；Chrome JPY → KWD → closed，刷新后仍保留 | 本地通过；即时迁移，不冒充多日保持；人工解释仍待盲评 |
| 公平小实验与总耗时 | 区组分配、正常自查对照、固定练习窗口、陌生任务、延迟阶段、盲评导出与报告 | 4 个合成会话完整跑通、20 条盲评记录导出；空真人报告 n=0 | 套件通过；尚未招募真人，未得到有效性或省时结论 |

当前源码已发布到 [codex/viva-learning-validation](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/tree/codex/viva-learning-validation)，实现 commit `0ae63b8`，含 CI 的分支 HEAD `eccc401`。**未合并 main，未公开部署**；本地 checkout 为 `viva-learning-validation`。

## 2. 标准答案与评分 contract

固定支付任务 `fx-contract-v1`：金额与固定手续费均以 AUD 表示，先扣固定费、后按目标币/AUD 汇率换汇；Decimal 运算；只对最终付款金额使用 HALF_UP，按目标币种小数位处理。全部数据合成，不调用付款 API，也不声称 HALF_UP 是真实 Airwallex 全业务的通用约定。

- **实际行为**：运行团队审核过的 fixture 算法，有意保留“全部保留 2 位”的错误版本与正确版本。
- **独立业务结果**：按需求转成最小货币单位再舍入，不调用 artifact 的实现。
- **三项评分各 0/1**：预测实际输出；判断是否满足 contract；选择直接相关证据。三项分开报告，不能相互代替。
- **人工解释分 0–2**：0=错误/无支持；1=相关规则但因果链不足；2=正确规则与代码行为、证据串成链。机器结果不会自动给出这个分数。
- **证据绑定**：记录 task ID、concept、contract、包含源码和输入的 artifact hash、回答、分项结果、服务器时间。

例：JPY 输入 1234.56 AUD，固定费 2.00 AUD，汇率 97.3。代码输出 119928.09，独立 contract 要求 119928。预测 119928.09 是 Behavior 正确；说它符合 contract 则 Requirement 错误。只覆盖 USD 的测试不能证明 JPY 正确。

币种精度依据：[Airwallex Currency precision](https://www.airwallex.com/docs/payouts/how-airwallex-payouts-work/currency-precision)。测试不要求心算，允许计算器、参考材料或本地运行。

## 3. Gap 的真实生命周期

`open → awaiting_transfer → closed`

1. 错误打开 Gap，记录原任务和原 artifact hash。
2. 系统给出执行/contract 对比；学习者用自己的话记录纠正/反思。该记录明确不冒充 senior 审核。
3. 提供同概念、不同 artifact 的任务。原题重放或重复请求不能关闭 Gap。
4. 三项客观维度全对才关闭；失败则重新打开。人工 Reasoning 状态仍是 `human_review_pending`。
5. SQLite 跨刷新和服务重启保留证据。

demo 的复查立刻发生，只说明软件能记录即时迁移。真人保持测评另设至少 24 小时的服务器到期时间。通过这些小任务不等于具有专家能力，也不能替代正常 PR review。

## 4. 可执行实验协议

### 招募与材料

8 或 12 名自愿参与者；不要要求对照组故意粗心，也不要按是否答得好临时调整分组。使用同一类型的初级开发者，先记录基线。样本小，只能给探索性证据。

每 4 人随机区组中包含 A/a、A/b、B/a、B/b：A/B 为实验臂，a/b 为任务形式。服务器保留 seed 和 allocation hash，参与者 API 不返回分组表。参与者不应拿到数据库、源码答案或管理导出；这仍不是防作弊考试系统。

| 环节 | A：正常自查 | B：结构化练习 |
|---|---|---|
| baseline | 独立任务，最多 4 分钟 | 相同规则与时间，另一形式由平衡分配决定 |
| 练习 | 6 分钟；同样的代码/contract/测试/参考解释；自由运行并写普通 review note | 6 分钟；先提交预测/判断/证据，再反馈，可重试，记录反思 |
| 即时迁移 | 两个未见任务，每题最多 4 分钟 | 相同；既有正确也有错误实现，顺序随形式平衡 |
| 保持 | 至少 24 小时后两道新任务 | 相同延迟与任务规则 |

**比赛时间约束（v4.1）：** 默认 24 小时间隔要求首轮在周三 11:00 前完成，才能在周四 12:00 最终提交前拿到保持数据。首轮若在周三下午，需改用 16 小时间隔。当前 `viva/cli.py` 对真人 study 强制至少 86400 秒，须先加一个显式参数（例如 `--overnight`，允许 ≥ 57600 秒并在报告中写明）；不能用 `--synthetic` 绕过。

两组练习阶段均可使用 AI。短测评统一可查给定规则、计算器/本地执行，不用实时 AI；勾选任何实际偏离并保留记录。测评反馈双方同样不提前揭晓，避免一组获得额外训练。界面会到时自动结束练习/提交测评超时；服务器也检查期限，刷新不能延长测评。若浏览器挂起或离线，超出练习窗口的时间单列，不把它伪装为严格相等的有效学习时间。

### 主指标与总成本

- 迁移客观分 0–6，baseline 0–3，报告逐人分数、任务形式、均值/中位数和 `transfer/6 − baseline/3`。
- 延迟保持单独报告 0–6；没回来就是缺失，不能拿即时结果代替。
- 人工 Reasoning 分单列。mentor 在看不到 arm、机器分数和身份的 CSV 上打分并记录 review_seconds。
- 即时总 wall time 从首题开始到两个迁移任务结束，包括练习、反馈、重试和等待。自报中断单列而不自动扣除。baseline 与两道迁移题的人工耗时全部齐全时，才给 combined person-seconds；否则为 null。
- 招募、开发、组织实验成本不在上述产品流程耗时内；如果讨论部署 ROI，需要另行采集。
- 报告 allocated、保留会话、withdrawn、各阶段完成数、超时、AI 使用偏离和练习 overrun。不能只展示完成者的漂亮平均数。

**本实验能回答的只是：在这些有限任务上，结构化练习相对正常自查是否显示迁移收益、要花多少时间。** 不能用它证明长期专家能力、事故率下降、公司的付费意愿或反作弊有效性。先看逐人证据与缺失情况，不做小样本显著性宣传。

### 盲评与数据处理

只向 mentor 提供 `blind-review.csv`，保留 `facilitator-key.json` 和分组报告在主持人处。不要先告诉 mentor 分组再让他“盲评”。评分列是 reasoning_score、assessor（化名）、review_seconds。导出不含参与者会话 token 或分组，也不含机器得分；每行有独立 review_id。

不收姓名、录音、真实代码或客户数据；参与者同意后才分配。原始数据存在本地 ignored data 目录，参与者可在界面删除会话。主持人在试验后 7 天内删除原始数据和导出副本；这项删除是人工责任，当前没有定时删除服务。不要将会话私密链接、原始答卷或分组表提交 Wiki/Git。

## 5. 运行命令

获取实现分支后运行（Python 3.11+，uv）：

```sh
git clone --branch codex/viva-learning-validation https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026.git viva-learning-validation
cd viva-learning-validation
uv sync --frozen
uv run uvicorn viva.app:app --host 127.0.0.1 --port 8765
```

本机访问 `http://127.0.0.1:8765`。点 Try the learning loop 运行 demo。独立创建真人 study：

```sh
uv run python -m viva.cli init-study --participants 8
uv run python -m viva.cli export-blind STUDY_CODE --out data/review
uv run python -m viva.cli report STUDY_CODE
uv run python -m viva.cli report STUDY_CODE --reviews data/review/blind-review.csv
```

主持人把命令生成的 code 发给已同意参与者；本次没有自动联系任何人。每人独立浏览器会话，保存自己的私密 resume link。当前服务只监听本机；多人异机访问与部署尚未配置，不把 localhost 称为公共站点。

软件验证：

```sh
uv run python -m unittest discover -s tests -v
uv run python -m scripts.verify_pilot
node --check viva/static/app.js
git diff --check
```

`verify_pilot` 使用受控时钟和模拟回答，输出到 ignored `output/qa/`，醒目标注 SYNTHETIC SOFTWARE QA。延迟被推进是测试技术，不是真人过了 24 小时。

## 6. 本次验收记录

- 14 项 unittest 通过：独立 oracle、评分反例、输入处理、Gap 持久化/复查失败、请求重放、平衡分组、两组完整试验流程、时间限制、延迟门槛、空报告、退出删除。
- 4 个合成会话完整跑通，导出 20 条盲评测评记录；human_participants=0。
- Chrome 实测：JPY 错误业务判断 → 三维分开反馈 → 记录纠正 → KWD 新任务 → Gap closed → 刷新仍保留。修正 favicon 后浏览器控制台无错误。
- 真人有效性、真实平均总耗时、mentor 评分、付费/采用验证：**未运行**。
- 源码已推送：实现 commit `0ae63b8b0bde60b705ec353ec29706d1e8226aba`，分支 HEAD `eccc40155099a9ef3e85f6cf0e87e2ecc0850eae`；未合并 main、未部署。Wiki 自身通过 Git history 追踪。
- [远端 CI run 36527162601](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601)：对 HEAD `eccc401` 状态 completed / success，运行 14 项测试、合成 pilot、JS 语法与 diff 检查。
- Chrome 另外验证了 study 同意/加入、baseline 提交、练习反馈与固定窗口到期后自动进入陌生任务；这次浏览器会话也是 synthetic QA。
