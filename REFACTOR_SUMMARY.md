# 分镜系统重构总结

## 重构概述

**重构日期**：2025-02-26

**重构目标**：
- 简化分镜生成流程，从"分段→分镜"两步改为直接生成"时间戳分镜"
- 移除segment-divider技能，整合功能到shot-designer
- 保持与script-visualizer的独立性，支持灵活使用
- 自动集成seedance视频提示词生成（无需用户确认）
- 优化文件组织结构，添加"07_output"目录统一存放所有用户可读文件

---

## 重构内容

### 1. 移除segment-divider技能

**原因**：简化流程，减少冗余步骤

**操作**：
- 删除 `.opencode/skills/core/segment-divider/` 目录
- 从novel-adapter.md中移除segment相关权限和引用
- 从script-visualizer.md中移除segment-divider调用
- 更新FILE_FORMATS.md，移除segment相关格式

### 2. 升级shot-designer技能

**新功能**：
- ✅ 自动计算镜头数量（基于剧本长度）
- ✅ 直接生成时间戳分镜（0-3秒、3-6秒...）
- ✅ 生成完整的镜头信息（scene、action、image_prompt、camera、lighting、assets、dialogue）
- ✅ 生成image_prompt（video_prompt留空，由seedance生成）
- ✅ 扁平化输出结构（无嵌套segments）

**输入文件**：
- `{项目名}/07_output/剧本可读.md`
- `{项目名}/04_assets/assets.json`
- `{项目名}/00_metadata/project.json`

**输出文件**：
- `{项目名}/06_storyboard/storyboard.json`
- `{项目名}/06_storyboard/storyboard_readable.md`

**自动计算逻辑**：
```
<500字  → 15秒（3-4个镜头）
500-1000字 → 30秒（5-6个镜头）
1000-1500字 → 45秒（7-8个镜头）
>1500字 → 60秒（9-10个镜头）
```

### 3. 自动集成seedance技能

**新功能**：
- ✅ shot-designer完成后自动调用seedance（无需用户确认）
- ✅ seedance读取storyboard.json生成视频提示词
- ✅ 更新storyboard.json的video_prompt字段
- ✅ 生成独立的视频提示词.md文件

**职责分离**：
- **shot-designer**：生成分镜基础信息（image_prompt、camera、assets等）
- **seedance**：生成专业Seedance视频提示词（时间戳、动作、音效、对话）

**输出文件**：
- 更新 `{项目名}/06_storyboard/storyboard.json`（填充video_prompt字段）
- 生成 `{项目名}/07_output/视频提示词.md`（可直接复制到即梦平台）

### 4. 新增"07_output"目录

**目的**：使用中文命名的用户友好型文件，方便用户直接查看和使用，保持目录结构一致性

**目录结构**：
```
{项目名}/07_output/
├─ 剧本可读.md         # 剧本可读版
├─ 角色提示词.md       # 角色四视图提示词（可读版）
├─ 道具提示词.md       # 道具提示词（可读版）
├─ 场景提示词.md       # 场景提示词（可读版）
└─ 视频提示词.md       # Seedance视频提示词（可读版）
```

**文件来源**：
- `剧本可读.md` ← script-generator生成
- `角色提示词.md` ← role-asset-promptor生成
- `道具提示词.md` ← tool-asset-promptor生成
- `场景提示词.md` ← scene-asset-promptor生成
- `视频提示词.md` ← seedance生成

**优势**：
- ✅ 中文文件名，用户友好
- ✅ 集中存放，便于查阅
- ✅ 可直接复制使用（特别是视频提示词.md）
- ✅ 与JSON文件分离，清晰明了
- ✅ 07_output编号与00-06保持一致

### 5. 更新FILE_FORMATS.md

**新增格式**：
- `storyboard.json` - 时间戳分镜数据（扁平化结构）
- `storyboard_readable.md` - 分镜脚本可读版
- `video_prompts.md` - Seedance视频提示词（可读版，存放在"07_output"目录）

**路径变更**：
- `script_readable.md` → `{项目名}/07_output/剧本可读.md`
- `characters_readable.md` → `{项目名}/07_output/角色提示词.md`
- `props_readable.md` → `{项目名}/07_output/道具提示词.md`
- `scenes_readable.md` → `{项目名}/07_output/场景提示词.md`
- `video_prompts.md` → `{项目名}/07_output/视频提示词.md`

**移除格式**：
- `segments.json` - 片段划分数据（已废弃）
- `segment_shots.json` - 片段镜头数据（已废弃）

---

## 新的分镜流程

### 方案对比

| 方案 | 优点 | 缺点 |
|------|------|------|
| **方案A：完全合并**（采用✅） | 一步到位，自动判断，减少用户决策 | 需要智能计算镜头数量 |
| 方案B：保留片段划分 | 灵活控制每个片段的镜头数 | 多一步操作，流程复杂 |

### 采用方案A的原因

根据用户反馈和实际使用场景：
1. 用户更关心"最终有多少个镜头"，而非"如何划分片段"
2. 自动计算镜头数量更智能，减少用户负担
3. 一步到位的体验更流畅
4. script-visualizer仍可独立使用，满足精细调整需求
5. seedance自动集成，无需用户手动请求

### 新工作流

```
剧本可读.md → shot-designer → storyboard.json (含image_prompt)
                                         ↓
                                  seedance自动调用
                                         ↓
                    更新storyboard.json (填充video_prompt) +
                    生成视频提示词.md到"07_output"目录
                                         ↓
                                  用户直接使用或导入script-visualizer
```

---

