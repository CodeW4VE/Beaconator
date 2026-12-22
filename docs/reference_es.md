# Referencia de Beaconator

La referencia completa. Para saber qué hace el mod y cómo instalarlo, está el [README](../README_es.md).

## Controles del mapa

| Entrada | Qué hace |
|---------|----------|
| Arrastrar | Mover el mapa |
| Rueda | Zoom |
| **Encajar** / **Centrar en mí** | Ver todo el plan / ir a donde estás |
| Clic izquierdo en un nodo | Quitarlo del plan |
| Clic derecho en un nodo | Marcarlo excluido |
| Shift + arrastrar (izq. / der.) | Quitar / excluir todo el rectángulo |
| Ctrl + arrastrar | Volver el rectángulo a pendiente |
| Ctrl + Z o **Deshacer** | Deshacer el último cambio |
| Flechas | Mover la retícula un bloque (Shift 5, Ctrl 16) |
| Re Pág / Av Pág | Mover la retícula en Y |
| Alt + arrastrar, o **Mover** | Mover un solo nodo fuera de la retícula |

El mapa se dibuja a un píxel por bloque con los chunks que cargaste, y se guarda en disco. El plan
se guarda solo y se vuelve a abrir cuando entrás a ese servidor.

## Mover un solo nodo

Sirve cuando un nodo cae en un barranco o encima de algo que querés conservar. Solo se mueve ese
nodo. Vuelve a su fila o columna si queda a cuatro bloques o menos (con Ctrl lo dejás donde
quieras). Con **Mover** prendido, las flechas mueven el último nodo que tocaste. Un nodo movido
tiene una línea hasta su celda en el mapa, y si sale de su fila queda fuera de la red de agua.

## Teclas

Todas se cambian desde los controles del juego o desde la pestaña **Teclas** del mod, con
modificadores (`G`, `Shift + G` y `Ctrl + Shift + G` son tres teclas distintas).

| Acción | Por defecto |
|--------|-------------|
| Modo edición | `B` |
| Abrir la pantalla | `Shift + B` |
| Haces sí/no | `G` |
| Poner el centro donde estás, dibujo sí/no, colocación asistida sí/no, capa arriba/abajo, escanear, deshacer | sin asignar |

Con el modo edición prendido, en el mundo: la rueda agranda o achica la retícula, Shift + rueda
cambia los beacons por nodo (1 a 6), Ctrl + rueda ajusta la separación, y los clics izquierdo y
derecho quitan o excluyen un nodo.

## Otras funciones

- De 1 a 6 beacons por nodo en una sola pirámide, para tener todos los efectos primarios a la
  vez. Las capas y los bloques se calculan solos.
- Los nodos excluidos llevan un vidrio negro encima, para que se lean como "no es nuestro" de lejos.
- Colocación asistida: elige el bloque correcto de tu barra y no te deja poner bloques del plan
  donde el plan no los quiere. Un filtro de capas deja trabajar una hilada a la vez.
- Importa y exporta Litematica. Con Litematica instalado, la colocación fácil sigue su interruptor.
- Inglés y español, desde la pantalla. La pantalla también abre desde Mod Menu.
- Los ajustes de visualización tienen dos páginas; la segunda es **Colores / capas**.
- En 26.x las placas de presión se muestran como marcas, no como modelos completos.

## Corrientes de agua (para digsorts)

Solo sirve si llevás agua desde los beacons hasta un sorter en el medio.

1. Mirá el bloque por donde el agua sale del sorter, abrí **Agua** y tocá **Desagüe: mirálo**.
2. Tocá **Generar**: una corriente por fila de nodos y un tronco hasta el desagüe, a un bloque de
   cada base de pirámide. Cada ítem hace su camino más corto con una sola curva.
3. Corregí a mano: con **Dibujar** prendido, arrastrá para trazar y clic derecho para borrar. Lo
   que dibujás reemplaza lo generado, por eso **Generar** pregunta antes de tirarlo.
4. Mirá la pestaña **Materiales**: canal, hielo, baldes, placas. El hielo se cuenta como lo que
   hay que picar (9 por hielo compacto, 81 por hielo azul).

Una corriente que atraviesa una base sale en rojo y un nodo al que no llega lleva una cruz; ninguna
de las dos cosas se prohíbe.

Bordes de chunk: sobre hielo solo, los ítems pierden velocidad cuando un chunk se descarga, así que
el mod pone una fuente de agua en el último bloque antes de cada borde y nunca una placa junto a
uno. Una esquina sobre un borde lleva un poste rojo en el mundo y una cruz en el mapa. La pestaña
**Coste** se pone verde cuando todos los bordes tienen agua en movimiento.

Con **Fuentes y placas** prendido en **Agua > Aspecto**, el mod muestra dónde va cada fuente y cada
placa. El agua que ya corre en la dirección correcta cuenta como hecha. Las fuentes y placas se
muestran y se cuentan, no se colocan, y la red de agua todavía no se exporta a Litematica.

## La geometría

Un beacon con `nivel` capas llega a `10 * nivel + 10` bloques, así que una pirámide completa de
nivel 4 cubre un cuadrado de 101 bloques. Con esa separación la cobertura encaja exacta; más ancha
deja franjas sin efecto, que el mod pinta de rojo.

Varios beacons en una pirámide hacen que la capa `k` mida `(2k + a)` por `(2k + b)`, donde `a x b`
es el rectángulo de los beacons. Cuatro en fila cuestan 236 bloques por nodo, cuatro en cuadrado
216. Beaconator usa el rectángulo más barato. Cinco y seis beacons cuestan lo mismo (los dos caben
en un 2x3).

La cobertura es el volumen de efecto vanilla: `2r + 1` de ancho, `r` hacia abajo y sin límite hacia
arriba. La matemática vive en `xyz.w4ve.beaconator.model`, sin código de Minecraft, con tests
contra un perímetro real de 208 nodos.
