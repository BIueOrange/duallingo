# DualLingo

浏览器即开即用的中英互译练习工具。AI 动态出题 + 智能评分 + 间隔复习 + 错题本 + 薄弱点分析。

**[biueorange.github.io/duallingo](https://biueorange.github.io/duallingo/)**

电脑和手机浏览器均可使用，无需下载安装。支持 PWA 离线使用。

## 功能

| 模块 | 说明 |
|------|------|
| **AI 动态出题** | 接入 DeepSeek API，按方向、分类、难度自动生成翻译题 |
| **翻译对比** | 逐词逐字对比参考答案，绿色匹配 / 红色错误 / 黄色遗漏 |
| **智能评分** | 语义匹配：同义词识别、编辑距离、虚词降权、内容词加权、Bigram 语序 |
| **AI 纠错** | DeepSeek 逐句批改，指出用词/语法错误并给出润色建议 |
| **语法分析** | 客户端检测主谓一致、a/an 误用、句首大写、双重否定等 8 类常见错误 |
| **间隔复习** | SM-2 算法，科学安排复习节奏，按遗忘曲线自动调度 |
| **错题本** | 得分 < 80% 自动收录，按分类/方向筛选，弹窗查看 AI 纠错详情 |
| **AI 薄弱点分析** | 汇总错题数据，AI 分析错误类型分布、最弱方向/分类并给出改进建议 |
| **单词本** | 从错题自动提取生词/错词，支持按时间/频次排序 |
| **练习统计** | 今日练习、总计完成、复习库、待复习、错题数、单词数 |
| **暗色模式** | 手动切换或自动跟随系统 |
| **PWA** | 可添加到桌面，Service Worker 离线缓存 |

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + Enter` / `⌘ + Enter` | 提交翻译 |

## 分类与难度

| 分类 | 难度 | 说明 |
|------|------|------|
| 雅思 | 简单 / 中等 / 困难 | 15-120 词，涵盖社会、科技、教育、文化等真实场景 |
| 四六级 | | |
| 考研 | | |
| 日常会话 | | |
| 学术 | | |

## 本地使用

1. 下载 `index.html`、`manifest.json`、`sw.js`、图标文件
2. 双击 `index.html` 用浏览器打开
3. 在「统计」页面设置 DeepSeek API Key
4. 所有数据保存在浏览器 localStorage，不上传任何服务器

## 技术

- 纯前端单页应用，零框架依赖（Vanilla JS + CSS + HTML）
- DeepSeek API：题目生成、AI 评分、薄弱点分析
- 数据持久化：localStorage（7 个存储键，含损坏自动恢复）
- 评分引擎：语义匹配（同义词 + 编辑距离 + 前缀匹配）+ Bigram 语序 + 长度均衡
- 复习算法：SM-2 间隔重复（EF 动态调整 + 权重衰减恢复）
- PWA：Service Worker + Web App Manifest + 离线缓存

## 数据隐私

- API Key 仅存储在浏览器本地，只发送到 `api.deepseek.com`
- 所有练习数据保存在 localStorage，不上传任何第三方服务器
- 无埋点、无分析、无广告

---

# DualLingo

*A browser-based Chinese-English translation practice tool. AI question generation, smart scoring, spaced repetition, error notebook, and weakness analysis.*

**[biueorange.github.io/duallingo](https://biueorange.github.io/duallingo/)**

*Works on desktop and mobile. PWA-enabled for offline use.*

## Features

| Module | Description |
|--------|-------------|
| **AI Question Gen** | DeepSeek API generates translation questions by direction, category, and difficulty |
| **Word-by-Word Diff** | Color-coded comparison: green match / red error / yellow missing |
| **Smart Scoring** | Semantic matching with synonym recognition, edit distance, stop-word de-weighting, content-word boosting, bigram F1 |
| **AI Corrections** | Per-sentence feedback: word choice, grammar, natural expression suggestions |
| **Grammar Check** | Client-side detection of 8 error types: subject-verb agreement, a/an, capitalization, double negatives, etc. |
| **Spaced Repetition** | SM-2 algorithm with dynamic ease factor and weight decay/recovery |
| **Error Notebook** | Auto-saves submissions below 80%, filterable by category/direction, AI detail overlay |
| **Weakness Analysis** | AI-powered error pattern analysis with improvement recommendations |
| **Vocab Notebook** | Auto-extracts problem words from mistakes, sortable by recency/frequency |
| **Stats Dashboard** | Daily count, total completed, SRS pool, due reviews, error/vocab counts |
| **Dark Mode** | Manual toggle or auto-follow system preference |
| **PWA** | Installable, Service Worker with network-first HTML + cache-first assets |

## Shortcuts

| Shortcut | Action |
|--------|------|
| `Ctrl + Enter` / `⌘ + Enter` | Submit translation |

## Local Use

1. Download `index.html`, `manifest.json`, `sw.js`, and icon files
2. Open `index.html` in your browser
3. Set your DeepSeek API Key in the Stats tab
4. All data is stored in browser localStorage — nothing leaves your device

## Tech

- Vanilla JS SPA, zero framework dependencies
- DeepSeek API for generation, scoring, and analysis
- localStorage with corruption recovery (7 storage keys)
- Scoring: semantic matching + bigram F1 + length balance
- SRS: SM-2 algorithm with dynamic EF adjustment
- PWA: Service Worker + Web App Manifest + offline caching

## Privacy

- API Key stored locally, sent only to `api.deepseek.com`
- All practice data lives in localStorage, never uploaded
- No tracking, no analytics, no ads
