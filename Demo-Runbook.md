# Viva 完整演示手册

> 对应代码分支 `codex/viva-learning-validation`，HEAD `eccc401`。29 Sep 2026 按当前代码、浏览器已验证交互和本次完整 API 回放核对。当前是固定支付案例的学习验证切片，没有真实 PR 接入、页面代码编辑、LLM 自动出题或 senior 工作台。文档以本 Wiki 为准。
>
> 上台主线约 3 分钟：**JPY 暴露理解缺口 → 记录纠正 → KWD 新任务复查 → Gap 关闭 → 刷新验证持久化**。BHD 第三题和完整实验流程留给加长演示/Q&A。演示答案不要提前发给将参加正式实验的同学。

## 1. 演示前准备

本机代码目录：`/Users/liuzhenqian/Desktop/feit hackathon/viva-learning-validation`。

先打开 `http://127.0.0.1:8765`。若已经能打开，直接演示，不要重复启动服务。需要重新启动时：

```sh
cd "/Users/liuzhenqian/Desktop/feit hackathon/viva-learning-validation"
uv sync --frozen
uv run uvicorn viva.app:app --host 127.0.0.1 --port 8765
```

保持终端运行，在 Chrome 中打开该地址。健康检查 `http://127.0.0.1:8765/health` 应显示 status=ok、contract=fx-contract-v1。

队友首次获取代码：

```sh
git clone --branch codex/viva-learning-validation https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026.git viva-learning-validation
cd viva-learning-validation
uv sync --frozen
uv run uvicorn viva.app:app --host 127.0.0.1 --port 8765
```

同一浏览器可能自动恢复上次会话。要从头演示，点底部 **Leave session** 返回首页，再点 **Try the learning loop →**。无需清空数据库；Leave session 会保留旧记录。只刷新页面不会创建新会话。

## 2. 主线：按钮、填写内容、预期结果和讲稿

### 第一步：介绍首页（约 20 秒）

展示首页 The work is done. What did you learn? 左侧是 learning loop，右侧是正式实验入口。

点 **Try the learning loop →**，本次不填写 study code。

讲稿：

> AI can finish the task, but finishing a task does not guarantee that the engineer understands it. Viva turns completed work into short practice, then checks whether the lesson transfers to a different task.

这是预置案例演示，不是某位真实员工的学习结果。

### 第二步：介绍 JPY 工单（约 20 秒）

指向页面左侧：

| 项目 | 页面值 |
|---|---|
| Source amount | 1234.56 AUD |
| Fixed fee | 2.00 AUD |
| Exchange rate | 97.3 |
| Destination | JPY |
| Task | demo-start |

指向代码 `quantize(Decimal("0.01"))`，它把结果统一保留两位。再指向 The written contract：固定费先扣，随后换汇，只在最终金额舍入；本题 JPY 要求 0 位小数。

讲稿：

> This function rounds every payout to two decimal places. Our written contract says a JPY payout must have zero. We will test three separate things: predicting the code, judging the business requirement, and choosing relevant evidence.

页面已提供 contract 和候选测试证据，不要说 bug 是系统临时自主发现的，或案例是现场由 AI 生成的。

### 第三步：故意提交“懂运行、不懂业务”的回答（约 30 秒）

按下表填写，金额不要加逗号或货币符号。

| 字段 | 填写/选择 |
|---|---|
| 1. What does this exact code return? | `119928.09` |
| 2. Does that output meet the written contract? | **Meets the contract**（故意错误） |
| 3. Which evidence tests this conclusion? | **Regression: USD payout rounded to 2 decimals → PASS**（故意选无关币种证据） |
| Confidence | High |
| Explain the rule… | `Two decimal places should work for every currency.` |
| Interruption time | 0 |

点 **Commit answer**。

讲稿：

> Here the engineer predicts the buggy output correctly, but incorrectly believes that it meets the business requirement. Passing a USD test does not establish correctness for JPY.

Confidence 只作记录，不是客观评分依据；解释文字也不会被当前系统自动打成专家水平。

### 第四步：展示分项反馈和打开的 Gap（约 25 秒）

应看到标题 **A useful mistake.**，以及：

| 反馈项 | 预期 |
|---|---|
| behavior | Correct |
| requirement | Revisit |
| evidence | Revisit |
| Actual code output | 119928.09 |
| Independent business requirement | 119928 |
| currency_precision | open |

讲稿：

