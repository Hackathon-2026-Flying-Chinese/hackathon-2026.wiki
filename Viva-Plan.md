> **本 Wiki 是当前文档权威入口。** v1–v3 从 plan 分支迁入；v4 起直接在独立的 .wiki.git 仓库提交，不再从旧 docs 覆盖。

# Viva — 方案细化（Airwallex PS1 "Getting Good"）

> 状态：**主方案 v4 — 学习验证切片**（29 Sep 2026 下午）。本文件是方案的单一事实来源，幻灯片与 demo 以此为准。版本记录见 [Home](Home)。
> 一句话（pitch line）：**"AI took the reps. Viva gives them back — inside the work you already do."**
> 副标题：**"AI can do the work. Only you can defend it."**
> 定位：把完成的工作变成可验证练习：预测代码行为、对照独立业务规则、选择证据、记录纠正，再在不同任务上复查同一概念。即时迁移和延迟保持分开报告。
> 差异化假设：跨任务概念复查与可追溯的能力证据。竞品已有风险触发和学习反馈，不宣称它们只检查、不学习。
>
> **v4.2 锁定范围（29 Sep 晚）：** 本次 demo **必做**：① 有边界的 AI 访谈（客观答案锁定后，按任务上下文提 1 问、按回答最多追问 1 次，模型不评分）；② 语音、录像和按时间戳回放（摄像头由学员选择开启，但录像能力必须实现）；③ senior 在复核视图回放并提交纠正，纠正关联到 Gap；④ 新任务复查关闭 Gap。规格与验收见 [Demo Runbook](Demo-Runbook) 第 9 节。所有正式作答都在 Web 完成，GitHub 和 Slack 只是入口。数据外发许可、三种部署下的数据位置、PR 版本绑定和访问控制见 [Product Architecture](Product-Architecture)。实验模式协议不变（不加 AI 访谈和音视频）。
>
> **v4.1 补充（29 Sep 晚）：** 新增 [Product Architecture](Product-Architecture)（最终产品形态、从内部代码生成题目、数据安全）；语音作答和可选录像列入周三范围（规格见 [Demo Runbook](Demo-Runbook) 第 9 节），实验模式只保留转写；保持测评的间隔按周四 12:00 截止调整（第 11 节）；统一了几处与当前实现不一致的描述。
>
> **v4 本次范围：** 修正行为/业务 oracle 与三维评分；真实保存 Gap 并在不同 artifact 上复查；提供分组、计时、盲评导出和报告的可运行实验套件。真人尚未招募，学习效果未测得。实现与验收见 [Learning Validation](Learning-Validation)。
>
> **v4.4（29 Sep 晚）：** 新增 **Judgment Score**（0–100）：新任务上第一次作答的三项客观结果按风险加权，取最近 10 次；每个人看到自己的成长趋势图，负责人只看团队汇总，不用于绩效（4.4）。demo 显示真实会话的逐次结果，外加一张明确标注 SYNTHETIC 的历史趋势图。
>
> **v4.3（29 Sep 晚）：** v3.1 的"扣分"落实为**按概念的 0–3 级熟练度**：第一次失败不变，同概念新任务复查通过 +1，复查仍失败（第二次失败）−1 并交 senior；等级直接决定 G 和下次档位；本人及被指派的 reviewer 可查看相关概念等级，负责人只看汇总，不用于绩效（4.4）。本次 demo 实现完整逻辑。
>
> **v3.1 修改（wiki）：** 每次答辩最多**两次机会**：第一次未通过不扣分，拿到缺口报告，学习后进行第二次答辩；**第二次仍未通过则扣分**，并把具体风险交给 senior（3、4.1、4.4、14）。
>
> **v3 相对 v2 的变化：** 采用团队提出的主干流程（风险 × 新颖度 × 熟练度决定是否答辩，答辩聚焦决策，通过就减少人工审核）；触发改为三因素评分加硬规则，分四档（4.3）；答辩定名为 **Decision Defense**，每次 2–3 道题：解释决策、选择证据、应对一个条件变化（4.2 ③④）；未通过先让本人重答一次，再把具体风险交给 senior（4.4）；demo、数据模型、评委问答同步更新。
>
> **v2 相对 v1 的变化：** 在第 1 节末加入竞品与定位；流程从直线改为四个循环（4.1、4.5–4.7）；demo 脚本按"先预测再揭晓"和"senior 纠正"重写（第 9 节）；补充语音、录音与数据安全（4.2 ④、8、13）；新增待拍板项（14）。详细调研见 [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy)。

---

## 1. 问题

**官方书面题目（原文）：** "Every expert got good the same way: doing small, low-stakes work badly, over and over, with someone correcting them. Those are precisely the tasks that are being automated first… Design how a person becomes genuinely good at something when the beginner version of their work is already solved."

**我们对问题的界定：**
- 入门级工作（小 bug 修复、初稿、手搭模型）原本是"判断力被安装进人脑"的地方（briefing: "it was where judgment got installed"）。AI 接管后，新人**交付得更多，理解得更少**，也就是 briefing 说的 "You've shipped something you didn't fully understand"。
- 5 年后的风险：AI 写的东西出了问题（讲者举例：每天损失上百万的 bug），团队里没人能讲清它为什么这样工作、错在哪、怎么修。
- 这种"已上线但没有任何人能解释的产出"，业界已有人称为 **comprehension debt（理解负债）**（Addy Osmani，O'Reilly Radar；引用时注明出处，不要说是我们提出的）。它和技术债一样会积累，而且出事时才暴露。
- 招聘端的佐证：Stanford Digital Economy Lab（2026 年 8 月更新，美国 ADP 薪资数据）显示，22–25 岁、处在 AI 高暴露职业的员工，就业水平比同龄低暴露职业的趋势**低约 19%**（2022.11–2026.06），主要通过**减少招聘年轻人**实现，而不是裁员。作者强调这是描述性结果，不是因果结论。
- 健身房类比（Airwallex 讲者认可）：AI 替你举铁，任务完成了，肌肉没长。

**现有做法为什么不够：**
- 课程、导师：题目明确不要，而且脱离真实工作。
- 少用 AI、禁用 AI：题目明确不要，也违背公司的效率动机。
- Code review：审的是代码，不是人有没有懂；AI 让 PR 数量暴涨，reviewer 只能粗看。
- 高校的书面考试：一样可以被 AI 代写。

