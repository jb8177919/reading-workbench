# reading-workbench · 精读工作台数据仓库

仅本人使用的「精读工作台」云端数据仓库（公开仓库，匿名只读 raw，0 成本）。
与 `video-search-workbench`（视频检索台）**完全独立**，目录、数据、用途都不混用。

## 目录

| 路径 | 内容 |
| --- | --- |
| `data/records.json` | v4 学习记录：作答 `attempts`、错题错因、费曼复述各版本与评分、笔记/高亮、复习日志、设置（含每日目标 `settings.dailyGoal`）、当前书章与阅读进度 `library.readingPos/chapterPos`、错题本手动状态 `wrongbook`、AI 变式题 `extQuestions`、工作台内问答 `aiQA`（v4 可带 `parentNodeId/parentTitle/graphNodeId/angle/batchId/source`）、AI 点评 `aiReviews`、AI 学习分析 `aiReports` |
| `data/layout.json` | 面板布局（停靠/并排/上下分栏/合并/浮窗，v4 共 11 个面板，新增「知识画布」）与阅读偏好 |
| `data/graph/index.json` | **v4 知识画布图谱**：6 章 139 节点 / 142 条边（章 → 分支 → 知识点 + 10 条跨章关联 + 用户新钉的原文/题目/错题/问答/笔记/自由卡片）、AI 提议连线（`status:"proposed"` 虚线）、删除墓碑 `tombstones` 与画布设置 |
| `data/graph/threads/<qaId>.json` | 每个画布问答的回答线程（由随包教练写回，手机端与画布详情可直接读取） |
| `data/questions.json` | **56 道历史原题**：原顺序、原分组（6 组）、原答案状态；未公布答案的题不补答案 |
| `data/knowledge.json` | 每章思维导图、知识点（带原文锚点与证据层级）、跨章知识点串联 |

## 大文件策略（不用手动上传，数据保留全）

- GitHub 只存会变的小记录（records / layout / graph / questions / knowledge 等 JSON 文本），方便零成本同步。
- 大文件不经过 GitHub 连接器：`books/亲密关系（第6版）.pdf`（16.5 MB）与两本内化手册 docx 归档在本机项目目录 `精读工作台/books/`；`data/library.json`（约 650 KB，已学 6 章 + 时代拓展专题 + 两本手册原文）、`data/feishu_wrongbook.json`（飞书多维表格 56 题 28 字段快照）、`data/q_sources.json`（题目→原文定位）在构建时直接内置进工作台页面。用户不需要手动上传任何文件。

## 存储方式（0 成本）

- 页面通过 `https://raw.githubusercontent.com/jb8177919/reading-workbench/main/data/*.json` 匿名读取（GitHub raw 缓存约 1–5 分钟；页面每 15 秒轮询，也可手动同步/立即拉取）。
- 页面自身不持有任何令牌；写入时由页面把「【精读台指令】/【精读图谱】/【精读请教】/【精读多角】/【精读点评】/【精读分析】/【精读变式】」发到豆包对话，由「精读教练」随包技能调用 GitHub 连接器写回。
- 知识画布的改动会自动以 `【精读图谱】{op:"delta"}` 增量发送（节点/边 upsert、删除墓碑、删除后重新钉回的 revive、画布设置）；AI 提议连线 `{op:"propose"}` 只写 `status:"proposed"` 的虚线边，用户点「采纳」后才变 `user` 实线。
- 画布提问 `【精读请教】` 与多角度 `【精读多角】` 的回答写入 `records.aiQA`（含 `parentNodeId/graphNodeId/angle/batchId/source`）并同时写 `data/graph/threads/<qaId>.json`；页面每 15 秒拉取回填到问答节点。
- 保存时页面会省略 `aiReviews` / `aiReports` / `aiQA` 以控制消息长度；随包技能必须读远端最新版做并集，不能丢。`wrongbook`、`extQuestions` 随负载以本地为准。
- 公开仓库：所有人可见可下载，不要往里放隐私内容；单文件上限 100 MB。

## v4 知识画布

- 在「思维导图 / 知识点 / 做题 / 错题本 / 飞书原错题本 / 原文选区 / 笔记」里的内容都能一键「📌 画布」钉到知识画布，并与来源知识点自动连线。
- 画布内可点选节点查看详情、追问（`【精读请教】`）、从一个节点出发「⚡ 多角度」并行开 2–4 个问答节点（`【精读多角】`）、手动连线、编辑标题/笔记、删节点或边（立墓碑防复活）、删除种子点后重新钉回会撤销墓碑。
- 「AI 提议连线」由随包教练返回 1–4 条 `status:"proposed"` 虚线边，用户点「采纳 / 忽略」后才会同步为实线或删除。
- 「3D 星座」用 Canvas 2D 伪 3D 展示整张知识网络；双击任一节点或在详情里点「3D 展台」可看中心概念 + 环绕卫星的 3D 知识展台。
- 手机端不渲染画布页面，但可通过 `reading-workbench-mobile` 技能读取/写入同一份 `graph/index.json` 与 `threads/`。

## 已学范围（内容放置口径）

第 1 章 人际关系的构成 · 第 3 章 吸引力 · 第 4 章 社会认知 · 第 5 章 沟通 · 第 6 章 相互依赖 · 第 8 章 爱情 · 时代拓展专题
（其余 8 章只在全书目录里列出标题，暂不放原文；未学章节是否补录待用户确认。）

## 历史原题口径

- 56 题 = 早期 14 + 闭卷综合 19 + CL/CLalt 压轴 1 + 选择权 8 + 第 4 章 6 + 第 5 章 8。
- 只有 A-01～A-11 带原答案；其余 45 题保留「原练习未公布答案；待提交作答后复盘」。
- AI 新出的题只能进「拓展练习」（`extQuestions`），不混入历史原题，也不会回写 `questions.json`。
