# Frente de Acero

Juego de estrategia en tiempo real para navegador, de un jugador contra la IA. Tablero de hexágonos con estética de Segunda Guerra Mundial.

**[▶ Jugar online](https://frente-de-acero.vercel.app)**

---

## El juego

Comandás un ejército azul en un tablero hexagonal. El objetivo: destruir todas las fábricas y el cuartel enemigo, o controlar el 90% del territorio.

- **6 tipos de unidades:** infantería, tanque, antitanque, artillería, médico y comandante
- **Triángulo de combate:** antitanque > tanque > infantería > antitanque
- **Economía:** capturá pueblos y banderas para generar oro; construí unidades en fábricas y cuarteles
- **20 mapas** generados con semilla (pasto, bosques, ríos, lagunas, caminos, pueblos)
- **3 niveles de dificultad**, cada uno con una doctrina de combate sorteada al inicio
- **Sin instalación.** Abrí el `.html` y jugá.

## Controles

| Acción | Control |
|--------|---------|
| Seleccionar unidad | Click izquierdo |
| Selección múltiple | Arrastre / Shift+click |
| Mover / atacar | Click derecho |
| Todas las unidades | A |
| Unidad ociosa | O o , |
| Grupos | Ctrl+1…9 |
| Centrar vista | Espacio |
| Pausa | P |
| Zoom | Rueda del mouse |

## Jugar sin conexión

Descargá `frente-de-acero.html` y abrilo con doble click (Chrome recomendado). No necesita servidor ni conexión a internet.

`mapas-frente-de-acero.html` muestra los 20 mapas con un botón para abrir cada uno directamente (los dos archivos tienen que estar en la misma carpeta).

## Desarrollo

Todo el juego vive en un único archivo: `frente-de-acero.html` (HTML + CSS + JS, sin librerías ni build). Las instrucciones para trabajar con Claude Code están en `CLAUDE.md`.

```bash
bash tests/todas.sh        # pruebas rápidas (requiere Node 18+)
python3 tools/galeria.py   # regenera la lámina de mapas (requiere Playwright)
```