### 竞品与定位（v2 新增）

PR 理解测验已有 SlopBlock、Gater、Reviewsaur。29 Sep 核对官网：SlopBlock 会跳过低风险改动并支持不同严格度；Gater 支持配置范围与理解追踪；Reviewsaur 提供解释及学习反馈。因此不再使用“竞品每个 PR 都拦、只检查不学习”的对比。

本次差异化假设是：错误映射到概念 → 保留纠正 → 在不同任务重新取证 → 同时测迁移和总成本。公开材料不足以确认全部竞品内部实现；不把未披露当不存在。
vivaproof 已有同名 Viva；命名待团队决定。黑客松聚焦支付工程，AML 和高校版保留为路线图。

详细竞品表见 [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy)。

---

## 2. 目标用户

| 角色 | 是谁 | 他们要什么 |
|---|---|---|
| **使用者（主）** | 日常用 AI 干活的初级支付工程师（当前切片） | 继续用 AI 提速；同时真的变强，不在第一次出事时露馅 |
| **买单者** | 工程经理、合规或运营负责人 | 可交付的速度；可控的风险；能证明"人在环中"是真实的 |
| **切入场景（beachhead）** | Fintech 支付工程：币种精度与舍入；AML 留在路线图 | 涉及资金的变更要"有人真的懂"，否则出事代价极高 |
| **次要市场** | 高校（口试式评估） | 在 AI 时代"确认学生真的学会了" |

**Persona（用于 demo）：** Mia，某支付公司入职 4 个月的 graduate engineer。用 AI 一天交付的 PR 比前辈当年一周还多，但第一次值班遇到汇率舍入事故时讲不出问题出在哪。

---

## 3. 方案如何满足题目的硬约束

| 题目约束 | v4 做法与证据边界 |
|---|---|
| 学习有时间代价 | 测整个流程 wall time、重试、中断与人工复核耗时；不以单次答辩 ≤5 分钟代替总成本证明 |
| 摩擦不能成为筛选弱者的门槛 | 允许安全犯错和具体反馈；不把强制关卡本身当作价值，也不因练习通过自动减少代码审核 |
| 不要另一个课程/tutor | 在真实工作对应的短任务里练习和纠正，不要求额外上课 |
| 不要少用 AI | 两组工作与练习都允许 AI；短测评统一提供参考和计算器，不使用实时 AI，仅用于观察个人表现，偏离协议如实记录 |
| 捷径应带来可感知损失 | 理解能否减少后续调试/复核成本是待验证假设，尚未宣称省时 |
| 做错、被纠正 | 实际执行纠正行为预测；独立业务规则纠正需求判断。第一次未通过不降级，拿到缺口报告、学习后在同概念的新任务上第二次答辩；第二次仍未通过，该概念熟练度降 1 级、练习更频繁，并交 senior（v4.3，见 4.4）。学习者反思不冒充 senior 的人工复核 |
| 反复练习 | Gap 真实保存，换 artifact 复查通过才关闭；demo 即时迁移不冒充多日保持 |

---

## 4. 产品如何运作

### 4.1 完整产品流程（路线图；本次可运行范围见 4.6 和 Learning Validation）

v3 采用团队提出的主干（按"风险 × 新颖度 × 熟练度"决定要不要答辩，答辩聚焦决策，通过更新理解证据并保留正常审核，未通过把具体风险交给资深人员），并补上两处：**触发分档**（4.3）和**两次答辩机会**（4.4：第一次未通过等级不变，拿报告学习后在同概念新任务上第二次答辩；第二次仍未通过则该概念熟练度降 1 级，v3.1 / v4.3）。v2 的四个循环保留在后台。

```
员工使用任意 AI 完成任务
        ↓
系统读取：工单、产出（diff / 决策）、测试结果、变更范围（可选：AI 对话记录）
        ↓
先查高风险硬规则，再审查纯格式等低风险豁免；依赖/锁文件不自动豁免
        ↓
触发评分 S = 风险 R × 新颖度 N × 熟练度缺口 G（各 1–3 分）+ 硬规则
并告诉员工"为什么触发、还差多少能降档"
        ↓
 ┌────────────┬──────────────┬─────────────────────┬──────────────────────────┐
免答辩 S≤3      轻量 4–8        标准 9–17               完整 18–27
正常提交        1 道题          Decision Defense         Decision Defense
（5% 随机抽查）  Web 快速作答    2–3 道题，2–5 分钟        + senior 必看审核摘要
                 └──────────────┴──────────┬──────────┘
                                           ↓
               Decision Defense：① 解释决策 ② 选择证据 ③ 应对一个条件变化
               （③ 先预测，再由测试 / 沙箱揭晓）
                                           ↓
               系统运行测试，生成审核摘要（= PR 描述 / 决策记录）
                                           ↓
              ┌────────────────────────────┴────────────────────────────┐
            通过                                                第一次未通过（等级不变）
              │                                                         │
   保留正常审核并提供证据（见 4.4）                   缺口报告 → 本人学习 → 第二次答辩
   更新该项能力记录 → 下次更可能降档                     │ 通过 → 同左      │ 第二次仍未通过
                                                                        ↓
                                            该概念熟练度 −1 级（练习更频繁）
                                            具体风险点（题目、原话、代码行、录音片段）交 senior
                                            senior：写一句纠正（回到本人能力记录）
                                                    + 决定结对修改 / 担保放行 / 打回

后台循环：间隔复查（到期的概念加进下次答辩）· 能力画像 · 理解负债地图 · 事故回放（路线图）
```

### 4.2 各环节细节

**① 读入（Ingest）**
- 产出本身：代码 diff、决策文档、表格或模型。
- 上下文：工单或需求描述。
- 可选：与 AI 的对话记录，用来判断哪些部分是 AI 写的，重点追问。

**② 能力分类（Capability profile）**
- 一个任务可以同时属于多种能力类型，并按权重分配，例如"构建 0.6 + 决策 0.4"。
- 分类结果决定每种能力分到几道题。

