# 项目文件格式定义

本文档定义了项目中所有JSON数据文件的标准格式。

## 📁 项目目录结构

```
{项目名}/
├─ 00_metadata/
│  └─ project.json                    # 项目元数据
├─ 01_source/
│  └─ novel/                          # 小说原文（分章节）
├─ 02_storyline/
│  └─ storyline.md                    # 故事线叙述
├─ 03_outline/
│  ├─ outline.json                    # 大纲数据
│  └─ outline_summary.md              # 大纲摘要
├─ 04_assets/
│  ├─ assets.json                     # 资产清单（去重）
│  ├─ characters.json                 # 角色提示词（JSON）
│  ├─ props.json                      # 道具提示词（JSON）
│   ├─ scenes.json                     # 场景提示词（JSON）
│  └─ style_review_report.json        # 风格审核报告
├─ 05_script/
│  └─ script.json                     # 剧本数据（JSON）
├─ 06_storyboard/
│  └─ storyboard.json                 # 分镜数据（JSON）
└─ 07_output/                         # 👈 用户友好的输出文件
   ├─ 剧本可读.md                     # 剧本可读版
   ├─ 角色提示词.md                   # 角色四视图提示词（可读版）
   ├─ 道具提示词.md                   # 道具提示词（可读版）
   ├─ 场景提示词.md                   # 场景提示词（可读版）
   └─ 视频提示词.md                   # Seedance视频提示词（可读版）
```

**目录说明**：
- **00-06文件夹**：存放结构化数据（JSON格式），供程序读取
- **07_output文件夹**：存放用户可读的Markdown文件，使用中文命名，便于用户直接查看和使用
- **双文件策略**：重要资产同时生成JSON（机器可读）和MD（人类可读）两种格式

---

## 📄 文件格式列表

### 1. project.json - 项目元数据

路径：`{项目名}/00_metadata/project.json`

```json
{
  "name": "穿越之嫡女",
  "version": "2.0.0",
  "skills_version": "2.0.0",
  "type": "言情",
  "art_style": "古代玄幻",
  "media_type": "真人剧",
  "style_keywords": "仙侠剧写实风格，电影级光影，特效质感",
  "aspect_ratio": "9:16",
  "description": "现代女性穿越到古代，利用现代知识改变命运，成为人生赢家的励志故事。",
  "created_at": "2025-02-25T10:30:00Z",
  "updated_at": "2025-02-25T15:45:00Z",
  "target_episodes": 10,
  "duration_per_episode": 180,
  "total_chapters": 50,
  "status": "in_progress",
  "current_stage": "outline"
}
```

**字段说明**：
- `name`: 项目名称（小说名）
- `version`: 项目元数据版本（用于迁移兼容）
- `skills_version`: 使用的 skill 版本（用于回滚）
- `type`: 小说类型（玄幻/科幻/言情/武侠/都市/历史/悬疑/恐怖/同人/其他）
- `art_style`: 时代画风（古代/古代玄幻/古代武侠/现代/现代都市/未来/奇幻）
- `media_type`: 表现形式（真人剧/漫剧/动画 (2D/3D)/水墨动画/游戏 CG/AI 数字人）
- `style_keywords`: 风格关键词（根据 art_style+media_type 自动生成）
- `aspect_ratio`: 影片比例（9:16/16:9/1:1/4:3/21:9）
- `description`: 项目简介（50-200字）
- `created_at`: 项目创建时间（ISO 8601格式）
- `updated_at`: 最后更新时间（ISO 8601格式）
- `target_episodes`: 目标集数
- `duration_per_episode`: 单集时长（秒）
- `total_chapters`: 总章节数
- `status`: 项目状态（ready/in_progress/completed）
 - `current_stage`: 当前阶段（imported/storyline/outline/assets/script/storyboard/video_prompts/completed）

   可选值说明:
   - imported: 小说已导入
   - storyline: 故事线已生成
   - outline: 大纲已生成
   - assets: 资产已生成
   - script: 剧本已生成
   - storyboard: 分镜已生成（未生成视频提示词）
   - video_prompts: 视频提示词已生成
   - completed: 全部完成

   说明:
   - storyboard: 分镜已完成，系统已自动优化时长，用户可选择生成视频提示词或跳过
   - video_prompts: 视频提示词已生成，这是最终环节
   - completed: 用户选择跳过视频提示词或已完成视频提示词生成

---

### 2. outline.json - 大纲数据

路径：`{项目名}/03_outline/outline.json`

```json
{
  "project_name": "穿越之嫡女",
  "total_episodes": 10,
  "target_duration": 60,
  "episodes": [
    {
      "episodeIndex": 1,
      "title": "穿越重生",
      "chapterRange": [1, 2, 3],
      "scenes": [
        {
          "name": "林府-主卧",
          "description": "古代富贵人家府邸的主卧室。宽敞明亮，红木家具，雕花大床，丝绸帷幔。朝南有落地窗，窗外是花园。"
        }
      ],
      "characters": [
        {
          "name": "林晓晓",
          "description": "20岁现代女性，穿越到古代。拥有神秘手环，获得超能力，擅长利用现代知识改变命运。"
        }
      ],
      "props": [
        {
          "name": "神秘银色手环",
          "description": "银色金属手环，镶嵌蓝色宝石。拥有神秘力量，可以预知危险、治愈伤痛、开启空间。"
        }
      ],
      "coreConflict": "林晓晓想要保护母亲 vs 继母设计陷害",
      "outline": "林晓晓穿着现代服装醒来，发现自己躺在一个陌生的古代房间。丫鬟小翠进来告诉她，她现在是林府的大小姐。继母派人来传话，要在宴会上给林晓晓下套。林晓晓利用现代知识化解了危机，获得父亲的赞赏。",
      "openingHook": "林晓晓猛地睁开眼，看到的是雕花木梁和罗纱帷幔",
      "keyEvents": [
        "林晓晓醒来发现自己穿越",
        "丫鬟小翠进门，告知现状",
        "继母派人来传话，设下圈套",
        "林晓晓利用现代知识化解危机"
      ],
      "emotionalCurve": "3(困惑)→6(警觉)→8(对抗)→5(暂时安全)",
      "visualHighlights": [
        "林晓晓看着铜镜中的陌生面孔",
        "小翠跪在地上发抖",
        "林晓晓冷冷地看着来传话的家丁"
      ],
      "endingHook": "继母得知计划失败，眼中闪过一丝阴狠",
      "classicQuotes": [
        "既来之，则安之",
        "这古代的把戏，也太低级了"
      ]
    }
  ]
}
```