> The actual output and the correct business result are different. Viva gives credit for understanding the code, while separately exposing the business judgment and evidence gaps.

这里没有修改支付函数，也没有自动放行任何真实代码。

### 第五步：记录纠正，进入另一任务（约 20 秒）

在 **What rule will you check in the next task?** 输入：

```text
Use the destination currency precision for the final payout, and test that destination currency rather than assuming the USD test is enough.
```

点 **Save reflection & open a different task →**。

应进入 KWD 任务 `demo-review`，Gap 显示 **awaiting transfer**，保留 JPY 的 origin 和刚输入的反思。

讲稿：

> Recording the correction does not close the gap. The engineer must apply the same principle to a different artifact.

此处是学习者反思，不冒充 senior 的人工审核。

### 第六步：KWD 新任务验证迁移（约 35 秒）

页面输入已变为 327.81 AUD，固定费 1.20 AUD，汇率 0.2017，目标币种 KWD。

| 字段 | 填写/选择 |
|---|---|
| Prediction | `65.88` |
| Verdict | **Violates the contract** |
| Evidence | **Regression: KWD payout compared to the written contract → FAIL** |
| Confidence | High |
| Explain the rule… | `KWD needs three decimal places, but this function rounds to two. The KWD regression directly checks that requirement.` |
| Interruption time | 0 |

点 **Commit answer**。

应看到 **Evidence aligned.**，三项均 Correct，实际输出 **65.88**，业务要求 **65.877**。Gap 变为 **closed**，来源链是 `demo-start → demo-review`。

这里没有把错误输出 65.88 当成业务正确值；预测现有代码的答案仍然是 65.88。

讲稿：

> This time the engineer recognizes that KWD requires three decimal places and selects the relevant test. The gap closes only after successful review of a different artifact.

### 第七步：刷新验证保存，并收尾（约 20 秒）

点 **Reload saved progress**，或浏览器刷新。应仍看到 closed、origin、纠正记录和新的复查任务。

讲稿：

> The evidence is saved, rather than drawn as a simulated progress chart. This is immediate transfer in a controlled demo. Delayed retention and real time savings still require the human pilot.

**三分钟主线可以在这里结束。** 如要走到整个 demo 的 SESSION COMPLETE，继续下一节的 BHD 第三题。

## 3. 完整走到 Session Complete：BHD 第三题

在 KWD 反馈页的反思框输入：

```text
I will look up each destination currency's precision and check a destination-specific regression test before judging the payout.
```

点 **Save reflection & open a different task →**，进入 `demo-review-2`：196.31 AUD、固定费 1.10 AUD、汇率 0.2487、BHD。

| 字段 | 内容 |
|---|---|
| Prediction | `48.55` |
| Verdict | **Violates the contract** |
| Evidence | **Regression: BHD payout compared to the written contract → FAIL** |
| Confidence | High |
| Explanation | `BHD requires three decimals. The code rounds to two, and the BHD regression exposes that mismatch.` |

点 **Commit answer**。预期三项均 Correct、实际输出 **48.55**、业务要求 **48.549**，Gap 仍 closed。

再输入一条至少 10 字符的反思，例如：

```text
Use destination-specific precision and relevant tests for each payout.
```

点击同一个 **Save reflection & open a different task →** 按钮。**当前最后一题的按钮文案仍相同，但不会再产生第四题，而是进入 SESSION COMPLETE / Learning leaves a trace.**

完整成功路径：`demo-start → feedback → demo-review → feedback → demo-review-2 → feedback → complete`。

## 4. 可选的失败分支（Q&A 时演示）

新建一轮 demo，先按上面的 JPY 错误回答打开 Gap。

KWD 阶段将 Prediction 填成 **65.877**，另外两项仍选择 Violates 和 KWD regression。65.877 是业务要求，不是当前代码输出；应看到 Behavior 需复查，Gap 重新 open，而不会因为读过反馈就关闭。

记录反思后，在新的 BHD 任务按上一节全部答对。Gap 才能再次关闭。这展示复查失败会影响真实状态，不是固定播放的成功动画。

## 5. 演示实验套件，不把它当真人结果

现场 3 分钟主 demo 不用启动整个人体实验。若评委追问“你怎么验证有效”，展示首页的 Join a study、[实验协议](Learning-Validation)和以下流程即可。

### 快速软件演练

在服务器使用的同一 checkout、同一默认数据库创建 **synthetic** study：

