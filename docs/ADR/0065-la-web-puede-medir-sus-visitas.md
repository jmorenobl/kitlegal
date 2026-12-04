# 0065 · La web puede medir sus visitas; el programa sigue sin enviar nada

- **Estado**: aceptada (2026-12-03)
- **Fecha**: 2026-12-03
- **Hito**: transversal, fuera de un run. Sustituye el ADR 0034 en su opción 1 («Medir el uso»), solo en lo que toca a
  la web, y el ADR 0024 en «Sin nada de terceros en la página», solo para la medición. No cambia el ADR 0027, punto 9:
  el binario, las skills y el servidor MCP siguen sin enviar preguntas, asuntos ni datos de uso a ningún servidor.

## Contexto y problema

El ADR 0034 descartó medir el uso de la web citando el ADR 0027. Pero el 0027 habla del programa: lo que la persona
pregunta a su asistente y los asuntos que lleva, que corren en su equipo. Las visitas a `kitlegal.es` son otra cosa:
cuántas personas llegan a una página y desde dónde, lo que cualquier web sabe de sí misma. Extender la regla del
programa a la web dejaba al proyecto sin saber qué páginas sirven, sin otra fuente que Search Console (que solo ve lo
que llega desde Google) y el buzón.

El 2026-12-03 Jorge pidió añadir Umami, una herramienta de medición sin cookies y sin identificadores persistentes, y
pidió además que la web pueda medir lo que haga falta en el futuro, cookies con su aviso incluidas, sin reabrir una
decisión cada vez.

## Decisión

1. **La web puede medir sus visitas.** Qué se mide y con qué herramienta lo decide quien mantiene la web; no hace
   falta un ADR por herramienta. Lo que exige es:
   - la política de seguridad de contenido de `web/src/layouts/Base.astro` admite el origen de la herramienta, y solo
     ese (`script-src` y `connect-src`), nunca `'unsafe-inline'` en lo publicado;
   - si la herramienta guarda cookies o cualquier dato en el navegador que no sea estrictamente necesario, la web
     pide el consentimiento antes de cargarla (artículo 22.2 de la LSSI) y no la carga si la persona no lo da;
   - los textos de la web dicen la verdad sobre lo que se mide (`web/PRODUCT.md`, principio 4).
2. **Hoy se mide con Umami**, alojado en `umami.aibuildr.tech`: sin cookies, sin almacenamiento en el navegador y
   sin identificadores entre sesiones, así que no necesita aviso de consentimiento.
3. **El programa no cambia.** Ni el binario, ni las skills, ni el servidor MCP envían nada (ADR 0027, punto 9). La
   web lo sigue diciendo así: lo que no envía nada es el programa, no la web.

## Consecuencias

- `web/src/layouts/Base.astro` carga el guion de Umami en todas las páginas y la política admite su origen en
  `script-src` y `connect-src`. La regla «ningún script en línea» sigue en pie.
- `web/PRODUCT.md` y los textos de `web/src/data/` que decían que la web no recoge ningún dato de uso pasan a hablar
  del programa.
- Un cambio de herramienta, o una que use cookies, se hace con un cambio en la web y, si hace falta, el aviso de
  consentimiento; no reabre este ADR.