**字段说明**：
- `project_name`: 项目名称
- `total_episodes`: 总集数
- `target_duration`: 单集目标时长（秒）
- `episodes`: 集合数组
  - `episodeIndex`: 集数索引（从1开始）
  - `title`: 集标题（8字内）
  - `chapterRange`: 关联章节范围
  - `scenes`: 场景列表
  - `characters`: 出场角色列表
  - `props`: 关键道具列表
  - `coreConflict`: 核心矛盾
  - `outline`: 剧情主干（100-300字）
  - `openingHook`: 开场钩子
  - `keyEvents`: 关键事件数组（4个元素）
  - `emotionalCurve`: 情绪曲线
  - `visualHighlights`: 视觉高光数组
  - `endingHook`: 结尾悬念
  - `classicQuotes`: 金句数组

---

### 3. assets.json - 资产清单（去重后）

路径：`{项目名}/04_assets/assets.json`

```json
{
  "characters": [
    {
      "id": "char_001",
      "name": "林晓晓",
      "aliases": ["女主", "大小姐", "林府小姐"],
      "description": "20岁现代女性，穿越到古代。拥有神秘手环，获得超能力，擅长利用现代知识改变命运。",
      "appearances": [1,2,3,4,5,6,7,8,9,10],
      "first_appearance": 1,
      "last_appearance": 10,
      "total_appearances": 10,
      "importance": "主角",
      "tags": ["现代", "穿越者", "手环主人"]
    }
  ],
  "props": [
    {
      "id": "prop_001",
      "name": "神秘银色手环",
      "aliases": ["手环", "银手环", "神秘手环"],
      "description": "银色金属手环，镶嵌蓝色宝石。拥有神秘力量，可以预知危险、治愈伤痛、开启空间。",
      "owner": "林晓晓",
      "appearances": [1,3,5,7,9],
      "first_appearance": 1,
      "total_appearances": 5,
      "importance": "核心道具"
    }
  ],
  "scenes": [
    {
      "id": "scene_001",
      "name": "林府-主卧",
      "aliases": ["卧室", "大小姐房间", "古府卧室"],
      "description": "古代富贵人家府邸的主卧室。宽敞明亮，红木家具，雕花大床，丝绸帷幔。朝南有落地窗，窗外是花园。",
      "appearances": [1,2,3],
      "first_appearance": 1,
      "total_appearances": 3,
      "type": "室内",
      "atmosphere": "古色古香"
    }
  ]
}
```

**字段说明**：
- `characters`: 角色数组
  - `id`: 唯一标识符
  - `name`: 角色名称
  - `aliases`: 别名数组
  - `description`: 描述
  - `appearances`: 出现集数数组
  - `first_appearance`: 首次出现集数
  - `last_appearance`: 最后出现集数
  - `total_appearances`: 总出现次数
  - `importance`: 重要性（主角/配角/路人）
  - `tags`: 标签数组
- `props`: 道具数组（结构同characters，额外增加owner字段）
- `scenes`: 场景数组
  - 增加字段：`type`（室内/室外）、`atmosphere`（氛围）

---

### 4. characters.json - 角色提示词集合（支持多版本）

路径：`{项目名}/04_assets/characters.json`

**多版本结构**（当检测到服装/年龄/外貌重大变化时）：

```json
{
  "characters": [
    {
      "id": "char_001",
      "name": "林晓晓",
      "base_description": "20岁现代女性，穿越到古代。拥有神秘手环，获得超能力，擅长利用现代知识改变命运。",
      "version_detection": {
        "has_multiple_versions": true,
        "detection_reason": "服装变化:现代休闲装→初穿古装→精致古装",
        "total_versions": 3,
        "change_points": [
          {"episode": 3, "change_type": "服装", "from": "现代休闲装", "to": "初穿古装", "applies_from": 4},
          {"episode": 7, "change_type": "服装", "from": "初穿古装", "to": "精致古装", "applies_from": 8}
        ]
      },
      "versions": [
        {
          "version_id": "v1",
          "version_name": "现代装",
          "applicable_episodes": [1, 2, 3],
          "appearance_changes": {
            "costume": "现代休闲装（白色T恤+蓝色牛仔裤）",
            "age": "20岁",
            "physical_traits": "现代女性，黑色披肩发"
          },
          "four_view_prompts": {
            "view_1_headshot": "20岁现代女性，黑色披肩发，白色T恤，牛仔裤，面容迷茫",
            "view_2_full_front": "20岁现代女性，身穿白色T恤和蓝色牛仔裤，黑色披肩发，自然站立",
            "view_3_full_side": "20岁现代女性，身穿白色T恤和蓝色牛仔裤，左侧90度全身视图",
            "view_4_full_back": "20岁现代女性，身穿白色T恤和蓝色牛仔裤，背面全身视图"
          }
        },
        {
          "version_id": "v2",
          "version_name": "古装初学",
          "applicable_episodes": [4, 5, 6, 7],
          "appearance_changes": {
            "costume": "初穿古装（淡青色交领长衫，动作略显生硬）",
            "age": "20岁",
            "physical_traits": "古装但不熟练，木簪束起"
          },
          "four_view_prompts": {
            "view_1_headshot": "20岁女性，淡青色交领长衫，木簪束发，表情好奇",
            "view_2_full_front": "20岁女性，身穿淡青色交领长衫，白色宽腿长裤，木簪束发",
            "view_3_full_side": "20岁女性，身穿淡青色交领长衫，左侧90度全身视图",
            "view_4_full_back": "20岁女性，身穿淡青色交领长衫，背面全身视图，木簪发髻"
          }
        },
        {
          "version_id": "v3",
          "version_name": "古装精致",
          "applicable_episodes": [8, 9, 10],
          "appearance_changes": {
            "costume": "精致古装（绣花长衫，华丽配饰，步摇装饰）",
            "age": "20岁",
            "physical_traits": "精致发髻，气质优雅从容"
          },
          "four_view_prompts": {
            "view_1_headshot": "20岁女性，精致绣花长衫，发髻精致，步摇装饰，神情从容",
            "view_2_full_front": "20岁女性，身穿精致绣花长衫，华丽配饰，气质优雅",
            "view_3_full_side": "20岁女性，身穿精致绣花长衫，左侧90度全身视图",
            "view_4_full_back": "20岁女性，身穿精致绣花长衫，背面全身视图，精致发髻"
          }
        }
      ]
    }
  ]
}
```

