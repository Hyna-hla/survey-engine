# 用研问卷引擎（Survey Engine）

一套可直接投放的问卷调查引擎：单文件、零依赖、数据不出本机。访问上方 GitHub Pages 在线体验。

- `index.html` — 通用问卷引擎（示例上下文为 AI 生产力工具，题库是 JS 配置对象，替换即成任何产品的问卷）
- `player-survey.html` — 落地示例：游戏玩家社区调查（同一引擎换题库）

内建的调查方法：

1. 问卷漏斗结构：知情同意 → 甄别（跳转/终止）→ 行为画像 → 态度量表 → Kano → MaxDiff → PSM/Gabor-Granger → 开放题
2. 防偏差设计：选项随机（会话内固定）、反向计分题、注意力检查、直线作答检测
3. Kano 功能分类（成对提问 + Better-Worse 系数四象限）
4. MaxDiff 最大差异测量（循环平衡设计）
5. Van Westendorp PSM 价格敏感度 + Gabor-Granger 价格阶梯（收入最优价）
6. CES / CSAT / NPS 三件套，Cronbach's α 信度自动检验
7. 数据质量：即答即存（断点续答）、CSV 宽表 + JSON 双格式导出

技术形态：原生 JavaScript · 单文件 · 零依赖 · localStorage 本地存储。