## 技术细节

### shot-designer技能结构

**SKILL.md内容**：
1. 技能描述：专业的影视分镜师，负责将剧本转换为时间戳分镜
2. 输入输出：清晰的文件路径
3. 自动计算规则：基于剧本长度的镜头数量计算
4. 输出格式：完整的storyboard.json + storyboard_readable.md示例

**字段说明**：
- `time_range`: "0-3秒"（时间戳）
- `duration`: "3秒"（镜头时长）
- `camera`：shot_size、angle、movement（镜头参数）
- `lighting`：光线描述
- `dialogue`：台词数组
- `image_prompt`：图片生成提示词（shot-designer生成）
- `video_prompt`：视频生成提示词（初始为占位符，由seedance填充）

### seedance自动调用

**触发时机**：shot-designer完成后立即自动调用

**输入**：
- `{项目名}/06_storyboard/storyboard.json`（包含镜头基础信息）

**输出**：
- 更新 `{项目名}/06_storyboard/storyboard.json`（填充video_prompt字段）
- 生成 `{项目名}/07_output/视频提示词.md`（即梦平台可直接使用的格式）

**提示词格式**：
```
0-3秒：大特写平视镜头，林晓晓眼部特写...。音效：轻微的呼吸声和衣物摩擦声。
```

### 文件组织结构

**双目录策略**：
- `{项目名}/04_assets/` - 存放JSON文件（机器可读）
- `{项目名}/07_output/` - 存放MD文件（人类可读）

**优势**：
- 清晰分离数据和可读文件
- 用户可直接打开"07_output"目录查看所有可读文件
- JSON文件供程序读取，MD文件供用户查看
- 07_output编号与00-06保持一致性

---

## 用户体验优化

### 之前流程

1. 划分片段（用户输入片段数量）
2. 为每个片段分镜（用户输入片段序号、宫格数）
3. 手动请求视频提示词生成

### 现在流程

1. 自动生成分镜（一步到位）
2. 自动生成视频提示词（无需请求）

### 改进点

- ✅ 减少交互步骤
- ✅ 自动智能计算
- ✅ 自动生成视频提示词
- ✅ 保留完整上下文（用户决策历史）
- ✅ 中文文件名，用户友好
- ✅ 仍支持script-visualizer独立使用

---

## 文件变更清单

### 删除文件
- `.opencode/skills/core/segment-divider/SKILL.md`

### 修改文件

1. **`.opencode/agents/novel-adapter.md`**
   - 移除segment-*权限
    - 添加seedance权限
    - 更新分镜生成流程（step 6.1-6.4）
    - 添加自动seedance调用（step 6.2）
    - 更新分镜阶段特点说明
    - 更新文件路径引用（readable.md → 07_output/）

2. **`.opencode/agents/script-visualizer.md`**
   - 移除segment-divider调用
   - 直接调用shot-designer

3. **`.opencode/skills/core/shot-designer/SKILL.md`**
   - 添加自动计算逻辑
   - 更新输出格式（扁平化结构）
   - 添加时间戳字段
   - 移除video_prompt生成（留空占位符）

4. **`.opencode/skills/utils/asset-promptors/role-asset-promptor/SKILL.md`**
   - 更新输出路径：`characters_readable.md` → `07_output/角色提示词.md`

5. **`.opencode/skills/utils/asset-promptors/tool-asset-promptor/SKILL.md`**
   - 更新输出路径：`props_readable.md` → `07_output/道具提示词.md`

6. **`.opencode/skills/utils/asset-promptors/scene-asset-promptor/SKILL.md`**
   - 更新输出路径：`scenes_readable.md` → `07_output/场景提示词.md`

7. **`.opencode/skills/core/script-generator/SKILL.md`**
   - 更新输出路径：`script_readable.md` → `07_output/剧本可读.md`

8. **`.opencode/skills/core/review-director/SKILL.md`**
   - 更新输入路径：`script_readable.md` → `07_output/剧本可读.md`

9. **`.opencode/skills/core/shot-designer/SKILL.md`**
   - 更新输入路径：`script_readable.md` → `07_output/剧本可读.md`

10. **`.opencode/skills/utils/asset-style-reviewer/SKILL.md`**
   - 更新输入路径引用

11. **`FILE_FORMATS.md`**
   - 新增项目目录结构说明（包含"07_output"目录）
   - 新增storyboard.json格式
   - 新增video_prompts.md格式（存放在"07_output"目录）
   - 更新script_readable.md路径（→ 07_output/剧本可读.md）
   - 更新characters_readable.md路径（→ 07_output/角色提示词.md）
   - 更新props_readable.md路径（→ 07_output/道具提示词.md）
   - 更新scenes_readable.md路径（→ 07_output/场景提示词.md）
   - 新增项目目录结构说明
   - 更新工作流程表
   - 更新数据流向图
   - 移除segment相关格式

13. **`REFACTOR_SUMMARY.md`**（本文档）
   - 记录所有重构内容和变更
   - 更新目录说明（"用户查阅" → "07_output"）
   - 添加剧本可读.md的路径变更

---

## 后续工作

- [x] 添加"07_output"目录
- [x] 将剧本可读.md移至07_output
- [x] 自动集成seedance技能
- [x] 更新所有相关文件路径
- [x] 保持目录结构编号一致性（00-07）
- [ ] 测试新流程的完整性和准确性
- [ ] 收集用户反馈，优化自动计算逻辑
- [ ] 考虑添加手动调整镜头数量的选项

---

**版本**: 2.1.0  
**最后更新**: 2025-02-26