**③ 生成追问（Question planner）**
- 每道题带三个属性：考察的能力类型、追问招式、锚点（对应产出里的哪一行、哪个结论）。
- **可执行产出**：分别保留行为 oracle（代码实际输出）与业务 oracle（独立需求/参考实现）。两者不一致是业务缺陷，不直接等于预测者不懂。本次仅执行审核过的固定函数，不执行上传或模型生成代码。
- 不可执行的产出（决策、写作）：用逻辑闭环清单和评分细则打分（见第 5 节）。
- 题量按档位定（v3）：轻量 1 题；标准和完整 2–3 题，控制在 2–5 分钟。每题最多追问 1 次。

**④ 答辩：Decision Defense（Interview agent）**
- **三类题（v3）**：任何任务都被当成一组决策来答辩，代码任务也一样（例如"为什么在这一步舍入"）。
  1. **解释决策**（必有）："你为什么这样处理 X？"员工用自己的话回答。
  2. **选择证据**（必有）：系统列出 4–6 条候选证据（测试用例、日志、代码行、文档或监管条款），其中混入无关或不支持结论的。员工点选能支持自己结论的 1–2 条，并说一句为什么。好处：不依赖口才和英语；有标准答案，可以自动判分；也能看出这个人有没有真看过测试。
  3. **应对一个条件变化**（标准档和完整档必有）：条件变了（例如币种换成 JPY），**先写预测和信心，再由测试或沙箱揭晓**。
  - 轻量档只出 1 题：可执行的产出优先出第 3 类，否则出第 2 类。
- **先预测，再揭晓（v2 核心交互）**：预测题和反事实题一律是"你先说结果（加一个信心值），再点运行"。沙箱跑出真实结果后，和你的预测并排显示。这里仅判行为预测；随后对照独立业务 contract。运行结果不是业务真值。
- **有边界的 AI 访谈（v4.2，本次 demo 必做）**：三项客观答案锁定后、揭晓前，模型根据本题上下文和学员的选择提 1 个解释性问题，根据回答最多追问 1 次。一次一问、追问上限、泄题过滤、失败回退到模板问题都在服务器代码里强制执行；模型不打分、不改判分规则。规格见 [Demo Runbook](Demo-Runbook) 9.2。
- 文字、语音、语音加录像都可以作答，地位相同。**状态（v4.2）：语音、录像和按时间戳回放为本次 demo 必做；摄像头默认关闭，由学员选择开启。** 演示模式保留音视频，供 senior 回放；实验模式协议不变，不加入音视频。设计要点：
  - STT（语音转文字）：按住说话 → 浏览器 `MediaRecorder` 录音 → 后端**本地** faster-whisper 转写（音频不交给第三方；用 `initial_prompt` 提示 JPY、KWD、ISO 4217 等专有词）。不用 Chrome 默认的 Web Speech，因为它会把音频发到云端。
  - TTS（文字转语音）：只使用浏览器的**本地声音**（`SpeechSynthesisVoice.localService`），或客户批准的 TTS；否则不朗读。浏览器的远程声音会把问题文本发给第三方，问题文本本身也属于敏感数据。**问题文字始终显示在屏幕上**。
  - **一次只问一个问题，在代码里强制检查**，不只靠 prompt（NYU 语音口试研究的教训）。
- **自适应**：回答太浅就往下追一层（v3 起每题最多追 1 次，保证 2–5 分钟）；回答已经很深就跳到下一题。
- 练习阶段给具体反馈，测评阶段双方统一不揭晓。信心值单独记录，不替代正确性评分。
- 每题请作答者报一个信心值（低/中/高），用来做校准。

**⑤ 评分（Grader）**
- **客观三项（Behavior / Requirement / Evidence）由确定性代码评分**，不经过模型。
- 解释部分（Reasoning）目前由不知道分组的人工评审。以后如果用模型**辅助**起草 Reasoning 评审，它的 prompt 与访谈模型分开，每条意见须引用作答原文，并标注"AI draft"，由人确认；模型不单独决定分数。
- 具体规则见第 5 节。

**⑥ 输出**
- **给个人**：理解缺口报告（哪里没懂，指向产出里的具体位置），加上能力画像的变化，以及待复查的缺口列表。
- **给 senior**：需要复核的片段（带录音时间戳），见 4.5。
- **给团队（路线图）**：审核摘要。AI 本来就能写 PR 描述，所以这里的价值不是"省掉写描述"，而是摘要里带着作答者本人的判断、所选证据和三项评分。
- **给组织**：理解负债地图，显示哪些模块、哪些决策目前没有人能讲清；以及团队层面的能力分布。

### 4.3 触发策略（路线图，非当前切片；能力阈值仍待校准）

团队的原始想法：任务简单、风险低、员工熟练，就省略答辩；任务大而复杂、风险高、员工不熟练，就触发答辩。v3 把它做成一套**能自动计算、能向员工解释**的规则。

**第 0 步：豁免（不计分）**
先检查高风险硬规则，再决定豁免；锁文件、依赖升级或文档后缀不能绕过风险。此规则引擎属于后续完整产品，不是当前切片已实现项。

**第 1 步：三个因素，各 1–3 分，系统自动算，并附上理由**

| 因素 | 1 分 | 2 分 | 3 分 | 数据来源 |
|---|---|---|---|---|
| **风险 R**：错了代价多大 | 内部工具、文案；有功能开关可以随时关掉 | 一般业务逻辑；公开接口变更；跨多个模块 | **资金流**（汇率、手续费、清结算、账本）；鉴权和权限；个人信息；合规规则；不可逆的数据迁移 | 团队配置的**风险地图**（目录或文件 → 等级，写法类似 CODEOWNERS）；变更范围；改动行有没有测试覆盖 |
| **新颖度 N**：对这个人、这份代码有多新 | 这个人改过这个模块，同类改动通过过答辩 | 模块熟、改法新，或者反过来 | 第一次碰这个模块；引入新依赖、新外部接口、新写法 | git 历史；能力记录 |
| **熟练度缺口 G**：熟练度反过来算 | 该概念熟练度 3 级（见 4.4） | 该概念熟练度 2 级 | 该概念熟练度 0 或 1 级（没有记录、最近没通过，或第二次失败后） | 答辩记录。**按领域分开算**；太久没有新记录会自动降一级 |

