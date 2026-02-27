# Toonflow混合架构 - OpenCode实现

## 📋 项目概述

本项目将Toonflow的多Agent架构转换为OpenCode的**混合架构**（主Agent + Sub-Skill），用于短剧创作全流程。

### 核心功能

1. **小说导入** - 支持.txt和.md格式，自动按章节拆分
2. **故事线生成** - 分析小说，提取核心故事线
3. **大纲创作** - 生成多集短剧大纲
4. **资产管理** - 提取角色、道具、场景资产
5. **提示词生成** - 为资产生成AI绘画提示词

## 🏗️ 架构设计

### 主 Agents（2 个）
- **novel-adapter** - 小说适配器：负责小说→故事线→大纲→资产→剧本→分镜的完整流程
- **script-visualizer** - 剧本可视化器：负责分镜→视频提示词的可视化流程

### Skills（9 个，扁平目录结构）

#### 核心创作 Skills（5 个）
1. **story-narrator** - 故事叙述者：分析小说，生成故事线（起承转合结构）
2. **outline-creator** - 大纲创作者：生成多集大纲（包含章节划分、冲突设计）
3. **review-director** - 审核导演：审核故事线和大纲（识别逻辑漏洞、评估节奏）
4. **script-generator** - 剧本生成器：生成剧本数据（包含场景、对话、动作）
5. **shot-designer** - 分镜师：将剧本转换为时间戳分镜（自动计算镜头数量）

#### 资产相关 Skills（3 个）
6. **asset-extractor** - 资产去重整理器：从大纲提取资产（角色/道具/场景）
7. **asset-style-reviewer** - 风格审核员：审核资产风格一致性（检测时代冲突）
8. **jimeng-asset-promptor** - 即梦提示词生成器：生成资产提示词（支持即梦 4.5，二维交叉风格系统）

#### 视频生成 Skills（1 个）
9. **seedance** - Seedance 提示词生成器：生成视频提示词（支持即梦 Seedance 2.0 平台）

### 目录结构说明

**OpenCode 配置目录**（扁平结构）：
```
.opencode/
├── agents/                          # Agent 配置
│   ├── novel-adapter.md            # 小说适配器
│   └── script-visualizer.md        # 剧本可视化器
│
└── skills/                          # Skill 配置（扁平结构）
    ├── story-narrator/SKILL.md
    ├── outline-creator/SKILL.md
    ├── review-director/SKILL.md
    ├── script-generator/SKILL.md
    ├── shot-designer/SKILL.md
    ├── asset-extractor/SKILL.md
    ├── asset-style-reviewer/SKILL.md
    ├── jimeng-asset-promptor/SKILL.md
    └── seedance/SKILL.md
```

**注意**：由于 OpenCode 的技能路径约束，所有 skill 必须平铺在 `skills/` 目录下，不支持子目录分类。
.opencode/
├── agents/                          # 主Agent配置
│   ├── novel-adapter.md            # 小说适配器
│   └── script-visualizer.md        # 剧本可视化器
│
└── skills/                          # Skill配置
    ├── core/                        # 核心角色技能
    │   ├── story-narrator/SKILL.md
    │   ├── outline-creator/SKILL.md
    │   ├── review-director/SKILL.md
    │   ├── segment-divider/SKILL.md
    │   └── shot-designer/SKILL.md
    │
    └── utils/                       # 工具型技能
        ├── asset-extractor/SKILL.md
        ├── asset-promptors/         # 资产提示词生成（子目录）
        │   ├── role-asset-promptor/SKILL.md
        │   ├── tool-asset-promptor/SKILL.md
        │   └── scene-asset-promptor/SKILL.md
        ├── script-generator/SKILL.md
        └── video-promptor/SKILL.md  # 预留
```

### 项目文件生成结构
```
{项目名}/                           # 项目命名：只用小说名
├── 00_metadata/
│   └── project.json            # 项目元数据（包含 art_style、media_type、style_keywords）
│
├── 01_source/                  # 原始输入文件
│   └── novel/                  # 原始小说章节（按章节拆分）
│
├── 02_storyline/
│   └── storyline.md            # 故事线（起承转合结构）
│
├── 03_outline/
│   ├── outline.json            # 完整大纲数据
│   └── outline_summary.md      # 人类可读摘要
│
├── 04_assets/
│   ├── assets.json             # 去重后的资产清单
│   ├── characters.json         # 角色资产提示词
│   ├── props.json              # 道具资产提示词
│   └── scenes.json             # 场景资产提示词
│
├── 05_script/
│   ├── script.json             # 完整剧本数据
│   └── script_readable.md      # 人类可读剧本
│
├── 06_storyboard/
│   └── storyboard.json         # 完整分镜数据（带时间戳）
│
└── 07_output/
    ├── 角色提示词.md
    ├── 道具提示词.md
    ├── 场景提示词.md
    ├── 剧本可读.md
    └── 视频提示词.md
