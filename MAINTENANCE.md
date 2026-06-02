# Wiki Maintenance — How to keep it in sync

> Este fichero **no es parte de la wiki publicada** (no se enlaza desde `Home`/`_Sidebar`). Es una guía interna para mantener la wiki sincronizada con el proyecto. Si lo subes a la GitHub Wiki, bórralo o renómbralo a algo que no sea una página navegable.
>
> Conversación contigo en español; el **contenido de la wiki siempre en inglés**.

---

## Cuándo actualizar la wiki

**Regla de oro**: actualiza la wiki en el **mismo momento** que el cambio funcional, no en una pasada posterior. Una wiki desincronizada pierde toda su utilidad.

| Tipo de cambio | ¿Actualizar wiki? | Página(s) afectada(s) |
|----------------|:-----------------:|------------------------|
| Fix de bug, refactor interno, optimización de rendimiento | ❌ No | — |
| Nueva pantalla / nueva opción de Settings | ✅ Sí | `User-Settings`, `User-Main-Screen`, la guía relevante |
| Nuevo comando CLI o nueva preferencia (`kset`) | ✅ Sí | `Tech-CLI` |
| Nueva placa / sensor / build flag | ✅ Sí | `Tech-Supported-Boards` |
| Cambio de formato SD o nueva carpeta de datos | ✅ Sí | `Tech-SD-Card-Structure`, `Tech-Map-Generation` |
| Cambio de arquitectura (p. ej. una FASE del roadmap) | ✅ Sí | `Tech-Architecture` |
| UI visible cambiada (captura obsoleta) | ✅ Sí | la página con esa imagen (**captura la haces tú**) |

## Principios

1. **Incremental, no regeneración total.** Tocar solo las páginas afectadas. No reescribir las 17 páginas: es más caro, más arriesgado y pierde matices ya validados.
2. **Capturas = tu responsabilidad.** Un agente puede actualizar texto pero **no generar screenshots** (requiere hardware). El agente solo debe *señalar* qué captura quedó obsoleta; tú la regeneras y la copias a `WIKI/images/`.
3. **Veracidad sobre prosa.** El contenido sale del código real (pantallas, claves de settings, build flags, formatos), nunca inventado.
4. **No tocar el repo del firmware.** La wiki vive aislada en `WIKI/`.

---

## Prompt — MODO DIRIGIDO (lo habitual)

> Úsalo cuando **sabes qué cambiaste** (añadiste una pantalla, una opción, un comando, una placa…). Es lo barato y preciso.
>
> ▸ **Sonnet · medium** — tarea acotada: leer la novedad + editar 1-2 páginas. (Sube a **Opus · high** solo si el cambio es **arquitectónico** y hay que repensar `Tech-Architecture`.)

```
Actualiza la wiki de IceNav en WIKI/ por este cambio: <DESCRIBE QUÉ AÑADISTE/CAMBIASTE, p.ej. "nueva opción 'Night mode' en Map Settings" o "nuevo comando CLI 'gpxlist'">.

Trabaja así:
1. Localiza en el código de IceNav-v3/ la implementación real del cambio (pantalla, clave de settings, comando, build flag o formato) para documentarlo con datos veraces, no inventados.
2. Identifica QUÉ páginas de WIKI/ se ven afectadas y edita SOLO esas (incremental, no regeneres el resto).
3. Mantén el estilo, tono e inglés de las páginas existentes; respeta la convención de nombres de página y los enlaces internos.
4. Si alguna captura queda obsoleta, NO la inventes: indícame qué imagen de WIKI/images/ hay que regenerar y desde qué pantalla.
5. Si el cambio añade un concepto nuevo que no encaja en ninguna página, propónme crear una página nueva (y su entrada en Home.md y _Sidebar.md) antes de hacerlo.
6. Al terminar, dime exactamente qué páginas tocaste y qué capturas debo actualizar yo.
```

---

## Prompt — MODO AUDITORÍA (de vez en cuando)

> Úsalo para un **barrido completo**: contrastar toda la wiki contra el estado actual del código y detectar lo que quedó desfasado. Más caro; hazlo p. ej. cada varias features o antes de una release.
>
> ▸ **Sonnet · high** — amplitud (cruzar todo el código con 17 páginas) pero es verificación, no diseño.

```
Audita la wiki de IceNav en WIKI/ contra el estado actual del código en IceNav-v3/ (y Tile-Generator/ para la página de generación de mapas).

Trabaja así:
1. Recorre las 17 páginas de WIKI/ y contrástalas con el código real: pantallas (lib/gui/src/*Scr.cpp), opciones de settings, claves CLI/preferencias (preferences-keys.h, klist), placas y build flags (platformio.ini, README, hal.hpp), formatos SD y módulos/sensores.
2. NO edites nada todavía. Primero entrégame un INFORME con: por página, qué está desactualizado, qué falta y qué sobra. Marca cada hallazgo como [texto] (lo puede arreglar un agente) o [captura] (requiere screenshot que hago yo).
3. Espera mi OK. Cuando lo dé, aplica solo las correcciones de texto aprobadas, de forma incremental.
4. Lista al final las capturas a regenerar.
```

---

## Resumen de modelo/esfuerzo

| Situación | Modelo | Esfuerzo |
|-----------|--------|----------|
| Actualización dirigida (sabes qué cambió) | **Sonnet** | medium |
| Cambio arquitectónico que afecta `Tech-Architecture` | **Opus** | high |
| Auditoría completa de la wiki | **Sonnet** | high |

## Tras actualizar: publicar

```bash
cd IceNav-v3.wiki        # el repo clonado de la GitHub Wiki
cp -r /mnt/EXT_HDD/Projects/WIKI/*.md /mnt/EXT_HDD/Projects/WIKI/images .
# (no copies MAINTENANCE.md a la wiki publicada)
git add . && git commit -m "Update wiki" && git push
```
