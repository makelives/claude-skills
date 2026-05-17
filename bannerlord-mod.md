---
name: bannerlord-mod
description: 制作 Mount & Blade II: Bannerlord 的 mod（C# 脚本、Harmony Patch、CampaignBehavior 等）
argument-hint: 描述你想要做的 mod 效果
---

# Bannerlord Mod 制作技能

## 环境信息

| 项目 | 路径 |
|------|------|
| 游戏根目录 | `E:/Program Files (x86)/Steam/steamapps/common/Mount & Blade II Bannerlord` |
| Modules 目录 | `E:/.../Mount & Blade II Bannerlord/Modules/` |
| 游戏 DLL | `E:/.../Mount & Blade II Bannerlord/bin/Win64_Shipping_Client/` |
| 游戏版本 | v1.3.15 |
| .NET SDK | 6.0.428 (C:/Program Files/dotnet/) |
| 目标框架 | net6.0 |

## 工作流程

### 第一步：弄清楚要改什么

Bannerlord mod 的主要方式：

1. **CampaignBehavior** — 监听战役事件，修改游戏逻辑（最常用）
2. **Harmony Patch** — 拦截并修改原版方法（更底层、更灵活）
3. **XML 覆盖** — 修改数据定义（兵种、物品、阵营等）

对于大多数 mod，优先考虑 CampaignBehavior + CampaignEvents。

### 第二步：创建 Mod 目录结构

```bash
mkdir -p "E:/.../Mount & Blade II Bannerlord/Modules/ModName/bin/Win64_Shipping_Client"
```

### 第三步：创建 SubModule.xml

```xml
<?xml version='1.0' encoding='utf-8'?>
<Module>
  <Name value = "ModDisplayName"/>
  <Id value = "ModName"/>
  <Version value = "v1.0.0"/>
  <SingleplayerModule value="true"/>
  <ModuleType value ="Community" />
  <DependedModules>
    <DependedModule Id="Native" DependentVersion="v1.3.15" Optional="false"/>
    <DependedModule Id="SandBoxCore" DependentVersion="v1.3.15" Optional="false"/>
    <DependedModule Id="SandBox" DependentVersion="v1.3.15" Optional="false"/>
    <!-- 如果不需要战役功能(SandBox)，可以只依赖 Native -->
  </DependedModules>
  <SubModules>
    <SubModule>
      <Name value="ModNameSubModule" />
      <DLLName value="ModName.dll" />
      <SubModuleClassType value="ModName.ModNameSubModule" />
      <Tags>
        <Tag key="DedicatedServerType" value="none" />
      </Tags>
    </SubModule>
  </SubModules>
</Module>
```

**DependedModules 说明：**
- `Native` — 必须，基础游戏引擎
- `SandBoxCore` — 战役核心系统（如需要 CampaignBehavior 则必须）
- `SandBox` — 沙盒战役模式
- `StoryMode` — 主线剧情模式（如需兼容则添加）
- `CustomBattle` — 自定义战斗

### 第四步：创建 .csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Configuration>Release</Configuration>
    <Platform>x64</Platform>
    <OutputType>Library</OutputType>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <OutputPath>bin\Win64_Shipping_Client\</OutputPath>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <PropertyGroup>
    <GameDir>E:\Program Files (x86)\Steam\steamapps\common\Mount &amp; Blade II Bannerlord</GameDir>
  </PropertyGroup>

  <ItemGroup>
    <!-- 核心 DLL（必须） -->
    <Reference Include="TaleWorlds.CampaignSystem">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.CampaignSystem.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="TaleWorlds.Core">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.Core.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="TaleWorlds.Library">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.Library.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="TaleWorlds.MountAndBlade">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.MountAndBlade.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="TaleWorlds.ObjectSystem">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.ObjectSystem.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="TaleWorlds.SaveSystem">
      <HintPath>$(GameDir)\bin\Win64_Shipping_Client\TaleWorlds.SaveSystem.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

  <!-- 如需访问 SandBox 模块的类型 -->
  <ItemGroup>
    <Reference Include="SandBox">
      <HintPath>$(GameDir)\Modules\SandBox\bin\Win64_Shipping_Client\SandBox.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

**常用 DLL 速查：**

