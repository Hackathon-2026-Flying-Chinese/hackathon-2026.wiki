# Demo Build Plan — 从现在到周四 13:30 的执行计划

> 29 Sep 2026 傍晚。已定：访谈模型 Sonnet 5.5；现场 demo 开摄像头；reviewer 链接通过 `?presenter=1` 显示（第 9 节）。依据：[Viva Plan](Viva-Plan) v4.4、[Product Architecture](Product-Architecture) 第 4–7 节、[Demo Runbook](Demo-Runbook) 第 9 节（规格与验收 1–22）。代码基线：`codex/viva-learning-validation` @ `eccc401`（14 项测试通过）。
> 本页只回答"**怎么在时间内做出来、谁做、做到什么算完**"。功能规格不在这里重复，以 Runbook 第 9 节为准；两者冲突时以 Runbook 为准，并回来修正本页。
> 旧仓库 `docs/plan/viva-plan.md` 仍是 v3（触发卡片、AML、经理仪表盘），**已被 Wiki v4.x 取代**，不要按它排 demo。

## 0. 结论先行

| 项目 | 决定 |
|---|---|
| 决赛 demo 主线 | Runbook 9.5（约 3 分 30 秒）：JPY 锁定答案 → AI 访谈（语音 + 摄像头开启）→ 揭晓、Gap open → senior 回放并纠正 → 学员看到纠正 → KWD 新任务 → Gap closed、熟练度 1 → 2、预计档位 12（标准档）→ 刷新仍在 |
| 回退方案（按顺序） | ① 模型不可用：模板问题（界面标注，流程不中断）② 麦克风/摄像头出问题：文字作答 ③ 整个新功能不可用：Runbook 第 2 节现有文字版主线 ④ 电脑出问题：slides 里嵌入的备用视频 B |
| 必做范围 | Runbook 9.2 AI 访谈、9.3 音视频、9.4 senior 复核、9.8 熟练度等级、9.9 Judgment Score 趋势图；验收 9.6 共 22 条 |
| 不做 | 真实 PR / GitHub App / Slack / MCP / SSO / 风险引擎 / AML / 经理仪表盘（slides 里按 Product Architecture 讲路线图） |
| 实验模式 | **协议不变**，不加访谈和音视频（验收第 9、18、22 条）。只需补一个 `--overnight` 参数（第 5 节） |
| 硬截止 | 周三 12:30 预筛 slides；**周四 11:00 代码封版**；周四 12:00 最终提交；周四 13:30 展示 |

## 1. 已有条件（29 Sep 傍晚本机核对）

| 条件 | 状态 |
|---|---|
| 文字版 demo（JPY → KWD → BHD，Gap 持久化）、实验套件、CI | 已完成，14 项测试 |
| `faster-whisper-base` 模型 | 本机 HuggingFace 缓存里已有；`small` 未下载（要用今晚下载） |
| ffmpeg | 已安装（`/opt/homebrew/bin/ffmpeg`），PyAV 解码 webm 时不强制需要 |
| Anthropic API key | 本机环境变量已设置；**不进仓库**，放 `.env`（已 gitignore） |
| 前端 | 单文件 `viva/static/app.js`（约 12 KB，所有页面都在里面）→ 三条线同时改会冲突，见第 2.3 节 |

## 2. 先定接口，再并行（今晚第一件事）

三条线都要改 `app.py` 的状态机、数据库和 `app.js`。**不先定接口就并行，周三晚上联调一定爆炸。** 所以今晚由集成负责人先交一个"骨架提交"，其他人在骨架上填实现。

### 2.1 demo 状态机（只改 demo 模式）

```
demo ──submit（锁定三项答案，服务器评分但不下发）──▶ interview
interview ──turn 1 问答 ──▶（needs_follow_up 且 turn<2）──▶ turn 2 问答 ──▶ feedback（揭晓）
feedback ──（tier=full 且未通过，或复查仍失败）──▶ 同时进入 review 队列（不阻塞学员）
feedback ──reflection──▶ 下一个 demo 任务 / complete
```

