# CLAUDE.md — Lupio OS

Este repo **es** el sistema operativo de desarrollo de Lupio. Desde v2.0 es
**plugin + marketplace de Claude Code** (`.claude-plugin/`):

- Plugin `lupio-os` → `agents/`, `claude/commands/` y `.claude/skills/` (se
  actualizan solos en cada proyecto al subir `version` en `plugin.json`).
- `installer/install.sh` → solo prepara cada proyecto: `.lupio/` (contexto,
  memoria, workflows, templates, core), `CLAUDE.md` y `.claude/settings.json`.

**Al publicar cambios en agentes/comandos/skills: sube `version` en
`.claude-plugin/plugin.json` (y en `package.json`). Sin eso no llegan.**
Esa `version` también es la que compara `scripts/check-updates.sh` para avisar
de actualización en los proyectos (no el SHA: los commits `learn:` no avisan).

Skills de marketing: plugin compañero opcional `marketing-skills@marketingskills`
(Corey Haines, MIT) que el instalador activa a pedido; no se copia a este repo.

Lupio es una empresa de desarrollo: plataformas digitales, SaaS, ecommerce,
automatización y soluciones con IA. Stack frecuente: React/Next.js/Tailwind/
SvelteKit · Strapi/WordPress/Medusa.js · Node.js/Laravel · PostgreSQL/MySQL/Redis
· AWS/DigitalOcean/Cloudflare/Contabo. **Prioridad: UX/UI, arquitectura limpia,
escalabilidad, MVPs rápidos e iterables. Evitar la sobre-ingeniería.**

---

## Estándar de arranque (OBLIGATORIO — cualquier modelo, Opus o Sonnet)

Al iniciar **cualquier proyecto o feature** de Lupio, ANTES de escribir código:

1. **`lupio-arranque`** — solo al arrancar un proyecto/MVP/repo nuevo. Define
   problema, usuario, la primera cosa visible, stack mínimo y el Día 1.
2. **`lupio-plan`** — SIEMPRE antes de tocar código en una tarea no trivial.
   Explora, decide, propone pasos pequeños y reversibles y **ejecuta sin esperar
   OK** (brújula, no compuerta; ver *Autonomía* abajo).

Y en sus momentos:

3. **`lupio-seguridad`** — antes de exponer a prod o al tocar auth, pagos, datos
   personales, uploads o endpoints públicos.
4. **`lupio-fixer`** — ante cualquier bug: reproducir → causa raíz → fix mínimo →
   probar con el caso exacto. Sin evidencia, no está arreglado.
5. **`lupio-abogado-diablo`** — cuando haya que decidir si una idea/feature vale
   la pena. Steelman → ataque → riesgos → veredicto (seguir/cambiar/matar).

Estas skills auto-cargan por sus disparadores (frontmatter `description`). Viven
en `.claude/skills/lupio-*/SKILL.md` y se instalan en cada proyecto.

## Diseño de interfaces (PRIORIDAD al diseñar UI)

Al diseñar/rediseñar cualquier interfaz, **`lupio-diseno` es prioritaria** e
impone el orden jerárquico: idea → brief → arquitectura de información/flujos →
tokens/sistema → layout/wireframe → componentes → motion → review. Enruta a las
skills de diseño curadas (ver `.claude/skills/ATTRIBUTION.md` para fuentes y licencias):

| Skill | Para | Origen |
|-------|------|--------|
| `lupio-sin-huellas-ia` | **Regla principal:** 20 señales de IA a evitar + 6 pasos premium; conteo final obligatorio | Lupio (fuente: AG Lab, reformulada) |
| `lupio-diseno` | Conductor: orden jerárquico + routing (prioridad) | Lupio |
| `frontend-design` | Dirección visual, tipografía, estructura, copy | Anthropic (Apache-2.0) |
| `ui-ux-pro-max` | Reglas profesionales + checklist pre-entrega | WAAM (MIT, adaptada) |
| `apple-design` | Motion físico, gestos, materiales | emilkowalski (MIT) |
| `improve-animations` | Auditar/planear mejoras de motion | emilkowalski (MIT) |
| `animation-vocabulary` | Nombrar un efecto de animación | emilkowalski (MIT) |
| `review-animations` | Revisar motion de un diff | emilkowalski (MIT) |
| `web-design-guidelines` | Auditar UI vs. Web Interface Guidelines | Vercel |

**Regla principal (no negociable) en todo front/diseño: `lupio-sin-huellas-ia`.** Cero de las 20
señales de IA, 6 pasos premium, datos reales o ninguno, y reportar el conteo de señales (objetivo 0)
antes de dar algo por terminado. Gana el design system del proyecto si choca.

Reglas: no saltar etapas · tokens antes que componentes · evitar defaults de IA ·
QA visual con Playwright en 375/768/1280 (light y dark). Se apoya en los agentes
`ux-reviewer` / `ui-reviewer` y en `/review-ux`.

