# Beaconator

[![Build](https://github.com/CodeW4VE/Beaconator/actions/workflows/build.yml/badge.svg)](https://github.com/CodeW4VE/Beaconator/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Minecraft](https://img.shields.io/badge/minecraft-1.21--26.3-green.svg)](https://fabricmc.net/)

Planificá y construí perímetros de beacons: ponés un beacon, agrandás la retícula y ves dónde va
cada uno de los demás y cuánto terreno cubre cada uno.

![Un perímetro desde el aire, con un haz sobre cada beacon](docs/img/01-beams.jpg)

[English](README.md)

- Un mapa de la zona con toda la retícula encima. Con un clic dejás, quitás o excluís nodos.
- El volumen real que cubre cada beacon, para ver los huecos antes de construir.
- Un haz sobre cada posición: rojo si falta, amarillo si está empezado, verde si está listo. Los
  nodos se ponen verdes solos mientras construís.
- Lista de materiales: lo que pide el plan y lo que todavía falta.
- Opcional en el servidor: con el mismo jar ahí, todo el equipo comparte un plan en vivo.

## Instalación

- Minecraft 1.21 a 1.21.8, 1.21.11, 26.1.2 y 26.3. Un jar por versión.
- Fabric Loader 0.16+ (0.19.5+ para 26.3) y [Fabric API](https://modrinth.com/mod/fabric-api).
- Java 21 para 1.21.x, Java 25 para 26.x.

Poné el jar en `mods/`. Funciona solo en el cliente. Si además lo ponés en un servidor Fabric,
el plan se comparte; a los clientes vanilla de ese servidor nunca se les manda nada.

Al actualizar se conservan los planes, estados de nodos, corrientes y totales (viven en
`config/beaconator/` y `config/beaconator.json`).

## Uso

1. `Shift + B` abre la pantalla. `B` prende y apaga el modo edición.
2. En la pestaña **Plan**, parado cerca del centro de la zona, tocá **Plan nuevo aquí**. Si el
   perímetro ya está a medias, tocá **Detectar del mundo** y el mod lee los beacons que ya hay.
3. En la pestaña **Mapa**, dale forma: clic izquierdo quita un nodo, clic derecho lo marca como
   excluido (construido, pero fuera del perímetro).
4. En la pestaña **Retícula**, elegí beacons por nodo, nivel de pirámide, separación y tamaño.
   Con **Separación según el nivel** prendido, la cobertura encaja sin huecos ni solapes.
5. A construir. `G` esconde los haces cuando estorban.

![La pestaña del mapa con toda la retícula](docs/img/02-map.jpg)

**En equipo:** si el servidor tiene el mod, aparece una pestaña **Servidor**. Tocá **Compartir el
mío** y los demás lo abren por su nombre. Publicar un plan pide operador; marcar nodos no.

Comandos: `/bea` (abre la pantalla) y `/bea share` (sube el plan abierto al servidor).

## Referencia

Todos los comandos, opciones y detalles están en [docs/reference_es.md](docs/reference_es.md).

## Compilar

```
JAVA_HOME=/ruta/a/jdk-21 ./gradlew build
```

El jar queda en `build/libs/`.

## Licencia

MIT. Inspirado en los mods de esquemas y de HUD que usa todo el mundo; no se copió código de ninguno.
