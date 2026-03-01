# AGENTS.md - novel-asset-prompt 项目指南

## 项目概述
本项目是 Toonflow 混合架构的 OpenCode 实现，用于短剧创作全流程（小说→故事线→大纲→资产→剧本→分镜→视频提示词）。

## 1. 构建/测试命令

### 1.1 项目性质
- **无传统构建命令**：项目为纯 Markdown 配置文件（.md）
- **无编译/打包步骤**：OpenCode 框架自动加载配置
- **无单元测试**：通过实际运行 Agent/Skill 进行测试

### 1.2 调试与测试方法
```bash
# 启动 OpenCode
opencode

# 在 OpenCode 中切换到对应 Agent
novel-adapter          # 小说适配器（主流程）
script-visualizer      # 剧本可视化器（分镜流程）

# 测试单个 Skill（在对应 Agent 中调用）
# 示例：在 novel-adapter 中请求"分析前 5 章生成故事线"
# 系统会自动加载 story-narrator skill
```

### 1.3 快速验证流程
1. 准备测试小说文件（.txt 或.md 格式）
2. 启动 `novel-adapter` Agent
3. 按提示创建项目并导入小说
4. 观察各 Skill 执行过程和输出文件

## 2. 项目结构

```
novel-asset-prompt/
├── .opencode/
│   ├── agents/                    # Agent 配置（2 个）
│   │   ├── novel-adapter.md       # 小说适配器（主流程）
│   │   └── script-visualizer.md   # 剧本可视化器（分镜）
│   └── skills/                    # Skill 配置（9 个，扁平结构）
│       ├── story-narrator/
│       ├── outline-creator/
│       ├── review-director/
│       ├── script-generator/
│       ├── shot-designer/
│       ├── asset-extractor/
│       ├── asset-style-reviewer/
│       ├── jimeng-asset-promptor/
│       └── seedance/
├── AGENTS.md                      # 本文件
├── README.md                      # 项目说明
├── ARCHITECTURE.md                # 架构设计
└── FILE_FORMATS.md                # 数据格式定义
```

## 3. 代码风格指南

### 3.1 Frontmatter 规范

**Agent 配置（.opencode/agents/*.md）**：
```yaml
---
description: |
  Agent 描述（多行文本）
mode: primary
model: "zhipuai-coding-plan/glm-4.7"
temperature: 0.6
tools:
  skill: true
  read: true
  write: true
  question: true
  glob: true
permission:
  skill:
    "story-*": allow
    "outline-*": allow
    "review-*": allow
color: "#3b82f6"
---
```

**Skill 配置（.opencode/skills/*/SKILL.md）**：
```yaml
---
name: skill-name
description: |
  Skill 描述（多行文本）
license: MIT
compatibility: opencode
metadata:
  role: 核心创作角色
  stage: 故事线生成
  input: 小说章节文件
  output: 故事线文档
---
```

### 3.2 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| Agent 名称 | kebab-case（小写 + 连字符） | `novel-adapter` |
| Skill 名称 | kebab-case（小写 + 连字符） | `story-narrator` |
| 文件名 | kebab-case + .md | `novel-adapter.md` |
| 项目文件夹 | 用户自定义（中文允许） | `穿越之嫡女/` |
| 数据文件 | snake_case + .json/.md | `project.json` |
| 章节文件 | `chapter_XX.txt`（XX 从 01 开始） | `chapter_01.txt` |

### 3.3 目录结构约束

**重要**：由于 OpenCode 技能路径约束：
- 所有 skill 必须平铺在 `.opencode/skills/` 目录下
- 路径格式：`.opencode/skills/{skill_name}/SKILL.md`
- **不支持子目录分类**（即使逻辑上可以分组）

### 3.4 文件格式规范

**JSON 文件**：
- 编码：UTF-8
- 缩进：2 个空格
- 日期格式：ISO 8601（`2025-02-25T10:30:00Z`）
- 键名：snake_case

**Markdown 文件**：
- 编码：UTF-8
- 标题：使用 `#` 层级（最多 3 级）
- 代码块：指定语言（如 ```yaml）
- 列表：使用 `-` 或 `1.`

## 4. Agent 职责与权限

### 4.1 novel-adapter（小说适配器）
**职责**：小说→故事线→大纲→资产→剧本→分镜（完整流程）

**权限配置**：
```yaml
permission:
  skill:
    "story-*": allow
    "outline-*": allow
    "review-*": allow
    "asset-extractor": allow
    "jimeng-asset-promptor": allow
    "asset-style-reviewer": allow
    "script-*": allow
    "shot-*": allow
    "seedance": allow