```sh
uv run python -m viva.cli init-study --participants 4 --seed 42 --practice-seconds 20 --assessment-seconds 180 --delay-seconds 1 --synthetic
```

终端输出一个 study code。回到首页，输入这个 code，勾选同意，点 **Join study →**。

1. **BASELINE**：完成独立任务，每题 180 秒上限；提交后不显示测评分数。
2. **PRACTICE**：系统分组，不能在界面手选组。A 看到 Review it your way、Run artifact & inspect reference 和普通 review note；B 看到先预测、Commit answer、反馈与反思。两组都必须走满本次设定的 20 秒窗口，时间到后自动进入下一阶段。
3. **TRANSFER1 / TRANSFER2**：两道陌生任务，各 180 秒上限；两组不提前看到测评反馈。
4. **IMMEDIATE SESSION SAVED**：保留 private resume link。超过本次 synthetic 的 1 秒延迟后，点 Reload saved progress。
5. **DELAYED1 / DELAYED2**：完成两道新任务。
6. **SESSION COMPLETE**：结果由主持人 CLI 导出，不会在页面自动变成经理仪表盘。

必须明确说：这是把时间缩短的**软件演练**；1 秒延迟不是实际保持实验。它与正常 demo、真人 study 的数据分别标识。

也可直接展示受控软件验证：

```sh
uv run python -m scripts.verify_pilot
```

预期输出 passed、synthetic_sessions=4、blind_assessment_rows=20、human_participants=0。结果位于本地 ignored `output/qa/synthetic-report.json`，不是学习效果数据。

### 真人实验

```sh
uv run python -m viva.cli init-study --participants 8
```

不要加 synthetic，不缩短默认延迟。默认流程：baseline 最多 4 分钟 → 相同 6 分钟练习 → 两道迁移题各最多 4 分钟 → 至少 24 小时后回来完成两道保持题各最多 4 分钟。第一轮任务时间上限约 18 分钟，另计说明与同意时间。

两组练习均可正常使用 AI；测评使用相同给定参考、计算器/本地执行，不实时用 AI。实际偏离照实勾选。主持人只安排参与者，不替他们作答。

当前服务只在本机监听。正式试验可先让参与者轮流在这台机器上操作，每人独立浏览器会话并保存自己的 resume link；第二天也回到同一台运行相同数据库的机器。把 localhost 链接发到别人的电脑不会连接到这台服务器。异机多人访问需要另行配置，不是本次已部署能力。

### 导出与总耗时

把以下 STUDY_CODE 替换为终端实际生成的 code：

```sh
uv run python -m viva.cli export-blind STUDY_CODE --out data/review-human
uv run python -m viva.cli report STUDY_CODE
uv run python -m viva.cli report STUDY_CODE --reviews data/review-human/blind-review.csv
```

第一条生成盲评 CSV 与主持人映射；只把 CSV 给 mentor。mentor 填 reasoning_score（0–2）、assessor（化名）、review_seconds 后，再执行第三条。

展示报告时看：各阶段 n、baseline/transfer/retention、总 wall time、练习 overrun、超时、AI 使用偏离、withdrawn 和人工 review_seconds。人工评分未齐时 combined person-seconds 为 null，不是零成本；没有真人记录时均值也是 null，不是 0 分。

## 6. 7 分钟完整展示的时间分配建议

| 时间 | 内容 |
|---|---|
| 0:00–0:45 | PS1 的问题、新人失去练习机会、使用者是谁 |
| 0:45–1:15 | 一句话机制：预测、规则、证据、纠正、换任务复查 |
| 1:15–4:15 | 本手册 JPY → KWD → Gap closed → 刷新主 demo |
| 4:15–5:15 | 公平实验如何比较迁移效果和总成本；真人 n=0 时坦诚说套件待运行 |
| 5:15–6:15 | 技术与差异：独立业务 oracle、持久化概念记录、跨任务证据；竞品已有测验和反馈 |
| 6:15–7:00 | 当前边界、下一步团队试点、收尾 |

不要把前三分钟花在解释风险公式、数据库表和所有未来功能。金额计算不要求现场心算；提前复制本页演示文本即可。

## 7. 演示中的常见情况

