# 项目架构设计

本文档描述 novel-asset-prompt 项目的整体架构、skill 依赖关系和数据流。

---

## 架构概览

### 混合架构模式

本项目采用 **主 Agent + Sub-Skill** 的混合架构：

- **2 个主 Agent**：负责用户交互和流程协调
- **9 个 Skills**：提供专业领域能力

```
┌─────────────────────────────────────────────────────────────┐
│                     用户交互层                                │
├─────────────────────────────────────────────────────────────┤
│  novel-adapter        │  script-visualizer                  │
│  (小说适配器)          │  (剧本可视化器)                       │
├─────────────────────────────────────────────────────────────┤
│                     Skills 层（扁平结构）                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │story-narrator│  │outline-creator│  │review-director│     │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │script-generator││shot-designer │  │seedance      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │asset-extractor││asset-style-  │  │jimeng-asset- │      │
│  │              │  │reviewer      │  │promptor      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## Skill 依赖关系图

### novel-adapter 工作流

```
novel-adapter
│
├─→ story-narrator ────────→ storyline.md
│    └─→ review-director（审核故事线）
│
├─→ outline-creator ───────→ outline.json
│    └─→ review-director（审核大纲）
│
├─→ asset-extractor ───────→ assets.json
│
├─→ jimeng-asset-promptor ─→ characters.json
│                            props.json
│                            scenes.json
│    └─→ asset-style-reviewer（审核风格）
│
├─→ script-generator ──────→ script.json
│
└─→ shot-designer ─────────→ storyboard.json
     └─→ seedance（生成 video_prompt）
```

### script-visualizer 工作流

```
script-visualizer
│
├─→ shot-designer ─────────→ storyboard.json
│
└─→ seedance ──────────────→ video_prompt.md
```

---

## 数据流说明

### 阶段 1：故事线与大纲

```
小说章节（01_source/novel/）
    ↓
story-narrator（分析提取）
    ↓
storyline.md（02_storyline/）
    ↓
review-director（审核）
    ↓
outline-creator（规划集数）
    ↓
outline.json（03_outline/）
```

**关键数据**：
- 输入：小说章节（每章 2000-5000 字）
- 输出：storyline.md（起承转合结构）、outline.json（10-20 集大纲）
- 审核点：故事线逻辑、大纲节奏

---

### 阶段 2：资产提取与提示词

```
outline.json
    ↓
asset-extractor（收集去重）
    ↓
assets.json（04_assets/）
    ↓
jimeng-asset-promptor（生成提示词）
    ↓
characters.json / props.json / scenes.json
    ↓
asset-style-reviewer（风格审核）
    ↓
修改指导（如有问题）
```

**关键数据**：
- 输入：outline.json（包含场景、角色、道具描述）
- 输出：assets.json（去重资产清单）、提示词 JSON（3 个文件）
- 审核点：时代一致性、类型匹配度、内部统一性

---

### 阶段 3：剧本与分镜

```
outline.json + assets.json
    ↓
script-generator（生成剧本）
    ↓
script.json + script_readable.md（05_script/）
    ↓
shot-designer（设计分镜）
    ↓
storyboard.json（06_storyboard/）
    ↓
seedance（生成视频提示词）
    ↓