- `submit` 在 demo 模式下：`grade()` 结果存进 `s["pending_result"]`，`stage="interview"`；`view()` 在 interview 阶段**不能**返回 `last_result`、`actual_output`、`required_output`。
- 揭晓时才把 `pending_result` 移到 `last_result`，并执行现有 Gap 逻辑 + 新的等级 / 分数逻辑。
- 锁定后再调 `submit` → 409（验收第 5 条要求客观分与无访谈时完全一致：`grade()` 一行都不改）。
- study 模式走原路径，不进入 interview（验收第 9 条）。

### 2.2 数据库新增表（`store.initialize` 一次加齐，各线只填数据）

| 表 | 字段 | 归属 |
|---|---|---|
| `interview_turns` | session_id, attempt_id, turn, question_type, question, source(`model`/`template`), model, prompt_version, input_hash, raw_output, filter_reason, answer_text, media_id, created | 线 A |
| `media` | id, session_id, attempt_id, turn, kind(`audio`/`video`), path, duration, transcript, segments(JSON), created | 线 B |
| `access_log` | session_id, actor(`learner`/`reviewer:<token 前 6 位>`), action(`sign`/`play`/`open_review`), media_id, at | 线 B + C |
| `reviewer_tokens` | token, session_id, created | 线 C |
| `corrections` | session_id, concept, attempt_id, media_ts, text, created | 线 C |
| `concept_levels` / `level_events` | 见 Runbook 9.8 | 线 D |
| `score_points` | 见 Runbook 9.9 | 线 D |

### 2.3 文件拆分（减少合并冲突）

| 文件 | 内容 | 归属 |
|---|---|---|
| `viva/app.py` | 只改状态机和把各模块的路由挂上去 | 集成负责人 |
| `viva/interview.py` | 构造输入、调模型、过滤、模板回退、记录 | 线 A |
| `viva/media.py` | 上传、转写、HMAC 签名链接、播放、删除 | 线 B |
| `viva/review.py` | reviewer token、复核数据、纠正 | 线 C |
| `viva/progress.py` | 熟练度等级、预计档位、Judgment Score | 线 D |
| `viva/tasks.py` | 每个任务加 `tier`、`risk`；加 `TEMPLATES`（三种题型的模板问题） | 线 A（集成负责人审） |
| `viva/demo/synthetic_history.json` | 合成历史，不入库 | 线 D |
| `viva/static/interview.js` / `media.js` / `review.html` + `review.js` / `progress.js` | 各线的前端；`app.js` 只在对应阶段调用 `window.Viva*.render(...)` | 各线 |

每个模块暴露 `router = APIRouter()`，`create_app(db_path, clock, llm=None, transcriber=None)` 接收可注入的模型客户端和转写器，**测试里用假的，CI 不需要 API key，也不需要下载模型**。

### 2.4 接口（骨架里先返回 501，各线实现）

| 方法与路径 | 请求 | 返回 | 线 |
|---|---|---|---|
| `POST /api/sessions/{sid}/interview/next` | `{version}` | `{turn, question_type, question, source}`；turn>2 或已结束时 409 | A |
| `POST /api/sessions/{sid}/interview/answer` | `{version, turn, text?, media_id?}` | 下一问或 `{done: true}` | A |
| `POST /api/sessions/{sid}/interview/finish` | `{version}` | 揭晓后的 view | A（集成） |
| `POST /api/sessions/{sid}/media` | multipart：file、turn、kind | `{media_id, transcript, segments:[{start,end,text}]}` | B |
| `POST /api/media/{media_id}/link` | 头部带 session id 或 `X-Reviewer-Token` | `{url}`（5 分钟过期） | B |
| `GET /api/media/{media_id}?exp=&sig=` | — | 文件流；写 access_log | B |
| `GET /review/{token}` / `GET /api/review/{token}` | — | 复核页 / 复核数据（不含 Judgment Score） | C |
| `POST /api/sessions/{sid}/corrections` | `X-Reviewer-Token` 头 + `{concept, attempt_id, media_ts, text}` | 纠正记录；body 里的 `role` 被忽略 | C |
| `GET /api/sessions/{sid}/access-log` | — | 学员看自己的访问日志 | C |

