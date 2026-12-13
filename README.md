# Flip 7 scorekeeper

Marcador para el juego de cartas **Flip 7**. Es una sola página estática (HTML, CSS y JS en `index.html`), sin dependencias ni build.

## Funcionalidades

- Carga de puntos por ronda, con acumulado y barra de progreso hasta 200.
- La partida termina al cerrar la ronda en la que alguien llega a 200; gana el de mayor puntaje (si hay empate arriba, se juega desempate).
- Tabla global de partidas ganadas (+1 al ganador), con reinicio a 0 confirmado por modal.
- Historial de rondas y botón para deshacer la última.
- Jugadores editables: agregar, renombrar, activar/desactivar por ronda y eliminar.

## Datos

Todo se guarda en `localStorage` del navegador (claves `flip7-score-v1`, `flip7-global-v1`, `flip7-players-v1`). No hay backend: los datos quedan en ese navegador y dispositivo.

## Deploy en GitHub Pages

1. Subí `index.html` a la raíz de la rama `main`.
2. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En un minuto queda en `https://<usuario>.github.io/<repo>/`.