video_prompt.md（07_output/）
```

**关键数据**：
- 输入：outline.json、assets.json
- 输出：script.json（结构化剧本）、storyboard.json（带时间戳分镜）
- 审核点：无（自动生成）

---

## Skill 职责矩阵

| Skill | 输入 | 输出 | 审核点 | 错误处理 |
|-------|------|------|--------|---------|
| story-narrator | 小说章节 | storyline.md | 故事完整性 | 章节缺失时提示 |
| outline-creator | storyline.md | outline.json | 集数规划、节奏 | 故事线不存在时提示 |
| review-director | storyline.md / outline.json | 审核报告 | 逻辑漏洞、节奏 | 无（仅审核） |
| asset-extractor | outline.json | assets.json | 资产去重 | 大纲不存在时提示 |
| jimeng-asset-promptor | assets.json + project.json | 提示词 JSON | 风格一致性 | assets.json 不存在时提示 |
| asset-style-reviewer | 提示词 JSON + project.json | 审核报告 | 时代冲突 | 提示词文件不存在时提示 |
| script-generator | outline.json + assets.json | script.json | 对话合理性 | 资产缺失时使用默认描述 |
| shot-designer | script.json | storyboard.json | 镜头数量 | 剧本不存在时提示 |
| seedance | storyboard.json | video_prompt.md | 资产引用 | storyboard.json 不存在时提示 |

---

## 错误处理机制

### 通用错误处理策略

所有 skill 应遵循以下错误处理原则：

1. **文件不存在**：
   - 检查路径是否正确
   - 提示用户先执行前置步骤
   - 示例：`assets.json` 不存在 → 提示"请先运行 asset-extractor 提取资产"

2. **JSON 解析失败**：
   - 显示错误位置和原因
   - 建议用户检查文件格式
   - 示例：`JSON 解析失败，第 3 行第 5 列，缺少逗号`

3. **缺少必填字段**：
   - 列出缺失字段
   - 提供修复建议
   - 示例：`project.json 缺少 media_type 字段，请添加："media_type": "真人剧"`

4. **风格冲突**：
   - 指出冲突元素
   - 提供修改建议
   - 示例：`检测到现代元素"连衣裙"与 art_style="古代" 冲突`

---

## 版本兼容性

### project.json 版本

| 版本 | 新增字段 | 说明 |
|------|---------|------|
| 1.0.0 | name, type, art_style, aspect_ratio | 初始版本 |
| 2.0.0 | media_type, style_keywords | 二维交叉风格系统 |

### 迁移策略

旧项目升级时：
1. 读取现有 `project.json`
2. 保留原有字段
3. 添加 `media_type`（默认：真人剧）
4. 添加 `style_keywords`（根据 art_style + media_type 自动匹配）
5. 更新 `version` 字段为 "2.0.0"

---

## 性能优化

### 并行执行机会

以下 skill 可以并行执行：

- `asset-extractor` 完成后，可并行调用：
  - `jimeng-asset-promptor`（生成角色提示词）
  - `jimeng-asset-promptor`（生成道具提示词）
  - `jimeng-asset-promptor`（生成场景提示词）

但当前实现为顺序执行，原因：
- 保持日志清晰
- 便于错误追踪
- 避免资源竞争

### 缓存策略

- **storyline.md**：用户确认后缓存，修改后重新生成
- **outline.json**：用户确认后缓存，修改后重新生成
- **assets.json**：从 outline.json 自动提取，无缓存
- **提示词 JSON**：覆盖模式，不保留历史版本

---

## 扩展性设计

### 添加新 Skill

1. 在 `skills/` 目录创建新文件夹
2. 定义 SKILL.md 和 frontmatter
3. 在 novel-adapter.md 或 script-visualizer.md 中添加权限
4. 更新 ARCHITECTURE.md 依赖关系图

### 添加新平台支持

当前支持平台：
- **即梦 4.5**（jimeng-asset-promptor）
- **Seedance 2.0**（seedance）

未来扩展：
- 可灵平台 → `kling-promptor`
- Runway → `runway-promptor`

---

## 文件保存规则

所有文件使用**覆盖模式**：
- 直接覆盖原文件
- 不保留版本号
- 不创建备份

原因：
- 减少磁盘占用
- 避免版本混乱
- 用户可通过 Git 回滚

---

## 目录结构约束

由于 OpenCode 的技能路径约束：
- 所有 skill 必须平铺在 `skills/` 目录下
- 路径格式：`skills/{skill_name}/SKILL.md`
- 不支持子目录分类

这是框架限制，无法绕过。

---

**版本**: 1.0.0  
**创建日期**: 2026-02-27  
**更新日期**: 2026-02-27
