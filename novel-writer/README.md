# Novel Writer

<div align="center">

**突破上下文限制的长篇小说写作助手**

[![Skill](https://img.shields.io/badge/Skill-Novel_Writer-blue)](https://github.com/anthropics/claude-code)
[![Language](https://img.shields.io/badge/Language-Chinese-red)](https://github.com/anthropics/claude-code)
[![Version](https://img.shields.io/badge/Version-1.0.0-green)](https://github.com/anthropics/claude-code)

使用外部文件存储故事状态，实现无长度限制的长篇小说创作

</div>

---

## 目录

- [功能特点](#功能特点)
- [工作原理](#工作原理)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [命令参考](#命令参考)
- [使用流程](#使用流程)
- [核心原则](#核心原则)
- [FAQ](#faq)

---

## 功能特点

### 核心能力

- **无限长度创作** - 通过外部文件存储突破对话上下文限制
- **智能记忆管理** - 自动维护人物设定、情节线索和故事连贯性
- **结构化项目管理** - 完整的章节、大纲、人物档案管理
- **风格一致性** - 自动遵循预设的写作风格和叙事模式
- **增量确认机制** - 每个章节都需用户审核确认
- **随时恢复创作** - 每次会话都可无缝续写

### 角色分工

| 角色 | 职责 |
|------|------|
| **用户** | 导演 - 提供情节、做出创作决策 |
| **Claude** | 执行者 - 撰写内容、维护一致性、记忆细节 |

---

## 工作原理

### 决策树流程

```
用户请求
│
├─ 新小说 / "开始写小说"
│  └→ 初始化项目
│
├─ 继续创作 / "继续写"
│  └→ 检测项目 → 加载上下文 → 撰写章节
│
├─ 指定章节 / "写第N章"
│  └→ 加载上下文 → 撰写第N章
│
├─ 大纲管理 / "大纲"
│  └→ 显示/编辑 outline.md
│
├─ 进度查询 / "进度"
│  └── 显示当前进度
│
├─ 人物管理 / "人物"
│  └── 显示角色档案
│
└─ 导出 / "导出"
   └── 合并所有章节为单个文件
```

### 上下文加载策略

每次写作只加载必要的信息，避免上下文过载：

| 内容 | 加载时机 | 来源 |
|------|---------|------|
| 当前章节大纲要求 | 始终加载 | outline.md |
| 最近3章摘要 | 始终加载 | summaries/*.json |
| 相关人物档案 | 角色出场时 | characters/*.json |
| 未解决情节线索 | 始终加载 | novel.json |
| 前章结尾500字 | 连贯性需要 | chapters/*.md |
| 风格指南 | 始终加载 | style-guide.json |

---

## 快速开始

### 安装

将此 skill 放置在 Claude Code 的 skills 目录中：

```bash
~/.claude/skills/novel-writer/
```

### 开始第一部小说

```bash
# 在你的工作目录中
cd ~/Documents/my-novels

# 使用 skill 开始创作
/novel-writer
我想写一部小说
```

---

## 项目结构

```
novel-project/
├── .novel                    # 项目标识文件（版本追踪）
├── novel.json                # 主控文件
├── outline.md                # 章节大纲
├── style-guide.json          # 风格参数
├── chapters/                 # 完整章节文本
│   ├── chapter-001.md
│   └── ...
├── summaries/                # 章节摘要（每章300字）
│   ├── chapter-001.json
│   └── ...
└── characters/               # 角色档案
    └── ...
```

### novel.json 结构

```json
{
  "meta": {
    "title": "小说标题",
    "genre": "仙侠/科幻/都市/言情/悬疑",
    "target_total_words": 300000,
    "chapter_count": 100,
    "words_per_chapter": "2500-3500"
  },
  "outline_confirmed": false,
  "current_chapter": 1,
  "characters": [],
  "timeline": [],
  "unresolved_threads": [],
  "last_accessed": "",
  "total_words_written": 0
}
```

### style-guide.json 结构

```json
{
  "narrative_mode": "第三人称",
  "tone": "严肃，略带悬疑",
  "pace": "中等偏快",
  "sample_text": "用户确认的风格样本",
  "special_instructions": "对话简洁，多环境渲染"
}
```

### character.json 结构

```json
{
  "name": "角色姓名",
  "role": "主角/配角/反派/路人",
  "appearance": "外貌描述",
  "personality": "性格特征",
  "background": "背景故事",
  "goals": "角色目标",
  "relationships": {
    "其他角色": "关系描述"
  },
  "speech_pattern": "说话方式/口癖",
  "abilities": "能力/特长",
  "notes": "其他细节"
}
```

---

## 命令参考

| 命令 | 描述 |
|------|------|
| `/novel init` | 在当前目录创建新小说项目 |
| `/novel continue` | 加载现有项目并显示状态 |
| `/novel status [path]` | 显示进度（可指定项目路径） |
| `/novel outline` | 查看/编辑大纲 |
| `/novel write [n]` | 撰写第n章（默认下一章） |
| `/novel rewrite [n]` | 重写第n章 |
| `/novel characters` | 列出所有角色档案 |
| `/novel character <name>` | 显示指定角色档案 |
| `/novel summary` | 显示全书摘要 |
| `/novel export [format]` | 导出所有章节（txt/md） |

---

## 使用流程

### 阶段一：初始化新项目

#### Step 1：收集需求

系统会询问以下问题来理解你的创作构想：

1. **故事梗概** - 故事关于什么？（1-3段）
2. **核心冲突** - 主角的目标和主要障碍？
3. **主要人物** - 除主角外的关键角色？
4. **结局走向** - 悲剧/喜剧/开放式？
5. **字数预期** - 目标字数？
6. **小说类型** - 仙侠/科幻/都市/言情/悬疑？
7. **参考风格** - 喜欢的作者或风格样本？（可选）

#### Step 2：确认风格参数

根据你的输入确认：

- **叙事视角**：第一人称 / 第三人称
- **风格基调**：幽默 / 严肃 / 黑暗 / 温暖
- **节奏**：快节奏 / 中等 / 慢节奏
- **单章字数**：建议 2000-4000 字

#### Step 3：生成大纲

基于你的情节创建逐章大纲，格式如下：

```markdown
# 《小说标题》大纲

## 第一卷：卷名（约X万字）

### 第一章 章节标题（约3000字）
- **核心事件**：...
- **涉及人物**：...
- **伏笔**：...
- **冲突**：...
```

**用户确认/修订后才继续。**

#### Step 4：创建项目结构

```
1. 创建 novel-project/ 目录
2. 初始化 novel.json
3. 保存 outline.md
4. 创建 style-guide.json
5. 创建空目录：chapters/, summaries/, characters/
6. 创建 .novel 标识文件
```

### 阶段二：撰写章节

每次写作前显示上下文摘要：

```
📖 当前章节：第X章 - [章节标题]

📋 本章要求：
[从 outline.md 提取]

📜 前情提要：
[从 summaries/ 提取最近3章摘要]

👥 涉及人物：
[列出相关角色的关键特征]

⚡ 需要呼应的伏笔：
[列出未解决的线索]

---
开始写作...
```

### 阶段三：保存与更新

1. 生成内容（遵循风格指南）
2. 展示给用户审核
3. 用户确认或要求修改
4. 保存到 `chapter-{n}.md`
5. 生成摘要（300字以内）
6. 更新 novel.json

### 章节摘要格式

保存到 `summaries/chapter-{n}.json`：

```json
{
  "chapter": "chapter-005",
  "title": "章节标题",
  "summary": "本章摘要（300字以内）",
  "key_events": ["事件1", "事件2"],
  "characters_appeared": ["角色A", "角色B"],
  "plot_threads_added": ["新伏笔"],
  "plot_threads_resolved": ["已解决伏笔"],
  "word_count": 3200,
  "ending_note": "结尾状态，方便接续"
}
```

### 阶段四：继续创作

在包含 `.novel` 文件的目录中运行 `/novel continue`：

```
📚 小说项目：「{title}」

📊 当前进度：
  ├─ 已完成章节：{completed}/{total}
  ├─ 已写字数：{written} / {target}
  └─ 完成度：{percentage}%

📍 当前位置：第{current}章 - {chapter_title}

📜 最近摘要：
{last chapter summary}

⚡ 未完成线索：
{list of unresolved threads}

---

接下来做什么？
  1. 继续写下一章
  2. 查看大纲
  3. 查看人物
  4. 修改某章节
```

---

## 核心原则

### 1. 用户即导演

- 用户提供所有情节，做出创作决策
- Claude 执行、维护一致性、记忆细节
- 未经用户批准绝不擅自编造重大情节

### 2. 外部存储优于对话上下文

- 所有内容存储在文件中，而非对话中
- 每次会话独立，随时可恢复
- 上下文仅包含当前任务所需信息

### 3. 增量确认机制

- 每章保存前先展示给用户
- 写作前需确认大纲
- 任何阶段都可修订

### 4. 风格一致性

- 每章参考 style-guide.json
- 使用角色档案保持对话一致
- 检查前文摘要确保连贯

---

## FAQ

<details>
<summary><b>Q: 支持哪些类型的小说？</b></summary>

A: 支持所有类型的小说创作，包括但不限于：
- 仙侠/玄幻
- 科幻/赛博朋克
- 都市/言情
- 悬疑/推理
- 武侠/历史
- 同人创作

</details>

<details>
<summary><b>Q: 可以同时创作多个小说项目吗？</b></summary>

A: 可以。每个小说项目在独立的目录中，通过 `.novel` 文件标识，切换项目只需切换到对应目录。

</details>

<details>
<summary><b>Q: 如何修改已写好的章节？</b></summary>

A: 使用 `/novel rewrite [n]` 命令可以重写指定章节。修改后会自动更新对应的摘要和进度记录。

</details>

<details>
<summary><b>Q: 导出功能支持哪些格式？</b></summary>

A: 目前支持 `.txt`（纯文本）和 `.md`（Markdown）两种格式，方便后续编辑和发布。

</details>

<details>
<summary><b>Q: 摘要长度限制是硬性的吗？</b></summary>

A: 建议每章摘要控制在300字以内，以确保上下文加载效率。但核心事件和情节线索会完整记录。

</details>

---

## 许可证

MIT License - 详见 LICENSE 文件

---

<div align="center">

**[顶部](#novel-writer)** | **[使用](#命令参考)** | **[FAQ](#faq)**

Made with [Claude Code](https://github.com/anthropics/claude-code)

</div>
