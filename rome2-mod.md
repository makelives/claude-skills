---
name: rome2-mod
description: 制作 Total War: Rome II 的 mod（支持剧本脚本、数据库修改、单位/派系/建筑编辑等）
argument-hint: 描述你想要做的 mod 效果
---

# Rome II Mod 制作技能

## 环境信息

| 项目 | 路径 |
|------|------|
| 游戏根目录 | `E:/Program Files (x86)/Steam/steamapps/common/Total War Rome II` |
| 游戏 data | `E:/Program Files (x86)/Steam/steamapps/common/Total War Rome II/data` |
| 主数据包 | `data_rome2.pack`（数据库在 `db/`，脚本在 `campaigns/main_rome/`） |
| RPFM 工具 | `E:/Tools/RPFM/rpfm_cli.exe` (CLI) 和 `rpfm_ui.exe` (GUI) |
| Schema 路径 | `C:/Users/58436/AppData/Roaming/rpfm/schemas/schema_rom2.ron` |
| user.script.txt | `C:/Users/58436/AppData/Roaming/The Creative Assembly/Rome2/scripts/user.script.txt` |
| 游戏日志 | `C:/Users/58436/AppData/Roaming/The Creative Assembly/Rome2/logs/mods.log.txt` |
| 特性编辑工具 | `D:/Claude/rome2_trait_editor.py` |

## 工作流程

### 第一步：弄清楚要改什么

根据 mod 需求，确定方案：

1. **修改数值** (单位属性、建筑效果、科技、派系特性等) → DB 数据库 mod
2. **添加脚本逻辑** (事件触发、条件发钱、特殊机制等) → Lua 脚本 mod
3. **文本/汉化** → 本地化 mod

用 RPFM CLI 探索 `data_rome2.pack` 中的表结构：
```bash
rpfm_cli --game rome_2 pack list --pack-path "E:/.../data/data_rome2.pack" | grep -i "关键词"
```

### 第二步：提取参考文件

对于 DB mod，提取表为可读 TSV：
```bash
cd /tmp/workdir
rpfm_cli --game rome_2 pack extract --pack-path "E:/.../data/data_rome2.pack" \
  --tables-as-tsv "C:/Users/58436/AppData/Roaming/rpfm/schemas/schema_rom2.ron" \
  -f "db/table_name/table"
```

提取后在当前目录下得到 `db/table_name/table.tsv`，可直接用文本编辑器查看。

### 第三步：创建 mod 文件

**关键警告：DB 表在 mod 中是完整替换，不是按行合并！**

当 mod pack 包含一个 DB 表时，游戏会**用 mod 中的整个表替换原版表**，而非只覆盖同名行。因此 DB mod 必须包含**完整的原版表 + 修改的行**，不能只放修改的几行。

**脚本 mod** 同理：`scripting.lua` 必须包含**完整原版代码 + 新增代码**。

### 第四步：打包

DB mod 需要先创建完整 TSV（原版全部行 + 修改的目标行），然后打包：

```bash
# DB mod: 创建 pack → 添加 TSV（转为二进制）→ 设为 Mod 类型
rpfm_cli --game rome_2 pack create --pack-path /tmp/mod_name.pack

rpfm_cli --game rome_2 pack add --pack-path /tmp/mod_name.pack \
  --tsv-to-binary "C:/Users/58436/AppData/Roaming/rpfm/schemas/schema_rom2.ron" \
  -f "disk_path/table.tsv;db/table_parent_folder/"

rpfm_cli --game rome_2 pack set-file-type --pack-path /tmp/mod_name.pack --file-type mod

# 脚本 mod: 创建 pack → 添加文件 → 设为 Mod 类型
rpfm_cli --game rome_2 pack create --pack-path /tmp/mod_name.pack

rpfm_cli --game rome_2 pack add --pack-path /tmp/mod_name.pack \
  -f "disk_path/scripting.lua;campaigns/main_rome/"

rpfm_cli --game rome_2 pack set-file-type --pack-path /tmp/mod_name.pack --file-type mod
```

### 第五步：安装

```bash
# 复制到游戏 data 目录
cp /tmp/mod_name.pack "E:/.../Total War Rome II/data/mod_name.pack"

# 更新 user.script.txt，加入 mod 文件名
```

`user.script.txt` 格式（每个 mod 一行）：
```
patch_cn.pack
all_Auxiliary_units_unlock.pack
mod_name.pack
```

### 第六步：测试

1. 打开游戏启动器 → Mod 管理器 → 启用新 mod
2. 开新战役或自定义战斗验证效果
3. 如有问题，查看 `mods.log.txt` 确认 mod 是否被加载

---

## TSV 文件格式

RPFM 导出的 TSV 结构：

```
第 1 行: 列名（tab 分隔）
第 2 行: 元数据行（#表名;版本号;内部路径 + tab 填充）
第 3 行起: 数据行（tab 分隔）
```

例如 `effect_bundles_to_effects_junctions` 表：
```tsv
effect_bundle_key	effect_key	effect_scope	value	advancement_stage
#effect_bundles_to_effects_junctions_tables;2;db/effect_bundles_to_effects_junctions_tables/effect_bundles_to_effects_junctions				
rom_faction_trait_nomadic	rom_faction_trait_nomadic_core_horde	in_all_your_provinces_unseen	3.0000	start_turn_completed
```