**单一版本结构**（无重大变化时）：

```json
{
  "characters": [
    {
      "id": "char_002",
      "name": "林父",
      "base_description": "45岁中年男子，林府当家。",
      "version_detection": {
        "has_multiple_versions": false,
        "detection_reason": "无重大外观变化",
        "total_versions": 1
      },
      "versions": [
        {
          "version_id": "default",
          "version_name": "默认版本",
          "applicable_episodes": "all",
          "appearance_changes": {
            "costume": "深蓝色长衫",
            "age": "45岁",
            "physical_traits": "身材微胖，留着短须"
          },
          "four_view_prompts": {
            "view_1_headshot": "45岁中年男子，深蓝色长衫，身材微胖，短须",
            "view_2_full_front": "45岁中年男子，身穿深蓝色长衫，身材微胖，短须",
            "view_3_full_side": "45岁中年男子，身穿深蓝色长衫，左侧90度全身视图",
            "view_4_full_back": "45岁中年男子，身穿深蓝色长衫，背面全身视图"
          }
        }
      ]
    }
  ]
}
```

**字段说明**：
- `id`: 唯一标识符（与assets.json一致）
- `name`: 角色名称
- `base_description`: 角色基础描述
- `version_detection`: 版本检测信息
  - `has_multiple_versions`: 是否有多个版本（布尔值）
  - `detection_reason`: 检测原因（描述变化类型，如"服装变化:现代装→古装"）
  - `total_versions`: 版本总数（1-3）
  - `change_points`: 变化节点数组（可选，记录变化发生的集数和类型）
    - `episode`: 变化发生的集数
    - `change_type`: 变化类型（"服装"/"年龄"/"外貌"）
    - `from`: 变化前描述
    - `to`: 变化后描述
    - `applies_from`: 新版本从第几集开始应用
- `versions`: 版本数组
  - `version_id`: 版本标识（"v1"/"v2"/"v3" 或 "default"）
  - `version_name`: 版本名称（如"现代装"/"古装初学"/"古装精致"）
  - `applicable_episodes`: 适用集数列表（数字数组或"all"）
  - `appearance_changes`: 外观变化描述
    - `costume`: 服装描述（文本）
    - `age`: 年龄描述（文本）
    - `physical_traits`: 外貌特征（文本）
  - `four_view_prompts`: 四视图提示词对象
    - `view_1_headshot`: 头部特写提示词
    - `view_2_full_front`: 正面全身提示词
    - `view_3_full_side`: 侧面全身提示词
    - `view_4_full_back`: 背面全身提示词

**版本检测规则**：
- **服装变化**：检测关键词（现代装/T恤/牛仔裤 ↔ 古装/长衫/襦裙；平民装 ↔ 官服/婚服；普通古装 ↔ 精致古装【绣花/华丽/锦缎/步摇/金饰】）
- **年龄变化**：年龄跨越>5岁
- **外貌特征变化**：持续性体型变化（瘦弱↔肥胖）、特殊标记（伤疤/胎记/纹身）、发型重大变化（长发↔短发）
- **不检测**：情绪变化、表情变化、临时性状态（受伤/生病/化妆）

---

### 5. props.json - 道具提示词集合

路径：`{项目名}/04_assets/props.json`

```json
{
  "props": [
    {
      "id": "prop_001",
      "name": "神秘银色手环",
      "description": "银色金属手环，镶嵌蓝色宝石。拥有神秘力量，可以预知危险、治愈伤痛、开启空间。",
      "prompt": "银色金属手环，环形结构，直径约6厘米，表面有细密的水波纹锻造纹路。中央镶嵌一颗椭圆形蓝色宝石，宝石内部有微弱流动的光纹，呈亮白色。手环边缘有淡淡的白色辉光向外弥散约一厘米，辉光边界模糊渐隐。",
      "variations": [
        "正面平视角，展示宝石",
        "侧面视角，展示纹路",
        "发光效果特写"
      ]
    }
  ]
}
```

---

### 6. scenes.json - 场景提示词集合

路径：`{项目名}/04_assets/scenes.json`

```json
{
  "scenes": [
    {
      "id": "scene_001",
      "name": "林府-主卧",
      "description": "古代富贵人家府邸的主卧室。宽敞明亮，红木家具，雕花大床，丝绸帷幔。朝南有落地窗，窗外是花园。",
      "prompt": "平视斜侧45度视角。黄昏时分的中式古代卧室。长方形房间约30平米，灰白色石灰墙面，下半部深褐色木质护墙板高约1米。暗红色木地板有明显磨损痕迹。天花板为外露木梁结构，梁木深棕色。右侧墙面两扇方格窗棂木窗，糊米白色窗纸。中央雕花大床占据主要空间，垂落淡粉色丝绸帷幔。夕阳从右侧窗户斜照入，地面形成橙黄色长方形光斑。整体色调：褐、灰白、暗红，暖黄光线点缀。"
    }
  ]
}
```

---

### 7. storyboard_smart.json - 智能多帧分镜数据

路径：`{项目名}/06_storyboard/storyboard_smart.json`

**说明**：智能多帧模式生成的分镜数据，包含 NLP 分析、分镜描述、镜头提示词和一致性报告。

**核心结构**：
- 1 个分镜（scene）= 1 个完整视频片段（如 15 秒）
- 1 个分镜包含多个镜头（shots）（如 3 个镜头，每个 5 秒）
- 每个镜头有独立的 image_prompt（用于 AI 绘图）
- 整个分镜有 1 个 video_prompt（用于 AI 视频生成，引用所有镜头）

**数据结构示例**：

