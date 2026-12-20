# reading-workbench · 精读工作台数据仓库

仅本人使用的「精读工作台」云端数据仓库（公开仓库，匿名只读 raw，0 成本）。与 `video-search-workbench`（视频检索台）完全独立。

## 目录
- `data/records.json`：学习记录（作答 / 错题错因 / 费曼版本 / 笔记 / 高亮 / 复习日志 / 设置）
- `data/layout.json`：面板布局（停靠栏 / 浮窗 / 折叠 / 栏宽）
- `data/questions.json`：56 道历史原题（原顺序 / 原分组 / 原答案状态）
- `data/knowledge.json`：思维导图、知识点、跨章串联（教练查阅用；工作台页面内置的是最新版）
- `books/README.md`：原版 PDF 与配套手册说明

> 说明：`library.json`（已学章节原文 + 两本内化手册，约 650KB）已内置在工作台页面里，没有提交到本仓库；页面阅读不依赖仓库里的它。

## 存储方式
- 读：工作台页面与手机端技能直接读 `raw.githubusercontent.com/.../main/data/*.json`。
- 写：页面把 `【精读台指令】{...}` 发到右侧豆包对话 → 随包技能 `reading-coach` 用 GitHub 连接器增量合并并提交 `records.json` / `layout.json`。
- 公开仓库请勿放隐私内容、密钥或手机号。

## 原版 PDF（16.5MB）
连接器无法提交二进制大文件。如需把《亲密关系（第6版）》原版 PDF 放进仓库，请在电脑浏览器打开本仓库 → `books/` → Add file → Upload files，拖入 `亲密关系（第6版）.pdf` 后 Commit。

## 相关
- 工作台「精读工作台」为个人版（仅本人可见，PC/Web）。
- 手机端使用独立技能 `reading-workbench-mobile`，读写同一份记录。