## 3. 四条开发线：任务清单与完成标准

每条线的"完成"= 对应验收条目有自动测试 + 在 Chrome 里手动走通一次。

### 线 A：有边界的 AI 访谈（约半天）

1. 首问与追问的输入构造，严格按 Runbook 9.2 表格：**不含** actual_output、required_output、正确证据 id。
2. 调 Claude **Sonnet 5.5**（`claude-sonnet-5-5`，已定；模型名放环境变量 `VIVA_MODEL`，只作应急开关），要求 JSON 输出 `{question_type, question, targets, needs_follow_up}`；超时 8 秒。
3. 过滤器（纯函数，好测）：题型不在三种之内、出现实际输出 / 业务要求值 / meets / violates / 正确证据文字、问号不是 1 个、含"and list / as well as / 以及 / 并且列出" → 丢弃，用模板问题，记 `filter_reason`。
4. 追问计数由服务器强制（turn ≤ 2），不靠 prompt。
5. 每轮写 `interview_turns`（模型名、prompt 版本、输入 hash、原始输出）。
6. 前端：显示问题 + 本地 TTS（只用 `localService === true` 的声音，没有就不读）；文字框 / 录音按钮（调线 B 组件）；"template question" 标注。
7. 验收 13：准备 10 组不同的（任务 × 三项选择）输入，把生成的问题贴进 PR 描述，人工逐条检查。

**完成标准**：验收 3、4、5、13；断网 / 删掉 key 时整个流程用模板问题跑完。

### 线 B：语音、录像、转写、回放（约半天）

1. **今晚先做 spike（1 小时内出结论）**：Chrome `MediaRecorder` 录一段带视频的 webm → `faster-whisper` base int8 CPU 转写 → 看 segments 时间戳和耗时。若带视频的 webm 解码有问题，改为音视频分两个 recorder（音频单独一轨用于转写）。
2. 前端：摄像头开关默认关；开启显示预览；单段 ≤ 60 秒；录音时页脚显示 "Recording on · demo · stored on this machine"。
3. 后端：存 `data/media/{sid}/`；`initial_prompt` 加 JPY、KWD、BHD、ISO 4217、contract、HALF_UP；模型在进程启动时加载一次（首次加载慢，**不要在演示中第一次加载**）。
4. HMAC 签名链接（密钥放 `data/secret`，首次启动生成），5 分钟过期；签发和播放都写 `access_log`。
5. Leave session / 删除会话时删掉媒体目录。
6. `uv add faster-whisper`，更新 `uv.lock`；CI 用假转写器，不下载模型。

**完成标准**：验收 1、2、8（媒体删除部分）；拔网线后录音 → 转写仍可用。

### 线 C：senior 复核与纠正（约半天）

1. 首次失败且 `tier == "full"`（JPY 任务）时生成 reviewer token。学员页默认**不显示**这个链接；只有 URL 带 `?presenter=1` 时，页面底部出现 "Presenter: open reviewer view" 链接（已定）。服务器端同样只在请求带 `presenter=1` 时把 reviewer 链接放进 view，且只在 demo 模式下；study 模式一律不返回。验收加一条：不带 `?presenter=1` 或在实验模式下，页面和 API 响应里都没有 reviewer token。
2. 复核页：三项客观结果、每轮 AI 问题与转写；点转写片段 → 播放器跳到 `segment.start`；页眉标注 "demo reviewer role — not SSO"；只显示相关概念的等级。
3. 纠正：token 从头部读，服务器核对 token 绑定的 sid；学员 sid、别的会话的 token 一律 403；纠正写进 `corrections` 并挂到 Gap 的 `corrections[]`，与学员反思分开。
4. 学员下一题顶部显示 "Senior correction" 卡片（与 "Your reflection" 视觉区分）。
5. 学员页显示访问日志（谁在什么时间打开了哪段媒体）。

