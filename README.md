# ChainMiningPlugin

一个适用于 Minecraft 1.21 服务端的连锁挖矿插件：开启模式后，挖掉一个方块，会连带挖掉与它相连的同类方块。

**语言 / Language：** [简体中文](README.md) | [正體中文](docs/i18n/zh-TW.md) | [English](docs/i18n/en.md) | [Français](docs/i18n/fr.md) | [Deutsch](docs/i18n/de.md) | [日本語](docs/i18n/ja.md) | [Español](docs/i18n/es.md) | [한국어](docs/i18n/ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## 简介

ChainMiningPlugin 是基于 Bukkit/Spigot API 开发的 Minecraft 服务端插件（作者：Usamaruko），为生存服务器添加“连锁挖矿”玩法。玩家使用 `/lswk` 命令开启或关闭自己的连锁挖矿模式；模式开启时，手持镐、铲或斧挖掘方块，会连带挖掘与其正交相邻的同材质方块，并在聊天栏提示本次共挖掘的方块数量，同时按数量扣除工具耐久。

插件没有配置文件，也没有权限节点，放入 `plugins` 目录重启服务器即可使用。

## 核心特性

- **个人开关**：`/lswk` 切换自己的连锁挖矿模式，聊天栏即时反馈开启／关闭状态。
- **连锁挖掘**：挖掘起始方块时，与其在六个正交方向上相邻且材质相同的方块会一并被挖掘并正常掉落（范围有上限，见下文“行为说明”）。
- **数量统计**：每次连锁挖掘后提示本次共挖掘的方块总数。
- **耐久联动**：按挖掘的方块数量扣除工具耐久，工具耐久耗尽时自动关闭模式。
- **即装即用**：无配置文件、无权限节点、无额外依赖。

## 安装

### 方式一：下载现成的安装包

现成安装包有两种获取途径：

- **Releases 页面**（推荐）：打开 [v1.0 Release](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0)，通过 Release **正文**中的链接下载 `ChainMiningPlugin-1.0.zip`（该 Release 的正式附件 Assets 为空，下载链接位于正文中），解压后得到 `ChainMiningPlugin-1.0.jar`。
- **仓库内置**：仓库的 `build/libs/` 目录中已提交构建好的 `ChainMiningPlugin-1.0.jar`，可直接取用。

获取后将 `ChainMiningPlugin-1.0.jar` 放入服务端的 `plugins/` 目录，重启服务器即可。

### 方式二：从源码构建

前置条件：JDK 21（项目自带 Gradle Wrapper 8.7，无需单独安装 Gradle）。

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # Windows 上请使用 gradlew.bat build
```

构建产物位于 `build/libs/ChainMiningPlugin-1.0.jar`，放入 `plugins/` 目录并重启服务器即可。

## 快速上手

1. 进入游戏，主手手持任意镐、铲或斧；
2. 输入 `/lswk`，看到绿色提示「连锁挖矿模式 已开启」；
3. 挖掘一个方块（例如铁矿石）：与它相连的同类方块会一并被挖掘，聊天栏提示「连锁挖矿完成，您采集了 N 方块」；
4. 再次输入 `/lswk` 可关闭模式。

## 命令

| 命令 | 说明 |
| --- | --- |
| `/lswk` | 开启／关闭你自己的连锁挖矿模式 |

任何玩家都可以使用该命令（插件未配置权限节点）；控制台等非玩家执行者会收到红色提示「没有权限使用此命令！」。

## 行为说明

插件不生成配置文件，以下行为均由源码决定：

- **生效工具**：木、石、铁、金、钻石、下界合金六种材质的镐、铲、斧，合计 18 种；剑、锄头等其他物品不触发连锁。
- **连锁规则**：只有与起始方块材质相同、且通过上、下、左、右、前、后六个正交方向相连的方块才会被连锁；源码对递归深度有限制（`depth >= 7` 时停止扩展），不会无限蔓延。
- **耐久消耗**：每个被连锁挖掘的方块消耗 1 点工具耐久（含起始方块）；耐久耗尽时插件会提示并自动关闭连锁模式。
- **模式状态**：按玩家记录在内存中，玩家重新进入服务器或服务器重启后需要重新执行 `/lswk` 开启。
- **工具不符**：模式开启时，若主手物品不是镐／铲／斧，挖掘方块会收到提示，连锁模式会被自动关闭。
- **提示语言**：游戏内提示全部为简体中文硬编码，暂不支持自定义或修改语言。

### 游戏内提示对照

| 提示原文 | 含义 |
| --- | --- |
| `连锁挖矿模式 已开启` ／ `连锁挖矿模式 已关闭` | 模式切换反馈（绿色） |
| `连锁挖矿完成，您采集了 N 方块` | 本次连锁挖掘的方块总数（黄色，N 为数量） |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | 主手工具不符合要求，模式已自动关闭（红色） |
| `你的工具已经损坏，连锁挖矿模式已关闭` | 工具耐久耗尽，模式已自动关闭（红色） |
| `没有权限使用此命令！` | 非玩家（如控制台）尝试执行命令（红色） |

## 环境要求

- **服务端**：Minecraft 1.21（`plugin.yml` 中 `api-version: '1.21'`）。插件针对 Spigot API `1.21-R0.1-SNAPSHOT` 编译、仅使用 Bukkit/Spigot API，面向 Spigot 1.21 开发。Paper 等其他服务端的兼容性属于基于同一套 API 的推断，尚未实际测试；Minecraft 1.21 以外的版本同样未经测试。
- **构建**：JDK 21（`build.gradle` 中 `targetJavaVersion = 21`）。

## 贡献

欢迎提交 Issue 和 Pull Request：

1. Fork 本仓库并新建分支；
2. 提交你的修改；
3. 发起 Pull Request 并说明改动内容。

## 许可证

本项目基于 [GPL-3.0](LICENSE) 开源，完整文本见 [LICENSE](LICENSE) 文件。
