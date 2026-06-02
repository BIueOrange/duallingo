# DualLingo

浏览器即开即用的中英互译练习工具，AI 动态出题 + 智能评分 + 错题本 + 薄弱点分析。

*A browser-based Chinese-English translation practice tool — AI-powered question generation, smart scoring, error notebook, and weakness analysis.*

## 地址 / URL

**[biueorange.github.io/duallingo](https://biueorange.github.io/duallingo/)**

电脑和手机浏览器均可使用，无需下载安装。 / *Works on desktop and mobile browsers, no installation required.*

## 功能 / Features

- **AI 动态出题** / *AI Question Generation* — 接入 DeepSeek API，按难度和分类自动生成翻译题，中译英和英译中分别使用不同的出题策略 / *Generates translation questions via DeepSeek API by difficulty (easy/medium/hard) and category (IELTS/CET-4&6/Kaoyan/Daily/Academic), with direction-specific prompts*
- **翻译练习** / *Translation Practice* — 支持中译英和英译中两种模式，逐词/逐字对比参考答案 / *CN→EN and EN→CN modes with word-by-word comparison against reference*
- **智能评分** / *Smart Scoring* — 语义匹配算法：同义词识别、模糊前缀匹配、编辑距离、虚词降权、内容词加权 / *Semantic matching: synonym recognition, fuzzy prefix matching, edit distance, stop word down-weighting, content word boosting*
- **AI 评分** / *AI Scoring* — 接入 DeepSeek API 提供逐句纠错和润色建议 / *DeepSeek-powered sentence-level corrections and natural expression suggestions*
- **语法分析** / *Grammar Check* — 自动检测主谓一致、a/an 误用、句首大写、双重否定等常见错误 / *Detects subject-verb agreement, a/an misuse, capitalization, double negatives, and more*
- **错题本** / *Error Notebook* — 得分 < 80% 自动收录，支持筛选和详情弹窗 / *Auto-saves submissions scoring below 80%, filterable with detail overlay*
- **AI 薄弱点分析** / *AI Weakness Analysis* — 汇总错题数据，AI 分析错误类型、最弱方向/分类、给出改进建议 / *Aggregates error data for AI-powered analysis of error patterns, weakest areas, and improvement recommendations*
- **练习统计** / *Practice Stats* — 每日练习量、总计完成数、错题本数量和均分 / *Daily count, total completed, error notebook size and average score*
- **暗色模式** / *Dark Mode* — 手动切换或自动跟随系统 / *Manual toggle or auto-follow system preference*
- **PWA 支持** / *PWA Support* — 可添加到手机/电脑桌面，离线使用 / *Installable on desktop and mobile, works offline*

## 快捷键 / Shortcuts

| 快捷键 / Shortcut | 功能 / Action |
|--------|------|
| `Ctrl + Enter` | 提交翻译 / Submit |

## 本地使用 / Local Use

1. 下载 `index.html` / *Download `index.html`*
2. 双击用浏览器打开 / *Open in browser*
3. 在统计页面设置 DeepSeek API Key / *Set your DeepSeek API Key in the Stats tab*
4. 所有数据保存在浏览器本地存储中 / *All data stored in browser localStorage*

## 技术 / Tech

纯前端单页应用，无框架依赖。DeepSeek API 用于题目生成、AI 评分和薄弱点分析。数据存储在 localStorage，支持 PWA 离线使用。

*Vanilla JS single-page app, zero framework dependencies. DeepSeek API for question generation, AI scoring, and weakness analysis. localStorage for data persistence, PWA for offline use.*