| 情况 | 操作/解释 |
|---|---|
| 打开后不是首页 | Leave session，再 Try the learning loop；不要先删数据库 |
| Explain/Reflection 无法提交 | 文字至少 10 字符；预测、业务判断和证据都必须填 |
| 正确预测出错误金额，为什么还没通过 | 行为理解与业务判断是分项；看哪一项 Revisit |
| Gap 没出现 | 第一题可能三项都答对了；主线需要先按脚本故意制造业务判断和证据错误 |
| 点刷新后还在原阶段 | 这是恢复同一 session 的设计；要重新演示用 Leave session |
| 实验练习不能提前结束 | 两组使用固定窗口；等计时结束。测评超时会按未按时提交处理 |
| 服务停了 | 在原 checkout、同一数据库重新启动，使用原 private resume link 恢复 |
| 端口已被占用 | 先打开 health 判断旧服务是否正常；不要重复启动或盲目杀进程 |
| 评委问“这证明人学会了吗” | 当前只展示功能机制；真实迁移效果由真人实验测量，长期保持单独检查 |
| 评委问“模型怎么评分” | 当前三维客观项是确定性评分，解释待人工盲评；不宣称接了 LLM |

## 8. 证据与限制

| 要求来源 | 实现位置 | 验证状态 | 限制 |
|---|---|---|---|
| [Viva Plan](Viva-Plan) 第 5.3 节 | [viva/tasks.py](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/blob/eccc401/viva/tasks.py) | 本次重新回放三题，核对 119928.09/119928、65.88/65.877、48.55/48.549 | 仅为预置合成任务 |
| [Learning Validation](Learning-Validation) Gap 协议 | [viva/app.py](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/blob/eccc401/viva/app.py) | 浏览器主线及刷新此前通过；本次 API 全程走到 complete、Gap closed | 即时迁移；解释评分待人工 |
| 公平实验与耗时 | [viva/cli.py](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/blob/eccc401/viva/cli.py) | [同一代码版本 CI 已通过](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601)：14 项测试、4 合成会话 | 真人试验未运行；本次文档更新未重复跑无变更的测试 |

手册是演示与主持材料，不是新的产品功能承诺。源码分支尚未合并 main，也没有公开部署。

## 9. 下一版 demo：有边界的 AI 访谈 + 音视频 + senior 纠正（规格与验收）

> v4.2。**以下均为必做范围，当前代码尚未实现。** 实现并按 9.6 逐条在 Chrome 实测通过后，再替换第 2 节主线，并在第 8 节登记证据。第 2 节现有文字版主线保留，作为实现未完成时的回退。

### 9.1 目标体验（一次完整循环）

1. 学员提交三项客观答案（预测、业务判断、证据），**答案先锁定、暂不揭晓**。
2. **AI 访谈**：根据本题的任务上下文和学员刚才的选择，提出 1 个解释性问题；根据学员的回答，**最多再追问 1 次**。
3. 学员用**语音作答**；摄像头**由学员自己选择**是否开启（默认关闭）。音频（和视频）被录下，本地转写，带分段时间戳。
4. 揭晓：三项客观结果与之前相同，都是确定性评分。Gap 打开。
5. **senior 复核**：在复核视图里回放 AI 标出的片段，写一句纠正。纠正写入这个 Gap 的记录，作者角色由服务器根据 reviewer 链接确定为 senior（见 9.4）。
   - **为什么这里第一次失败就进复核：** JPY 任务模拟的是 Mia 第一次改手续费函数，触发分 R3 × N3 × G3 = 27，属于**完整档**。按规则，完整档首次失败就可以复核（[Viva Plan](Viva-Plan) 4.4）。**一般档位首次失败只给反馈和再答一次的机会，不进 senior 队列。** 实现时每个任务带一个 `tier` 字段，不要写成"所有首次失败都找 senior"。
6. 学员看到 senior 的纠正，写自己的反思，进入**新任务**复查；三项全对，Gap 才关闭。

"摄像头由学员选择"和"产品不实现录像"是两回事：**录像、录音和回放能力都必须实现**，开不开摄像头是学员的选择。

### 9.2 AI 访谈的边界（写进代码，而不只是 prompt）