G 按领域算的原因：前端老手第一次改清结算代码，在支付领域仍然按新手处理。

**第 2 步：分数 S = R × N × G（1–27），分四档**

| S | 档位 | 做什么 | 时间 |
|---|---|---|---|
| 1–3 | **免答辩** | 正常提交；其中约 5% 随机抽一道轻量题（防止钻空子，也用来校准评分） | 0 |
| 4–8 | **轻量** | 1 道题；从 PR check 或 Slack 提醒点链接进入 Web 作答（不在评论或 Slack 里作答） | 约 1 分钟 |
| 9–17 | **标准** | Decision Defense，2–3 道题 | 2–5 分钟 |
| 18–27 | **完整** | 标准 + senior **无论通过与否**都看一眼审核摘要 | 2–5 分钟，senior 另加 1–2 分钟 |

用乘法而不是加法：任何一个因素很低都会把分数拉下来（熟练员工做低风险的熟悉改动几乎不会被打扰）；三个都高时分数急剧上升。

| 例子 | R × N × G | S | 档位 |
|---|---|---|---|
| 熟练员工改内部工具文案 | 1 × 1 × 1 | 1 | 免答辩 |
| 熟练员工改自己熟悉的手续费逻辑 | 3 × 1 × 1 | 3 | 分数是免答辩，但硬规则要求至少**轻量**（见下） |
| 中等熟练员工用新写法改一般业务 | 2 × 2 × 2 | 8 | 轻量 |
| 前端老手第一次改清结算 | 3 × 3 × 3 | 27 | 完整 |
| Mia（入职 4 个月）第一次改手续费函数 | 3 × 3 × 3 | 27 | 完整 |

**第 3 步：硬规则（覆盖分数）**
- **R = 3**（资金流、安全、不可逆）：至少轻量。它既是检查，也是审计证据。
- **有到期的间隔复查概念**：在本次答辩里加 1 题；本次免答辩时，单独推 1 道轻量题。
- **团队手动指定**：例如上线前夜，某些改动一律要答辩。
- **防止拆分规避**：把大改动拆成很多小 PR 来压低分数？R 和 N 按这个人最近几天在同一模块的**累计改动**计算。

**第 4 步：对员工透明**
触发时告诉员工原因，以及离降档还差多少。例如："本次触发：settlement/ 属于高风险路径（R3）；你第一次改这个模块（N3）；你在'构建 · 支付'上还没有记录（G3）。后续需在独立任务上补充迁移证据；何时降档须经试点校准。"这样"懂 = 更快"是看得见的，捷径的代价也看得见。

**刻意不放进公式的：AI 写了多少。** 检测不可靠，还会鼓励员工隐瞒自己用了 AI；题目也明确不要"少用 AI"。我们只看风险、新颖度和这个人是否已经证明过自己懂。

**非代码任务（例如 AML 告警）同样适用：** R 看金额、客户风险等级、是否涉及上报期限；N 看这个人有没有处理过这种类型（typology）；G 看他在"审核 · 合规"上的记录。

### 4.4 结果处理（v3）

**通过：更新本次证据，保留正常代码审核**
- 理解题通过不能证明整个 PR 正确；R1–R3 都不因此自动取消审核。
- 摘要能否节省 reviewer 时间须经试点验证。
- 轻量题只更新直接测到的维度，不推断整项 L3/L4 能力。

**未通过：两次答辩机会（v3.1）**
1. **第一次未通过：等级不变。** 拿到缺口报告（哪道题、哪句回答、对应哪行代码），去学习、搞懂（查文档、问 AI、问同事都可以），然后在**同概念的新任务**上进行第二次答辩（原题重答不算）。
2. **第二次通过**：按上面"通过"的规则处理，该概念熟练度 +1。
3. **第二次仍未通过：该概念熟练度 −1 级**（规则见下方"概念熟练度等级"），同类改动下次更容易被触发、档位更高。同时把**具体风险点**交给 senior，包括题目、作答原话、对应代码行和录音片段（4.5）。senior 做两件事：
   - 写一句纠正，回到本人的缺口报告和能力记录，形成学习闭环；
   - 决定下一步：结对修改、senior 担保放行，或者打回。
4. 完整档另有一条：无论通过与否，senior 都会看一眼审核摘要（4.3）。
5. 作答者可以对评分（包括降级）提出申诉，由人工复核。

**为什么给两次机会、第二次才降级：** 第一次失败正是题目要的"做砸了、被纠正"，不应受罚，否则员工会回避有难度的任务；拿到报告后仍然没搞懂，不一定是走了捷径，也可能是知识基础不足，说明**需要更多练习或人工支持**：所以第二次失败会把这个概念的练习安排得更频繁，并交给 senior。也不一失败就直接交给 senior，否则 senior 会变成瓶颈，而员工也跳过了"自己搞懂"这一步。

**概念熟练度等级（v4.3，本次 demo 必做）**

v3.1 的"扣分"落实为**每个概念一个 0–3 级的熟练度等级**。不设总分，也没有跨概念的排名。

| 等级 | 含义 | 对应 G | 额外效果 |
|---|---|---|---|
| 0 | 需要更多练习或人工支持（第二次失败后） | G3 | 同类改动**至少标准档**；复查提前安排（产品里例如 2 天内，demo 里立即出现下一题） |
| 1 | 未证明（新概念的起点） | G3 | — |
| 2 | 有一次新任务上的迁移证据 | G2 | — |
| 3 | 多次迁移证据，且近期 | G1 | 长期没有新证据会降回 2 级（沿用 4.3 的过期降级） |

| 事件 | 等级变化 |
|---|---|
| 第一次未通过 | **不变**（不罚） |
| 在**同概念的新任务**上复查通过 | +1，最高 3 |
| 复查仍未通过，即"第二次失败" | **−1**，最低 0；同时交给 senior |
| 原题重答 | 不变，也不能关闭 Gap |
| 申诉成立 | 人工撤销这次降级 |

