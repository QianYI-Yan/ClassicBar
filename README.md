[![](https://img.shields.io/badge/powered_by-DeepSeek--V4.1--Flash-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://www.deepseek.com/) [![](https://img.shields.io/badge/powered_by-DeepSeekHarness-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

> 徽章仅表示本仓库（QianYI-Yan/ClassicBar）的 Fabric 移植与后续修复由 AI 辅助完成；原始模组 [ClassicBar](https://github.com/Tfarcenim/ClassicBar) 由 Tfarcenim 编写，本仓库未对其原始代码作 AI 生成标注。
> Badges refer only to this fork's Fabric port and fixes; the original mod ClassicBar by Tfarcenim is human-written and is not labeled as AI-generated.

# 模组介绍 / Mod Description
- [既不人性化也不人类话的介绍](#123)
- 给modrinth的介绍↓
- [中文版本](#cn)
- [English Version](#en)
- [qita](#ee)
- 原始模组仓库读我点妈的↓
- [original description](#original)
---

https://modrinth.com/mod/classicbar-fabric

## <a id="123"></a>
  这是通过deepsleep进行移植原始模组到fabric的项目的仓库

  高版本没好看的条用，然后烧了20块1亿的token..........................

  我在玩哪个版本才会更新哪个版本的内容，目前是 26.3

  1.20.1我是不玩的所以理论上只有那一个release，1.21.1可能会玩所以顺带做一下fabric和neoforge，
  
  目前支持的版本：1.20.1 / 1.21.1 / 1.21.11 / 26.2 / 26.3（均为 fabric，各自一个分支）

  2026年8月20日
  现在是推了1.21.11和26.2的，然后仓库目前和发布的release是不同的代码的，仓库的是让deepsleep整理过的，发的是没整理只做完移植就发的

  2026年11月26日
  适配了 26.3（API 与 26.2 兼容，只改依赖版本即可），并修复了状态条条件不满足仍一直显示的问题（transition_speed 极小值时淡出动画过慢）


## <a id="cn"></a>中文版本

### 概述
- **选择性跟进最新版**：本模组会**选择性地**跟进 Minecraft 的某些最新版本，而非全量跟随每个新版本。  
  **不提供**向下兼容（旧版本不支持）。
- **零模组兼容性**：我们**不保证**本模组能与其他任何 Mod 一同运行。  
  仅确保在**仅安装 Fabric 和 Fabric API（无其他模组）** 的环境下的**所支持高版本**中能够正常工作。
- **关于 Fabric**：本模组是 Fabric 模组。兼容性？Fabric 上也没啥大模组需要兼容的吧（笑）。真要混用，请自测，我们不担保。

### 许可证
- **原始模组代码**：沿用原有的 **MIT License**。
- **由 DeepSeek 新编写的代码**：采用 **CC-BY-NC-SA** 协议。

---

## <a id="en"></a>English Version

### Overview
- **Selectively updated to newer versions** – This mod will be **selectively** updated to certain newer Minecraft releases, rather than following every single new version.  
  **No backward compatibility** is provided for older versions.
- **Zero mod compatibility** – We **do not guarantee** that this mod will work alongside any other mods.  
  It is only ensured to function properly in an environment **with only Fabric and Fabric API installed (no other mods)** on the **supported higher versions**.
- **About Fabric** – This is a Fabric mod. Compatibility? There aren't really any big Fabric mods to worry about (lol). If you mix it with others, test yourself – we offer no guarantees.

### License
- **Original mod code** – Remains under the **MIT License**.
- **Newly written code by DeepSeek** – Licensed under **CC-BY-NC-SA**.

---
## <a id="ee"></a>其他

介绍也是拿deepseek写的，原本的是：

- 仅更新到高版本
- 0模组兼容性，只确保高版本在原版情况下能用（fabric有需要兼容性的东西吗
- 原始模组的代码遵循原本的MIT，deepseek新写的代码使用CC-BY-NC-SA

----


---



.

.

.

.

.

.
.




# <a id="original"></a>ClassicBar
Replaces the traditional icon rows in the HUD with icon bars.  In addition, the health bar now scales with max health unlike vanilla
mod support is planned.

Vanilla bars:Health, Armor, Food, Saturation, Oxygen, Toughness, Mount health, Absorption

Currently supported mods: random things (lava charm/waders), natural absorption, tough as nails (thirst)

## Config options

Disable Icons
Draw full absorption bar
Change armor bar layers
Disable toughness bar
Cisable numbers
Specify dynamic health bar colors + ranges 
Change colors of the bars

Planned config options:   disable each bar individually

Clientside only.