| 规则 | 实现方式 |
|---|---|
| 访谈发生在客观答案锁定之后、揭晓之前 | 服务器状态机新增 `interview` 阶段；锁定后不能再改三项答案 |
| LLM 只出问题，**不评分、不改评分规则** | 三项客观分仍由 `grade()` 决定；LLM 的输出只进入 `interview_turns` 表 |
| 问题必须基于本题上下文 | **首问输入**：本题的 contract、币种、代码片段、学员的三项选择和信心值、当前轮次（1）。**追问输入**：首问的全部输入，加上本次访谈的上一轮问题、学员回答的转写、当前轮次（2）。两种输入都不包含实际输出、业务要求值或正确证据。输出为 JSON schema：`{question_type, question, targets, needs_follow_up}` |
| 不泄题 | 服务器过滤：问题里出现本题的实际输出、业务要求值、"meets / violates" 这类判定词，或点名正确证据时，丢弃并改用模板问题 |
| 一次只问一件事，最多追问 1 次 | **主要靠受限题型**：`question_type` 只能是三种之一，每种只要求一个动作：`why_rule`（解释为什么这个规则适用或不适用）、`which_evidence`（说出哪条证据支持结论）、`what_if`（某个条件变化后结果会怎样）。不在这三种之内的输出直接丢弃，改用模板问题。**辅助检查**：只有一个问号；不含"并且列出""以及"这类并列要求。追问计数 ≤ 1 由服务器强制执行 |
| 网络或模型不可用时不中断演示 | 超时（例如 8 秒）或失败时，回退到概念包里的固定模板问题，并在界面上标注"template question" |
| 可追溯 | 每轮记录：模型名、prompt 版本、输入的 hash、输出、是否被过滤或回退 |
| 数据外发 | demo 只用合成任务，允许调用外部模型 API；**私有部署时改为客户批准的本地或客户云模型**（见 [Product Architecture](Product-Architecture) 第 5 节） |

实验模式（`Join a study`）**不加入 AI 访谈，也不加入音视频**，保持 v4 已发布的协议不变，否则两组的条件就不再可比。**证据范围要讲清楚：** 实验验证的是"预测 → 反馈 → 迁移"这套学习机制；它不能直接证明 AI 访谈、录像或 senior 纠正本身有效，展示时不要这样说。

### 9.3 音视频（必做）

- **前端**：`getUserMedia({audio: true, video: cameraOn})` + `MediaRecorder`（webm），单段最长 60 秒；摄像头开关默认关闭，开启时显示预览；录音中页脚显示"Recording on · demo · stored on this machine"。
- **后端**：`POST /api/sessions/{sid}/media` 上传；本地 `faster-whisper` 转写（`base` 或 `small`，int8，CPU；`initial_prompt` 加入币种和 contract 术语），返回全文和分段时间戳。文件存到 `data/media/{sid}/`（已被 gitignore）。
- **播放**：只能通过**短期签名链接**（HMAC，例如 5 分钟过期）访问媒体，每次签发都记日志。这是模拟产品里私有存储加短期授权链接的做法。
- **TTS**：朗读 AI 的问题。只使用 `SpeechSynthesisVoice.localService === true` 的本地声音；没有本地声音就不朗读，只显示文字。浏览器的远程声音会把问题文本发给第三方。
- **删除**：Leave session 或删除会话时，一并删除媒体目录。
- **依赖**：`uv add faster-whisper`；今晚在有网络的地方**预先下载模型**。

### 9.4 senior 复核与纠正（必做）

- **复核视图** `GET /review/{sid}`：用**单独的 reviewer 链接**（独立 token，和学员的 session token 不同）进入，模拟产品里"只有被指派的 reviewer 才能看"。页面标注 "demo reviewer role — not SSO"。
- 内容：三项客观结果；AI 的每个问题和学员的回答转写；点击转写的某一段，音视频就跳到对应时间播放。
- **提交纠正**：`POST /api/sessions/{sid}/corrections`，请求体只有 `{concept, attempt_id, media_ts, text}`。**请求体里不接受 `role` 字段**：服务器根据请求携带的 reviewer token 确定角色是 senior，并核对这个 token 绑定的正是这个会话；学员的 session token 或其他会话的 reviewer token 一律拒绝。纠正写进 Gap 记录的 `corrections[]`，和学员的反思分开存储、分开显示。
- 学员下一次进入该概念的新任务时，页面顶部显示 senior 的纠正。
- 访问日志：谁（哪个 token）在什么时间打开了哪段媒体，学员页面可以看到。

### 9.5 实现后，主线怎么走（约 3 分 30 秒，放在 7 分钟展示里）

