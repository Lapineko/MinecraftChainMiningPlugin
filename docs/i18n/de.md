# ChainMiningPlugin

Ein Chain-Mining-Plugin für Minecraft-1.21-Server: Ist der Modus aktiv, werden beim Abbau eines Blocks auch die verbundenen Blöcke desselben Typs abgebaut.

**Sprachen:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## Einführung

ChainMiningPlugin ist ein Minecraft-Server-Plugin auf Basis der Bukkit/Spigot-API (Autor: Usamaruko), das Survival-Servern eine „Chain-Mining“-Mechanik (Kettenabbau) hinzufügt. Spieler schalten ihren eigenen Chain-Mining-Modus mit dem Befehl `/lswk` ein oder aus. Ist der Modus aktiv, baut der Abbau eines Blocks mit Spitzhacke, Schaufel oder Axt in der Hand auch die angrenzenden Blöcke desselben Materials ab, zeigt die Gesamtzahl der abgebauten Blöcke im Chat an und verbraucht entsprechend Werkzeug-Haltbarkeit.

Das Plugin hat keine Konfigurationsdatei und keine Berechtigungsknoten: einfach in den `plugins`-Ordner legen und den Server neu starten.

## Funktionen

- **Pro Spieler umschaltbar**: `/lswk` schaltet den eigenen Chain-Mining-Modus um, mit sofortiger Rückmeldung im Chat.
- **Kettenabbau**: Beim Abbau des Startblocks werden auch Blöcke desselben Materials abgebaut, die in den sechs orthogonalen Richtungen mit ihm verbunden sind – mit normalen Drops (die Reichweite ist begrenzt, siehe „Verhalten“ unten).
- **Blockzähler**: Nach jedem Kettenabbau wird die Gesamtzahl der abgebauten Blöcke im Chat angezeigt.
- **Haltbarkeitskosten**: Die Haltbarkeit des Werkzeugs verringert sich um die Zahl der abgebauten Blöcke; ist das Werkzeug aufgebraucht, schaltet sich der Modus automatisch aus.
- **Sofort einsatzbereit**: keine Konfigurationsdatei, keine Berechtigungsknoten, keine zusätzlichen Abhängigkeiten.

## Installation

### Option 1: Fertiges Paket herunterladen

Das fertige Paket ist über zwei Wege erhältlich:

- **Releases-Seite** (empfohlen): Öffne das [v1.0-Release](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0) und lade `ChainMiningPlugin-1.0.zip` über den Link im **Textkörper** des Releases herunter (der formale Assets-Bereich des Releases ist leer; der Download-Link steht im Textkörper). Entpacke die Datei, um `ChainMiningPlugin-1.0.jar` zu erhalten.
- **Im Repository**: Im Verzeichnis `build/libs/` des Repositories ist eine fertige `ChainMiningPlugin-1.0.jar` eingecheckt und kann direkt verwendet werden.

Lege `ChainMiningPlugin-1.0.jar` in den `plugins/`-Ordner des Servers und starte den Server neu.

### Option 2: Aus dem Quellcode bauen