**完成标准**：验收 6、7、10、11、12。

### 线 D：熟练度等级 + Judgment Score + `--overnight`（各 2–3 小时，由最先完成的人或第 4 位开发承担）

1. `--overnight`（**今晚就做，周三下午实验要用**）：`init-study --overnight` 允许 `delay_seconds ≥ 57600`，报告里写实际间隔；不影响 `--synthetic` 标记。
2. 等级规则按 Runbook 9.8；结果页显示"币种精度 x / 3 级 + 原因"和"下次同类改动预计档位 R3 × N2 × G = S"（0 级至少标准档）。
3. Judgment Score 按 Runbook 9.9：只算新任务首次作答、按 R 加权、最近 10 次、<5 次显示"证据不足（n/5）"；高信心答错比例单列。
4. 趋势图：内联 SVG，合成历史灰色虚线 + "SYNTHETIC — illustration, not a real learner"，真实作答实心点；不引入任何 CDN。
5. reviewer 视图和实验模式都不显示分数；合成历史不入库、不进 CLI 报告。

**完成标准**：验收 15–22。

## 4. 时间表

> 现在：周二 29 Sep 约 17:00。时间是目标，不是承诺；每个检查点没达到就按第 7 节降级。

| 时间 | 开发（R1 / R2 / R3 + 线 D） | Pitch 与实验（R4 / R5） |
|---|---|---|
| **周二 18:00–18:30** | 全员 15 分钟站会：确认本页、认领四条线、定下命名（预筛要用） | 同左 |
| 18:30–20:30 | 集成负责人：骨架提交（2.1–2.4，含假 llm / transcriber 注入、全部新表、501 stub），推到 `codex/viva-learning-validation`。线 A：prompt 草稿 + JSON schema + 过滤器单测。线 B：音视频 spike。线 C：复核页线框 | R5：预筛 3 页 slides 初稿（Slide 2 Tech & Progress 写"已完成 / Day 3 MVP"）。R4：录**备用视频 A**（30–60 秒，当前文字版 JPY → KWD → Gap closed → 刷新） |
| 20:30–23:00 | 各线在骨架上开发，各自分支 `feat/interview`、`feat/media`、`feat/review`、`feat/progress`；线 D 先交 `--overnight` 并合并 | R4：招募消息（8 或 12 人，周三 15:00–18:00 + 周四 07:00–10:00 两段）、知情同意书、mentor 盲评人选。R5：slides 第二稿 |
| 23:00 | **检查点 1**：骨架已合并；spike 结论已出（webm 能否直接转写）；`--overnight` 已合并 | 视频 A 已嵌入 slides |
| **周三 08:00–12:30** | 继续开发。每条线 12:00 前把"API + 单测"合并（UI 可以还没完） | R5 + 一位开发：定稿并按时提交预筛 slides（12:30） |
| 13:30–15:00 | 前端接入；集成负责人合并各线、每次合并跑全部测试 | R4：用**冻结的实验 checkout**（见第 5 节）起服务，彩排实验流程一遍 |
| 15:00–18:00 | 继续开发（**不要动实验那个 checkout 和数据库**） | R4：首轮真人实验（baseline → 练习 → 迁移） |
| 18:00 | **检查点 2**：四条线都已合并，主线能从头走到尾（哪怕 UI 粗糙） | 首轮完成人数记录 |
| 18:00–21:00 | 修 bug、补测试、打磨 UI | R5：决赛 slides（7 分钟结构，第 8 节） |
| 21:00–23:00 | **按 Runbook 9.6 在 Chrome 逐条验收 1–22**，结果写进 Runbook 第 8 节 | 旁观验收，记录讲稿要点 |
| 23:00–24:00 | 彩排 9.5 主线 ×2，计时 | 同左 |
| **周四 07:00–10:00** | 只修阻断性 bug | R4：保持测评（按实际间隔，报告里写明，不称 24 小时） |
| 08:00–09:30 | 录**备用视频 B**（3 分 30 秒完整主线，带旁白）；更新 Runbook 第 2 节主线 | 把视频 B 嵌入 slides，点击播放，实际试播 |
| 10:00–11:00 | 打 tag `demo-final`，CI 通过 | R4：导出盲评 CSV → mentor 评分 → `report`；R5：把真实 n 和结果（或 n=0 的诚实说法）放进 slides |
| **11:00** | **代码封版** | — |
| 11:00–12:00 | 展示电脑：新数据库、预热 whisper、预授权麦克风 / 摄像头、断网测试一次 | slides 定稿，**12:00 提交** |
| 12:00–13:30 | 全员彩排 ×2（完整 7 分钟 + 3 分钟 Q&A） | 同左 |
| 13:30 | 展示 | |

