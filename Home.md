# Hackathon 2026 · Flying Chinese Wiki

FEIT Hackathon 2026 · Flying Chinese · Airwallex PS1 "Getting Good"

> 本 wiki 同步自仓库 `plan` 分支的 `docs/` 目录。方案以仓库为准（版本通过 `plan-v*` tag 管理），wiki 用于方便浏览。

## 目录

| 页面 | 内容 |
|---|---|
| [Viva Plan](Viva-Plan) | **主方案（单一事实来源）**：问题、用户、流程、评分、demo、验证、分工、路线图、评委问答 |
| [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy) | 竞品调研；STT 和 TTS 选型；摄像头与录音定位；数据安全设计 |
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

## 约定

- **每个定稿版本打一个 tag**：`plan-v1`、`plan-v2`……查看某一版：`git show plan-v1:docs/plan/viva-plan.md`；对比两版：`git diff plan-v1 plan-v2 -- docs/plan/viva-plan.md`。
- **提交信息**用 `docs(plan): …`、`docs(research): …`、`docs(briefing): …` 开头，写清楚改了什么、为什么改。
- **团队拍板的事项**：在 `viva-plan.md` 第 14 节勾选，并在上面的版本记录里写一行。
- **不要把真实的私人数据、录音、API key 提交进仓库。** 实验录音只存在本地，活动结束后删除。