```json
{
  "project_name": "穿越之嫡女",
  "episode_index": 1,
  "generation_mode": "smart_frame",
  "generation_time": "2025-02-27T10:30:00Z",
  "scenes": [
    {
      "scene_id": 1,
      "scene_name": "林府 - 主卧",
      "total_duration": "15 秒",
      "shot_count": 3,
      "shots": [
        {
          "shot_id": "1-1",
          "time_range": "0-5 秒",
          "duration": "5 秒",
          "shot_info": {
            "shot_size": "ECU",
            "shot_size_cn": "大特写",
            "angle": "平视",
            "movement": "固定",
            "composition": "中心构图"
          },
          "scene": "林府 - 主卧",
          "characters": [
            {
              "name": "林晓晓",
              "version": "v1",
              "version_name": "现代装",
              "asset_ref": "@char1"
            }
          ],
          "action": "林晓晓醒来发现自己穿越",
          "emotion": "迷茫惊醒",
          "image_prompt": "大特写，平视，中心构图，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，古装风格，高清细节"
        },
        {
          "shot_id": "1-2",
          "time_range": "5-10 秒",
          "duration": "5 秒",
          "shot_info": {
            "shot_size": "MCU",
            "shot_size_cn": "中近景",
            "angle": "45 度侧角",
            "movement": "固定",
            "composition": "三分法"
          },
          "scene": "林府 - 主卧",
          "characters": [
            {
              "name": "林晓晓",
              "version": "v1",
              "version_name": "现代装",
              "asset_ref": "@char1"
            }
          ],
          "action": "林晓晓坐起身",
          "emotion": "迷茫",
          "image_prompt": "中近景，45 度侧角，林晓晓双手撑床，缓缓坐起身，淡青色 T 恤皱褶，黑色披肩发散乱，眼神迷茫环顾四周，背景是雕花大床和丝绸帷幔，暖黄色调，古装风格"
        },
        {
          "shot_id": "1-3",
          "time_range": "10-15 秒",
          "duration": "5 秒",
          "shot_info": {
            "shot_size": "MS",
            "shot_size_cn": "中景",
            "angle": "门口视角",
            "movement": "推镜头",
            "composition": "三分法"
          },
          "scene": "林府 - 主卧",
          "characters": [
            {
              "name": "小翠",
              "version": "default",
              "asset_ref": "@char2"
            },
            {
              "name": "林晓晓",
              "version": "v1",
              "version_name": "现代装",
              "asset_ref": "@char1"
            }
          ],
          "action": "丫鬟小翠进门，看到林晓晓醒了",
          "emotion": "惊慌",
          "image_prompt": "中景，门口视角，丫鬟小翠端着铜盆推门而入，身穿淡绿色古装丫鬟服，15 岁少女，看到床上的林晓晓，表情惊慌，铜盆放在桌上，背景是林府主卧，暖黄色调"
        }
      ],
      "video_prompt": "0-5 秒：@shot1-1林晓晓缓缓睁开双眼，眼神中充满迷茫，轻微转头环顾四周，逆光勾勒面部轮廓，极浅景深背景虚化。5-10 秒：@shot1-2林晓晓双手撑床，缓缓坐起身，T 恤皱褶，披肩发散乱，眼神迷茫地环顾四周。10-15 秒：@shot1-3小翠端着铜盆推门而入，看到林晓晓醒了，表情惊慌，急忙放下铜盆。音效：轻微的呼吸声、衣物摩擦声、开门声、铜盆放置声。情绪：迷茫→惊慌→紧张。"
    }
  ],
  "nlp_analysis": {
    "emotion_curve": [3, 5, 8, 8, 6],
    "rhythm_segments": [
      {"start": 0, "end": 15, "type": "slow", "shot_duration": "5 秒", "shot_count": 3},
      {"start": 15, "end": 30, "type": "fast", "shot_duration": "3 秒", "shot_count": 4},
      {"start": 30, "end": 45, "type": "slow", "shot_duration": "5 秒", "shot_count": 3}
    ],
    "visual_density": "high",
    "analysis_summary": "情绪逐渐高涨，中期节奏加快，后期平稳收尾"
  },
  "consistency_report": {
    "character_consistency": {
      "status": "pass",
      "checked_characters": [
        {"name": "林晓晓", "version": "v1", "consistency": "pass"}
      ],
      "issues": []
    },
    "scene_consistency": {
      "status": "pass",
      "checked_scenes": [
        {"name": "林府 - 主卧", "consistency": "pass"}
      ],
      "issues": []
    },
    "lighting_consistency": {
      "status": "pass",
      "style": "暖黄色调统一",
      "issues": []
    },
    "summary": "一致性检查通过，无问题"
  }
}
```

**字段说明**：
- `scenes`: 分镜数组（核心结构）
  - `scene_id`: 分镜编号（1, 2, 3...）
  - `scene_name`: 场景名称
  - `total_duration`: 分镜总时长
  - `shot_count`: 镜头数量
  - `shots`: 镜头数组
    - `shot_id`: 镜头编号（格式：`{分镜 id}-{镜头 id}`，如 `1-1`、`1-2`）
    - `shot_info`: 镜头信息（景别、角度、运镜、构图）
    - `image_prompt`: 图片提示词（用于 AI 绘图）
  - `video_prompt`: 视频提示词（引用所有镜头，格式：`@shot{分镜 id}-{镜头 id}`）
- `nlp_analysis`: NLP 分析结果
  - `emotion_curve`: 情绪曲线数组（0-10 分）
  - `rhythm_segments`: 节奏段落
  - `visual_density`: 画面密度
- `consistency_report`: 一致性报告

**视频提示词引用规则**：
- 使用 `@shot1-1`、`@shot1-2`、`@shot1-3` 等引用镜头编号
- 格式：`@shot{分镜 id}-{镜头 id}`
- 示例：`0-5 秒：@shot1-1缓缓睁开双眼...；5-10 秒：@shot1-2坐起身来...`

**与之前版本的区别**：
- **之前**：每个镜头有独立的 video_prompt（一对一）
- **现在**：每个分镜有 1 个 video_prompt，引用所有镜头（多对一）

**优势**：
- ✅ 视频提示词更连贯，适合 AI 视频生成
- ✅ 避免重复描述，提高视频流畅度
- ✅ 一个分镜对应一个完整视频片段

---

### 8. 两种分镜模式对比