```

### 4.2 script-visualizer（剧本可视化器）
**职责**：剧本→分镜→视频提示词（独立分镜流程）

**权限配置**：
```yaml
permission:
  skill:
    "shot-*": allow
    "seedance": allow
```

## 5. Skill 依赖关系

```
novel-adapter
├─→ story-narrator → storyline.md
│   └─→ review-director（审核）
├─→ outline-creator → outline.json
│   └─→ review-director（审核）
├─→ asset-extractor → assets.json
├─→ jimeng-asset-promptor → 提示词 JSON
│   └─→ asset-style-reviewer（审核）
├─→ script-generator → script.json
└─→ shot-designer → storyboard.json
    └─→ seedance（生成 video_prompt）
```

## 6. 错误处理原则

### 6.1 通用错误处理策略

**文件不存在**：
- 检查路径是否正确
- 提示用户先执行前置步骤
- 示例：`assets.json` 不存在 → 提示"请先运行 asset-extractor"

**JSON 解析失败**：
- 显示错误位置和原因
- 建议用户检查文件格式
- 示例：`JSON 解析失败，第 3 行第 5 列，缺少逗号`

**缺少必填字段**：
- 列出缺失字段
- 提供修复建议
- 示例：`project.json 缺少 media_type 字段`

**风格冲突**：
- 指出冲突元素
- 提供修改建议
- 示例：`检测到现代元素"连衣裙"与 art_style="古代" 冲突`

### 6.2 Skill 级错误处理

每个 Skill 应：
1. 检查输入文件是否存在
2. 验证 JSON 格式和必填字段
3. 捕获异常并提供清晰错误信息
4. 不静默失败，明确告知用户问题

## 7. 核心设计原则

### 7.1 Question 工具强制使用规范
**所有用户选择交互必须使用 question 工具，绝对禁止用文字直接询问**

**必须使用 question 的场景**：
1. 项目创建：收集项目信息（批量询问）
2. 项目存在确认：询问是否继续
3. 故事线审核确认：review-director 审核后
4. 大纲审核确认：review-director 审核后
5. 资产风格确认：发现风格问题时
6. 剧本后路径选择：继续分镜或使用 script-visualizer
7. 分镜后确认：生成视频提示词或跳过

**错误示例 vs 正确示例**：
```yaml
❌ 错误：用文字直接询问
agent: 请问小说是什么类型？

✅ 正确：使用 question 工具
question:
  - question: "请问小说是什么类型？"
  - header: "小说类型"
  - options: ["玄幻", "科幻", "言情", ...]
