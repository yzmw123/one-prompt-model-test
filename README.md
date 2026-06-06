# 一个提示词，七个大模型：调酒小游戏横评

> 同一套[提示词](./prompt.md)，分别丢给 7 个主流大模型，让它们各自生成一个「调酒小游戏」单文件 HTML 页面，横向对比 **UI 审美、交互设计、代码逻辑、知识准确性**。

## 这是什么

一次简单粗暴的大模型横向评测。一个[提示词](./prompt.md)下去，要求很具体：能选鸡尾酒、展示标准配方、用力度条控制倒酒量、有液体动画、有装饰物、最后还要根据配方比对打分。一个提示词同时考察模型的四个维度。

7 个模型的产物都在本仓库里，每个都是一个可以直接打开的单文件 HTML —— 无后端、无外部框架、无任何外部依赖。

## 测试方法

- 提示词完全一样（见 [`prompt.md`](./prompt.md)），评判标准也完全一样。
- ChatGPT、QWEN 走 **Codex**；DeepSeek、MiniMax、MiMo、GLM 走 **Claude Code v2.1.141**；Claude Opus 走**中转站**。
- 工具不同，但输入与评判口径一致。
- 每个产物均为同一提示词**一次性生成，未做人工修改**。
- 评分为个人主观体感，不构成严格技术评测。

## 在线试玩 & 源码

> 在线试玩通过 [htmlpreview.github.io](https://htmlpreview.github.io/) 直接渲染（这些 HTML 完全自包含，可直接预览）。也可以点「源码」下载后用浏览器打开。

| 模型 | 走的工具 | 在线试玩 | 源码 |
|---|---|---|---|
| Claude Opus 4.8 | 中转站 | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/claude-opus-4.8.html) | [HTML](./claude-opus-4.8.html) |
| ChatGPT 5.5 Xhigh | Codex | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/chatgpt-5.5-xhigh-codex.html) | [HTML](./chatgpt-5.5-xhigh-codex.html) |
| MiniMax 3.0 | Claude Code | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/minimax-3.0.html) | [HTML](./minimax-3.0.html) |
| DeepSeek V4 Pro | Claude Code | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/deepseek-v4-pro.html) | [HTML](./deepseek-v4-pro.html) |
| GLM 5.1 | Claude Code | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/glm-5.1.html) | [HTML](./glm-5.1.html) |
| MiMo 2.5 Pro | Claude Code | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/mimo-2.5-pro.html) | [HTML](./mimo-2.5-pro.html) |
| QWEN 3.7 | Codex | [▶ 试玩](https://htmlpreview.github.io/?https://github.com/yzmw123/one-prompt-model-test/blob/main/qwen-3.7-codex.html) | [HTML](./qwen-3.7-codex.html) |

## 总览评分

| 模型 | API 费用 | 视觉质感 | 交互设计 | 知识准确性 | 容量上限 | 综合体感 |
|---|---|---|---|---|---|---|
| Claude Opus 4.8 | 中转站 | ★★★★★ | ★★★★ | ★★★★ | 320ml | 断档领先 |
| ChatGPT 5.5 | 15% 额度 | ★★★★ | ★★★ | ★★★★ | 动态 | 布局拉胯 |
| MiniMax 3.0 | ¥5.92 | ★★★★★ | ★★★ | ★★★★ | 无限 | 惊艳但有 Bug |
| DeepSeek V4 Pro | ¥0.4 | ★★★★ | ★★★ | ★★ | 无限 | 便宜能用 |
| GLM 5.1 | ¥5.13 | ★★★ | ★★★★ | ★★ | 280ml | 骨架有了细节差 |
| MiMo 2.5 Pro | 未知 | ★★★ | ★★ | ★★★★ | 260ml | 交互最怪 |
| QWEN 3.7 | 免费额度 | ★★ | ★★ | ★★★★ | 无限 | 布局不合理 |

逐个模型的详细点评见 **[完整评测报告 →](./评测报告.md)**

## 关键发现

- **金汤力成了照妖镜。** DeepSeek、GLM、Claude 都把金汤力（Gin & Tonic）的辅料写成了苏打水，而正确的应该是汤力水（Tonic Water）；ChatGPT、MiniMax、MiMo 写对了。说明「金汤力 = 苏打水」这个错误认知在训练语料里可能相当普遍。
- **容量上限区分产品思维。** MiMo（260ml）、GLM（280ml）、Claude（320ml）有容量上限且满了会提示，ChatGPT 更进一步做了动态上限；DeepSeek、MiniMax、QWEN 可以无限倒酒 —— 这不只是 Bug，而是模型有没有考虑「边界条件」的差异。
- **装饰物布局暴露布局能力。** 大部分模型的装饰物排布都不合理，只有 ChatGPT 基本做到了分布在杯口上方范围内。
- **用 AI 评 AI 不能全信。** 把所有产物丢给 ChatGPT 让它用视觉能力自评，它给自己打了最高分。

## 成本对比

| 模型 | API 费用 | 备注 |
|---|---|---|
| DeepSeek V4 Pro | ¥0.4 | 136,734 tokens |
| GLM 5.1 | ¥5.13 | — |
| MiniMax 3.0 | ¥5.92 | — |
| QWEN 3.7 | 免费 | 298,696 tokens（免费额度） |
| ChatGPT 5.5 | 15% 额度 | Plus 套餐，5 小时限制 |

> Claude Opus 4.8 走中转站，费用取决于中转站定价，不列入直接对比。
> DeepSeek 的 ¥0.4 跑出这个效果，性价比断档；ChatGPT Plus 花 15% 额度才生成一个 HTML，性价比最差。

## 一句话总结

复杂项目用 **Claude**，简单任务用 **DeepSeek** 省钱，其余看具体场景。

> Claude 综合体验最好但价格不便宜，DeepSeek 性价比最高但有知识性错误，ChatGPT 最贵但最让人失望，MiniMax 审美在线但 Bug 多，GLM 骨架有了但细节差，MiMo 交互设计最奇怪，QWEN 布局最不合理。

## 文件结构

```
one-prompt-model-test/
├── prompt.md                      # 测试用的提示词（所有模型输入完全一致）
├── 评测报告.md                     # 完整逐模型评测
├── claude-opus-4.8.html           # Claude Opus 4.8 产物
├── chatgpt-5.5-xhigh-codex.html   # ChatGPT 5.5 Xhigh（Codex）产物
├── minimax-3.0.html               # MiniMax 3.0 产物
├── deepseek-v4-pro.html           # DeepSeek V4 Pro 产物
├── glm-5.1.html                   # GLM 5.1 产物
├── mimo-2.5-pro.html              # MiMo 2.5 Pro 产物
└── qwen-3.7-codex.html            # QWEN 3.7（Codex）产物
```

## 提示词

完整提示词见 [`prompt.md`](./prompt.md)。核心要求：单文件 HTML（含完整 HTML/CSS/JS，不依赖后端、不使用外部框架），主题「调酒小游戏」—— 选鸡尾酒、展示标准配方、用力度条控制倒酒量、液体倒入动画、装饰物、最后按配方比对给出 0–100 分评价。

## 免责声明

以上纯个人主观体感，不构成任何技术评测标准。每个人对「好用」的定义不一样，建议自己跑一遍再下结论。
