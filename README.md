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

### 主Agents（2个）
- **novel-adapter** - 小说适配器：负责小说→大纲→资产的完整流程
- **script-visualizer** - 剧本可视化器：负责剧本→分镜→图片的可视化流程

### Skills（11个）

#### 核心角色Skills（5个）
1. **story-narrator** - 故事叙述者：分析小说，生成故事线
2. **outline-creator** - 大纲创作者：生成多集大纲
3. **review-director** - 审核导演：审核故事线和大纲
4. **segment-divider** - 片段划分师：划分剧本片段
5. **shot-designer** - 分镜设计师：设计分镜和提示词

#### 工具型Skills（6个）
6. **asset-extractor** - 资产去重整理器：收集、去重、规范化资产
7. **role-asset-promptor** - 角色资产提示词生成器
8. **tool-asset-promptor** - 道具资产提示词生成器
9. **scene-asset-promptor** - 场景资产提示词生成器
10. **script-generator** - 剧本生成器
11. **video-promptor** - 视频提示词生成器（预留）

## 📁 目录结构

### OpenCode配置目录
```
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
projects/
└── {小说名}/                       # 项目命名：只用小说名
    ├── 00_metadata/
    │   ├── project.json            # 项目配置
    │   └── progress.json           # 当前进度
    │
    ├── 01_source/                  # 原始输入文件
    │   ├── novel/                  # 原始小说章节
    │   └── reference/              # 参考素材（可选）
    │
    ├── 02_storyline/
    │   └── storyline.md            # 故事线（覆盖模式）
    │
    ├── 03_outline/
    │   ├── outline.json            # 完整大纲数据（覆盖）
    │   └── outline_summary.md      # 人类可读摘要（覆盖）
    │
    ├── 04_assets/
    │   ├── assets.json             # 去重后的资产清单
    │   ├── characters.json         # 角色资产提示词集合
    │   ├── props.json              # 道具资产提示词集合
    │   └── scenes.json             # 场景资产提示词集合
    │
    ├── 05_script/
    │   ├── script.json             # 完整剧本数据
    │   └── script_readable.md      # 人类可读剧本
    │
    └── 06_storyboard/
        ├── storyboard.json         # 完整分镜数据
        └── segments/               # 按片段分（可选）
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

### Agent配置示例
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
---
```

### Skill配置示例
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
2. **目录结构**：确保SKILL.md文件在正确的目录中
3. **Frontmatter**：每个Agent和Skill都必须有完整的frontmatter
4. **权限控制**：Agent通过permission控制skill访问

## 🔧 自定义和扩展

### 添加新Skill
1. 在对应目录创建新文件夹
2. 创建SKILL.md文件
3. 添加frontmatter和内容
4. 在Agent的permission中添加权限

### 修改现有Skill
1. 直接编辑SKILL.md文件
2. 更新frontmatter或内容
3. 保存后自动生效

## 📚 参考文档

- [OpenCode Agents文档](https://opencode.ai/docs/zh-cn/agents/)
- [OpenCode Skills文档](https://opencode.ai/docs/zh-cn/skills/)
- [Toonflow原始架构文档](./AI_AGENTS_DOCUMENT.md)

## 🎯 后续计划

- [ ] 实现video-promptor功能
- [ ] 添加更多资产类型支持
- [ ] 优化资产去重算法
- [ ] 支持多语言小说分析

---

**版本**: 1.0.0  
**更新日期**: 2026-02-25  
**架构**: 混合架构（主Agent + Sub-Skill）
