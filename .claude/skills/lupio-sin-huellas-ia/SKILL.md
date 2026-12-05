---
name: lupio-sin-huellas-ia
description: >-
  REGLA PRINCIPAL de front y diseño en Lupio (no negociable, en todos los
  proyectos). Evita las 20 señales que delatan una web hecha con IA y aplica los
  6 pasos para que se vea premium. Úsala SIEMPRE que se construya, rediseñe o
  revise cualquier landing, home, página de producto, sección o componente
  visual. Disparadores: "landing", "home", "hero", "página de producto",
  "sección", "diseña", "rediseño", "se ve a IA", "premium", "huellas de IA",
  "frontend", "UI", "maqueta".
---

# lupio-sin-huellas-ia — regla principal de front y diseño

> Fuente: "Las 20 señales de IA y los 6 pasos para hacerla premium" (AG Lab,
> Andrés Gómez, dic 2026), reformulada con palabras propias.
> Se usa junto a `lupio-diseno` (manda el orden) y `ui-ux-pro-max`.
> **Si choca con el design system del proyecto, gana el design system.**
> **Si choca con "Adaptación a Lupio" (abajo), gana "Adaptación a Lupio".**

## Principio
Ninguna señal sola delata a una landing hecha con IA; la delata la
**acumulación** (10–15 a la vez). Quitar las 20 no basta: hay que sustituirlas
por una dirección clara (los 6 pasos).

## Parte 1 — Las 20 señales a evitar
| # | Señal | Cómo se ve |
|---|-------|------------|
| 1 | Flechas en todos los botones | "Comprar ahora →", "Ver más ↗" |
| 2 | Puntos medios entre palabras | "Traducción · Asistente · 40 h" |
| 3 | Etiqueta pequeña sobre cada título | tag en mayúsculas antes de cada sección |
| 4 | Fondo crema en toda la página | beige cálido tipo #F4F1EA |
| 5 | Una palabra en cursiva en el titular | "Habla cualquier idioma, *cada* día" |
| 6 | Iconos de destello ✦ | junto a títulos y botones |
| 7 | Todo dentro de tarjetas | cajas redondeadas con sombra para cada ítem |
| 8 | Frases vacías | "sin esfuerzo", "en segundos", "sin complicaciones" |
| 9 | Secciones numeradas | "01 Funciones", "02 Precios" |
| 10 | Punto verde parpadeante | "● En vivo" cuando no hay nada en vivo |
| 11 | Resplandores de color difuminados tras el titular | morado, rosa |
| 12 | Instrument Serif en titulares | la serif por defecto de lo generado |
| 13 | Borde izquierdo de color en cada tarjeta | |
| 14 | Tres tarjetas con icono en fila | bloque de "beneficios" en 3 columnas |
| 15 | Píldora sobre el titular | "✦ Nuevo · 2026" |
| 16 | La palabra "transforma" | "Transforma tu día / tu negocio" |
| 17 | Estadísticas inventadas sin fuente | "99,9 %", "4,9 ★", "12M+ usuarios" |
| 18 | Frases de dos palabras en ráfaga | "Habla. Escucha. Entiende." |
| 19 | Secciones que aparecen con fade al hacer scroll | |
| 20 | Fondo de puntos o cuadrícula | patrón punteado decorativo |

## Parte 2 — Los 6 pasos para que se vea premium
1. **Tipografía.** Nombre del producto en una sola sans muy gruesa, enorme, de borde a borde.
2. **Producto.** Foto recortada (fondo transparente) flotando centrada sobre el título, solapando algunas letras.
3. **Luz.** Fondo casi negro, una sola luz de estudio desde arriba, sombra suave y real bajo el producto. Sin resplandores de color.
4. **Datos y espacio.** Solo 3–4 datos **reales**, en tipografía mono pequeña, en las esquinas. ~60 % de espacio vacío.
5. **Acción.** Una única barra de vidrio esmerilado abajo con el botón de compra. Ningún otro botón.
6. **Movimiento.** Un solo movimiento sutil: el producto flota despacio (ciclo de 4–6 s). Nada se anima al hacer scroll.

## Parte 3 — Reglas de trabajo
- **Dos pasadas, una a la vez:** primero eliminar las 20 señales; después aplicar los 6 pasos. No mezclar.
- **Datos reales o ninguno.** Sin cifra con fuente, usar una característica del producto, nunca un número inventado.
- **La foto del producto es lo que más pesa.** Exigir recorte con transparencia; sin buena foto, avisar antes de diseñar.
- **Entrega:** HTML responsive, CSS propio, sin librerías externas salvo que el proyecto ya las use.
- **Checklist antes de dar por terminado:** recorrer las 20 señales y contar cuántas siguen presentes. Objetivo: 0. **Reportar el conteo.**

## Adaptación a Lupio (no negociable)
- Tipografía: solo **Montserrat**. El paso 1 se resuelve con Montserrat en peso alto, no con otra fuente.
- Color: solo tokens existentes (ink / paper / grises / `#9AA6BF`). El "casi negro" del paso 3 es `ink`; no introducir colores nuevos.
- Móvil táctil: sin blur grande, `backdrop-blur` ni WebGL (el iPhone se colgaba). El paso 5 (vidrio esmerilado) debe tener **fallback sólido** en táctil.
- Textos: Lupio es una **empresa** de software e IA para operaciones grandes y mercado global; no usar ejemplos de pyme ni "empresas en Ecuador".

> Las 4 reglas anteriores son específicas del sitio/marca Lupio. En proyectos de
> **clientes**, sustituye tipografía y color por los del design system de ese
> proyecto (gana el design system), pero mantén intactas las 20 señales, los 6
> pasos, el fallback sólido en táctil y "datos reales o ninguno".

## Prompt corto
```
Aplica la skill lupio-sin-huellas-ia.
Paso A: detecta y elimina las 20 señales de IA y dime cuántas había.
Paso B: aplica los 6 pasos premium respetando "Adaptación a Lupio".
Solo datos reales. Al terminar, recorre las 20 señales y reporta el conteo final (objetivo 0).
```