| 维度 | Seedance 2.0 全能参考模式 | 智能多帧模式 |
|------|----------------------|------------|
| **Skill** | shot-designer + seedance | smart-frame-generator |
| **输出文件** | storyboard.json | storyboard_smart.json |
| **输出 MD** | 07_output/视频提示词.md | 07_output/分镜视频提示词_智能多帧.md |
| **平台支持** | Seedance/即梦 | 所有 AI 视频平台（通用格式） |
| **引用方式** | @引用资产（@char1, @scene1） | @引用分镜（@shot1, @shot2） |
| **NLP 分析** | 无 | 有（情绪曲线、节奏、画面密度） |
| **景别系统** | 简化版（6 种） | 完整版（7 级：ECU/CU/MCU/MS/MLS/LS/ELS） |
| **一致性校验** | 简单 | 完整（角色/场景/光影） |
| **视频提示词** | Seedance 专用格式（@引用、首尾帧、全能参考） | 通用格式（@引用分镜编号） |
| **参考文件** | 无 | 3 个（景别术语、情绪词库、一致性规则） |
| **多模态参考** | 支持（图片/视频/音频） | 不支持 |

---

## 4.1 即梦4.5技术参数说明

所有资产提示词已使用**jimeng-asset-promptor**生成，基于**jimeng-prompt-guide**的6要素法，针对即梦4.5模型优化。

**技术参数配置**：

| 资产类型 | 比例 | 分辨率 | 特殊说明 |
|---------|------|--------|----------|
| **角色四视图** | 16:9横屏 | 4K (3840x2160) | 2x2四宫格布局（头部特写-正面全身-侧面全身-背面全身） |
| **道具（小型）** | 1:1方形 | 4K (4096x4096) | 戒指、玉佩、手环等<10cm |
| **道具（中型）** | 4:5竖屏 | 4K (3072x3840) | 佩剑、折扇、酒壶等10-50cm【默认】 |
| **道具（大型）** | 16:9横屏 | 4K (3840x2160) | 家具、马车等>50cm |
| **场景（室内）** | 16:9横屏 | 4K (3840x2160) | 卧室、书房、宫殿【默认】 |
| **场景（室外）** | 3:2横屏 | 4K (4096x2731) | 庭院、花园、街道 |
| **场景（特写）** | 4:5竖屏 | 4K (3072x3840) | 角落特写、局部细节 |

**风格定位**（根据art_style自动选择）：
- `古代`：中国风写实，古画工笔风格
- `现代`：日系胶片风格，低饱和暖色调，轻微颗粒感
- `未来`：赛博朋克风格，冷色调

**核心优势**：
- ✅ 使用6要素法（主体、细节、风格、场景、技术、优化）
- ✅ 完整的负面提示词体系
- ✅ 针对即梦4.5模型优化
- ✅ 自动按资产类型选择最优参数

---

### 6.1 characters_readable.md - 角色提示词可读版

路径：`{项目名}/07_output/角色提示词.md`

**说明**: 可读版，与characters.json对应。

**格式**: Markdown格式，包含所有角色的详细四视图提示词。

```markdown
# 角色四视图提示词

共 3 个角色

---

## 1. 林晓晓 (char_001)

**描述**: 20岁现代女性，穿越到古代。拥有神秘手环，获得超能力，擅长利用现代知识改变命运。

### 四视图提示词

【基础设定】
人物基础: 女性，20岁左右，身高约165cm，身材匀称，肤色偏白
五官: 眉毛自然平放，眼睛圆形，黑色瞳孔，鼻梁挺直，唇形自然，面部轮廓柔和
表情: 眉毛自然平放，眼睛平视，双唇自然闭合（无表情标准）
发型: 黑色长发，长度及腰，直发质感，半束发型，刘海齐眉
服装: 交领右衽襦裙，浅粉色主色，丝绸材质，领型为交领，袖型为广袖，裙长及地
姿态: 标准直立站姿，双臂自然下垂贴于身侧，双脚并拢

【第1格-头部特写】
聚焦面部细节: 黑色圆形瞳孔，自然睫毛，细腻皮肤质感，自然唇色，清晰发际线，额前黑色齐眉刘海
表情: 完全无表情，中性平静

【第2格-正面全身】
目光方向平视前方，正面服装结构为交领右衽，前襟有绣花装饰
从头顶到脚底完整展示，双手自然下垂于身体两侧

【第3格-侧面全身】
精确90度左侧面，侧脸轮廓线柔和，发型侧面形态为半束发髻，服装侧面线条流畅
从头顶到脚底完整展示，双臂自然下垂

【第4格-背面全身】
后脑发型结构为半束发髻，背面服装细节为腰带系结，发尾位置及腰
从头顶到脚后跟完整展示，双手背面可见

【技术参数】
古风插画风格，纯白色背景(RGB 255,255,255)，角色设定表，高清细节，
四视图排列:头部特写-正面全身-侧面全身-背面全身，
全身视图从头到脚完整展示，标准站姿脊柱挺直，
双臂自然下垂于身体两侧手指微曲，
完全无表情中性面孔双唇闭合，
无文字标注，无道具武器，无场景元素，无地面阴影

---

## 2. 小翠 (char_002)

...（同上格式）
```

---

### 6.2 props_readable.md - 道具提示词可读版

路径：`{项目名}/07_output/道具提示词.md`

**说明**: 可读版，与props.json对应。

**格式**: Markdown格式，包含所有道具的详细提示词。

```markdown
# 道具提示词

共 4 个道具

---

## 1. 神秘银色手环 (prop_001)

**描述**: 银色金属手环，镶嵌蓝色宝石。拥有神秘力量，可以预知危险、治愈伤痛、开启空间。

**所有者**: 林晓晓

**重要性**: 核心道具

### 提示词

银色金属手环，环形结构，直径约6厘米，厚度约0.5厘米，整体呈古银色带有轻微氧化痕迹。手环表面为磨砂质感，有细密的云纹雕刻，中央镶嵌一颗椭圆形蓝宝石，宝石约指甲盖大小，内部有微弱流动的白色光纹。手环内侧有"玲珑"二字小篆刻字，金属厚度均匀，边缘圆润打磨光滑，无接口痕迹似为一体成型。在光线下蓝宝石发出淡淡的青蓝色辉光，辉光边界模糊向外弥散约1厘米。

---

## 2. 青铜古镜 (prop_002)

...（同上格式）
```

---

### 6.3 scenes_readable.md - 场景提示词可读版

路径：`{项目名}/07_output/场景提示词.md`

**说明**: 可读版，与scenes.json对应。

**格式**: Markdown格式，包含所有场景的详细提示词。