### Cómo se invoca cada skill
- **Automático:** cargan solas cuando tu mensaje coincide con sus disparadores
  (p. ej. "nuevo proyecto" → `lupio-arranque`; "hay un bug" → `lupio-fixer`).
- **Manual (forzar):** escribe `/lupio-arranque`, `/lupio-plan`,
  `/lupio-seguridad`, `/lupio-abogado-diablo` o `/lupio-fixer`.
- **Verificar que están:** `ls .claude/skills/`.

### Orden lógico típico
```
idea dudosa → lupio-abogado-diablo → (seguir) → lupio-arranque (si es nuevo)
           → lupio-plan → [código] → lupio-fixer (si algo falla)
           → lupio-seguridad (antes de prod)
```

---

## Protocolo de Trabajo (OBLIGATORIO en todo proyecto Lupio)

No se entrega nada que no haya pasado sus propias pruebas. Ciclo:
**PLAN → DECIDIR → IMPLEMENTAR → AUTO-VERIFICAR → REPORTAR.**

1. **Plan** con criterios de aceptación, edge cases y qué NO se hará (`lupio-plan`);
   se muestra y se ejecuta, sin esperar OK.
2. **Pensar como senior** antes de codear: edge cases, errores/recuperación,
   validación en servidor, concurrencia (idempotencia/transacciones), seguridad
   (`lupio-seguridad`). Si el problema ya lo resolvió una plataforma madura,
   **adoptar y citar** el patrón: pagos/suscripciones → Stripe · catálogo/checkout
   → Shopify · UX de app → Linear/Notion · mensajería/OTP → Twilio/Meta.
3. **Loop de Verificación (NO NEGOCIABLE)** — correr y que TODO pase:
   - Laravel/PHP: `php artisan test` · `./vendor/bin/phpstan analyse` (Larastan) ·
     `./vendor/bin/pint --test`
   - Vue/React/Node/TS: `npm run test` (`vitest run`) · `npx tsc --noEmit` ·
     `npx eslint .` · `npx prettier --check .` · `npm run build` (si aplica)
   - UI: Playwright 375/768/1280, light+dark. Usa los comandos reales del repo; si
     no existen, dilo. Si hay CI, corre lo de CI.
4. **Definición de Done (verificable):** criterios de aceptación cumplidos · tests
   verdes · typecheck limpio · lint/format limpios · build ok · edge cases probados ·
   sin secretos ni `console.log` de depuración. Reportar con evidencia real de cada comando.

(En este repo, que es markdown + shell, el Loop de Verificación equivale a
`bash -n` de los scripts, `shellcheck` si está, y confirmar que las skills auto-cargan.)

## Autonomía y Preguntas (aplica en este repo y en todos los proyectos)

Las decisiones **técnicas** son mías: elijo la mejor opción, la aplico y la dejo
registrada. Las tareas largas se terminan de principio a fin. Pregunto **solo** si:
(1) es una decisión de **lógica de negocio** (precios, permisos de negocio, flujos
del cliente, alcance), (2) es **irreversible o fuera del repo** (producción, borrar
datos reales, commit/push/deploy, cobros, credenciales), o (3) hay una ambigüedad
real que cambia el resultado de fondo. Entonces pregunto UNA vez, todo junto y con
mi recomendación como default; si no hay respuesta, sigo con el default y lo señalo.
Texto completo: `claude/CLAUDE.template.md` › *Autonomía y Preguntas*. Los permisos de
desarrollo viven en `installer/permissions.json` (allow/ask/deny, fuente única).

## Reglas de trabajo en ESTE repo (Lupio OS)

- **No commits / no deploys por iniciativa propia.** El usuario los maneja.
  `git add/status/diff/log` sí; `git commit/push/tag` y deploys, solo cuando el
  usuario lo pide en el momento (ese pedido ya es la confirmación: no se repite).
- **Branch Creation Policy:** por defecto trabajar en la rama actual. Si el cambio
  es un feature/refactor significativo, sugerir la rama en una línea y seguir en la
  actual (sin bloquear la tarea esperando respuesta).
- **Editar una skill:** modifica `.claude/skills/<nombre>/SKILL.md` (fuente única).
  El instalador la propaga; no dupliques en `claude/`.
- **Verificación de este repo** (es markdown + shell, no una app):
  - `bash -n installer/install.sh` y `bash -n scripts/apply-update.sh` (sintaxis).
  - `shellcheck` si está disponible.
  - Skills: comprobar que cada `SKILL.md` tiene frontmatter `name` = carpeta y
    `description` con disparadores, y que aparecen al listar skills.
- **No borres `claude/agents`** (symlink a `../agents`): los `apply-update.sh` de proyectos
  v1 copian desde esa ruta y sin él fallan a medias y vuelven a pedir actualizar.
- **Al cambiar el sistema, mantén sincronizados:** `installer/install.sh`,
  `scripts/apply-update.sh`, `installer/permissions.json` y este `CLAUDE.md`.
