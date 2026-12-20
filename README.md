# reading-workbench · 精读工作台数据仓库

仅本人使用的「精读工作台」云端数据仓库（公开仓库，匿名只读 raw，0 成本）。与 `video-search-workbench`（视频检索台）完全独立。

## 目录
- `data/library.json`：书架与原文（较大，随工作台包内置）
- `data/questions.json`：56 道历史原题（原顺序/原分组/原答案状态）
- `data/knowledge.json`：思维导图、知识点、跨章串联
- `data/records.json`：学习记录
- `data/layout.json`：面板布局
- `books/`：原版 PDF 与配套手册（本地归档，PDF 16.5MB）

## 存储方式
页面匿名读取 raw；写入由页面把【精读台指令】发到豆包对话，由「精读教练」随包技能调用 GitHub 连接器提交。公开仓库请勿放隐私内容。