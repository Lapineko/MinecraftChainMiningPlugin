# ChainMiningPlugin

Minecraft 1.21 서버용 연쇄 채굴(체인 마이닝) 플러그인입니다. 모드를 켜면 블록 하나를 캐면 연결된 같은 종류의 블록도 함께 캐집니다.

**언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## 소개

ChainMiningPlugin은 Bukkit/Spigot API 기반의 Minecraft 서버 플러그인(제작자: Usamaruko)으로, 서바이벌 서버에 '연쇄 채굴' 기능을 추가합니다. 플레이어는 `/lswk` 명령어로 자신만의 연쇄 채굴 모드를 켜고 끌 수 있습니다. 모드가 켜진 상태에서 곡괭이, 삽 또는 도끼를 들고 블록을 캐면, 인접한 같은 재질의 블록도 연쇄적으로 캐지며, 채팅창에 이번에 캔 블록의 총개수가 표시되고 그만큼 도구의 내구도가 소모됩니다.

설정 파일과 권한 노드가 없으므로 `plugins` 폴더에 넣고 서버를 재시작하기만 하면 됩니다.

## 주요 기능

- **플레이어별 전환**: `/lswk`로 자신의 연쇄 채굴 모드를 전환하며, 채팅창에 바로 결과가 표시됩니다.
- **연쇄 채굴**: 처음 캔 블록에서 여섯 방향(위·아래·왼쪽·오른쪽·앞·뒤)으로 연결된 같은 재질의 블록도 함께 캐지며 정상적으로 드롭됩니다(범위에는 제한이 있습니다. 아래 '동작 안내' 참고).
- **블록 개수 표시**: 연쇄 채굴할 때마다 캔 블록의 총개수가 채팅창에 표시됩니다.
- **내구도 소모**: 캔 블록 개수만큼 도구 내구도가 감소하며, 내구도가 다 되면 모드가 자동으로 꺼집니다.
- **바로 사용 가능**: 설정 파일, 권한 노드, 추가 의존성이 없습니다.

## 설치

### 방법 1: 빌드된 패키지 다운로드

빌드된 패키지는 두 가지 방법으로 구할 수 있습니다:

- **Releases 페이지**(권장): [v1.0 릴리스](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0)를 열고 릴리스 **본문**에 있는 링크로 `ChainMiningPlugin-1.0.zip`를 다운로드합니다(이 릴리스의 정식 Assets는 비어 있고 다운로드 링크는 본문에 있습니다). 압축을 풀면 `ChainMiningPlugin-1.0.jar`를 얻을 수 있습니다.
- **저장소 내**: 저장소의 `build/libs/` 디렉터리에 빌드된 `ChainMiningPlugin-1.0.jar`가 커밋되어 있어 바로 사용할 수 있습니다.

`ChainMiningPlugin-1.0.jar`를 서버의 `plugins/` 폴더에 넣고 서버를 재시작하세요.

### 방법 2: 소스에서 빌드

