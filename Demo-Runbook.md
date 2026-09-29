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

## 9. 语音作答与录像（规格；实现并验证后再并入第 2 节主线）

> v4.1 新增。**以下功能当前代码尚未实现**，第 2 节主线仍以文字作答为准。实现并在 Chrome 实测后，再把第 2 节第三步、第七步改成下面的版本，并在第 8 节登记证据。

### 9.1 放在哪里

只加在**解释**这一栏（"Explain the rule…"和反思框），三项客观题（预测、业务判断、证据）仍然点选或填数字，所以评分逻辑完全不变。

| 模式 | 语音 | 录像 | 原始音视频 |
|---|---|---|---|
| 演示 `Try the learning loop` | 可用 | 可选，默认关闭 | 保存在本机 `data/media/`，**Leave session 时一并删除** |
| 真人实验 `Join a study` | 可用 | **不提供** | 转写完成后**立即删除**，只保留转写文字。保证盲评 CSV 不暴露身份，也兑现同意书里"不收录音" |

### 9.2 实现清单（给写代码的同学）

**前端 `viva/static/app.js`**
- 解释框旁加 🎙 按钮：点击开始、再点结束，`navigator.mediaDevices.getUserMedia({audio: true, video: cameraOn})` + `MediaRecorder`（webm/opus），单段最长 60 秒。localhost 属于安全上下文，浏览器允许麦克风。
- 演示模式下显示"📹 同时录像"开关，默认关闭；实验模式下不渲染这个开关。
- 录完上传后，把转写填进解释框。原始转写单独保存，本人可以修正错字，但修正版和原始版都会记录。
- 题目旁加 🔊 按钮：`speechSynthesis.speak()` 朗读题目，文字同时一直显示在页面上。
- 录音进行中时页脚改为："Recording on · demo only · stored on this machine · deleted when you leave"。

**后端 `viva/app.py` 和 `viva/store.py`**
- `POST /api/sessions/{sid}/media`（multipart：task_id、kind=audio|video、文件）。校验会话和当前任务；限制大小（例如 20 MB）。
- 转写：`faster-whisper`（`base` 或 `small`，`compute_type="int8"`，CPU 即可），`initial_prompt="payout contract ISO 4217 decimal places HALF_UP JPY KWD BHD KRW AUD USD"`，返回全文和分段 `[{start, end, text}]`。
- 新表 `media(session_id, task_id, kind, path, transcript, segments, created)`。实验模式下 `path` 为空：转写后立即删除文件。
- `GET /api/sessions/{sid}/media/{id}`：只在演示模式、持有该 session 时可以播放。
- `DELETE /api/sessions/{sid}` 同时删除 `data/media/{sid}/`（`data/` 已在 `.gitignore`）。
- **复核视图** `GET /review/{sid}`（仅演示模式）：按题列出三项评分、预测和实际输出、转写；点击某一段转写，音视频就跳到对应时间播放。这是 senior 工作台的最小雏形，页面上标注"demo reviewer view"。

**依赖与准备**
- `uv add faster-whisper`；**今晚在有网络的地方预先下载模型**，比赛现场网络不可靠。
- 在演示用的电脑上实测：20 秒语音的转写耗时、麦克风权限弹窗、录像文件大小。

**测试（加进现有 unittest）**
- 实验模式上传后磁盘上没有媒体文件，只剩转写。
- Leave session 或删除会话后，媒体目录被清空。
- 别的 session token 无法播放这段媒体。

**工作量估计**：一人约半天。建议周三上午预筛之后开始，下午实验开始前冻结；如果来不及，只做语音不做录像。

### 9.3 实现后，主线怎么改（不增加总时长）

| 步骤 | 原来 | 改成 |
|---|---|---|
| 第三步 | 键入解释 | 打开 📹（演示），点 🎙 说："Two decimal places should work for every currency." 转写出现在框里，再点 Commit answer |
| 第五步 | 键入反思 | 点 🎙 说出反思，转写落进反思框 |
| 第七步之后 +20 秒 | — | 打开复核视图：三项评分、转写，点击"Two decimal places…"那一段，直接跳到那几秒回放。讲稿："A reviewer jumps straight to the sentence where the misunderstanding happened, instead of reading a transcript or watching a whole recording." |
| 第一步 | 20 秒 | 压到 10 秒，把时间让给复核视图 |

讲稿里不要说"AI 从语气或表情判断理解程度"。录像只给人看，不参与评分（见 [Viva Plan](Viva-Plan) 5.5）。

## 10. 备用录屏视频（放进 slides）

评委说过音视频可以用，但要**嵌在 slides 里**，因为第二天要现场讲（见 [Judge Q&A](Briefing-Judge-QA)）。

| 视频 | 什么时候录 | 内容 | 用途 |
|---|---|---|---|
| **A. 30–60 秒进度片段** | **今晚**（当前文字版已能跑） | JPY 答错 → 三项分开反馈 → KWD 答对 → Gap closed → 刷新仍在 | 预筛 Slide 2 "Tech & Progress" 的证据：说明已经有可运行原型 |
| **B. 3 分钟完整演示** | 周三语音功能冻结之后 | 第 2 节主线（含语音和复核视图），带旁白 | 决赛现场演示失败时的备用；也可以直接插在 slides 里播放 |

录制要点：macOS 用 QuickTime（文件 → 新建屏幕录制，选项里打开麦克风）或 Cmd+Shift+5；浏览器缩放到 125% 让字看得清；关掉通知；导出 1080p MP4，控制在 100 MB 以内；在 slides 里设置为点击播放，并在展示用的电脑上实际试播一次。**视频里的所有数据都是合成任务**，片头打一行 "Synthetic payment tasks · local prototype"。