- "第二次答辩"就是**同概念的新任务复查**，沿用 v4 的 Gap 机制。
- **可见性**：本人能看到每个概念的等级和每次变化的原因；**该 PR 被指派的 reviewer 或 senior** 在复核时可以看到与这次复核**相关的概念**的等级和变化原因，看不到其他概念。负责人只看团队汇总，例如各等级的人数分布，看不到个人等级。**不用于绩效排名**，与 [Product Architecture](Product-Architecture) 第 5.3 节一致。
- **下一次同类改动的预计档位** = R × N × G（按当前等级），在结果页显示，让"懂 = 更快"看得见。

**Judgment Score（v4.4）：衡量"用 AI 工作时，自己的判断是否在变强"**

AI 完成工作后，人要贡献的是判断：看懂它在做什么（Behavior）、判断是否符合业务规则（Requirement）、拿出证据（Evidence）。Judgment Score 把这三项在**没见过的新任务**上的表现汇总成一个 0–100 的读数。

| 设计点 | 规则 |
|---|---|
| 计分单位 | 只算**新任务上的第一次作答**。重答、原题重放、实验模式的作答都不算 |
| 单次得分 | 三项里答对的项数 ÷ 3 |
| 加权 | 按该任务的风险 R（1–3）加权 |
| 汇总 | 最近 10 次合格作答的加权平均 × 100；少于 5 次时显示"证据不足（n/5）" |
| 信心校准 | 单独显示最近 10 次里"高信心却答错"的比例，不混入总分 |
| 趋势 | 每次合格作答后记录一个点，画成本人的成长曲线；首页的对比对象是"4 周前的你"，不是别人 |
| 难度校正 | 路线图：数据足够后按题目难度校正（类似国际象棋等级分：答对难题加得多）。黑客松版本不做 |

- **和熟练度等级的分工**：熟练度等级按概念算，决定下次练什么、多频繁；Judgment Score 是总读数，只用来看趋势，**不触发任何东西**。
- **可见性**：每个人只能看到**自己**的分数和趋势图。被指派的 reviewer 看的是相关概念的等级，不看分数。负责人只看团队汇总，例如团队中位数的变化和分布，看不到任何个人的分数或曲线。**不用于绩效排名**；路线图中的 Understanding Passport 如果使用它，由员工本人决定是否分享。
- **分数本身需要验证**：它与人工盲评的一致性要在试点里检查；与返工率、事故率的关系需要长期数据，目前不宣称。实验的主指标"迁移两题客观分 0–6"就是这个分数在小组层面的版本，所以真人实验也能小范围检验它的区分度。


### 4.5 循环 A：senior 纠正（v4.2：本次 demo 做最小版；"30 秒"仍是待测目标）

- 缺口报告同时推给指定的 senior。AI 在每个缺口上标出**作答原文和录音时间戳**，senior 点一下就跳到那一段（Whisper 自带分段时间戳）。
- senior 写一句纠正或补充，例如"舍入位数要按币种查 ISO 4217，不能写死"。这句话：
  - 进入作答者的缺口报告和能力画像；
  - 沉淀进该领域的题库，下次 Planner 出题时可以用上。
- 这补上了题目里的 "someone correcting them"，实际占用多少 senior 时间仍需计时，不能先当成已证实的节省。
- **录音和录像的定位：** 只作为给人看的证据，不进入 AI 评分。senior 只在四种情况下能打开：重答仍未通过、完整档、作答者申诉、随机抽样做评分校准。每次查看都记日志，作答者本人能看到。录像默认关闭（见第 8 节隐私一行）。

### 4.6 循环 B：真实跨任务复查（v4 本地切片）

- Gap 状态：open → awaiting_transfer → closed。保存 concept、原任务及 artifact hash、错误维度、纠正、时间和新任务证据。
- 数据持久化至 SQLite，刷新/重启后保留；原题重答不能关闭 Gap。
- 记录纠正后，必须在同概念、不同 artifact 上三项客观维度都正确；失败则保持/重新打开。
- 当前 demo 为 JPY → KWD → BHD 的即时迁移；不伪装成已经过数日。此处纠正记录是学习者反思，不是 senior 评价。
- 真人实验独立设置至少 24 小时后的保持测评，服务器检查到期时间；立即测评与保持分别报告。
- 运行、证据与限制见 [Learning Validation](Learning-Validation)。

### 4.7 循环 D：事故回放（路线图，不在黑客松实现）

- 线上出事时，调出相关改动的答辩记录：当时谁答了什么、哪里答对了、哪里没问到。
- 事故本身变成一道答辩题，推给团队里所有碰过这个模块的人。

---

## 5. 能力 × 追问矩阵与评分

### 5.1 追问招式（通用）

| 招式 | 问法示例 |
|---|---|
| 复述 Walkthrough | 从输入到输出，端到端讲一遍 |
| 为什么 Justify | 为什么这样做？依据是什么？ |
| 反事实 Counterfactual | 如果 X 变了，结果会怎样？ |
| 消融 Ablation | 把这一段删掉，会发生什么？ |
| 预测 Predict | 给这个新输入，输出是什么？（可以执行验证） |
| 反驳 Challenge | AI 站在对立面："我认为方案 B 更好，因为……"你怎么回应？ |
| 迁移 Transfer | 换一个场景（另一种货币、另一类客户），还成立吗？ |

### 5.2 按能力类型的追问重点

| 能力 | 核心考察 | 典型追问 |
|---|---|---|
| **决策** | 判断依据 + 逻辑闭环 | 目标和约束是什么？考虑过哪些方案，为什么否掉？什么证据出现会让你改主意？错了最先在哪暴露？怎么回滚或止损？ |
| **构建/实现** | 端到端理解 | 数据怎么流动？删掉第 X 行会怎样？给这个输入输出是什么？边界条件在哪？ |
| **调试/诊断** | 根因 vs 症状 | 这是根因还是症状？怎么验证你的假设？日志如果是另一个样子，你下一步查什么？ |
| **分析/建模** | 假设与敏感性 | 最关键的假设是什么？哪个输入变 10% 影响最大？这个量级合理吗？ |
| **审核/合规** | 风险识别 | 为什么放行或拦截？看到了哪条风险信号？还缺什么信息？ |
| **写作/沟通** | 核心论点 | 用一句话说出结论。受众是谁？删掉哪段损失最小？对方最强的反驳是什么？ |

### 5.3 三维客观评分与独立人工评分（v4）