사전 요구 사항: JDK 21(프로젝트에 Gradle Wrapper 8.7이 포함되어 있어 Gradle을 따로 설치할 필요가 없습니다).

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # Windows에서는 gradlew.bat build 사용
```

빌드 결과물은 `build/libs/ChainMiningPlugin-1.0.jar`입니다. `plugins/`에 넣고 서버를 재시작하세요.

## 빠른 시작

1. 게임에 접속한 뒤 메인 핸드에 아무 곡괭이, 삽 또는 도끼를 듭니다;
2. `/lswk`를 입력하면 초록색 메시지 `连锁挖矿模式 已开启`("연쇄 채굴 모드가 켜졌습니다")가 표시됩니다;
3. 블록(예: 철 광석)을 캐면 연결된 같은 종류의 블록도 함께 캐지고, 채팅창에 `连锁挖矿完成，您采集了 N 方块`("연쇄 채굴 완료, 총 N개의 블록을 캤습니다")가 표시됩니다;
4. 다시 `/lswk`를 입력하면 모드가 꺼집니다.

게임 내 메시지는 모두 간체 중국어로 하드코딩되어 있어 변경할 수 없습니다. 아래 표에서 뜻을 확인하세요.

## 명령어

| 명령어 | 설명 |
| --- | --- |
| `/lswk` | 자신의 연쇄 채굴 모드를 켜거나 끕니다 |

권한 노드가 설정되어 있지 않아 모든 플레이어가 이 명령어를 사용할 수 있습니다. 콘솔처럼 플레이어가 아닌 실행자는 빨간색 메시지 `没有权限使用此命令！`("이 명령어를 사용할 권한이 없습니다")를 받습니다.

## 동작 안내

이 플러그인은 설정 파일을 생성하지 않으며, 아래 동작은 모두 소스 코드에 의해 결정됩니다:

- **유효한 도구**: 여섯 가지 재질(나무·돌·철·금·다이아몬드·네더라이트)의 곡괭이, 삽, 도끼, 총 18종. 검, 괭이 등 다른 아이템으로는 연쇄 채굴이 발동하지 않습니다.
- **연쇄 규칙**: 처음 캔 블록과 같은 재질이면서 위·아래·왼쪽·오른쪽·앞·뒤 여섯 방향으로 연결된 블록만 연쇄적으로 캐집니다. 소스 코드에 재귀 깊이 제한이 있어(`depth >= 7`에서 확장 중단) 무한히 퍼지지 않습니다.
- **내구도 소모**: 연쇄로 캔 블록 하나당 도구 내구도가 1씩 감소합니다(처음 캔 블록 포함). 내구도가 다 되면 플러그인이 메시지를 보내고 모드를 자동으로 끕니다.
- **모드 상태**: 플레이어별로 메모리에만 저장되므로, 서버에 다시 접속하거나 서버가 재시작된 후에는 `/lswk`를 다시 실행해 모드를 켜야 합니다.
- **도구가 맞지 않는 경우**: 모드가 켜진 상태에서 메인 핸드에 곡괭이·삽·도끼가 아닌 것을 들고 블록을 캐면 경고가 표시되고 모드가 자동으로 꺼집니다.
- **메시지 언어**: 게임 내 메시지는 모두 간체 중국어로 하드코딩되어 있으며 임의로 바꿀 수 없습니다.

### 게임 내 메시지

| 원문 메시지(간체 중국어) | 뜻 |
| --- | --- |
| `连锁挖矿模式 已开启` / `连锁挖矿模式 已关闭` | 모드 켜짐 / 꺼짐 알림(초록색) |
| `连锁挖矿完成，您采集了 N 方块` | 연쇄 채굴 완료 — 총 N개 블록 채굴(노란색. N은 개수) |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | 메인 핸드의 도구가 올바르지 않아 모드가 자동으로 꺼짐(빨간색) |
| `你的工具已经损坏，连锁挖矿模式已关闭` | 도구 내구도가 다 되어 모드가 자동으로 꺼짐(빨간색) |
| `没有权限使用此命令！` | 플레이어가 아닌 것(콘솔 등)이 명령어를 실행하려 함(빨간색) |

## 요구 사항

- **서버**: Minecraft 1.21(`plugin.yml`의 `api-version: '1.21'`). Spigot API `1.21-R0.1-SNAPSHOT` 대상으로 컴파일되었고 Bukkit/Spigot API만 사용하며 Spigot 1.21을 대상으로 합니다. Paper 등 다른 서버 소프트웨어와의 호환성은 공통 API에서 추론한 것으로 실제로 테스트되지 않았습니다. Minecraft 1.21 이외의 버전도 마찬가지로 테스트되지 않았습니다.
- **빌드**: JDK 21(`build.gradle`의 `targetJavaVersion = 21`).

## 기여

Issue와 Pull Request를 환영합니다:

1. 저장소를 포크하고 브랜치를 만듭니다;
2. 변경 사항을 커밋합니다;
3. 변경 내용을 설명하는 Pull Request를 보냅니다.

## 라이선스

이 프로젝트는 [GPL-3.0](../../LICENSE) 라이선스로 공개되어 있습니다. 전문은 [LICENSE](../../LICENSE) 파일을 확인하세요.