## 5. 实验与开发互不干扰

- 首轮实验和第二天的保持测评必须用**同一份代码、同一个数据库**。开发会不断改 `app.py`，所以实验要用一个**冻结的 checkout**：
  ```sh
  git worktree add ../viva-pilot <合并 --overnight 之后的 commit>
  cd ../viva-pilot && uv sync --frozen
  VIVA_DB=data/pilot.sqlite3 uv run uvicorn viva.app:app --host 127.0.0.1 --port 8766
  uv run python -m viva.cli init-study --participants 8 --overnight --delay-seconds 57600
  ```
- 开发用 8765 端口，实验用 8766，不共用数据库。
- 服务只监听本机：参与者轮流在这台电脑上作答（Runbook 5 节）。开发在各自电脑上进行，本机只在联调时拉代码。
- 实验只证明"预测 → 反馈 → 迁移"这套机制；**不能**拿它证明 AI 访谈、录像或 senior 纠正有效（Plan 10 节）。

## 6. 测试与验收

| 验收条目（Runbook 9.6） | 自动测试 | 人工在 Chrome 验 | 线 |
|---|---|---|---|
| 1 摄像头默认关、只录音也能完成 | — | ✓ | B |
| 2 本机转写、断网可用 | 假转写器单测 | ✓（拔网线） | B |
| 3 问题不泄题、≤1 次追问 | ✓ 过滤器 + 计数 | ✓ | A |
| 4 模型不可用回退模板 | ✓（假 llm 抛超时） | ✓（删 key） | A |
| 5 客观分与无访谈一致 | ✓ | — | 集成 |
| 6 reviewer 链接权限、签名过期、访问日志 | ✓（clock 注入测过期） | ✓ | B + C |
| 7 纠正挂在 Gap、下一题可见、与反思分开 | ✓ | ✓ | C |
| 8 Gap 关闭规则、重启后仍在、Leave 后删媒体 | ✓ | ✓（重启服务） | 集成 + B |
| 9 实验模式无摄像头 / 访谈 / 媒体 | ✓ | ✓ | 集成 |
| 10–11 token 越权 | ✓ | — | C |
| 12 `tier` 决定首次失败是否进复核 | ✓ | — | C |
| 13 10 组访谈样例人工检查 | — | ✓ | A |
| 14 原有 14 项测试继续通过 | ✓ | — | 全员 |
| 15–18 熟练度等级 | ✓ | ✓ | D |
| 19–22 Judgment Score、合成数据隔离 | ✓ | ✓（断网看图） | D |

