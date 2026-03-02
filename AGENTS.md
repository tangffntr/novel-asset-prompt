# AGENTS.md - novel-asset-prompt 项目指南

## 项目概述
Toonflow 混合架构的 OpenCode 实现，用于短剧创作全流程（小说→故事线→大纲→资产→剧本→分镜→视频提示词）。

**注意**：本项目为 Markdown 配置文件（无 .ts/.js 代码），使用 OpenCode 框架自动加载。

## 1. 构建/测试命令

### 启动与测试
```bash
# 启动 OpenCode
opencode

# 切换到对应 Agent
novel-adapter          # 小说适配器（主流程）
script-visualizer      # 剧本可视化器（分镜流程）

# 测试单个 Skill（在对应 Agent 中调用）
# 示例：在 novel-adapter 中请求"分析前 5 章生成故事线"
# 系统会自动加载 story-narrator skill
```

### 无传统构建步骤
- 无编译/打包步骤
- 无单元测试框架
- 通过实际运行 Agent/Skill 进行验证
- 修改 `.md` 配置文件后自动生效

## 2. 代码风格指南

### Agent 配置（`.opencode/agents/*.md`）
```yaml
---
description: |
  Agent 描述（多行文本，清晰说明职责）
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
color: "#3b82f6"
---
```

### Skill 配置（`.opencode/skills/*/SKILL.md`）
```yaml
---
name: skill-name                      # kebab-case
description: |
  Skill 功能描述（多行，说明输入输出）
license: MIT
compatibility: opencode
metadata:
  role: 核心创作角色
  stage: 故事线生成
  input: 小说章节文件
  output: 故事线文档
---
```

### 命名规范
| 类型 | 规范 | 示例 |
|------|------|------|
| Agent 名称 | kebab-case | `novel-adapter` |
| Skill 名称 | kebab-case | `story-narrator` |
| 文件名 | kebab-case + .md | `novel-adapter.md` |
| 项目文件夹 | 用户自定义 | `穿越之嫡女/` |
| 数据文件 | snake_case + .json/.md | `project.json` |
| 章节文件 | `chapter_XX.txt` | `chapter_01.txt` |

### 文件格式规范
- **JSON**：UTF-8，2 空格缩进，ISO 8601 日期，snake_case 键名
- **Markdown**：UTF-8，`#` 标题（最多 3 级），指定语言的代码块

### 目录结构约束
**重要**：所有 skill 必须平铺在 `.opencode/skills/` 目录下，路径格式：`.opencode/skills/{skill_name}/SKILL.md`，**不支持子目录分类**。

## 3. Agent 职责

### novel-adapter（小说适配器）
**职责**：小说→故事线→大纲→资产→剧本→分镜（完整流程）

**新增功能**：
- 智能进度检测：自动检测项目当前进度
- 从任意阶段开始：用户可选择从故事线/大纲/资产/剧本/分镜阶段开始
- 文件完整性校验：检查前置文件是否存在
- 自动备份：从头开始时自动备份旧项目

**权限**：`story-*`, `outline-*`, `review-*`, `asset-extractor`, `jimeng-asset-promptor`, `asset-style-reviewer`, `script-*`, `shot-*`, `seedance`, `video-*`

## 4. 核心设计原则

### Question 工具强制使用规范
**所有用户选择交互必须使用 question 工具，绝对禁止用文字直接询问**

**必须使用 question 的场景**：
1. 项目创建：收集项目信息（批量询问）
2. 项目存在确认：询问是否继续
3. 故事线/大纲审核确认：review-director 审核后询问用户意见
4. 资产风格确认：发现风格问题时
5. 剧本后路径选择：继续分镜或稍后生成
6. 分镜后确认：生成视频提示词或跳过

```yaml
❌ 错误：agent: 请问小说是什么类型？
✅ 正确：使用 question 工具，提供选项供用户选择
```

### 用户意见优先原则
- 导演（review-director）审核意见仅供参考
- **无论导演是否通过，都必须询问用户意见**
- 用户的意见高于一切

### Skill 加载原则
- **禁止用文字假装完成任务**
- 涉及大纲操作必须加载 `outline-creator`
- 每个 Skill 完成后立即加载 `review-director` 审核
- 用户提出修改意见后立即加载相应 Skill

### 文件保存规则
- **覆盖模式**：所有文件使用覆盖模式，直接覆盖原文件
- **不保留版本号**：不创建备份文件
- **用户可通过 Git 回滚**：依赖版本控制

## 5. 数据文件路径

| 文件 | 路径 | 格式 | 说明 |
|------|------|------|------|
| project.json | `{项目名}/00_metadata/` | JSON | 项目元数据 |
| storyline.md | `{项目名}/02_storyline/` | Markdown | 故事线 |
| outline.json | `{项目名}/03_outline/` | JSON | 大纲数据 |
| assets.json | `{项目名}/04_assets/` | JSON | 资产清单 |
| characters.json | `{项目名}/04_assets/` | JSON | 角色提示词 |
| props.json | `{项目名}/04_assets/` | JSON | 道具提示词 |
| scenes.json | `{项目名}/04_assets/` | JSON | 场景提示词 |
| script.json | `{项目名}/05_script/` | JSON | 剧本数据 |
| storyboard.json | `{项目名}/06_storyboard/` | JSON | 分镜数据 |

详见 [FILE_FORMATS.md](./FILE_FORMATS.md) 了解完整数据格式规范。

## 6. 错误处理原则

每个 Skill 应：
1. 检查输入文件是否存在
2. 验证 JSON 格式和必填字段
3. 捕获异常并提供清晰错误信息
4. 不静默失败，明确告知用户问题

**常见错误处理**：
- 文件不存在 → 提示先执行前置步骤
- JSON 解析失败 → 显示错误位置和原因
- 缺少必填字段 → 列出缺失字段和修复建议
- 风格冲突 → 指出冲突元素和修改建议

## 7. Skill 依赖关系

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

## 8. 扩展与修改

### 添加新 Skill
1. 在 `.opencode/skills/` 目录创建新文件夹
2. 创建 `SKILL.md` 文件并添加 frontmatter
3. 在对应 Agent 的 `permission` 中添加权限
4. 更新 `ARCHITECTURE.md` 依赖关系图

### 修改现有 Skill
1. 直接编辑 `SKILL.md` 文件
2. 更新 frontmatter 或内容
3. 保存后自动生效（无需重启）

## 9. 参考文档

- [OpenCode Agents 文档](https://opencode.ai/docs/zh-cn/agents/)
- [OpenCode Skills 文档](https://opencode.ai/docs/zh-cn/skills/)
- [README.md](./README.md) - 项目说明
- [ARCHITECTURE.md](./ARCHITECTURE.md) - 架构设计
- [FILE_FORMATS.md](./FILE_FORMATS.md) - 数据格式

## 10. 版本信息

**版本**: 2.0.0
**更新日期**: 2026-02-27
**架构**: 混合架构（主 Agent + Sub-Skill）