Voraussetzung: JDK 21 (das Projekt bringt den Gradle Wrapper 8.7 mit, eine separate Gradle-Installation ist nicht nötig).

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # unter Windows: gradlew.bat build
```

Das Build-Ergebnis liegt unter `build/libs/ChainMiningPlugin-1.0.jar`. In `plugins/` legen und den Server neu starten.

## Schnellstart

1. Tritt dem Spiel bei und halte eine beliebige Spitzhacke, Schaufel oder Axt in der Haupthand;
2. Gib `/lswk` ein — du siehst die grüne Nachricht `连锁挖矿模式 已开启` („Chain-Mining-Modus aktiviert“);
3. Baue einen Block ab (z. B. Eisenerz): verbundene Blöcke desselben Typs werden mitabgebaut, im Chat erscheint `连锁挖矿完成，您采集了 N 方块` („Kettenabbau abgeschlossen, du hast N Blöcke abgebaut“);
4. Gib erneut `/lswk` ein, um den Modus auszuschalten.

Hinweis: Alle Ingame-Nachrichten sind fest auf vereinfachtes Chinesisch codiert; die Tabelle unten zeigt ihre Bedeutung.

## Befehle

| Befehl | Beschreibung |
| --- | --- |
| `/lswk` | Schaltet den eigenen Chain-Mining-Modus ein/aus |

Jeder Spieler darf diesen Befehl verwenden (es ist kein Berechtigungsknoten konfiguriert); Nicht-Spieler wie die Konsole erhalten die rote Meldung `没有权限使用此命令！` („Keine Berechtigung für diesen Befehl“).

## Verhalten

Das Plugin erzeugt keine Konfigurationsdatei; folgendes Verhalten ergibt sich aus dem Quellcode:

- **Gültige Werkzeuge**: Spitzhacken, Schaufeln und Äxte aus allen sechs Materialien (Holz, Stein, Eisen, Gold, Diamant, Netherit) – insgesamt 18 Gegenstände. Schwerter, Hacken und andere Gegenstände lösen keinen Kettenabbau aus.
- **Kettenregeln**: Es werden nur Blöcke desselben Materials wie der Startblock abgebaut, die über die sechs orthogonalen Richtungen (oben, unten, links, rechts, vorne, hinten) verbunden sind. Der Quellcode begrenzt die Rekursionstiefe (bei `depth >= 7` stoppt die Ausbreitung), sodass sich die Kette nicht unbegrenzt ausdehnt.
- **Haltbarkeitskosten**: Jeder kettenabgebaute Block kostet 1 Haltbarkeitspunkt (einschließlich des Startblocks); ist die Haltbarkeit aufgebraucht, sendet das Plugin eine Nachricht und schaltet den Modus automatisch aus.
- **Modusstatus**: Wird pro Spieler nur im Arbeitsspeicher gehalten; nach einem Rejoin oder Server-Neustart muss `/lswk` erneut ausgeführt werden.
- **Falsches Werkzeug**: Ist der Modus aktiv und wird ein Block mit einem anderen Gegenstand als Spitzhacke, Schaufel oder Axt in der Haupthand abgebaut, erscheint eine Warnung und der Modus schaltet sich automatisch aus.
- **Nachrichtensprache**: Alle Ingame-Nachrichten sind fest auf vereinfachtes Chinesisch codiert und können nicht angepasst werden.

### Ingame-Nachrichten

| Originalnachricht (vereinfachtes Chinesisch) | Bedeutung |
| --- | --- |
| `连锁挖矿模式 已开启` / `连锁挖矿模式 已关闭` | Modus ein- / ausgeschaltet (grün) |
| `连锁挖矿完成，您采集了 N 方块` | Kettenabbau abgeschlossen — insgesamt N Blöcke abgebaut (gelb; N ist die Anzahl) |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | Werkzeug in der Haupthand ungültig; Modus automatisch ausgeschaltet (rot) |
| `你的工具已经损坏，连锁挖矿模式已关闭` | Werkzeug-Haltbarkeit aufgebraucht; Modus automatisch ausgeschaltet (rot) |
| `没有权限使用此命令！` | Ein Nicht-Spieler (z. B. die Konsole) hat den Befehl versucht (rot) |

## Voraussetzungen

- **Server**: Minecraft 1.21 (`api-version: '1.21'` in `plugin.yml`). Das Plugin ist gegen die Spigot-API `1.21-R0.1-SNAPSHOT` kompiliert, verwendet ausschließlich die Bukkit/Spigot-API und zielt auf Spigot 1.21 ab. Die Kompatibilität mit Paper und anderer Server-Software ist eine aus der gemeinsamen API abgeleitete Annahme und wurde nicht in der Praxis getestet; andere Minecraft-Versionen als 1.21 sind ebenfalls ungetestet.
- **Build**: JDK 21 (`targetJavaVersion = 21` in `build.gradle`).

## Mitwirken

Issues und Pull Requests sind willkommen:

1. Forke das Repository und lege einen Branch an;
2. Committe deine Änderungen;
3. Öffne einen Pull Request mit einer Beschreibung der Änderungen.

## Lizenz

Dieses Projekt ist unter [GPL-3.0](../../LICENSE) quelloffen. Der vollständige Text steht in der Datei [LICENSE](../../LICENSE).
