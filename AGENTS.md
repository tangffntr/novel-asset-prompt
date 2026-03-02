# AGENTS.md - novel-asset-prompt 项目指南

## 项目概述
Toonflow 混合架构的 OpenCode 实现，用于短剧创作全流程（小说→故事线→大纲→资产→剧本→分镜→视频提示词）。本项目为 Markdown 配置文件（无 .ts/.js 代码），使用 OpenCode 框架自动加载。

## 快速参考
| 项目 | 说明 |
|------|------|
| 启动 | `opencode` → `novel-adapter` |
| 核心 | 所有用户交互必须用 `question` 工具 |
| 规则 | 用户意见 > 导演审核 |
| 文件 | 覆盖模式，依赖 Git 回滚 |
| 结构 | Skill 必须平铺在 `.opencode/skills/` |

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
description: Agent 描述（多行文本，清晰说明职责）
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
color: "#3b82f6"
---
```

### Skill 配置（`.opencode/skills/*/SKILL.md`）
```yaml
---
name: skill-name          # kebab-case
description: |
  Skill 功能描述（多行，说明输入输出）
license: MIT
compatibility: opencode
metadata:
  role: 核心创作角色
  stage: 故事线生成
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
- **目录结构**：所有 skill 必须平铺在 `.opencode/skills/` 目录下，**不支持子目录分类**
- **添加/修改 Skill**：创建文件夹和 `SKILL.md`，在 Agent 的 `permission` 中添加权限，自动生效

## 3. Agent 职责

### novel-adapter（小说适配器）
小说→故事线→大纲→资产→剧本→分镜（完整流程）。支持智能进度检测、从任意阶段开始、文件完整性校验、自动备份。权限：`story-*`, `outline-*`, `review-*`, `asset-*`, `script-*`, `shot-*`, `seedance`。

详见 [ARCHITECTURE.md](./ARCHITECTURE.md) 了解完整架构设计。

## 4. 核心设计原则 ⭐

### Question 工具强制使用
**所有用户选择交互必须使用 question 工具，绝对禁止用文字直接询问**

**必须使用 question 的场景**：
1. 项目创建（批量询问项目信息）
2. 项目存在确认
3. 故事线/大纲审核确认（review-director 审核后）
4. 资产风格确认
5. 剧本后路径选择（继续分镜或稍后生成）
6. 分镜后确认（生成视频提示词或跳过）

```yaml
❌ 错误：agent: 请问小说是什么类型？
✅ 正确：使用 question 工具，提供选项供用户选择
```

### 用户意见优先
- 导演审核仅供参考，**无论导演是否通过，都必须询问用户意见**
- 用户的意见高于一切

### Skill 加载原则
- **禁止用文字假装完成任务**
- 涉及大纲操作必须加载 `outline-creator`
- 每个 Skill 完成后立即加载 `review-director` 审核
- 用户提出修改意见后立即加载相应 Skill

### 文件保存规则
- **覆盖模式**：直接覆盖原文件，不保留版本号
- **用户可通过 Git 回滚**

## 5. 数据文件路径

| 文件 | 路径 | 说明 |
|------|------|------|
| project.json | `{项目名}/00_metadata/` | 项目元数据 |
| storyline.md | `{项目名}/02_storyline/` | 故事线 |
| outline.json | `{项目名}/03_outline/` | 大纲数据 |
| assets.json | `{项目名}/04_assets/` | 资产清单 |
| characters.json | `{项目名}/04_assets/` | 角色提示词 |
| props.json | `{项目名}/04_assets/` | 道具提示词 |
| scenes.json | `{项目名}/04_assets/` | 场景提示词 |
| script.json | `{项目名}/05_script/` | 剧本数据 |
| storyboard.json | `{项目名}/06_storyboard/` | 分镜数据 |

详见 [FILE_FORMATS.md](./FILE_FORMATS.md) 了解完整数据格式规范。

## 6. 错误处理原则

每个 Skill 应：检查输入文件、验证 JSON 格式、捕获异常、明确错误信息。

**常见错误处理**：
- 文件不存在 → 提示先执行前置步骤
- JSON 解析失败 → 显示错误位置和原因
- 缺少必填字段 → 列出缺失字段和修复建议
- 风格冲突 → 指出冲突元素和修改建议

## 7. Skill 依赖关系

```
story-narrator → storyline.md → review-director
outline-creator → outline.json → review-director
asset-extractor → assets.json → jimeng-asset-promptor → asset-style-reviewer
script-generator → script.json → shot-designer → storyboard.json → seedance
```

## 8. 参考文档

- [OpenCode Agents 文档](https://opencode.ai/docs/zh-cn/agents/)
- [OpenCode Skills 文档](https://opencode.ai/docs/zh-cn/skills/)
- [README.md](./README.md) - [ARCHITECTURE.md](./ARCHITECTURE.md) - [FILE_FORMATS.md](./FILE_FORMATS.md)

---

**版本**: 2.0.0 | **更新日期**: 2026-02-27 | **架构**: 混合架构（主 Agent + Sub-Skill）