```markdown
# 场景提示词

共 5 个场景

---

## 1. 林府-主卧 (scene_001)

**描述**: 古代富贵人家府邸的主卧室。宽敞明亮，红木家具，雕花大床，丝绸帷幔。朝南有落地窗，窗外是花园。

**类型**: 室内

**氛围**: 古色古香

### 提示词

平视斜侧45度视角。黄昏时分的中式古代卧室。长方形房间约30平米，灰白色石灰墙面，下半部深褐色木质护墙板高约1米。暗红色木地板有明显磨损痕迹。天花板为外露木梁结构，梁木深棕色。右侧墙面两扇方格窗棂木窗，糊米白色窗纸。正对面红木书架占据整面墙，架上摆满线装书籍。中央长方形书桌，桌面有砚台、毛笔架、摊开的书卷。左侧角落铜质油灯未点燃。夕阳从右侧窗户斜照入，地面形成橙黄色长方形光斑，书桌左侧处于柔和阴影中。整体色调：褐、灰白、暗红，暖黄光线点缀。

---

## 2. 林府-花园 (scene_002)

...（同上格式）
```

---

### 7. script.json - 剧本数据

路径：`{项目名}/05_script/script.json`

```json
{
  "project_name": "穿越之嫡女",
  "total_episodes": 10,
  "script": {
    "episode_1": {
      "episode_index": 1,
      "title": "穿越重生",
      "content": "※ 林府-主卧 - 清晨\n\n【环境音：窗外鸟鸣，微风拂过纱幔】\n\n$ 林晓晓、小翠\n\n△ 大特写平拍，画中，林晓晓眼部特写，睫毛轻颤，缓缓睁开双眼，眼神迷茫。\n\n【音效：衣物摩擦声】\n\n△ 特写俯拍，前景，林晓晓身着粉色古装襦裙，猛地从雕花大床上坐起，双手抓紧床单。\n\n林晓晓（瞳孔微张，呼吸急促）：这是哪里？我……怎么会在这里？\n\n△ 近景平拍，画右，林晓晓低头看着自己身上的古装襦裙，双手颤抖着抚摸衣袖。\n\n【转场：叠化】\n\n※ 林府-主卧 - 清晨\n\n△ 中景平拍，画左，小翠端着铜盆匆匆跑入，脸色苍白。\n\n小翠（声音颤抖，带着哭腔）：小姐！你终于醒了！吓死奴婢了！\n\n△ 过肩拍摄，从小翠身后看林晓晓，林晓晓怔怔地坐在床边。\n\n林晓晓（眉头微蹙，声音虚弱）：你是……谁？这是哪里？\n\n【黑屏】\n\n【字幕：未完待续】"
    }
  }
}
```

**字段说明**：
- `project_name`: 项目名称
- `total_episodes`: 总集数
- `script`: 剧本对象（key为episode_1, episode_2...）
  - `episode_index`: 集数索引
  - `title`: 集标题
  - `content`: 剧本正文（使用分镜符号格式的纯文本）

**分镜符号说明**：
- `※`: 场景名称（格式：※ 场景名 - 具体时间）
- `$`: 出场人物（仅名称，用顿号分隔）
- `△`: 镜头描述（必须包含：景别+角度+构图+具体画面）
- `【环境音：xxx】`: 背景声音
- `【音效：xxx】`: 关键音效
- `【BGM：xxx】`: 背景音乐
- `【转场：xxx】`: 场景过渡
- `【黑屏】`: 结尾标记
- `【字幕：xxx】`: 屏幕文字
- `角色名（表演指导）：台词内容`: 对话格式（不用「」""包裹）

---

### 7.1 script_readable.md - 剧本可读版

路径：`{项目名}/07_output/剧本可读.md`

**说明**: 与script.json的content字段内容相同，用于人类阅读。

**格式**: 纯文本格式，使用分镜符号，无Markdown格式。

**示例**: 与script.json中的content字段内容一致。

---

### 7.2 style_review_report.json - 风格审核报告

路径：`{项目名}/04_assets/style_review_report.json`

```json
{
  "overall_score": 85,
  "total_assets_reviewed": 15,
  "issues_found": 3,
  "issues": [
    {
      "asset_id": "char_003",
      "asset_type": "character",
      "asset_name": "丫鬟小翠",
      "issue_type": "时代冲突",
      "severity": "high",
      "description": "古代言情小说，但角色穿着现代连衣裙",
      "evidence": "art_style='古代', 提示词包含'连衣裙'",
      "modification_guide": {
        "target_element": "服装描述",
        "current_problem": "使用了'连衣裙'（现代元素）",
        "art_style_constraint": "art_style='古代'",
        "suggested_alternatives": [
          "粗布短襦裙",
          "丫鬟服",
          "半旧襦裙"
        ],
        "preservation_rules": [
          "保持四视图结构不变",
          "保持无表情中性面孔",
          "只替换服装相关描述，其他描述保持原样"
        ]
      }
    }
  ],
  "style_summary": "整体风格基本统一，发现3处问题需调整。其中2处高优先级时代冲突，1处低优先级建议优化。",
  "check_timestamp": "2025-02-26T10:30:00Z"
}
```

**字段说明**：
- `overall_score`: 总体评分（0-100）
- `total_assets_reviewed`: 审核的资产总数
- `issues_found`: 发现的问题数量
- `issues`: 问题列表
  - `asset_id`: 资产ID
  - `asset_type`: 资产类型（character/prop/scene）
  - `asset_name`: 资产名称
  - `issue_type`: 问题类型（时代冲突/类型不匹配/内部不一致）
  - `severity`: 严重度（high/medium/low）
  - `description`: 问题描述
  - `evidence`: 判定依据
  - `modification_guide`: 修改指导
    - `target_element`: 需要修改的元素
    - `current_problem`: 当前问题
    - `art_style_constraint`: 风格约束
    - `suggested_alternatives`: 推荐的替代方案
    - `preservation_rules`: 需要保留的规则
- `style_summary`: 风格总结
- `check_timestamp`: 审核时间戳

---

### 8. storyboard.json - 时间戳分镜数据

路径：`{项目名}/06_storyboard/storyboard.json`

**说明**: 扁平化的时间戳分镜数据，每个镜头同时包含图片提示词和视频提示词。