| DLL | 包含内容 |
|-----|---------|
| `TaleWorlds.CampaignSystem.dll` | CampaignBehaviorBase, CampaignEvents, Hero, Clan, Settlement 等 |
| `TaleWorlds.Core.dll` | MBSubModuleBase, Game, BasicCharacterObject 等 |
| `TaleWorlds.MountAndBlade.dll` | Mission, Agent, Team, Module 等战斗相关 |
| `TaleWorlds.Library.dll` | MBString, Vec2/Vec3, InformationManager 等工具类 |
| `TaleWorlds.ObjectSystem.dll` | MBObjectBase, MBObjectManager |
| `TaleWorlds.SaveSystem.dll` | IDataStore, SaveableTypeDefiner |
| `TaleWorlds.Localization.dll` | 本地化文本 |
| `TaleWorlds.InputSystem.dll` | 按键绑定 |

### 第五步：编写 C# 代码

#### 入口文件 (ModNameSubModule.cs)

```csharp
using TaleWorlds.CampaignSystem;
using TaleWorlds.Core;
using TaleWorlds.MountAndBlade;

namespace ModName;

public class ModNameSubModule : MBSubModuleBase
{
    protected override void OnGameStart(Game game, IGameStarter gameStarterObject)
    {
        if (game.GameType is Campaign && gameStarterObject is CampaignGameStarter gameStarter)
        {
            gameStarter.AddBehavior(new ModNameBehavior());
        }
    }
}
```

#### 业务逻辑 (ModNameBehavior.cs) — CampaignBehavior 模式

```csharp
using TaleWorlds.CampaignSystem;

namespace ModName;

public class ModNameBehavior : CampaignBehaviorBase
{
    // 需要持久化的状态字段
    private bool _initialized;

    public override void RegisterEvents()
    {
        // 在此注册事件监听
        CampaignEvents.OnSessionLaunchedEvent.AddNonSerializedListener(this, OnSessionLaunched);
    }

    private void OnSessionLaunched(CampaignGameStarter starter)
    {
        // 处理逻辑
    }

    public override void SyncData(IDataStore dataStore)
    {
        // 持久化字段必须在此同步
        dataStore.SyncData("_initialized", ref _initialized);
    }
}
```

### 第六步：编译

```bash
cd "E:/.../Mount & Blade II Bannerlord/Modules/ModName"
dotnet build -c Release
```

编译产物输出到 `bin/Win64_Shipping_Client/ModName.dll`。

### 第七步：测试

1. 启动 Bannerlord Launcher
2. Mods 列表勾选你的 mod
3. 开新游戏/读档测试
4. 如有崩溃，查看 `C:/ProgramData/Mount and Blade II Bannerlord/crashes/` 下的日志

## 关键 API

### 事件系统

```csharp
// 常用 CampaignEvents（在 CampaignBehaviorBase.RegisterEvents 中注册）

// 会话级事件
CampaignEvents.OnSessionLaunchedEvent       // 会话启动（新游戏和读档都触发）
CampaignEvents.OnNewGameCreatedEvent        // 仅新游戏触发（在 OnSessionLaunched 之前）
CampaignEvents.OnGameLoadedEvent             // 读档完成

// 时间推进
CampaignEvents.DailyTickEvent                // 每日触发
CampaignEvents.HourlyTickEvent               // 每小时触发
CampaignEvents.OnNewGameCreatedEvent         // 新游戏

// 玩家相关
CampaignEvents.OnPlayerLearnsAboutHeroEvent  // 玩家遇到英雄
CampaignEvents.HeroCreatedEvent              // 英雄创建
CampaignEvents.OnHeroComesOfAgeEvent         // 英雄成年

// 战斗相关
CampaignEvents.OnMissionStartedEvent         // 任务/战斗开始
CampaignEvents.OnMissionEndedEvent           // 任务/战斗结束

// 经济相关
CampaignEvents.SettlementEntered             // 进入定居点
CampaignEvents.OnSettlementLeftEvent         // 离开定居点
```

### 玩家操作

