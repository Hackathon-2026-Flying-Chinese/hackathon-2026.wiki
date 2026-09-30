# Hackathon 2026 · Flying Chinese Wiki

FEIT Hackathon 2026 · Flying Chinese · Airwallex PS1 "Getting Good"

> **本 Wiki 是当前文档权威入口。** v1–v3 从 plan 分支迁入；v4 起直接维护 .wiki.git，每次变更提交 Git。不要再用旧 docs 覆盖 Wiki。源码、测试和依赖由代码仓库独立版本管理。

## 目录

按“要做什么”分五类；不确定从哪读，先读 Viva Plan。

### 1. 方案与产品（是什么）

| 页面 | 内容 |
|---|---|
| [Viva Plan](Viva-Plan) | **主方案（单一事实来源）**：问题、用户、流程、评分、demo、验证、分工、路线图、评委问答 |
| [Product Architecture](Product-Architecture) | 最终产品形态（Web 工作台 + GitHub / Slack / MCP 入口）、从内部代码生成题目的流水线、数据安全与部署方式 |

### 2. Demo 与执行（怎么做、怎么演）

| 页面 | 内容 |
|---|---|
| [Demo Build Plan](Demo-Build-Plan) | 到周四 13:30 的执行计划：接口先行、四条开发线、按小时时间表、验收对照、风险降级、已定事项 |
| [Demo Runbook](Demo-Runbook) | 完整演示步骤、可复制答案、逐步讲稿、实验主持与排错 |

### 3. 验证与实验（有没有效）

| 页面 | 内容 |
|---|---|
| [Learning Validation](Learning-Validation) | 当前评分、真实复查、实验协议、运行命令与验收证据 |

### 4. 调研（别人怎么做）

| 页面 | 内容 |
|---|---|
| [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy) | 竞品调研；STT 和 TTS 选型；摄像头与录音定位；数据安全设计 |

### 5. 比赛资料（Briefing 原始材料）

| 页面 | 内容 |
|---|---|
| [Problem Statements](Briefing-Problem-Statements) | 四个赞助方的题目摘要和 briefing 转写 |
| [Airwallex Q&A](Briefing-Airwallex-QA) | 与 Airwallex 讲者的答疑记录 |
| [Judge Q&A](Briefing-Judge-QA) | 与评委的答疑记录（赛制、评分偏好） |
| [problem-statements-handout.pdf](assets/problem-statements-handout.pdf) | 题目原件（PDF） |
| [airwallex-handout.jpg](assets/airwallex-handout.jpg) | Airwallex 题目原文截图 |

## 版本记录

| 版本 | Tag | 日期 | 变化 |
|---|---|---|---|
| v1 | `plan-v1` | 29 Sep 2026 上午 | 团队确定的基线方案：交付流程里的答辩关、能力 × 追问矩阵、沙箱反事实、SOLO 评分、demo 脚本、验证实验 |
| v2 | `plan-v2` | 29 Sep 2026 下午 | 竞品调研后重新定位为"练习引擎"：新增竞品与 2×2 定位；流程从直线改为四个循环（先预测再揭晓、senior 30 秒纠正、间隔复查、L 牌到 P 牌，事故回放放进路线图）；demo 脚本重写；补充语音、录音与数据安全；标出与 vivaproof "Viva" 的重名问题 |
| v3 | `plan-v3` | 29 Sep 2026 下午 | 采用团队提出的主干流程；触发改为"风险 × 新颖度 × 熟练度缺口"三因素评分加硬规则，分免答辩、轻量、标准、完整四档；答辩定名 Decision Defense，每次 2–3 题（解释决策、选择证据、应对一个条件变化）；通过后按风险分级减少人工审核；未通过先让本人重答一次，再把具体风险交给 senior；demo 重写 |
| v4 | Wiki Git history | 29 Sep 2026 | 独立业务 oracle、三维评分、真实跨任务 Gap、公平实验套件；真人结果未收集 |
| v4.1 | Wiki Git history | 29 Sep 2026 晚 | 新增 Product Architecture（产品形态、出题流水线、数据安全）；语音/录像规格与备用录屏；保持测评间隔按周四 12:00 截止调整；修正几处与实现不一致的描述 |
| v4.2 | Wiki Git history | 29 Sep 2026 晚 | 锁定 demo 必做范围：有边界的 AI 访谈、语音与录像加回放、senior 纠正关联 Gap；作答统一在 Web；补齐数据外发许可、三种部署下的数据位置、PR 版本绑定与访问控制、TTS 边界；修正评分器与 GitHub 权限的旧说法 |
| v4.3 | Wiki Git history | 29 Sep 2026 晚 | 合入 v3.1（两次答辩机会）并落实"扣分"为按概念 0–3 级熟练度（本人可见、不用于绩效，demo 实现完整逻辑）；统一 senior 复核时机（完整档例外）；AI 追问输入包含上一轮问答，一次一件事靠受限题型；senior 角色由服务器按 reviewer token 判定；写明实验的证据范围 |
| v4.4 | Wiki Git history | 29 Sep 2026 晚 | 新增 Judgment Score（新任务首次作答、三项客观结果、按风险加权、最近 10 次）与个人成长趋势图；本人可见、负责人只看汇总、不用于绩效；demo 加标注 SYNTHETIC 的历史趋势图，合成数据不入库 |

代码切片：[codex/viva-learning-validation](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/tree/codex/viva-learning-validation)；[CI 已通过](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601)。独立分支，未合并 main。

## 约定

- Wiki 每次变更有独立 commit；页面 History 可看历史。修改前 fetch 并检查工作区，使用 fast-forward-only 更新；正常 push，禁止 force push，保留他人改动。
- 在 Wiki checkout 使用 git log --oneline -- Viva-Plan.md、git show COMMIT:Viva-Plan.md、git diff OLD NEW -- Viva-Plan.md。历史 plan-v1 至 plan-v3 tag 留在原代码仓库，不冒充 Wiki tag。
- 提交信息写清变更目的；实现、自动测试、真人验证、发布和团队决定分别记录。
- 主方案见 [Viva Plan](Viva-Plan)，执行协议与证据见 [Learning Validation](Learning-Validation)。
- **不要把真实的私人数据、录音、API key 提交进仓库。** 实验录音只存在本地，活动结束后删除。
