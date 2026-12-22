# ChainMiningPlugin

Un plugin de minage en chaîne pour les serveurs Minecraft 1.21 : une fois le mode activé, casser un bloc casse aussi les blocs du même type qui y sont connectés.

**Langues :** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## Présentation

ChainMiningPlugin est un plugin pour serveur Minecraft basé sur l'API Bukkit/Spigot (auteur : Usamaruko) qui ajoute un mécanisme de « minage en chaîne » aux serveurs survie. Les joueurs activent ou désactivent leur propre mode de minage en chaîne avec la commande `/lswk`. Lorsque le mode est actif, miner un bloc avec une pioche, une pelle ou une hache en main mine également les blocs adjacents du même matériau, affiche dans le chat le nombre total de blocs minés et consomme la durabilité de l'outil en conséquence.

Le plugin n'a ni fichier de configuration ni nœuds de permission : il suffit de le placer dans le dossier `plugins` et de redémarrer le serveur.

## Fonctionnalités

- **Activation individuelle** : `/lswk` bascule votre propre mode de minage en chaîne, avec un retour immédiat dans le chat.
- **Minage en chaîne** : casser le bloc de départ casse aussi les blocs du même matériau qui lui sont connectés dans les six directions orthogonales, avec leurs drops habituels (la portée est limitée, voir « Comportement » ci-dessous).
- **Compteur de blocs** : après chaque minage en chaîne, le nombre total de blocs minés s'affiche dans le chat.
- **Coût en durabilité** : la durabilité de l'outil diminue du nombre de blocs minés ; le mode se désactive automatiquement quand l'outil est usé.
- **Prêt à l'emploi** : aucun fichier de configuration, aucun nœud de permission, aucune dépendance supplémentaire.

## Installation

### Option 1 : télécharger un package déjà compilé

Le package compilé est disponible via deux voies :

- **Page Releases** (recommandé) : ouvrez la [release v1.0](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0) et téléchargez `ChainMiningPlugin-1.0.zip` via le lien présent dans le **corps** de la release (la section Assets formelle de la release est vide ; le lien de téléchargement se trouve dans le texte du corps). Décompressez-le pour obtenir `ChainMiningPlugin-1.0.jar`.
- **Dans le dépôt** : un `ChainMiningPlugin-1.0.jar` compilé est commité dans le dossier `build/libs/` du dépôt et peut être utilisé directement.

Placez `ChainMiningPlugin-1.0.jar` dans le dossier `plugins/` de votre serveur et redémarrez-le.

### Option 2 : compiler depuis les sources

Prérequis : JDK 21 (le projet inclut le Gradle Wrapper 8.7, aucune installation séparée de Gradle n'est nécessaire).

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # sous Windows : gradlew.bat build
```

Le résultat de la compilation se trouve dans `build/libs/ChainMiningPlugin-1.0.jar`. Placez-le dans `plugins/` et redémarrez le serveur.

## Démarrage rapide

1. Rejoignez le jeu et tenez n'importe quelle pioche, pelle ou hache dans votre main principale ;
2. Tapez `/lswk` — vous verrez le message vert `连锁挖矿模式 已开启` (« mode minage en chaîne activé ») ;
3. Cassez un bloc (par exemple du minerai de fer) : les blocs du même type connectés sont minés aussi, et le chat affiche `连锁挖矿完成，您采集了 N 方块` (« minage en chaîne terminé, vous avez miné N blocs ») ;
4. Tapez à nouveau `/lswk` pour désactiver le mode.

Tous les messages en jeu sont codés en dur en chinois simplifié ; consultez le tableau ci-dessous pour leur traduction.

## Commandes

| Commande | Description |
| --- | --- |
| `/lswk` | Active/désactive votre propre mode de minage en chaîne |

Tous les joueurs peuvent utiliser cette commande (aucun nœud de permission n'est configuré) ; les exécutants qui ne sont pas des joueurs, comme la console, reçoivent le message rouge `没有权限使用此命令！` (« permission refusée pour cette commande »).

## Comportement

Le plugin ne génère aucun fichier de configuration ; le comportement suivant est déterminé par le code source :

- **Outils valides** : pioches, pelles et haches dans les six matériaux (bois, pierre, fer, or, diamant, netherite), soit 18 objets au total. Les épées, houes et autres objets ne déclenchent pas le minage en chaîne.
- **Règles de chaîne** : seuls les blocs du même matériau que le bloc de départ, connectés par les six directions orthogonales (haut, bas, gauche, droite, avant, arrière), sont minés en chaîne. Le code limite la profondeur de récursion (l'expansion s'arrête à `depth >= 7`), la chaîne ne se propage donc pas indéfiniment.
- **Coût en durabilité** : chaque bloc miné en chaîne coûte 1 point de durabilité (bloc de départ inclus) ; quand la durabilité est épuisée, le plugin envoie un message et désactive automatiquement le mode.
- **État du mode** : enregistré par joueur en mémoire uniquement ; après une reconnexion ou un redémarrage du serveur, il faut relancer `/lswk` pour réactiver le mode.
- **Outil incorrect** : lorsque le mode est actif, casser un bloc avec autre chose qu'une pioche, une pelle ou une hache en main principale envoie un avertissement et désactive automatiquement le mode.
- **Langue des messages** : tous les messages en jeu sont codés en dur en chinois simplifié et ne peuvent pas être personnalisés.

### Messages en jeu

| Message original (chinois simplifié) | Signification |
| --- | --- |
| `连锁挖矿模式 已开启` / `连锁挖矿模式 已关闭` | Mode activé / désactivé (vert) |
| `连锁挖矿完成，您采集了 N 方块` | Minage en chaîne terminé — N blocs minés au total (jaune ; N est le nombre) |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | Outil en main principale non valide ; mode désactivé automatiquement (rouge) |
| `你的工具已经损坏，连锁挖矿模式已关闭` | Durabilité de l'outil épuisée ; mode désactivé automatiquement (rouge) |
| `没有权限使用此命令！` | Un non-joueur (par ex. la console) a tenté d'exécuter la commande (rouge) |

## Prérequis

- **Serveur** : Minecraft 1.21 (`api-version: '1.21'` dans `plugin.yml`). Le plugin est compilé contre l'API Spigot `1.21-R0.1-SNAPSHOT`, n'utilise que l'API Bukkit/Spigot et cible Spigot 1.21. La compatibilité avec Paper et les autres logiciels de serveur est une déduction fondée sur l'API partagée et n'a pas été testée en pratique ; les versions de Minecraft autres que 1.21 ne sont pas testées non plus.
- **Compilation** : JDK 21 (`targetJavaVersion = 21` dans `build.gradle`).

## Contribuer

Les issues et pull requests sont les bienvenues :

1. Forkez le dépôt et créez une branche ;
2. Committez vos changements ;
3. Ouvrez une pull request en décrivant vos modifications.

## Licence

Ce projet est open source sous licence [GPL-3.0](../../LICENSE). Voir le fichier [LICENSE](../../LICENSE) pour le texte complet.