```

### 文件保存规则
- **覆盖模式**：所有文件使用覆盖模式，直接覆盖原文件，不保留版本号
- **项目命名**：项目文件夹只用小说名
- **资产提示词**：characters/props/scenes各自保存为一个JSON文件

## 🚀 使用方法

### 0. 导入小说（首次使用必做）

在使用novel-adapter之前，必须先导入小说文件：

```bash
# 切换到novel-adapter (使用Tab键)

# 提供小说文件路径
D:\novels\穿越之嫡女.txt

# 或者使用相对路径
./novels/穿越之嫡女.md
```

**系统会自动**：
- 读取小说文件内容
- 按章节拆分（支持.md和.txt格式）
- 创建项目目录结构
- 保存章节文件
- 生成项目元数据

**完成后提示**：
```
小说已导入成功！共识别到50章，可以开始创作了~
```

详细说明请查看 [NOVEL_IMPORT_GUIDE.md](./NOVEL_IMPORT_GUIDE.md)

---

### 1. 小说→大纲流程

```bash
# 启动OpenCode
opencode

# 切换到novel-adapter (使用Tab键)

# 发起请求
请帮我分析这本小说的前20章，生成10集短剧大纲，每集3分钟
```

**novel-adapter自动协调**：
1. 加载story-narrator → 生成故事线
2. 加载review-director → 审核故事线
3. 询问用户意见
4. 加载outline-creator → 生成10集大纲
5. 加载review-director → 审核大纲
6. 询问用户意见
7. 加载asset-extractor → 提取资产清单
8. 加载role/tool/scene-asset-promptor → 生成图片提示词

### 2. 剧本→分镜流程

```bash
# 切换到script-visualizer (使用Tab键)

# 发起请求
请根据剧本生成分镜
```

**script-visualizer自动协调**：
1. 询问选择片段
2. 加载segment-divider → 划分片段
3. 询问宫格数量（默认4宫格）
4. 加载shot-designer → 生成分镜提示词
5. 询问是否生成分镜图

## 🎨 核心特性

### ✅ 专业术语风格
- narrator、creator、director等后缀
- 清晰表达专业角色职责

### ✅ 完整业务流程
- novel-adapter：小说→故事线→大纲→资产
- script-visualizer：剧本→片段→分镜→图片

### ✅ 高度可复用
- Skills可在不同Agent间复用
- 如review-director可审核故事线和大纲

### ✅ 纯配置实现
- 无需编写代码
- 易于维护和扩展

### ✅ 符合OpenCode设计理念
- Agent协调流程
- Skill提供专业能力

## 📝 配置说明

### Agent 配置示例
```yaml
---
description: "小说适配器：负责将小说转换为短剧大纲和资产"
mode: primary
model: anthropic/claude-sonnet-4-20250514
temperature: 0.3
tools:
  skill: true
permission:
  skill:
    "story-*": allow
    "outline-*": allow
    "review-*": allow
    "asset-*": allow
    "script-*": allow
    "shot-*": allow
    "seedance": allow
---
```

### Skill 配置示例
```yaml
---
name: story-narrator
description: "故事叙述者：分析小说生成故事线"
license: MIT
compatibility: opencode
metadata:
  role: 核心创作角色
  stage: 故事线生成
---
```

## ⚠️ 注意事项

1. **命名规范**：使用小写字母和连字符（如：story-narrator）
2. **目录结构**：由于 OpenCode 的技能路径约束，所有 skill 必须平铺在 `skills/` 目录下
3. **Frontmatter**：每个 Agent 和 Skill 都必须有完整的 frontmatter
4. **权限控制**：Agent 通过 permission 控制 skill 访问
5. **风格系统**：project.json 必须包含 art_style、media_type、style_keywords 字段

## 🔧 自定义和扩展

### 添加新 Skill
1. 在 `skills/` 目录创建新文件夹（如：`skills/my-new-skill/`）
2. 创建 SKILL.md 文件
3. 添加 frontmatter 和内容
4. 在 Agent 的 permission 中添加权限

### 修改现有 Skill
1. 直接编辑 SKILL.md 文件
2. 更新 frontmatter 或内容
3. 保存后自动生效

## 📚 参考文档

- [OpenCode Agents 文档](https://opencode.ai/docs/zh-cn/agents/)
- [OpenCode Skills 文档](https://opencode.ai/docs/zh-cn/skills/)
- [ARCHITECTURE.md](./ARCHITECTURE.md) - 架构设计文档
- [FILE_FORMATS.md](./FILE_FORMATS.md) - 数据格式说明

## 🎯 后续计划

- [ ] 支持多语言小说分析
- [ ] 添加更多视频平台支持（可灵、Runway 等）
- [ ] 优化资产去重算法
- [ ] 添加自动化测试机制

---

**版本**: 2.0.0  
**更新日期**: 2026-02-27  
**架构**: 混合架构（主Agent + Sub-Skill）