| 步骤 | 内容 | 时间 |
|---|---|---|
| 1 | 首页一句话 | 10 秒 |
| 2 | JPY 工单：contract 和代码 | 20 秒 |
| 3 | 提交三项（故意：预测对，但判断和证据错），答案锁定 | 25 秒 |
| 4 | AI 问："Why does two-decimal rounding satisfy this JPY payout?" 学员打开摄像头语音作答；AI 追问一次证据问题；学员作答 | 45 秒 |
| 5 | 揭晓：三项分开反馈，Gap open | 20 秒 |
| 6 | 切到 reviewer 链接：点击那句 "two decimals…" 回放，写纠正 "Use destination-currency precision (ISO 4217); a USD test can't prove JPY." | 35 秒 |
| 7 | 回到学员：看到 senior 纠正 → 写反思 → KWD 新任务答对 → Gap closed；熟练度 **1 → 2 级**，下次同类改动预计 3 × 2 × 2 = 12，**标准档** → 刷新仍在 | 40 秒 |

讲稿里不要说"AI 从语气或表情判断理解"。音视频只给人看，不参与评分。

### 9.6 验收清单（全部通过才替换第 2 节）

1. 摄像头默认关闭；开启后有预览；关闭时只录音也能完成整个流程。
2. 录音上传后在本机完成转写，显示分段时间戳；断网时转写仍可用。
3. AI 的问题引用了本题的币种和 contract，**不包含**实际输出、业务要求值、判定词或正确证据的名字；每题最多追问 1 次。
4. 断开模型 API 后，访谈回退到模板问题，流程不中断，界面有标注。
5. 三项客观分与没有访谈时完全一致（同一答案，同一结果）。
6. reviewer 链接能打开复核视图；学员的 session 链接不能打开；媒体只能通过会过期的链接播放；每次访问都有日志。
7. senior 纠正保存后挂在对应 Gap 上，学员在下一题能看到，并标注为 senior，和反思分开。
8. Gap 只有在新任务三项全对时才关闭；刷新和重启后全部记录仍在；Leave session 后媒体文件被删除。
9. 实验模式下没有摄像头开关、没有 AI 访谈、不保存媒体。
10. **学员的 session token 不能提交 senior 纠正**；请求体里带 `role` 字段也不会改变角色。
11. **另一个会话的 reviewer token 不能读取或修改本会话**的复核视图、媒体和纠正。
12. 任务的 `tier` 字段决定首次失败是否进入复核：JPY 演示任务为完整档，首次失败进入复核；非完整档任务首次失败只显示反馈。
13. AI 访谈样例验收：准备 10 组不同的任务和回答，人工检查生成的首问和追问**每一条都只要求一件事**、属于三种题型之一、没有泄题。
14. 现有 14 项 unittest 继续通过，并为第 3、5、6、8、9、10、11、12 条新增测试。

### 9.7 分工与工作量（估计）

| 模块 | 估计 | 建议 |
|---|---|---|
| 音视频采集、转写、签名链接播放、删除 | 约半天 | 1 人 |
| AI 访谈：状态机、LLM 调用、过滤与回退、日志 | 约半天 | 1 人 |
| 复核视图与 senior 纠正、Gap 关联 | 约半天 | 1 人 |
| 概念熟练度等级（9.8） | 约 2–3 小时 | 并入上一行的负责人，或由完成较早的一条线接手 |

三条线可以在周三预筛后并行开发，**周三晚上前完成联调并跑完 9.6**，周四上午只录备用视频和封版。

### 9.8 概念熟练度等级（v4.3，必做）

规则见 [Viva Plan](Viva-Plan) 4.4"概念熟练度等级"。实现要点：

- **存储**：新表 `concept_levels(session_id, concept, level, updated)`，以及 `level_events(session_id, concept, from, to, reason, attempt_id, at)`。demo 学员的币种精度从 **1 级**开始。
- **规则**：
  - 第一次失败：不变；
  - 同概念**不同 artifact** 上复查通过：+1，最高 3；
  - 复查仍失败：−1，最低 0，同时把该尝试放进 senior 复核队列；
  - 原题重放：不变。
- **显示**：结果页显示"币种精度：x / 3 级"和这次变化的原因；再显示"下一次同类改动预计档位"：R3 × N2（已经改过这个模块）× G（1 级及以下为 3，2 级为 2，3 级为 1）。0 级时按硬规则至少标准档。
- **可见性**：学员自己的页面显示全部概念等级；本会话的 reviewer 复核视图只显示**与这次复核相关的概念**（demo 里就是币种精度）的等级和变化原因。没有任何跨学员的列表或排名。
- **加进验收**：其他会话的 reviewer token 看不到本会话的等级（沿用第 11 条）。
- **实验模式**：不显示等级，协议不变。

