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
| Schema 路径 | `C:/Users/58436/AppData/Roaming/Frodo45127/rpfm/config/schemas` |
| user.script.txt | `C:/Users/58436/AppData/Roaming/The Creative Assembly/Rome2/scripts/user.script.txt` |
| 游戏日志 | `C:/Users/58436/AppData/Roaming/The Creative Assembly/Rome2/logs/mods.log.txt` |

## 工作流程

### 第一步：弄清楚要改什么

根据 mod 需求，确定方案：

1. **修改数值** (单位属性、建筑效果、科技等) → DB 数据库 mod
2. **添加脚本逻辑** (事件触发、条件发钱、特殊机制等) → Lua 脚本 mod
3. **文本/汉化** → 本地化 mod

用 RPFM CLI 探索 `data_rome2.pack` 中的表结构：
```bash
rpfm_cli --game rome_2 pack list --pack-path "E:/.../data/data_rome2.pack" | grep -i "关键词"
```

### 第二步：提取参考文件

对于脚本 mod，从 `data_rome2.pack` 提取原版脚本（在目标目录执行）：
```bash
cd /tmp/workdir
rpfm_cli --game rome_2 pack extract --pack-path "E:/.../data/data_rome2.pack" -f "campaigns/main_rome/scripting.lua"
```

### 第三步：创建 mod 文件

**DB mod**：用 RPFM 新建 pack，添加需要的 db 表行
**脚本 mod**：复制原版 scripting.lua，在末尾事件回调区域前添加自定义代码

### 第四步：打包

```bash
# 创建 pack
rpfm_cli --game rome_2 pack create --pack-path /tmp/mod_name.pack

# 添加文件（脚本 mod）
rpfm_cli --game rome_2 pack add --pack-path /tmp/mod_name.pack -f "disk_path/scripting.lua;campaigns/main_rome/"

# 或添加文件夹（DB mod）
rpfm_cli --game rome_2 pack add --pack-path /tmp/mod_name.pack -F "disk_path/db;/"

# 设为 Mod 类型（启动器可识别）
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

## Lua 脚本关键 API

```lua
-- 国库操作（Rome II 用 game_interface）
scripting.game_interface:treasury_mod("faction_key", amount)

-- 事件回调
scripting.AddEventCallBack("FactionTurnStart", callback)
scripting.AddEventCallBack("NewCampaignStarted", callback)

-- 在回调中获取派系
local faction = context:faction()
faction:is_human()    -- 是否人类玩家
faction:name()        -- 派系 key
```

## 常见数据库表

| 表 | 用途 |
|----|------|
| `main_units_tables` | 单位战役属性 |
| `land_units_tables` | 单位战斗属性 |
| `building_levels_tables` | 建筑等级 |
| `building_units_allowed_tables` | 建筑可招募单位 |
| `effect_bundles_to_effects_junctions_tables` | 效果绑定 |
| `factions_tables` | 派系属性 |
| `melee_weapons_tables` | 近战武器 |
| `missile_weapons_tables` | 远程武器 |
| `technologies_tables` | 科技树 |
| `units_to_groupings_military_permissions_tables` | 单位招募权限 |

## RPFM CLI 速查

```bash
rpfm_cli --game rome_2 pack list --pack-path <PATH>
rpfm_cli --game rome_2 pack create --pack-path <PATH>
rpfm_cli --game rome_2 pack add --pack-path <PACK> -f "<DISK_PATH>;<INTERNAL_PATH>"
rpfm_cli --game rome_2 pack extract --pack-path <PACK> -f "<INTERNAL_PATH>"
rpfm_cli --game rome_2 pack set-file-type --pack-path <PACK> --file-type mod
rpfm_cli --game rome_2 schemas update --schema-path <PATH>
```

## 重要提示

- **pack 类型用 Mod**，不要用 Movie——否则启动器不显示
- **脚本 mod 必须包含完整原版 scripting.lua** + 新增代码——否则游戏脚本会丢失
- **user.script.txt 要列全所有 mod**——不只加新的
- **脚本 mod 之间不兼容**——如果两个 mod 都替换 scripting.lua，只有最后加载的生效
- 首次加载非 Workshop mod 时启动器会弹"可疑 mod"警告，选允许即可