```csharp
// 玩家英雄
Hero.MainHero                                // 获取玩家英雄
Hero.MainHero.Gold                           // 玩家金币
Hero.MainHero.ChangeHeroGold(int amount)      // 修改金币（正数加、负数减）
Hero.MainHero.Clan                           // 玩家氏族

// 玩家氏族
Clan.PlayerClan.Gold                         // 氏族金币（等同于 Hero.MainHero.Gold）
Clan.PlayerClan.Renown                       // 声望
Clan.PlayerClan.Influence                     // 影响力
Clan.PlayerClan.Leader                        // 族长

// 显示消息
InformationManager.DisplayMessage(
    new InformationMessage("消息内容", Colors.Green));
```

### 持久化数据 (SyncData)

```csharp
public override void SyncData(IDataStore dataStore)
{
    // 基础类型
    dataStore.SyncData("_myBool", ref _myBool);
    dataStore.SyncData("_myInt", ref _myInt);
    dataStore.SyncData("_myFloat", ref _myFloat);
    dataStore.SyncData("_myString", ref _myString);

    // 容器
    dataStore.SyncData("_myList", ref _myList);
    dataStore.SyncData("_myDict", ref _myDict);
}
```

## 常见 Mod 模板

### 模板1：开局加钱/加属性

```csharp
public class StartBonusBehavior : CampaignBehaviorBase
{
    private bool _gaveBonus;

    public override void RegisterEvents()
    {
        CampaignEvents.OnSessionLaunchedEvent.AddNonSerializedListener(this, OnSessionLaunched);
    }

    private void OnSessionLaunched(CampaignGameStarter starter)
    {
        if (!_gaveBonus)
        {
            Hero.MainHero.ChangeHeroGold(10000);
            _gaveBonus = true;
        }
    }

    public override void SyncData(IDataStore dataStore)
    {
        dataStore.SyncData("_gaveBonus", ref _gaveBonus);
    }
}
```

### 模板2：每日效果

```csharp
public class DailyEffectBehavior : CampaignBehaviorBase
{
    public override void RegisterEvents()
    {
        CampaignEvents.DailyTickEvent.AddNonSerializedListener(this, OnDailyTick);
    }

    private void OnDailyTick()
    {
        // 每天对玩家执行的操作
        if (Hero.MainHero?.Clan != null)
        {
            Hero.MainHero.Clan.Renown += 1;
        }
    }

    public override void SyncData(IDataStore dataStore) { }
}
```

### 模板3：Harmony Patch

```csharp
using HarmonyLib;

namespace ModName;

public class ModNameSubModule : MBSubModuleBase
{
    protected override void OnSubModuleLoad()
    {
        var harmony = new Harmony("com.yourname.modname");
        harmony.PatchAll();
    }
}

[HarmonyPatch(typeof(TargetClass), "TargetMethod")]
public class TargetMethodPatch
{
    public static void Postfix(TargetClass __instance)
    {
        // 在原版方法执行后运行的代码
    }

    public static bool Prefix(TargetClass __instance)
    {
        // 返回 true = 执行原版方法，false = 跳过原版方法
        return true;
    }
}
```

**注意：Harmony Patch 需要 `0Harmony.dll`。** 从其他 mod（如 BannerlordTogether）的 bin 目录复制，或通过 NuGet 安装 `Lib.Harmony`。

## 参考已有 Mod

用户已安装的 Bannerlord mod（可在 Modules/ 下找到）：

| Mod | 类型 | 参考价值 |
|-----|------|---------|
| `FastMode` | OfficialOptional | 简单 CampaignBehavior 模式 |
| `BirthAndDeath` | OfficialOptional | CampaignBehavior + 数据持久化 |
| `BanditHeroes` | Community | Harmony Patch + CampaignBehavior |
| `StartMoney` | Community | 最简单模板（仅加钱） |

查看这些 mod 的 SubModule.xml 和源码是学习 Bannerlord modding 的好方法。

## 调试技巧

1. **崩溃日志**: `C:/ProgramData/Mount and Blade II Bannerlord/crashes/`
2. **Launcher 日志**: `C:/ProgramData/Mount and Blade II Bannerlord/Launcher/`
3. **游戏日志**: 启动参数加 `-log`，日志在 `C:/ProgramData/Mount and Blade II Bannerlord/logs/`
4. **运行时调试**: 使用 `InformationManager.DisplayMessage()` 输出调试信息到游戏内消息框
