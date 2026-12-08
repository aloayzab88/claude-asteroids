# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Clon de Asteroids en canvas HTML5 puro. Sin dependencias, sin bundler, sin tests, sin linter, sin `package.json`. Idioma del proyecto (README, comentarios, textos de UI): español.

## Ejecutar

Abrir `index.html` en el navegador, o `npx serve .` y visitar `http://localhost:3000`. No hay paso de build.

## Arquitectura

Todo el juego vive en `game.js` (script clásico con `'use strict'`, cargado desde `index.html`). Canvas fijo 800x600 (`W`, `H`); el espacio es toroidal (helper `wrap`).

- **Entidades** (clases `Bullet`, `Asteroid`, `Ship`, `Particle`): cada una tiene `update(dt)`, `draw()` y flag `dead`. Las listas se filtran por `dead` cada frame; no hay clase base ni `Game`.
- **Estado global** (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`): variables de módulo. `state` es `'playing' | 'dead' | 'gameover'`; `update()` ramifica por `state` primero. `initGame()` reinicia todo.
- **Loop**: `requestAnimationFrame`, `dt` en segundos limitado a 0.05.
- **Input**: `keys` (mantenidas) y `justPressed`. `pressed(code)` consume el flag (un solo disparo por pulsación). Controles por `e.code`: `KeyA`/`KeyD` rotar, `KeyW` empuje, `Space` disparar/reiniciar.
- **Colisiones**: distancia entre centros con `radius` (`dist`). Nave vs asteroide usa `a.radius * 0.82`; la nave es inmune mientras `ship.invincible > 0`.
- **Asteroides**: tamaños 1-3 indexan las tablas `RADII`, `SPEEDS`, `POINTS`; `split()` genera dos del tamaño inferior. Nivel nuevo: `3 + level` asteroides.
- Los power-ups y la estrella fugaz fueron eliminados (commit `13e713f`), aunque el README aún los menciona.