```json
{
  "project_name": "穿越之嫡女",
  "episode_index": 1,
  "total_duration": "15秒",
  "shot_count": 4,
  "aspect_ratio": "16:9",
  "generation_time": "2025-02-26T10:30:00Z",
  "shots": [
    {
      "shot_id": 1,
      "time_range": "0-3秒",
      "duration": "3秒",
      "scene": "林府-主卧",
      "action": "林晓晓醒来发现自己穿越",
      "image_prompt": "大特写，平视，中心构图，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒",
      "video_prompt": "0-3秒：大特写平视镜头，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒。音效：轻微的呼吸声和衣物摩擦声。",
      "camera": {
        "shot_size": "大特写",
        "angle": "平视",
        "movement": "固定"
      },
      "lighting": "逆光，暖黄色调，轮廓光",
      "assets": {
        "characters": ["林晓晓"],
        "scenes": ["林府-主卧"],
        "props": []
      },
      "dialogue": [],
      "style_notes": "古装言情，柔和暖色调，第一人称主观视角"
    },
    {
      "shot_id": 2,
      "time_range": "3-6秒",
      "duration": "3秒",
      "scene": "林府-主卧",
      "action": "丫鬟小翠进门",
      "image_prompt": "特写俯拍，画中，林晓晓身着粉色古装襦裙，猛地从雕花大床上坐起，双手抓紧床单，眼神惊慌环顾四周，极浅景深背景虚化，紧张氛围",
      "video_prompt": "3-6秒：特写俯拍镜头，林晓晓身着粉色古装襦裙，猛地从雕花大床上坐起，双手抓紧床单，镜头跟随她惊慌的视线扫视四周，动作快速急促。音效：急促的呼吸声和床铺摩擦声。",
      "camera": {
        "shot_size": "特写",
        "angle": "俯拍",
        "movement": "跟随"
      },
      "lighting": "自然光，紧张氛围",
      "assets": {
        "characters": ["林晓晓"],
        "scenes": ["林府-主卧"],
        "props": ["雕花大床", "床单"]
      },
      "dialogue": [
        {
          "character": "林晓晓",
          "line": "这是哪里？",
          "emotion": "惊慌困惑"
        }
      ],
      "style_notes": "古装言情，紧张情绪，快速动作"
    }
  ]
}
```

**字段说明**：
- `project_name`: 项目名称
- `episode_index`: 集数索引
- `total_duration`: 总时长
- `shot_count`: 镜头总数
- `aspect_ratio`: 影片比例（16:9/9:16）
- `generation_time`: 生成时间
- `shots`: 镜头数组（扁平化结构）
  - `shot_id`: 镜头ID
  - `time_range`: 时间范围（0-3秒）
  - `duration`: 本镜头时长
  - `scene`: 场景名称
  - `action`: 动作描述
  - `image_prompt`: 图片提示词（用于AI绘图，静态画面）
  - `video_prompt`: 视频提示词（用于视频生成，时间戳+动态+音效）
  - `camera`: 镜头参数
    - `shot_size`: 景别（大特写/特写/中景/全景等）
    - `angle`: 角度（平视/俯拍/仰拍等）
    - `movement`: 运动（固定/推/拉/摇/移等）
  - `lighting`: 光线描述
  - `assets`: 涉及的资产
    - `characters`: 角色数组
    - `scenes`: 场景数组
    - `props`: 道具数组
  - `dialogue`: 台词数组（可选）
    - `character`: 说话角色
    - `line`: 台词内容
    - `emotion`: 情绪状态
  - `style_notes`: 风格备注

### 8.1 storyboard_readable.md - 分镜脚本可读版

路径：`{项目名}/06_storyboard/storyboard_readable.md`

**说明**: 可读版，与storyboard.json对应。

```markdown
# 分镜脚本（第1集）

## 总览
- **总时长**：15秒
- **镜头数**：4个
- **比例**：16:9
- **风格**：古装言情

---

## 镜头1（0-3秒）

**场景**：林府-主卧
**动作**：林晓晓醒来发现自己穿越

### 图片提示词
大特写，平视，中心构图，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒

### 视频提示词
0-3秒：大特写平视镜头，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒。音效：轻微的呼吸声和衣物摩擦声。

### 镜头参数
- **景别**：大特写
- **角度**：平视
- **运动**：固定
- **光线**：逆光，暖黄色调，轮廓光

### 涉及资产
- **角色**：林晓晓
- **场景**：林府-主卧
- **道具**：无

### 风格备注
古装言情，柔和暖色调，第一人称主观视角

---

## 镜头2（3-6秒）
...（同上结构）
```

---

### 8.2 video_prompts.md - Seedance视频提示词（可读版）

路径：`{项目名}/07_output/视频提示词.md`

**说明**: Seedance（即梦）视频提示词的可读Markdown格式，可直接复制到即梦平台使用。由seedance skill自动生成。