| 维度 | 判断问题 | 标准答案来源 | 分值 |
|---|---|---|---|
| Behavior | 当前代码实际输出什么？ | 可信 fixture 的真实计算 | 0/1 |
| Requirement | 输出符合明确业务规则吗？ | 独立 contract 和另一算法实现的参考结果 | 0/1 |
| Evidence | 哪条测试直接支持结论？ | 预审的证据与目标场景对应关系 | 0/1 |
| Reasoning | 规则和证据如何推出结论？ | 不知分组/机器分数的 mentor | 0–2，单独报告 |

JPY 示例：代码输出 119928.09，业务要求 119928。预测前者应拿 Behavior 分；仍认为符合规则则 Requirement 不得分。预测业务期望值不等于读懂了错误实现。
Gap 关闭线是不同 artifact 上客观三项全对，仅表示该概念的即时迁移证据。人工解释仍标 human_review_pending；不换算成专家能力或生产合并许可。

合成 contract v1：固定手续费以 AUD 计，先扣费后换汇；Decimal 运算；仅最终金额按目标小数位 HALF_UP 舍入。这不是对所有真实 Airwallex 业务规则的声明。

### 5.4 决策类的逻辑闭环清单（7 项）

1. 目标
2. 约束
3. 备选方案
4. 取舍理由
5. 证据
6. 证伪条件（什么情况下我会改主意）
7. 回滚或止损

评分器逐项判断是否具备，并检查各项之间能否串成链：结论要能由证据推出，证伪条件要和证据对应。

### 5.5 其他信号
- **一致性**：前后回答是否自相矛盾。
- **信心校准**：高信心却答错，会单独标出来。这类人最危险，也最需要被纠正。
- **不评什么（v2）**：不从表情、语气、语速推断"自信、紧张、是否说谎"，也不评口音和流利度。只评内容。原因：欧盟 AI Act 第 5(1)(f) 条已禁止在职场和教育场景用 AI 从面部或声音推断情绪；而且按表现评分会偏向口才好、英语好的人，违背第 3 节的承诺。

---

## 6. AI 使用与测量边界

当前切片不宣称防代答。产出锚定、反事实和复查可以增加测量信息，但都不能保证答案由本人独立生成。

真人协议中，两组练习均允许 AI；短测评统一不实时使用 AI，但可查同样的业务规则、使用计算器或本地执行。主持人说明这是测量个人迁移，不是倡导工作中少用 AI。参与者可勾选协议偏离，报告保留这类记录并由研究者解释。

当前公开仓库里的固定任务适合主持的小试验，不适合高风险考试；不以匿名分数做人员排名或真实 PR 放行决策。

---

## 7. 学习科学依据

- **自我解释效应（self-explanation effect）**：让学习者解释给自己或别人听，能显著提升理解（Chi et al., 1989）。
- **检索练习或测试效应（testing effect）**：被提问、需要主动回忆，比重读更能巩固记忆（Roediger & Karpicke, 2006）。
- **SOLO 理解层级**：从复述到迁移，用于给理解深度定级（Biggs & Collis, 1982）。
- **间隔效应（spacing effect，v2）**：同样的练习量，分散在不同时间比集中在一次记得更牢（Cepeda et al., 2006 元分析）。对应循环 B。
- **高信心错误的纠正效应（hypercorrection effect，v2）**：人们以高信心答错、随后被纠正的内容，反而更容易记住（Butterfield & Metcalfe, 2001）。对应"先报信心、先预测、再揭晓"。
- **AI 语音口试的可行性和坑（v2）**：NYU 的研究用 AI 给 36 名本科生做语音口试，每人成本约 0.42 美元；三家模型讨论后评分一致性 α=0.86。但 83% 的学生觉得压力比笔试大，国际学生反映限时下表达困难，一次问多个问题负担过重（Ipeirotis & Rizakos, 2026）。所以我们让文字和语音地位相同，一次只问一个问题。
- **高校已经在往口试走**：悉尼大学的 "two-lane approach" 把口试这类有监督的评估列为 secure lane；TEQSA 的 *Assessment reform for the age of artificial intelligence*（2023）也建议在课程层面设置能确认"学生真的学会"的评估。
- Viva 相当于把高校正在采用的做法，搬进职场的日常交付流程。

---

## 8. 技术架构（v4 当前实现）

| 层 | 当前实现 | 边界 |
|---|---|---|
| 前端 | 静态 HTML/CSS/JavaScript | 文字版 demo、实验、反馈、复查、恢复/删除会话 |
| 服务 | FastAPI / Uvicorn | 本地 127.0.0.1；提交、服务器计时与阶段控制 |
| 评分 | Python Decimal，两个独立算法 | 不调用 LLM；行为、业务、证据分别评分 |
| 存储 | SQLite | studies、sessions、attempts、events；Gap 持久化 |
| 实验工具 | CLI | 平衡随机分组、盲评 CSV、匿名结果报告；无公开管理 API |
| 验证 | unittest + Chrome / Playwright | oracle、状态机、时间、隔离、持久化和浏览器流程 |

不接真实 GitHub PR、不运行不可信代码、不收客户数据。**周三必做（尚未实现）**：有边界的 AI 访谈、语音与录像加时间戳回放、senior 复核视图与纠正（见 [Demo Runbook](Demo-Runbook) 第 9 节）。从真实 PR 出题、通用沙箱、风险引擎、GitHub App、SSO、多领域评分为后续产品范围。

**完整产品形态与数据流**见 [Product Architecture](Product-Architecture)：核心是 Web 工作台，GitHub App、Slack 和 MCP server 是入口；出题时 LLM 只提议，行为 oracle 和业务 oracle 在客户自己的 CI runner 里验证；当前 `viva/tasks.py` 即一个单概念的"概念包"。

---

## 9. Demo 脚本（约 3 分钟，放在完整 7 分钟展示内）

> v4.2：下面是**当前代码**能跑的文字版主线。实现 AI 访谈、音视频和 senior 纠正并通过验收后，主线换成 [Demo Runbook](Demo-Runbook) 9.5（约 3 分 30 秒）；下面这一版作为回退。

