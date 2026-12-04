# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Tetris en JavaScript vanilla (HTML5 Canvas). Sin dependencias, sin `package.json`, sin build, lint ni tests. Todo el código está en `index.html`, `style.css` y `game.js`. El `README.md` (en español) documenta controles, puntuación y parámetros ajustables.

## Ejecutar

- Abrir `index.html` directamente en el navegador, o servir con `python3 -m http.server 8000` / `npx serve .`.
- No hay forma de ejecutar el código fuera del navegador: `game.js` toca el DOM al cargarse (`getElementById`, `init()` al final del archivo).

## Arquitectura de `game.js`

Un único script con **estado global mutable** (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`…, declarados juntos con `let` y asignados en `init()`). No hay clases ni módulos.

- **Tablero**: matriz `ROWS × COLS`; `0` = vacía, `1–7` = índice en `COLORS`/`PIECES`. El índice de color es el mismo número que se guarda dentro de la matriz de cada pieza (p. ej. la T es `[[0,3,0],…]`), por lo que `merge()` copia el valor tal cual al tablero. Al añadir una pieza hay que mantener alineados `PIECES` y `COLORS` y el `Math.random() * 7` de `randomPiece()`.
- **Pieza**: `{ type, shape, x, y }`. La rotación (`rotateCW`) devuelve una matriz nueva; `tryRotate` prueba kicks horizontales `[0,-1,1,-2,2]` y descarta el giro si ninguno encaja. No hay SRS ni rotación antihoraria.
- **Colisión**: `collide(shape, ox, oy)` lee el `board` global. Permite `ny < 0` (sobre el techo) sin colisionar.
- **Bucle**: `loop(ts)` con `requestAnimationFrame`; acumula `dropAccum` y baja una fila al superar `dropInterval`. Pausa y game over cancelan el frame con `cancelAnimationFrame(animId)`; reanudar llama a `loop()` a mano tras reiniciar `lastTime` (si no, `dt` se dispara).
- **Ciclo de pieza**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` detecta el game over (la nueva pieza ya colisiona) y llama a `endGame()`.
- **Puntuación/nivel**: se actualizan en `clearLines()` (`LINE_SCORES[n] * level`, nivel = `floor(lines/10)+1`, `dropInterval = max(100, 1000 - (level-1)*90)`). Soft drop suma 1/fila y hard drop 2/celda. El HUD se refresca con `updateHUD()`; el handler de `keydown` lo llama tras cada tecla, y `hardDrop()` no lo llama por sí mismo.
- **Render**: `draw()` repinta todo cada frame (rejilla, tablero, ghost con alpha 0.2, pieza actual). `drawNext()` usa un segundo canvas (`#next-canvas`, 120×120, celdas de 30 px) y solo se llama desde `spawn()`.

## Acoplamientos a tener en cuenta

- `COLS`/`ROWS`/`BLOCK` en `game.js` deben coincidir con `width`/`height` del `<canvas id="board">` en `index.html` (300×600); no se derivan automáticamente.
- Los ids del DOM (`score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`, `board`, `next-canvas`) se resuelven al cargar `game.js`; renombrarlos en el HTML rompe el script al instante.
- El overlay se reutiliza para PAUSA y GAME OVER; el botón "Reiniciar" llama a `init()` en ambos casos.
- El README afirma que `game.js` tiene ~300 líneas y que los controles están en el panel; si cambian teclas, actualizar la tabla del README y la lista `<kbd>` de `index.html`.