第 2 行末尾的 tab 填充数 = 列数 - 1（上例 5 列 = 4 个 tab）。此行不能省略，否则 RPFM 无法正确导入。

---

## 派系特性系统

### 两层结构

| 层级 | bundle key 格式 | 说明 |
|------|----------------|------|
| **文化特性** | `rom_faction_trait_{文化名}` | 该文化组所有派系共享 |
| **派系特性** | `rom_faction_trait_{文化名}_{派系名}` | 仅该派系独有 |

`rom_` = Grand Campaign（其他：`emp_`=Imperator Augustus, `3c_`=Empire Divided, `gaul_`=Caesar in Gaul 等）

### effect_key 后缀约定

| 后缀 | 含义 |
|------|------|
| `_unseen` | 文化层级隐藏效果（UI 不显示） |
| `_hidden` | 派系层级隐藏效果（UI 不显示） |
| 无后缀 | **显示特性**（UI 中可见） |

### 数据流

```
factions_tables (派系 key)
  → faction_to_faction_groups_junctions (派系 → 文化组)
    → faction_groups_tables (文化组 → 特性 bundle key)
      → effect_bundles_to_effects_junctions (bundle → 各项效果数值)
```

派系专属 bundle 按命名规则自动匹配：`{文化特性key}_{派系key去掉rom_前缀}`

### 特性修改工具

使用 `rome2_trait_editor.py` 交互式修改：
```
python D:/Claude/rome2_trait_editor.py
```
浏览可选派系 → 查看显示特性效果池 → 选择替换效果 → 自动生成完整 mod。

---

## 常见数据库表

| 表 | 用途 |
|----|------|
| `effect_bundles_tables` | 效果包定义（派系/文化特性名称） |
| `effect_bundles_to_effects_junctions_tables` | 效果绑定（特性具体数值） |
| `factions_tables` | 派系基本属性 |
| `faction_groups_tables` | 文化组定义 → 特性 bundle key |
| `faction_to_faction_groups_junctions_tables` | 派系→文化组 映射 |
| `cultures_subcultures_tables` | 文化/亚文化定义 |
| `main_units_tables` | 单位战役属性 |
| `land_units_tables` | 单位战斗属性 |
| `building_levels_tables` | 建筑等级 |
| `building_units_allowed_tables` | 建筑可招募单位 |
| `units_to_groupings_military_permissions_tables` | 单位招募权限 |
| `melee_weapons_tables` | 近战武器 |
| `missile_weapons_tables` | 远程武器 |
| `technologies_tables` | 科技树 |

## RPFM CLI 速查

```bash
# 列出 pack 内容
rpfm_cli --game rome_2 pack list --pack-path <PATH>

# 创建 pack
rpfm_cli --game rome_2 pack create --pack-path <PATH>

# 提取为可读 TSV
rpfm_cli --game rome_2 pack extract --pack-path <PACK> \
  --tables-as-tsv schema_rom2.ron -f "<INTERNAL_PATH>"

# 添加 TSV 到 pack（转为二进制）
rpfm_cli --game rome_2 pack add --pack-path <PACK> \
  --tsv-to-binary schema_rom2.ron -f "<DISK_PATH>;<INTERNAL_FOLDER>/"

# 添加文件到 pack（非 DB 文件）
rpfm_cli --game rome_2 pack add --pack-path <PACK> -f "<DISK_PATH>;<INTERNAL_FOLDER>/"

# 设置 pack 类型
rpfm_cli --game rome_2 pack set-file-type --pack-path <PACK> --file-type mod
```

## 已知 Mod 列表

**已激活** (user.script.txt):
- `patch_cn.pack` — 中文汉化（Workshop `1926563802`）
- `all_Auxiliary_units_unlock.pack` — 辅助部队解锁（Workshop `1773037678`）
- `start_money.pack` — 开局 +5000 金币（本地自制）

**未激活** (data/ 目录):
- `han.pack` — effect_bundles_to_effects_junctions 修改
- `iseni_v3.pack` / `iseni_v4.pack` — effect_bundles_to_effects_junctions 修改
- `huangjin.pack` — factions_tables 修改
- `qin_contentpackeng.pack` — 秦 DLC 内容

查看 mods.log.txt 可确认哪些 mod 实际被加载。

## 重要提示

- **pack 类型用 Mod**，不要用 Movie——否则启动器不显示
- **DB mod 必须包含完整原版表** ——只放修改行会导致其他所有条目消失
- **脚本 mod 必须包含完整原版 scripting.lua** + 新增代码——否则游戏脚本丢失
- **user.script.txt 要列全所有 mod**——不只加新的
- **脚本 mod 之间不兼容**——如果两个 mod 都替换 scripting.lua，只有最后加载的生效
- 首次加载非 Workshop mod 时启动器会弹"可疑 mod"警告，选允许即可
- 文化特性修改会影响同文化组**所有**派系，如需只改一个派系，修改其派系专属 bundle