1. 明确 JPY 工单的金额、固定费、汇率、目标小数位和舍入规则。
2. 预测实际输出 119928.09，但误判符合规则并选择仅覆盖 USD 的测试。
3. 展示真实输出与独立业务要求 119928；Behavior 正确，另两项需复查，Gap 为 open。
4. 保存纠正/反思后进入新的 KWD 任务；Gap 为 awaiting_transfer。
5. 在新 artifact 上三项答对，Gap 关闭；刷新后记录仍在。
6. 展示公平实验入口：正常自查对照、同材料/同时间、陌生任务、24 小时返回、盲评与完整耗时。

功能 demo 和自动模拟都不能当作真人学习效果。AML 和模拟能力增长仪表盘不占当前主线。

---

## 10. 公平小实验（套件已备，真人数据待招募）

完整协议与运行命令见 [Learning Validation](Learning-Validation)。

**证据范围（v4.2）：** 实验不加入 AI 访谈和音视频，所以它验证的是"预测 → 反馈 → 迁移"这套学习机制，不能直接证明 AI 访谈、录像或 senior 纠正本身有效。汇报时按这个范围讲。

- 8 或 12 名同意参与者；4 人区组平衡 A/B 和两套任务形式。不把对照组要求成故意粗心。
- A：正常 AI 辅助自查，自由看同样的代码、contract、测试和参考解释，写普通 review note。
- B：相同材料与时间；先承诺预测，再看反馈并写反思。
- baseline 后有同样的 6 分钟练习窗口，然后做两个未见迁移任务；正确和错误实现均有，避免总选 bug。
- 各测评任务 4 分钟上限；允许参考、计算器/本地执行，不实时用 AI。协议偏离、中断、超时记录，不静默删数据。
- 至少 24 小时后做新的保持任务；两组测评反馈同样延迟。
- 主指标：迁移两题客观分 0–6；同时报告 baseline 0–3、标准化变化和逐人数据。盲评 Reasoning 单独报告。
- 成本：首题至即时测评完成的 wall time，含练习、反馈、等待、重试；人工 review_seconds 单列，完整时合计成人时。超时、缺失、退出如实报告。
- n=0 时均值为 null；合成 QA 标 SYNTHETIC，不推导学习效果。小样本只作探索，不宣称长期专业能力、事故减少或商业 ROI。

---

## 11. 时间线与分工（按官方 briefing 修正）

| 截止/时间 | 工作 |
|---|---|
| 周三 30 Sep 12:30 | Pre-screen：Slide 1 概览；Slide 2 Tech & Progress（技术、已完成项、Day 3 MVP）；Slide 3 可选流程/UI。竞品图不能挤掉必需项 |
| 周三允许的开发/验证时间 | 核心功能、招募同意、首轮 baseline/练习/迁移 |
| 周四 1 Oct 上午 | 必要复测、盲评、到期的保持测评、封版 |
| **保持测评的间隔（v4.1）** | 默认 24 小时要求首轮在**周三 11:00 前**完成，才能赶上周四 12:00 截止，和预筛冲突。若首轮在周三下午进行，改用 16 小时间隔：例如周三 15:00–18:00 首轮 → 周四 07:00–10:00 保持测评 → 11:30 前出报告。**需要先改代码**：`viva/cli.py` 对真人 study 强制 `delay_seconds ≥ 86400`，要加一个显式参数（例如 `--overnight`，允许 ≥ 57600 秒，并把实际间隔写进报告）；不能用 `--synthetic` 绕过，否则真人数据会被标成合成数据。报告里写明实际间隔，不称作"24 小时保持" |
| **周四 1 Oct 12:00** | **最终提交**；不再把开发或结果入 slides 排在下午 |
| 周四 13:30 起 | 7 分钟展示 + 3 分钟 Q&A |

briefing 预筛正文将 30 Sep 误写 Tuesday；日期和日程对应周三。若主办方另发正式更新，以最新通知为准。
优先级：评分 contract → 真实 Gap 复查（已完成）→ **周三并行三条线：AI 访谈 / 音视频与回放 / senior 复核与纠正**（周三晚按 Runbook 9.6 验收）→ 实验与盲评 → 录备用视频、封版。AML、经理仪表盘、Passport 留在路线图。
建议角色：实现验证、标准答案审核、实验主持、盲评 mentor、pitch；尚无真人招募或 mentor 评分记录。

---

## 12. 规模化与愿景（回应"能否走出墨尔本"）

- **不依赖本地**：纯软件，接入的是全球通用的开发和工作工具（GitHub、Jira、Slack）；支持多语言答辩，适合跨国和移民员工众多的团队。
- **产品形态（v4.1）**：Web 工作台 + GitHub App（主入口）+ Slack + MCP server（在员工用的 AI 编码工具里查看缺口、申请练习，但不提供作答通道）。三种部署方式（区域 SaaS、客户自己的云、完全私有）见 [Product Architecture](Product-Architecture)。
- **领域包（domain packs）**：能力 × 追问矩阵可以按行业扩展，例如支付工程、合规运营、数据分析、法律起草、咨询建模。跨行业需要重建业务 oracle、领域内容和评分校准，不能只换 prompt。
- **路线图：**
  - Phase 0（黑客松）：一个支付概念、多个不同任务、真实复查与实验套件。
  - Phase 1：做成 GitHub App，在一个团队试点，作为 PR status check。
  - Phase 2：领域包 + 经理仪表盘 + 可导出的审计证据（面向受监管行业）+ **事故回放**（循环 D）。
  - Phase 3：**Understanding Passport**。答辩记录沉淀成可验证、可以带走的能力证明，让雇主重新敢招新人，回应题目里"公司不招毕业生就能省工资"那一环。
  - 并行：高校版，作为口试式评估工具。
- **5 年后的逻辑**：AI 做的越多，没人懂的产出就越多，理解负债越积越大。Viva 的价值随 AI 变强而**上升**，就像财务越复杂，审计越重要。
- **商业模式**：团队按席位收费的 SaaS；合规版（导出审计证据）；高校授权。

---

## 13. 评委问答（v4 口径）

