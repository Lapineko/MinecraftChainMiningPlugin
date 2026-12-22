# ChainMiningPlugin

Un plugin de minería en cadena para servidores de Minecraft 1.21: con el modo activado, al romper un bloque también se rompen los bloques del mismo tipo conectados a él.

**Idiomas:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

[![GitHub release](https://img.shields.io/github/v/release/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases)
[![GitHub license](https://img.shields.io/github/license/Lapineko/MinecraftChainMiningPlugin)](../../LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Lapineko/MinecraftChainMiningPlugin)](https://github.com/Lapineko/MinecraftChainMiningPlugin/stargazers)
![Minecraft 1.21](https://img.shields.io/badge/Minecraft-1.21-62B47A)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)

## Introducción

ChainMiningPlugin es un plugin para servidores de Minecraft basado en la API de Bukkit/Spigot (autor: Usamaruko) que añade una mecánica de «minería en cadena» a los servidores de supervivencia. Los jugadores activan o desactivan su propio modo de minería en cadena con el comando `/lswk`. Con el modo activado, al minar un bloque con un pico, una pala o un hacha en la mano, también se minan los bloques adyacentes del mismo material, se muestra en el chat el número total de bloques minados y se consume la durabilidad de la herramienta en consecuencia.

El plugin no tiene archivo de configuración ni nodos de permisos: basta con colocarlo en la carpeta `plugins` y reiniciar el servidor.

## Características

- **Activación por jugador**: `/lswk` alterna tu propio modo de minería en cadena, con confirmación inmediata en el chat.
- **Minería en cadena**: al romper el bloque inicial también se rompen los bloques del mismo material conectados a él en las seis direcciones ortogonales, con sus drops normales (el alcance tiene un límite, véase «Comportamiento» más abajo).
- **Contador de bloques**: tras cada minería en cadena se muestra en el chat el número total de bloques minados.
- **Coste de durabilidad**: la durabilidad de la herramienta se reduce según el número de bloques minados; cuando se agota, el modo se desactiva automáticamente.
- **Listo para usar**: sin archivo de configuración, sin nodos de permisos y sin dependencias adicionales.

## Instalación

### Opción 1: descargar un paquete ya compilado

El paquete compilado está disponible por dos vías:

- **Página de Releases** (recomendado): abre la [release v1.0](https://github.com/Lapineko/MinecraftChainMiningPlugin/releases/tag/v1.0) y descarga `ChainMiningPlugin-1.0.zip` mediante el enlace del **cuerpo** de la release (la sección formal de Assets de la release está vacía; el enlace de descarga está en el texto del cuerpo). Descomprime el archivo para obtener `ChainMiningPlugin-1.0.jar`.
- **En el repositorio**: en el directorio `build/libs/` del repositorio hay un `ChainMiningPlugin-1.0.jar` compilado y subido, que se puede usar directamente.

Coloca `ChainMiningPlugin-1.0.jar` en la carpeta `plugins/` de tu servidor y reinícialo.

### Opción 2: compilar desde el código fuente

Requisito previo: JDK 21 (el proyecto incluye Gradle Wrapper 8.7, no hace falta instalar Gradle aparte).

```bash
git clone https://github.com/Lapineko/MinecraftChainMiningPlugin.git
cd MinecraftChainMiningPlugin
./gradlew build        # en Windows: gradlew.bat build
```

El resultado de la compilación está en `build/libs/ChainMiningPlugin-1.0.jar`. Colócalo en `plugins/` y reinicia el servidor.

## Inicio rápido

1. Entra en el juego y sostén cualquier pico, pala o hacha en tu mano principal;
2. Escribe `/lswk`; verás el mensaje verde `连锁挖矿模式 已开启` («modo de minería en cadena activado»);
3. Rompe un bloque (por ejemplo, mineral de hierro): los bloques del mismo tipo conectados también se minan, y el chat muestra `连锁挖矿完成，您采集了 N 方块` («minería en cadena completada, has minado N bloques»);
4. Escribe de nuevo `/lswk` para desactivar el modo.

Todos los mensajes del juego están escritos directamente en chino simplificado; consulta la tabla de abajo para ver su traducción.

## Comandos

| Comando | Descripción |
| --- | --- |
| `/lswk` | Activa/desactiva tu propio modo de minería en cadena |

Todos los jugadores pueden usar este comando (no hay ningún nodo de permisos configurado); los ejecutores que no sean jugadores, como la consola, reciben el mensaje rojo `没有权限使用此命令！` («no tienes permiso para usar este comando»).

## Comportamiento

El plugin no genera ningún archivo de configuración; el siguiente comportamiento viene determinado por el código fuente:

- **Herramientas válidas**: picos, palas y hachas de los seis materiales (madera, piedra, hierro, oro, diamante, netherita), 18 objetos en total. Las espadas, azadas y otros objetos no activan la minería en cadena.
- **Reglas de la cadena**: solo se minan en cadena los bloques del mismo material que el bloque inicial y conectados a través de las seis direcciones ortogonales (arriba, abajo, izquierda, derecha, delante, detrás). El código limita la profundidad de recursión (la expansión se detiene en `depth >= 7`), por lo que la cadena no se propaga indefinidamente.
- **Coste de durabilidad**: cada bloque minado en cadena cuesta 1 punto de durabilidad (incluido el bloque inicial); cuando la durabilidad se agota, el plugin envía un mensaje y desactiva el modo automáticamente.
- **Estado del modo**: se guarda por jugador solo en memoria; tras volver a entrar al servidor o reiniciarlo, hay que ejecutar `/lswk` de nuevo para activarlo.
- **Herramienta incorrecta**: con el modo activado, si rompes un bloque sosteniendo en la mano principal algo que no sea pico, pala o hacha, aparece un aviso y el modo se desactiva automáticamente.
- **Idioma de los mensajes**: todos los mensajes del juego están escritos directamente en chino simplificado y no se pueden personalizar.

### Mensajes del juego

| Mensaje original (chino simplificado) | Significado |
| --- | --- |
| `连锁挖矿模式 已开启` / `连锁挖矿模式 已关闭` | Modo activado / desactivado (verde) |
| `连锁挖矿完成，您采集了 N 方块` | Minería en cadena completada — N bloques minados en total (amarillo; N es la cantidad) |
| `你必须手持镐子、铲子或斧子才能进行连锁挖矿！ 连锁挖矿模式已关闭` | La herramienta de la mano principal no es válida; modo desactivado automáticamente (rojo) |
| `你的工具已经损坏，连锁挖矿模式已关闭` | Durabilidad de la herramienta agotada; modo desactivado automáticamente (rojo) |
| `没有权限使用此命令！` | Un no jugador (p. ej. la consola) intentó ejecutar el comando (rojo) |

## Requisitos

- **Servidor**: Minecraft 1.21 (`api-version: '1.21'` en `plugin.yml`). El plugin está compilado contra la API de Spigot `1.21-R0.1-SNAPSHOT`, usa solo la API de Bukkit/Spigot y está orientado a Spigot 1.21. La compatibilidad con Paper y otros softwares de servidor es una deducción basada en la API compartida y no se ha probado en la práctica; las versiones de Minecraft distintas de 1.21 tampoco están probadas.
- **Compilación**: JDK 21 (`targetJavaVersion = 21` en `build.gradle`).

## Contribuir

Se aceptan issues y pull requests:

1. Haz un fork del repositorio y crea una rama;
2. Confirma tus cambios;
3. Abre una pull request describiendo lo que cambiaste.

## Licencia

Este proyecto es de código abierto bajo la licencia [GPL-3.0](../../LICENSE). Consulta el archivo [LICENSE](../../LICENSE) para ver el texto completo.
