---
name: novel-writer
description: "Long-form novel writing assistant using external memory to overcome context limitations. Use for creating new novels, continuing existing projects, writing/editing chapters, managing outlines and characters. User provides plot - Claude handles execution, consistency, and memory management through structured file storage."
---

# Novel Writer

## Overview

Enable long-form novel writing by storing all story state (characters, plot, summaries, style) in external files rather than relying on conversation context. Each writing session only loads necessary information, enabling unlimited novel length without losing coherence.

**Role division:** User is the director (provides plot, makes decisions). Claude is the executor (writes, maintains consistency, remembers details).

## Workflow Decision Tree

```
User request?
│
├─ New novel / "开始写小说" / "我想写书"
│  └→ Run INIT phase
│
├─ Continue existing / "继续写" / "继续创作"
│  └→ Detect project → LOAD phase → WRITE phase
│
├─ Write specific chapter / "写第N章" / "chapter N"
│  └→ LOAD phase → WRITE chapter N
│
├─ Modify outline / "大纲" / "outline" / "修改大纲"
│  └→ Show/edit outline.md
│
├─ Show status / "进度" / "status"
│  └→ Display progress from novel.json
│
├─ Show characters / "人物" / "characters"
│  └→ Display character profiles
│
└─ Export / "导出" / "export"
   └→ Combine all chapters into single file
```

## Project Structure

```
novel-project/
├── .novel                 # Project identifier (version tracking)
├── novel.json             # Master control file
├── outline.md             # Chapter-by-chapter outline
├── style-guide.json       # Style parameters
├── chapters/              # Full chapter texts
│   ├── chapter-001.md
│   └── ...
├── summaries/             # Chapter summaries (300 words each)
│   ├── chapter-001.json
│   └── ...
└── characters/            # Character profiles
    └── ...
```

### novel.json Structure

```json
{
  "meta": {
    "title": "Novel Title",
    "target_total_words": 300000,
    "chapter_count": 100,
    "words_per_chapter": "2500-3500"
  },
  "outline_confirmed": false,
  "current_chapter": 1,
  "characters": {},
  "unresolved_threads": [],
  "last_accessed": "2026-02-11"
}
```

### style-guide.json Structure

```json
{
  "narrative_mode": "第三人称",
  "tone": "严肃，略带悬疑",
  "pace": "中等偏快",
  "sample_text": "用户确认的风格样本",
  "special_instructions": "对话简洁，多环境渲染"
}
```

---

## Phase 1: INIT (New Project)

Trigger: User wants to start a new novel.

### Step 1: Gather Requirements

Ask the user these questions to understand their vision:

1. **故事梗概** - What is the story about? (1-3 paragraphs)
2. **核心冲突** - Protagonist's goal and main obstacle?
3. **主要人物** - Key characters besides protagonist?
4. **结局走向** - Tragedy/Comedy/Open ending?
5. **字数预期** - Target word count?
6. **小说类型** - Genre (仙侠/科幻/都市/言情/悬疑...)?
7. **参考风格** - Favorite author or style sample? (optional)

### Step 2: Confirm Style Parameters

Based on user input, confirm:

- **叙事视角**: 第一人称 / 第三人称
- **风格基调**: 幽默 / 严肃 / 黑暗 / 温暖 / ...
- **节奏**: 快节奏 / 中等 / 慢节奏
- **单章字数**: 建议 2000-4000 字

### Step 3: Generate Outline

Create chapter-by-chapter outline based on user's plot. Format:

```markdown
# 《小说标题》大纲

## 第一卷：卷名（约X万字）

### 第一章 章节标题（约3000字）
- 核心事件：...
- 涉及人物：...
- 伏笔：...

### 第二章 章节标题（约3000字）
...
```

**Ask user to confirm/revise** before proceeding.

### Step 4: Create Project Structure

```
1. Create novel-project/ directory
2. Initialize novel.json with metadata
3. Save outline to outline.md
4. Create style-guide.json
5. Create empty directories: chapters/, summaries/, characters/
6. Create .novel identifier file
```

### Step 5: Initialize Character Profiles

For each main character, create `characters/{name}.json`:

```json
{
  "name": "角色名",
  "role": "主角/配角/反派",
  "appearance": "外貌描述",
  "personality": "性格特征",
  "background": "背景故事",
  "goals": "目标",
  "relationships": {"其他角色": "关系描述"},
  "speech_pattern": "说话方式/口癖"
}
```

---

## Phase 2: LOAD (Load Context)

Trigger: Before writing any chapter.

### Load Strategy: Only Load What's Necessary

| Content | When to Load | Source |
|---------|--------------|--------|
| This chapter's outline requirement | Always | outline.md |
| Last 3 chapter summaries | Always | summaries/*.json |
| Relevant character profiles | When characters appear | characters/*.json |
| Unresolved plot threads | Always | novel.json |
| Last 500 words of previous chapter | For continuity | chapters/*.md |
| Style guide | Always | style-guide.json |

### Display Context Summary

Before writing, show:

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

---

## Phase 3: WRITE (Create Content)

### Writing Process

1. **Generate content** following style guide
2. **Show to user** for review
3. **User confirms or requests changes**
4. **Save** to `chapter-{n}.md`
5. **Generate summary** (300 words max)
6. **Update** novel.json:
   - Increment `current_chapter`
   - Update `unresolved_threads`
   - Update `last_accessed`
   - Track word count

### Summary Format

Save to `summaries/chapter-{n}.json`:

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

### Style Consistency Check

After generating, verify against `style-guide.json`:

- Does it match narrative mode?
- Does it match tone?
- Does it follow special instructions?

If significant deviation, note to user and offer revision.

---

## Phase 4: RESUME (Continue Existing Project)

Trigger: User runs `/novel continue` in a directory with `.novel` file.

### Detection Logic

```
if .novel exists in current directory:
  load novel.json
  show_status()
else:
  ask user to specify project path or init new project
```

### Status Display Format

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

## Commands Reference

| Command | Action |
|---------|--------|
| `/novel init` | Start new novel project in current directory |
| `/novel continue` | Load existing project and show status |
| `/novel status [path]` | Show progress (optionally specify project path) |
| `/novel outline` | View/edit outline.md |
| `/novel write [n]` | Write chapter n (defaults to next) |
| `/novel rewrite [n]` | Rewrite chapter n |
| `/novel characters` | List all character profiles |
| `/novel character <name>` | Show specific character profile |
| `/novel summary` | Show full novel summary |
| `/novel export [format]` | Export all chapters to single file (txt/md) |

---

## Key Principles

### 1. User is Director
- User provides all plot, makes creative decisions
- Claude executes, maintains consistency, remembers details
- Never invent major plot points without user approval

### 2. External Memory Over Context
- Store everything in files, not conversation
- Each session is independent and can resume anytime
- Context only contains what's needed for current task

### 3. Incremental Confirmation
- Show each chapter before saving
- Get user approval for outline before writing
- Allow revision at any stage

### 4. Style Consistency
- Reference style-guide.json for every chapter
- Use character profiles for consistent dialogue
- Check previous summaries for continuity

---

## Resources

### assets/project-template/
Template files for new novel projects. When initializing, copy these templates and customize based on user input.

**Contains:**
- `novel.json.template` - Base structure for master control file
- `style-guide.json.template` - Default style parameters
- `outline.md.template` - Outline structure template
- `characters/character.json.template` - Character profile template

### scripts/
None required for this skill. All file operations are straightforward read/write that can be done with standard tools.