1. **Does it improve learning?** — We have a runnable controlled pilot, not completed human results. Normal self-review is compared with structured prediction and feedback, followed by unseen-task transfer and delayed retention.
2. **Why trust grading?** — Actual behavior and the independent business contract are separate. Predicting buggy output correctly earns behavior credit; judgment and evidence are scored separately. Reasoning awaits blinded human review.
3. **More friction?** — We measure participant wall time, retries, interruptions and reviewer time. Net time savings are not yet established.
4. **Can people use AI?** — Both arms may use AI during work and practice. Short assessments use the same references without live AI; deviations are disclosed. This is measurement, not a general AI ban or cheat-proof claim.
5. **What is new?** — Competitors already have risk-based quizzes and feedback. We test persistent concept gaps, new-artifact retesting and transfer evidence against the time cost.
6. **What is implemented?** — Deterministic three-dimensional grading, independent oracle fixtures, persistent gaps, different-task review, allocation/timing, blinded exports and reports. No generic sandbox, PR gate or LLM grader is claimed.
7. **Does passing replace review?** — No. Bounded understanding evidence does not establish production correctness.
8. **What is simulated?** — Payment tasks are synthetic. Automated participants are software QA. Demo transfer is immediate; retention needs a genuinely delayed session.
9. **Why buy it?** — Better onboarding judgment at acceptable cost is a hypothesis requiring user interviews and a team pilot.
10. **Where is the AI?** (v4.2) — The model runs the interview: after the objective answers are locked, it asks a question grounded in the task and the learner's choices, and follows up once based on what they said. In the product it also drafts practice from the real diff. It cannot change how answers are graded — behaviour comes from running the code, the requirement from an independent reference. Question quality still needs checking, so we filter leaks, fall back to template questions, and let learners flag bad questions.
11. **Does our code leave our infrastructure?** (v4.2) — Only if you allow it. Extraction and execution run in your own CI runner, and a per-repository egress policy decides whether a snippet may go to an external model at all; redaction is an extra layer, not the permission. With the customer-cloud or fully private deployment, the model, database, transcripts and recordings all stay in your environment. The GitHub App doesn't request repository contents access and doesn't call the diff endpoints, though its pull-request permission could technically read diffs — you can verify its calls in GitHub's audit log.
12. **How do you know someone is actually getting better?** (v4.4) — The Judgment Score: on tasks they have never seen, how often they correctly read what the AI-built code does, judge it against the business rule, and pick the evidence — risk-weighted, first attempts only, trended against their own past. It's for the learner, not for ranking. Whether it tracks real-world outcomes is something a team pilot has to show; today we can only check it against blinded human review.

---

## 14. 决定与待办

- [x] 后续文档直接在 Wiki 更新，以 .wiki.git commit/history 管理；旧 plan 分支留作历史。
- [x] 本次完成三维评分、跨任务复查、可运行实验套件；验收见 [Learning Validation](Learning-Validation)。
- [x] 用户确认尚无参与者：先交付套件，不填造真人学习结果。
- [ ] 招募 8 或 12 人与盲评 mentor，安排首轮和至少 24 小时后的返回。
- [ ] **命名：预筛前必须定**（明天 12:30 的 slides 要用）。同名 Viva 是否改名。
- [x] **v4.2 锁定**：语音、录像（摄像头由学员选择开启）、时间戳回放、有边界的 AI 访谈、senior 纠正关联 Gap，均为本次 demo 必做；验收以 [Demo Runbook](Demo-Runbook) 9.6 为准。
- [x] 所有正式作答在 Web；GitHub、Slack、MCP 只是入口（[Product Architecture](Product-Architecture) 第 3 节）。
- [ ] 三条开发线的负责人：AI 访谈 / 音视频与回放 / senior 复核与纠正。
- [x] **Judgment Score（v4.4 定）**：名称用 Judgment Score（不用 "ability score"，因为它只衡量对 AI 产出的判断，不是整体能力）；每个人看到自己的趋势图；demo 另加标注 SYNTHETIC 的历史趋势图（[Demo Runbook](Demo-Runbook) 9.9）。
- [x] **第二次未通过的扣分规则（v4.3 定）**：按概念 0–3 级熟练度，第二次失败 −1、新任务复查通过 +1，直接决定 G；本人及被指派的 reviewer 可查看相关概念等级，负责人只看汇总，不用于绩效；"第二次答辩"＝同概念新任务复查；demo 实现完整逻辑（4.4、[Demo Runbook](Demo-Runbook) 9.8）。
- [ ] 保持测评间隔：首轮能否在周三 11:00 前完成？否则按第 11 节改用 16 小时。
- [ ] 后续多领域、风险触发、GitHub 集成由团队决定；产品形态以 [Product Architecture](Product-Architecture) 为准。

## 参考
- Stanford Digital Economy Lab, *Canaries in the Coal Mine?* August 2026 update — https://digitaleconomy.stanford.edu/news/canariesaug26/
- University of Sydney, two-lane approach — https://educational-innovation.sydney.edu.au/teaching@sydney/frequently-asked-questions-about-the-two-lane-approach-to-assessment-in-the-age-of-ai/
- TEQSA, *Assessment reform for the age of artificial intelligence* (2023) — https://www.teqsa.gov.au/guides-resources/resources/corporate-publications/assessment-reform-age-artificial-intelligence
- Chi, M. T. H. et al. (1989). Self-explanations: How students study and use examples in learning to solve problems. *Cognitive Science*.
- Roediger, H. L. & Karpicke, J. D. (2006). Test-enhanced learning. *Psychological Science*.
- Biggs, J. & Collis, K. (1982). *Evaluating the Quality of Learning: The SOLO Taxonomy*.
- Cepeda, N. J. et al. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*.
- Butterfield, B. & Metcalfe, J. (2001). Errors committed with high confidence are hypercorrected. *Journal of Experimental Psychology: Learning, Memory, and Cognition*.
- Ipeirotis, P. & Rizakos, K. (2026). Scalable and Personalized Oral Assessments Using Voice AI — https://arxiv.org/abs/2603.18221
- Addy Osmani, *Comprehension Debt: The Hidden Cost of AI-Generated Code* — https://addyosmani.com/blog/comprehension-debt/
- 竞品、语音、隐私调研：[Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy)
- 项目文档：[Problem Statements](Briefing-Problem-Statements)、[Airwallex Q&A](Briefing-Airwallex-QA)、[Judge Q&A](Briefing-Judge-QA)