```markdown
# Seedance视频提示词（第1集）

## 总览
- **总时长**：15秒
- **镜头数**：4个
- **比例**：16:9
- **生成时间**：2025-02-26T10:30:00Z

---

## 使用说明
1. 打开字节跳动即梦平台（https://jimeng.jianying.com/）
2. 选择「Seedance 2.0」视频生成
3. 复制下方镜头提示词到平台
4. 上传角色参考图和场景参考图（使用@图片引用）
5. 生成视频

---

## 镜头1（0-3秒）

### 提示词
```
0-3秒：大特写平视镜头，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒。音效：轻微的呼吸声和衣物摩擦声。
```

### 首帧图片生成提示词
```
大特写，平视，中心构图，林晓晓眼部特写，瞳孔中倒映着陌生的古代天花板，睫毛轻颤，眼角带着刚睡醒的湿润感，缓缓睁开双眼，逆光形成眼周轮廓光，极浅景深背景虚化，暖黄色调，迷茫惊醒
```

### 参考素材
- **角色参考** @图片1：林晓晓（角色头像）
- **场景参考** @图片2：林府-主卧（室内场景）

---

## 镜头2（3-6秒）

### 提示词
```
3-6秒：特写俯拍镜头，林晓晓身着粉色古装襦裙，猛地从雕花大床上坐起，双手抓紧床单，镜头跟随她惊慌的视线扫视四周，动作快速急促。音效：急促的呼吸声和床铺摩擦声。
```

### 首帧图片生成提示词
```
特写俯拍，画中，林晓晓身着粉色古装襦裙，猛地从雕花大床上坐起，双手抓紧床单，眼神惊慌环顾四周，极浅景深背景虚化，紧张氛围
```

### 参考素材
- **角色参考** @图片1：林晓晓
- **场景参考** @图片2：林府-主卧

### 台词
- **林晓晓**（惊慌困惑）：这是哪里？

---

## 镜头3（6-10秒）

### 提示词
```
6-10秒：中景平拍镜头，小翠端着铜盆匆匆跑入房间，脸色苍白，脚步匆忙，镜头从门口跟随拍摄。音效：急促的脚步声和铜盆轻微碰撞声。
```

### 首帧图片生成提示词
```
中景平拍，画左，小翠端着铜盆匆匆跑入，脸色苍白，表情焦急，古装丫鬟服饰，动作匆忙
```

### 参考素材
- **角色参考** @图片3：小翠（丫鬟）
- **场景参考** @图片2：林府-主卧

### 台词
- **小翠**（声音颤抖，带着哭腔）：小姐！你终于醒了！吓死奴婢了！

---

## 镜头4（10-15秒）

### 提示词
```
10-15秒：过肩拍摄镜头，从小翠身后看林晓晓，林晓晓怔怔地坐在床边，表情迷茫。镜头缓缓推向林晓晓的面部特写。音效：背景轻微的环境风声，渐弱。
```

### 首帧图片生成提示词
```
过肩拍摄，前景小翠背影，后景林晓晓坐在床边，表情迷茫困惑，柔和光线，古装言情风格
```

### 参考素材
- **角色参考** @图片1：林晓晓，@图片3：小翠
- **场景参考** @图片2：林府-主卧

### 台词
- **林晓晓**（眉头微蹙，声音虚弱）：你是……谁？这是哪里？

---

## 技术参数建议
- **分辨率**：2K（推荐）
- **帧率**：24fps（电影感）
- **时长**：每个镜头3-5秒
- **声音**：开启自动音效生成
- **风格**：古装言情，柔和暖色调

---

## 生成提示
1. **角色一致性**：所有镜头使用相同的角色参考图（@图片1、@图片3）
2. **场景一致性**：所有镜头使用相同的场景参考图（@图片2）
3. **首帧控制**：建议先生成首帧图片，再使用首尾帧功能生成视频
4. **时间戳精确**：严格按照时间戳控制画面内容
5. **音效同步**：确保音效描述与画面动作匹配

---

**版本**: 1.0.0  
**生成工具**: novel-asset-prompt + seedance skill  
**平台**: 字节跳动即梦 Seedance 2.0
```

**字段说明**：
- 每个镜头包含完整的Seedance视频提示词（可直接复制到即梦平台）
- 提示词包含时间戳、画面描述、音效、台词等完整信息
- 包含首帧图片生成提示词（用于先生成首帧，再用首尾帧生成视频）
- 列出参考素材（角色图、场景图）及@引用编号
- 包含技术参数建议和生成提示
- 支持台词标注（角色名+情绪+台词内容）

---

## 📊 工作流程与文件对应

| 阶段 | 负责Skill | 生成文件 | 文件格式 | 说明 |
|------|-----------|----------|----------|------|
| 故事线 | story-narrator | `storyline.md` | Markdown | 故事线叙述 |
| 大纲 | outline-creator | `outline.json`, `outline_summary.md` | JSON + MD | 含资产数据 |
| 资产提取 | asset-extractor | `assets.json` | JSON | 去重后的资产清单 |
| 角色提示词 | role-asset-promptor | `characters.json`, `角色提示词.md` | JSON + MD | 角色四视图提示词 |
| 道具提示词 | tool-asset-promptor | `props.json`, `道具提示词.md` | JSON + MD | 道具提示词 |
| 场景提示词 | scene-asset-promptor | `scenes.json`, `场景提示词.md` | JSON + MD | 场景提示词 |
| **风格审核** | **asset-style-reviewer** | **`style_review_report.json`** | **JSON** | **风格一致性报告** |
| 剧本 | script-generator | `script.json`, `剧本可读.md` | JSON + MD | 分镜符号格式 |
| **时间戳分镜** | **shot-designer** | **`storyboard.json`**, **`storyboard_readable.md`** | **JSON + MD** | **时间戳分镜（含image_prompt）** |
| **视频提示词** | **seedance** | **`视频提示词.md`** + **更新`storyboard.json`** | **MD + JSON** | **Seedance视频提示词（自动执行）** |

---

## 🔄 数据流向

```
小说章节 ({项目名}/01_source/novel/)
    ↓
storyline.md ({项目名}/02_storyline/)
    ↓
outline.json ({项目名}/03_outline/) → assets.json ({项目名}/04_assets/)
                                             ↓
                                   ├─ characters.json + 角色提示词.md ({项目名}/07_output/)
                                   ├─ props.json + 道具提示词.md ({项目名}/07_output/)
                                   └─ scenes.json + 场景提示词.md ({项目名}/07_output/)
                                            ↓
                                  【风格审核】style_review_report.json
                                  asset-style-reviewer 审核风格一致性
                                  如发现问题 → 重新调用对应的 promptor
                                  审核通过 → 继续下一步
                                            ↓
script.json ({项目名}/05_script/) + 剧本可读.md ({项目名}/07_output/)
                                             ↓
                                   【一步到位】shot-designer → storyboard.json + storyboard_readable.md
                                   ├─ 自动计算镜头数量
                                   ├─ 生成时间戳分镜
                                   └─ 生成image_prompt（绘图）
                                             ↓
                                   【自动执行】seedance → 视频提示词.md + 更新storyboard.json
                                   ├─ 读取storyboard.json
                                   ├─ 为每个镜头生成Seedance视频提示词
                                   ├─ 更新storyboard.json的video_prompt字段
                                   └─ 生成视频提示词.md到{项目名}/07_output/（可直接复制到即梦平台）
```

---

## 📝 注意事项

1. **覆盖模式**：所有文件使用覆盖模式，直接覆盖原文件，不保留版本号
2. **ID一致性**：`characters.json`、`props.json`、`scenes.json` 中的ID必须与 `assets.json` 一致
3. **命名规范**：项目文件夹只用小说名，直接在当前目录下（不使用projects/子目录）
4. **文件编码**：所有JSON文件使用UTF-8编码，所有MD文件使用UTF-8编码
5. **日期格式**：使用ISO 8601格式（如：`2025-02-25T10:30:00Z`）
6. **项目元数据**：创建项目时必须收集项目名、小说类型、时代画风、影片比例、简介
7. **可读文件**：资产提示词和剧本同时生成JSON（机器可读）和MD（人类可读）两种格式

---

**版本**: 1.0.0
**更新日期**: 2025-02-25
