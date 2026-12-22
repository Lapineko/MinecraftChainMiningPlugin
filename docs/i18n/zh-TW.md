# ChainMiningPlugin

一款適用於 Minecraft 1.21 伺服器的連鎖挖礦插件：開啟模式後，挖掉一個方塊，就會連帶挖掉與它相連的同類方塊。

**語言：** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## 簡介

ChainMiningPlugin 是基於 Bukkit/Spigot API 開發的 Minecraft 伺服器插件（作者：Usamaruko），為生存伺服器加入「連鎖挖礦」玩法。玩家使用 `/lswk` 指令開啟或關閉自己的連鎖挖礦模式；模式開啟時，手持鎬子、鏟子或斧頭挖掘方塊，會連帶挖掘與其正交相鄰的同材質方塊，並在聊天欄提示本次共挖掘的方塊數量，同時依數量扣除工具耐久度。

插件沒有設定檔，也沒有權限節點，放入 `plugins` 目錄重新啟動伺服器即可使用。

## 核心功能

- **個人開關**：`/lswk` 切換自己的連鎖挖礦模式，聊天欄即時回饋開啟／關閉狀態。
- **連鎖挖掘**：挖掘起始方塊時，與其在六個正交方向上相鄰且材質相同的方塊會一併被挖掘並正常掉落（範圍有上限，見下文「行為說明」）。
- **數量統計**：每次連鎖挖掘後提示本次共挖掘的方塊總數。
- **耐久聯動**：依挖掘的方塊數量扣除工具耐久度，工具耐久耗盡時自動關閉模式。
- **即裝即用**：無設定檔、無權限節點、無額外依賴。

## 安裝

### 方式一：下載現成的安裝包

現成安裝包有兩種取得途徑：

- **Releases 頁面**（建議）：開啟 [v1.0 Release](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0)，透過 Release **正文**中的連結下載 `ChainMiningPlugin-1.0.zip`（該 Release 的正式附件 Assets 為空，下載連結位於正文中），解壓後取得 `ChainMiningPlugin-1.0.jar`。
- **倉庫內建**：倉庫的 `build/libs/` 目錄中已提交建置好的 `ChainMiningPlugin-1.0.jar`，可直接取用。

取得後將 `ChainMiningPlugin-1.0.jar` 放入伺服器的 `plugins/` 目錄，重新啟動伺服器即可。

### 方式二：從原始碼建置

前置條件：JDK 21（專案自帶 Gradle Wrapper 8.7，無需另外安裝 Gradle）。

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # Windows 上請使用 gradlew.bat build
```

建置產物位於 `build/libs/ChainMiningPlugin-1.0.jar`，放入 `plugins/` 目錄並重新啟動伺服器即可。

## 快速上手

1. 進入遊戲，主手手持任意鎬子、鏟子或斧頭；
2. 輸入 `/lswk`，看到綠色提示「`连锁挖矿模式 已开启`」；
3. 挖掘一個方塊（例如鐵礦石）：與它相連的同類方塊會一併被挖掘，聊天欄提示「`连锁挖矿完成，您采集了 N 方块`」；
4. 再次輸入 `/lswk` 可關閉模式。

遊戲內提示皆為簡體中文（見下方「遊戲內提示對照」）。

## 指令

| 指令 | 說明 |
| --- | --- |
| `/lswk` | 開啟／關閉你自己的連鎖挖礦模式 |

任何玩家都可以使用該指令（插件未設定權限節點）；主控台等非玩家執行者會收到紅色提示「`没有权限使用此命令！`」。

## 行為說明

插件不會產生設定檔，以下行為均由原始碼決定：

- **生效工具**：木、石、鐵、金、鑽石、獄髓六種材質的鎬子、鏟子、斧頭，合計 18 種；劍、鋤頭等其他物品不會觸發連鎖。
- **連鎖規則**：只有與起始方塊材質相同、且透過上、下、左、右、前、後六個正交方向相連的方塊才會被連鎖；原始碼對遞迴深度有限制（`depth >= 7` 時停止擴展），不會無限蔓延。
- **耐久消耗**：每個被連鎖挖掘的方塊消耗 1 點工具耐久度（含起始方塊）；耐久耗盡時插件會提示並自動關閉連鎖模式。
- **模式狀態**：依玩家記錄在記憶體中，玩家重新進入伺服器或伺服器重新啟動後，需要重新執行 `/lswk` 開啟。
- **工具不符**：模式開啟時，若主手物品不是鎬子／鏟子／斧頭，挖掘方塊會收到提示，連鎖模式會被自動關閉。
- **提示語言**：遊戲內提示全部為簡體中文硬編碼，暫不支援自訂或修改語言。

### 遊戲內提示對照

| 提示原文（簡體中文） | 含義 |
| --- | --- |
| `连锁挖矿模式 已开启` ／ `连锁挖矿模式 已关闭` | 模式切換回饋（綠色） |
| `连锁挖矿完成，您采集了 N 方块` | 本次連鎖挖掘的方塊總數（黃色，N 為數量） |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | 主手工具不符合要求，模式已自動關閉（紅色） |
| `你的工具已经损坏，连锁挖矿模式已关闭` | 工具耐久耗盡，模式已自動關閉（紅色） |
| `没有权限使用此命令！` | 非玩家（如主控台）嘗試執行指令（紅色） |

## 環境需求

- **伺服器**：Minecraft 1.21（`plugin.yml` 中 `api-version: '1.21'`）。插件針對 Spigot API `1.21-R0.1-SNAPSHOT` 編譯、僅使用 Bukkit/Spigot API，面向 Spigot 1.21 開發。Paper 等其他伺服器的相容性屬於基於同一套 API 的推斷，尚未實際測試；Minecraft 1.21 以外的版本同樣未經測試。
- **建置**：JDK 21（`build.gradle` 中 `targetJavaVersion = 21`）。

## 貢獻

歡迎提交 Issue 和 Pull Request：

1. Fork 本倉庫並新建分支；
2. 提交你的修改；
3. 發起 Pull Request 並說明改動內容。

## 授權條款

本專案基於 [GPL-3.0](../../LICENSE) 開源，完整文本見 [LICENSE](../../LICENSE) 檔案。