```

### 7.2 用户意见优先原则
- 导演（review-director）审核意见仅供参考
- **无论导演是否通过，都必须询问用户意见**
- 用户可以采纳、部分采纳或完全忽略导演建议
- 用户的意见高于一切

### 7.3 Skill 加载原则
- **禁止用文字假装完成任务**
- 涉及大纲操作必须加载 `outline-creator`
- 每个 Skill 完成后立即加载 `review-director` 审核
- 用户提出修改意见后立即加载相应 Skill

## 8. 数据文件格式

### 8.1 核心数据文件
| 文件 | 路径 | 格式 | 说明 |
|------|------|------|------|
| project.json | `{项目名}/00_metadata/` | JSON | 项目元数据 |
| storyline.md | `{项目名}/02_storyline/` | Markdown | 故事线 |
| outline.json | `{项目名}/03_outline/` | JSON | 大纲数据 |
| assets.json | `{项目名}/04_assets/` | JSON | 资产清单（去重后） |
| characters.json | `{项目名}/04_assets/` | JSON | **角色提示词（支持多版本）** |
| props.json | `{项目名}/04_assets/` | JSON | 道具提示词 |
| scenes.json | `{项目名}/04_assets/` | JSON | 场景提示词 |
| script.json | `{项目名}/05_script/` | JSON | 剧本数据 |
| storyboard.json | `{项目名}/06_storyboard/` | JSON | **分镜数据（Seedance 2.0 模式）** |
| storyboard_smart.json | `{项目名}/06_storyboard/` | JSON | **分镜数据（智能多帧模式）** |

### 8.2 资产多版本系统

**角色多版本支持**：
- **触发条件**：服装/年龄/外貌出现重大变化
- **版本数量**：最多3个版本（v1/v2/v3）
- **自动检测**：jimeng-asset-promptor 自动分析 outline.json 检测变化节点
- **版本划分**：变化发生在第X集 → 新版本从第X+1集开始应用
- **边界处理**：部分集数缺少描述时继承相邻版本

**示例**：
```json
{
  "character": "林晓晓",
  "version_detection": {
    "has_multiple_versions": true,
    "detection_reason": "服装变化:现代T恤→淡青长衫→绣花华丽长衫",
    "total_versions": 3
  },
  "versions": [
    {"version_id": "v1", "version_name": "现代装", "applicable_episodes": [1,2,3]},
    {"version_id": "v2", "version_name": "古装初学", "applicable_episodes": [4,5,6,7]},
    {"version_id": "v3", "version_name": "古装精致", "applicable_episodes": [8,9,10]}
  ]
}
 ```
 
**场景/道具**：保持单一版本，无多版本概念
 
 ### 8.3 两种分镜模式对比

| 维度 | Seedance 2.0 全能参考模式 | 智能多帧模式 |
|------|----------------------|------------|
| **触发方式** | 剧本完成后选择"Seedance 2.0 全能参考模式" | 剧本完成后选择"智能多帧模式" |
| **使用的Skill** | shot-designer + seedance | smart-frame-generator |
| **输出文件** | storyboard.json | storyboard_smart.json |
| **输出MD** | 07_output/视频提示词.md | 07_output/分镜视频提示词_智能多帧.md |
| **平台支持** | 仅Seedance/即梦 | 所有AI视频平台（通用格式） |
| **引用方式** | @引用资产（@char1, @scene1） | @引用分镜（@shot1, @shot2） |
| **NLP分析** | 无 | 有（情绪曲线、节奏变化、画面密度） |
| **景别系统** | 简化版（6种） | 完整版（7级：ECU/CU/MCU/MS/MLS/LS/ELS） |
 
### 8.5 文件保存规则
 - **覆盖模式**：所有文件使用覆盖模式，直接覆盖原文件
 - **不保留版本号**：不创建备份文件
 - **用户可通过 Git 回滚**：依赖版本控制
 
 ## 9. 风格系统

### 9.1 项目元数据字段
```json
{
  "art_style": "古代玄幻",
  "media_type": "真人剧",
  "style_keywords": "仙侠剧写实风格，电影级光影，特效质感"
}
```

### 9.2 自动生成规则
`style_keywords` 根据 `art_style + media_type` 交叉匹配自动生成：

| art_style \\ media_type | 真人剧 | 漫剧 | 动画 2D | 动画 3D |
|------------------------|-------|------|--------|--------|
| 古代 | 古风剧写实风格 | 古风漫画风格 | 2D 古风动画 | 3D 古风动画 |
| 古代玄幻 | 仙侠剧写实风格 | 玄幻漫画风格 | 2D 仙侠动画 | 3D 仙侠动画 |
| 现代 | 都市剧写实风格 | 都市漫画风格 | 2D 现代动画 | 3D 现代动画 |
| 未来 | 科幻剧写实风格 | 科幻漫画风格 | 2D 科幻动画 | 3D 科幻动画 |

## 10. 扩展与修改

### 10.1 添加新 Skill
1. 在 `.opencode/skills/` 目录创建新文件夹
2. 创建 `SKILL.md` 文件并添加 frontmatter
3. 在对应 Agent 的 `permission` 中添加权限
4. 更新 `ARCHITECTURE.md` 依赖关系图

### 10.2 修改现有 Skill
1. 直接编辑 `SKILL.md` 文件
2. 更新 frontmatter 或内容
3. 保存后自动生效（无需重启）

### 10.3 添加新平台支持
当前支持平台：
- **即梦 4.5**（jimeng-asset-promptor）
- **Seedance 2.0**（seedance）

未来可扩展：
- 可灵平台 → `kling-promptor`
- Runway → `runway-promptor`

## 11. 参考文档

- [OpenCode Agents 文档](https://opencode.ai/docs/zh-cn/agents/)
- [OpenCode Skills 文档](https://opencode.ai/docs/zh-cn/skills/)
- [README.md](./README.md) - 项目说明
- [ARCHITECTURE.md](./ARCHITECTURE.md) - 架构设计
- [FILE_FORMATS.md](./FILE_FORMATS.md) - 数据格式

## 12. 版本信息

**版本**: 2.0.0
**更新日期**: 2026-02-27
**架构**: 混合架构（主 Agent + Sub-Skill）
