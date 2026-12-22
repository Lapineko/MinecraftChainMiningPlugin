# ChainMiningPlugin

A chain mining plugin for Minecraft 1.21 servers: with the mode enabled, breaking one block also breaks the connected blocks of the same type.

**Languages:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## Introduction

ChainMiningPlugin is a Minecraft server plugin built on the Bukkit/Spigot API (author: Usamaruko) that adds a "chain mining" mechanic to survival servers. Players toggle their own chain mining mode with the `/lswk` command. While the mode is on, mining a block with a pickaxe, shovel, or axe in hand also mines the adjacent blocks of the same material, reports the total number of blocks mined in the chat, and consumes tool durability accordingly.

The plugin has no config file and no permission nodes: drop it into the `plugins` folder and restart the server.

## Features

- **Per-player toggle**: `/lswk` switches your own chain mining mode, with instant feedback in the chat.
- **Chain mining**: breaking the starting block also breaks blocks of the same material connected to it in the six orthogonal directions, with normal drops (the range is capped, see "Behavior notes" below).
- **Block count**: after each chain mining action, the total number of blocks mined is shown in the chat.
- **Durability cost**: tool durability is reduced by the number of blocks mined; the mode turns off automatically when the tool is exhausted.
- **Zero setup**: no config file, no permission nodes, no extra dependencies.

## Installation

### Option 1: download a prebuilt package

A prebuilt package is available from two sources:

- **Releases page** (recommended): open the [v1.0 release](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0) and download `ChainMiningPlugin-1.0.zip` via the link in the release **body** (the release's formal Assets section is empty; the download link is in the body text). Unzip it to get `ChainMiningPlugin-1.0.jar`.
- **In the repository**: a built `ChainMiningPlugin-1.0.jar` is committed in the repository's `build/libs/` directory and can be used directly.

Place `ChainMiningPlugin-1.0.jar` in your server's `plugins/` folder and restart the server.

### Option 2: build from source

Prerequisite: JDK 21 (the project ships with Gradle Wrapper 8.7, so no separate Gradle installation is needed).

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # on Windows use: gradlew.bat build
```

The build output is `build/libs/ChainMiningPlugin-1.0.jar`. Place it in `plugins/` and restart the server.

## Quick start

1. Join the game and hold any pickaxe, shovel, or axe in your main hand;
2. Type `/lswk` — you will see the green message `连锁挖矿模式 已开启` ("chain mining mode enabled");
3. Break a block (e.g. iron ore): connected blocks of the same type are mined as well, and the chat shows `连锁挖矿完成，您采集了 N 方块` ("chain mining complete, you mined N blocks");
4. Type `/lswk` again to turn the mode off.

All in-game messages are hardcoded in Simplified Chinese; see the table below for their meaning.

## Commands

| Command | Description |
| --- | --- |
| `/lswk` | Toggle your own chain mining mode on/off |

Every player can use this command (no permission node is configured); non-player executors such as the console receive the red message `没有权限使用此命令！` ("no permission to use this command").

## Behavior notes

The plugin generates no config file; the following behavior is determined by the source code:

- **Valid tools**: pickaxes, shovels, and axes in all six materials (wooden, stone, iron, golden, diamond, netherite) — 18 items in total. Swords, hoes, and other items do not trigger chain mining.
- **Chain rules**: only blocks of the same material as the starting block, connected through the six orthogonal directions (up, down, left, right, front, back), are chain-mined. The source caps the recursion depth (expansion stops at `depth >= 7`), so the chain does not spread indefinitely.
- **Durability cost**: each chain-mined block costs 1 durability point (including the starting block); when durability runs out, the plugin sends a message and turns the mode off automatically.
- **Mode state**: stored per player in memory only; after rejoining the server or a server restart, run `/lswk` again to re-enable the mode.
- **Wrong tool**: while the mode is on, breaking a block with an item other than a pickaxe, shovel, or axe in the main hand sends a warning and turns the mode off automatically.
- **Message language**: all in-game messages are hardcoded in Simplified Chinese and cannot be customized.

### In-game messages

| Original message (Simplified Chinese) | Meaning |
| --- | --- |
| `连锁挖矿模式 已开启` / `连锁挖矿模式 已关闭` | Mode toggled on / off (green) |
| `连锁挖矿完成，您采集了 N 方块` | Chain mining complete — N blocks mined in total (yellow; N is the count) |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | Main-hand tool is not valid; mode turned off automatically (red) |
| `你的工具已经损坏，连锁挖矿模式已关闭` | Tool durability exhausted; mode turned off automatically (red) |
| `没有权限使用此命令！` | A non-player (e.g. the console) tried to run the command (red) |

## Requirements

- **Server**: Minecraft 1.21 (`api-version: '1.21'` in `plugin.yml`). The plugin is compiled against Spigot API `1.21-R0.1-SNAPSHOT`, uses only the Bukkit/Spigot API, and targets Spigot 1.21. Compatibility with Paper and other server software is an inference from the shared API and has not been tested in practice; Minecraft versions other than 1.21 are likewise untested.
- **Build**: JDK 21 (`targetJavaVersion = 21` in `build.gradle`).

## Contributing

Issues and pull requests are welcome:

1. Fork the repository and create a branch;
2. Commit your changes;
3. Open a pull request describing what you changed.

## License

This project is open source under [GPL-3.0](../../LICENSE). See the [LICENSE](../../LICENSE) file for the full text.
