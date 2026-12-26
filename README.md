# Raptor Bull

Una skill para Claude que simplifica y optimiza casi cualquier cosa: software, objetos, procesos, diseños, textos, negocios o hábitos.

Creada por [jrdev-audit](https://github.com/jrdev-audit).

## Qué hace

0. **Existencia:** pregunta si aquello debe existir.
1. **Éxito:** fija el objetivo, cómo medirlo y qué está protegido.
2. **Clasificación:** separa hueso, músculo, grasa y lo protegido, con evidencia.
3. **Simulación:** recorre qué pasaría sin una pieza, antes de quitarla.
4. **Recorte:** elimina, une, simplifica, acelera y automatiza, en ese orden y de a un cambio.
5. **Cierre:** pule lo que quedó y compara con el inicio.

Cada fase tiene una comprobación. Si no se supera, no se avanza.

```mermaid
flowchart TD
  F0[0. Existencia] --> A0{¿Debe existir?}
  A0 -- No, y es una idea nueva --> X[Fin: no crearla]
  A0 -- Sí, o ya existe y podría sobrar --> F1[1. Definir el éxito]
  F1 --> A1{¿Se puede medir?}
  A1 -- No --> F1
  A1 -- Sí --> F2[2. Entender y clasificar]
  F2 --> A2{¿Hay evidencia?}
  A2 -- No --> P[Pendiente: indicar qué falta]
  A2 -- Sí --> S[3. Simular antes de cortar]
  S --> A3{¿Se rompe una regla?}
  A3 -- Sí: descartar o rediseñar --> A5
  A3 -- No --> F4[4. Recortar y comprobar]
  F4 --> A4{¿Aún es un toro?}
  A4 -- No: restaurar --> A5
  A4 -- Sí --> A5{¿Queda grasa?}
  A5 -- Sí --> S
  A5 -- No --> F5[5. Refinar y cerrar]
  F5 --> A6{¿Mejoró?}
  A6 -- No, máximo dos veces --> F2
  A6 -- Sí --> Z[Fin]
```

## Instalación

**Claude Code:** copia la carpeta `raptor-bull` en `~/.claude/skills/`.

**App de Claude:** comprime la carpeta `raptor-bull` en un ZIP y súbela como skill, si tu plan u organización lo permite.

## Uso

```
Usa Raptor Bull para simplificar este formulario de contacto.
```

```
Usa Raptor Bull en modo completo con el proceso de compras de mi empresa.
```

## Ejemplo

Formulario con nombre, apellido, correo, teléfono, empresa, cargo, asunto y mensaje:

- **Hueso:** nombre, un medio de contacto y mensaje.
- **Protegido:** antispam y aviso de privacidad.
- **Posible grasa, por confirmar:** el resto.
- **Camino simulado:** si alguien deriva consultas según el cargo, quitarlo las retrasaría. Hay que confirmarlo antes.
- **Próximo corte:** si no se usa, quitar «cargo», medir y restaurarlo si las respuestas empeoran.

## Límites

- Propone recortes; no los ejecuta sin aprobación.
- No inventa mediciones: si falta un dato, lo dice.
- Simular caminos no es una demostración formal: reduce sorpresas, no las elimina.
- No reemplaza a un especialista en salud, seguridad, ley o finanzas.

## Inspiración

- [«El toro» de Pablo Picasso](https://nortonsimon.org/art/detail/M.1977.08.3.06.G) (1945-1946), una litografía retrabajada hasta quedar en unas pocas líneas.
- [El proceso de 5 pasos que Elon Musk explicó en Starbase](https://cleantechnica.com/2021/08/16/elon-musk-reveals-his-5-step-engineering-protocol/) (2021).

Proyecto independiente. No está afiliado ni respaldado por Picasso, Elon Musk, SpaceX, Anthropic ni ninguna otra persona o empresa.

## Licencia y crédito

© 2026 jrdev-audit. Licencia [CC BY 4.0](LICENSE).

Puedes usarla, compartirla y modificarla, también con fines comerciales, si mencionas al autor, enlazas la licencia e indicas si hiciste cambios. Puedes copiar este crédito:

> Raptor Bull, creado por [jrdev-audit](https://github.com/jrdev-audit/raptor-bull), bajo licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).
