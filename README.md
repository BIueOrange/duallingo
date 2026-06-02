# DualLingo

浏览器即开即用的中英互译练习工具，AI 动态出题 + 智能评分 + 错题本 + 薄弱点分析。

## 地址

**[biueorange.github.io/duallingo](https://biueorange.github.io/duallingo/)**

电脑和手机浏览器均可使用，无需下载安装。

## 功能

- **AI 动态出题** — 接入 DeepSeek API，按难度（简单/中等/困难）和分类（雅思/四六级/考研/日常/学术）自动生成翻译题，中译英和英译中分别使用不同的出题策略
- **翻译练习** — 支持中译英和英译中两种模式，逐词/逐字对比参考答案
- **智能评分** — 语义匹配算法：同义词识别、模糊前缀匹配、编辑距离、虚词降权、内容词加权
- **AI 评分** — 接入 DeepSeek API 提供逐句纠错和润色建议
- **语法分析** — 自动检测主谓一致、a/an 误用、句首大写、双重否定等常见错误
- **错题本** — 得分 < 80% 自动收录，支持按分类和方向筛选，详情弹窗展示 AI 纠错
- **AI 薄弱点分析** — 汇总错题数据，AI 分析错误类型分布、最弱方向/分类、给出改进建议
- **练习统计** — 记录每日练习量、总计完成数、错题本数量和均分
- **暗色模式** — 手动切换或自动跟随系统
- **PWA 支持** — 可添加到手机/电脑桌面，离线使用

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + Enter` | 提交翻译 |

## 本地使用

1. 下载 `index.html`
2. 双击用浏览器打开
3. 在统计页面设置 DeepSeek API Key 即可使用全部功能
4. 所有数据保存在浏览器本地存储中

## 技术

纯前端单页应用，无框架依赖。DeepSeek API 用于题目生成、AI 评分和薄弱点分析。数据存储在 localStorage，支持 PWA 离线使用。

---

# DualLingo

*A browser-based Chinese-English translation practice tool — AI-powered question generation, smart scoring, error notebook, and weakness analysis.*

## URL

**[biueorange.github.io/duallingo](https://biueorange.github.io/duallingo/)**

*Works on desktop and mobile browsers, no installation required.*

## Features

- **AI Question Generation** — *Generates translation questions via DeepSeek API by difficulty (easy/medium/hard) and category (IELTS/CET-4&6/Kaoyan/Daily/Academic), with direction-specific prompts for CN→EN and EN→CN*
- **Translation Practice** — *CN→EN and EN→CN modes with word-by-word comparison against reference translation*
- **Smart Scoring** — *Semantic matching: synonym recognition, fuzzy prefix matching, edit distance, stop word down-weighting, content word boosting*
- **AI Scoring** — *DeepSeek-powered sentence-level corrections and natural expression suggestions*
- **Grammar Check** — *Detects subject-verb agreement, a/an misuse, capitalization, double negatives, and more*
- **Error Notebook** — *Auto-saves submissions scoring below 80%, filterable by category and direction, with detail overlay showing AI corrections*
- **AI Weakness Analysis** — *Aggregates error data for AI-powered analysis of error patterns, weakest direction/category, and improvement recommendations*
- **Practice Stats** — *Daily practice count, total completed, error notebook size and average score*
- **Dark Mode** — *Manual toggle or auto-follow system preference*
- **PWA Support** — *Installable on desktop and mobile, works offline*

## Shortcuts

| Shortcut | Action |
|--------|------|
| `Ctrl + Enter` | Submit translation |

## Local Use

1. *Download `index.html`*
2. *Open in browser*
3. *Set your DeepSeek API Key in the Stats tab*
4. *All data stored in browser localStorage*

## Tech

*Vanilla JS single-page app, zero framework dependencies. DeepSeek API for question generation, AI scoring, and weakness analysis. localStorage for data persistence, PWA for offline use.*