规则：**每次合并到主分支前跑 `uv run python -m unittest discover -s tests -v` 和 `node --check`**；CI 已配置，红了不合并。

## 7. 风险与降级

| 风险 | 早期信号 | 降级方案 |
|---|---|---|
| webm（带视频）转写失败或太慢 | 今晚 spike | 音频单独录一轨；仍慢就用 `base` 而不是 `small`；再不行转写放后台，先显示"转写中" |
| 模型延迟 > 8 秒 / 现场网络差 | 周三联调时测 P90 | 模板问题兜底（界面标注）；展示时开手机热点；仍不行再临时改 `VIVA_MODEL`，并在讲稿里如实说明 |
| 周三 18:00 检查点有线没合并 | 检查点 2 | 优先级：访谈 > senior 纠正 > 音视频 > 等级 > 分数图。砍掉的部分在 slides 里标"路线图"，**不宣称已实现** |
| 合并冲突 | 各线改到 `app.py` / `app.js` 同一处 | 按 2.3 拆文件；只有集成负责人改状态机 |
| 实验招不到人 | 周三 12:00 报名数 | 如实报 n；展示套件和 synthetic QA，并明确标 SYNTHETIC |
| 现场麦克风 / 摄像头权限弹窗 | 彩排 | 展示前在 Chrome 对 `127.0.0.1:8765` 预先授权；文字作答兜底 |
| 演示时 whisper 首次加载卡顿 | 彩排 | 服务启动后先跑一次预热转写 |
| 整个现场演示失败 | — | 直接播 slides 里的视频 B |

## 8. 决赛 7 分钟 + demo 讲稿骨架

| 时间 | 内容 |
|---|---|
| 0:00–0:40 | PS1 问题：AI 拿走了练习；新人交付更多、理解更少 |
| 0:40–1:10 | 一句话机制：锁定答案 → AI 访谈 → 现实揭晓 → senior 纠正 → 新任务复查 |
| 1:10–4:40 | **现场 demo（Runbook 9.5 七步）** |
| 4:40–5:30 | 实验：公平对照怎么做、真实 n 和结果（没有就说没有） |
| 5:30–6:20 | 产品形态与数据安全（Product Architecture 第 3、5 节的一张图）；"客观答案交给代码和规则，不交给模型" |
| 6:20–7:00 | 边界、下一步团队试点、收尾一句 |

demo 现场分工：一人操作学员窗口（URL 带 `?presenter=1`，摄像头开启），一人操作 reviewer 窗口（JPY 揭晓后点 presenter 链接在另一个 Chrome 窗口打开），一人讲。可复制文本（学员语音回答的备用文字版、senior 纠正原文）提前放在剪贴板管理器里：

- 学员回答首问（故意错）："Two decimal places is the standard for money, so rounding JPY to two decimals should be fine."
- senior 纠正："Use destination-currency precision (ISO 4217); a USD test can't prove JPY."
- KWD 与 BHD 答案沿用 Runbook 第 2、3 节。

讲稿禁区（Plan 5.5、Runbook 9.5）：不说"AI 从语气或表情判断理解"；不说"模型评分"；不说 senior 时间"只要 30 秒"（还没测）；不把合成趋势当真实成长。

## 9. 决定与待办

- [x] **访谈模型**：Sonnet 5.5（`claude-sonnet-5-5`）。
- [x] **现场 demo 开摄像头**，备用视频 B 里也开。规格不变：摄像头默认关闭，由学员自己打开；录像只给人看，不参与评分。
- [x] **reviewer 链接**：页面加 `?presenter=1` 开关，仅 demo 模式有效（线 C 第 1 条）。
- [ ] **四条线的负责人**，以及谁是集成负责人（建议 R2 后端兼任）。
- [ ] **命名**：预筛 slides 要用（Plan 14）。
- [ ] **保持测评间隔**：首轮在周三下午 → 用 `--overnight` 16 小时（Plan 11）。