**加进 9.6 的验收**：

15. 第一次失败等级不变；新任务复查通过 +1；复查仍失败 −1 并进入 senior 队列；原题重放不变；等级不超出 0–3。
16. 结果页的预计档位与 R × N × G 的计算一致；0 级时至少显示标准档。
17. 每次等级变化都有 `level_events` 记录，刷新和重启后仍在。
18. 实验模式不显示等级。

**第 4 节可选失败分支的新讲法**：JPY 第一次失败（1 级不变）→ KWD 复查又失败 = 第二次失败 → **1 → 0 级**，界面显示"需要更多练习或人工支持"，这次尝试进入 senior 队列 → BHD 复查通过 → 0 → 1 级。

### 9.9 Judgment Score 与成长趋势图（v4.4，必做）

定义见 [Viva Plan](Viva-Plan) 4.4。

**计算（后端）**
- 新函数 `judgment_score(attempts)`：只取新任务上的第一次作答；单次得分为三项答对数 ÷ 3，按任务的 R 加权；取最近 10 次；少于 5 次返回 `null` 和已有次数。
- 另算"高信心答错比例"，单独返回。
- 每次合格作答后写一条 `score_points(session_id, attempt_id, score, n, at)`，用来画曲线。

**趋势图（前端）**
- 放在学员结果页，只对学员本人显示；reviewer 视图**不显示**分数。
- 用内联 SVG 手画折线，**不引入图表库或 CDN**，比赛现场断网也能显示。
- **两部分数据必须一眼分得清：**
  - **SYNTHETIC 历史**：一份固定的示例数据文件 `viva/demo/synthetic_history.json`，模拟 Mia 过去 6 周约 14 次合格作答，分数从约 40 升到约 75。画成**灰色虚线**，图上和图例都写 "SYNTHETIC — illustration, not a real learner"。
  - **本次会话的真实作答**：接在后面，画成实心彩色点。标题数字只按真实作答计算；不足 5 次时显示"证据不足（3/5）"，不把合成数据算进去。
- 图下方一行：信心校准，"最近高信心答错：x / n"。

**数据隔离**
- 合成历史只从这个固定文件读取，**不写进数据库**，不进入 CLI 报告、盲评导出或实验数据。
- 实验模式不显示分数和趋势图。

**加进 9.6 的验收**
19. 重答和原题重放不计入分数；少于 5 次真实作答时显示"证据不足"；计算与定义一致（单元测试覆盖加权和滚动窗口）。
20. 合成部分在图上是虚线加 SYNTHETIC 标注，真实部分是实心点；截图里不看图例也能区分。
21. 合成历史不出现在数据库、CLI 报告和盲评导出里。
22. reviewer 视图和实验模式都不显示分数；断网时趋势图照常显示。

**工作量**：约 2–3 小时（前端画图为主），可以交给完成较早的一条线。

**主线怎么用**：9.5 第 7 步结束时，页面下方已经有趋势图，讲一句 "Each learner sees their own trend — this history is synthetic, today's three attempts are real." 不额外占时间。

## 10. 备用录屏视频（放进 slides）

评委说过音视频可以用，但要**嵌在 slides 里**，因为第二天要现场讲（见 [Judge Q&A](Briefing-Judge-QA)）。

| 视频 | 什么时候录 | 内容 | 用途 |
|---|---|---|---|
| **A. 30–60 秒进度片段** | **今晚**（当前文字版已能跑） | JPY 答错 → 三项分开反馈 → KWD 答对 → Gap closed → 刷新仍在 | 预筛 Slide 2 "Tech & Progress" 的证据：说明已经有可运行原型 |
| **B. 3 分 30 秒完整演示** | 周三晚上 9.6 验收通过之后 | 9.5 主线（AI 访谈、音视频、senior 纠正、新任务复查），带旁白 | 决赛现场演示失败时的备用；也可以直接插在 slides 里播放 |

录制要点：macOS 用 QuickTime（文件 → 新建屏幕录制，选项里打开麦克风）或 Cmd+Shift+5；浏览器缩放到 125% 让字看得清；关掉通知；导出 1080p MP4，控制在 100 MB 以内；在 slides 里设置为点击播放，并在展示用的电脑上实际试播一次。**视频里的所有数据都是合成任务**，片头打一行 "Synthetic payment tasks · local prototype"。
