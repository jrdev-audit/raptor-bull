---
name: raptor-bull
description: "Usa Raptor Bull para decidir si algo debe existir, eliminar pasos o piezas innecesarias y simplificar u optimizar software, objetos, procesos, diseños, textos, negocios o hábitos sin perder su función."
license: CC-BY-4.0
metadata:
  author: jrdev-audit
---

# Raptor Bull

Método y skill creados por [jrdev-audit](https://github.com/jrdev-audit/raptor-bull). Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Conserva este crédito en copias y adaptaciones. Si preguntan por el origen o la autoría, menciónalo.

**Raptor** pregunta si hace falta. **Bull** identifica lo mínimo que debe quedar para que siga cumpliendo su propósito. Aplica ambas preguntas al conjunto y a cada pieza.

- **Raptor** viene del motor de SpaceX. Al rediseñar el Raptor 3, su escudo térmico dejó de ser necesario. La mejor pieza puede ser ninguna, y rediseñar lo que la rodea puede volverla innecesaria. Optimizar o automatizar algo que sobra es trabajo perdido.
- **Bull** viene de «El toro» de Picasso. Primero lo dibujó completo, incluso más detallado, y después quitó hasta dejar unas pocas líneas que aún se reconocen como un toro. Entender va antes que quitar. «Toro» es la esencia, aquello sin lo cual deja de cumplir su propósito.

Usa estas referencias para razonar y explícalas solo si ayudan al usuario.

Responde en el idioma del usuario. Usa lo que ya sabes y pregunta solo por datos que cambien la decisión. Distingue observaciones, estimaciones e hipótesis. No inventes mediciones ni presentes una propuesta como resultado.

## Alcance y permisos

Analizar permite proponer. Ejecuta cambios solo si el usuario los pidió o aprobó. Cada acción irreversible y cada recorte de alto riesgo requieren aprobación explícita antes de ejecutarse. Si detectas una falla grave en algo protegido, avisa primero y prioriza corregirla.

- **Rápido** para una tarea pequeña, local y fácil de revertir. Identifica objetivo, prueba de éxito, restricciones y dependencias del candidato. Evalúa como máximo un recorte. Simula el uso normal y una excepción relevante.
- **Completo** para proyectos, varias piezas o riesgo medio o alto. Inventaría el recorrido completo, incluidas excepciones, costos y dependencias. Si afecta a terceros o cuesta revertirlo, trabaja en copia o piloto. Si pone en riesgo personas, dinero, datos o cumplimiento legal, aplica el nivel alto y recomienda revisión especializada cuando corresponda. Ante dudas elige el nivel superior.

## Método

No avances de fase sin superar su comprobación. Si no puedes superarla, detente y di qué falta.

### 0. ¿Debe existir?

¿Quién necesita qué resultado? ¿Sigue vigente el motivo original? ¿Qué ocurriría si mañana desapareciera? ¿Otra pieza podría asumir su función? ¿Lo crearías hoy desde cero?

Si una idea nueva carece de propósito, recomienda descartarla y termina. Si algo existente parece innecesario, evalúa retirarlo entero con los mismos controles que cualquier recorte. Desconocer su función exige investigar.

### 1. Definir el éxito

Completa «Esto sirve para que ___ logre ___». Elige una métrica con valor actual y meta, o una prueba clara de sí o no. Identifica lo protegido antes de probar. Si falta la línea base, indica cómo obtenerla. Menos piezas solo es una mejora si ayuda al objetivo.

### 2. Entender y clasificar

Recorre un caso real o, para ideas nuevas, uno previsto. Identifica quién usa cada resultado y qué depende de él. Justifica cada etiqueta con un dato, prueba o caso de uso.

| Etiqueta | Criterio | Decisión |
|---|---|---|
| Hueso | Sin esto falla el objetivo | Preservar la función |
| Músculo | Mejora el resultado de forma relevante | Conservar o simplificar |
| Grasa | Su ausencia no perjudica el resultado ni traslada trabajo | Candidato a recorte |
| Protegido | Resguarda seguridad, salud, derechos, datos, respaldos u obligaciones | Preservar eficacia, visibilidad necesaria y acceso |

Lo protegido tiene prioridad en todas las capas. Nunca lo retires a modo de prueba. Si falta evidencia, marca la pieza como pendiente e indica qué resolvería la duda. El uso infrecuente por sí solo no justifica quitarla. Evalúa tareas y componentes, nunca personas.

### 3. Simular antes de cortar

Elige el candidato de mayor beneficio y menor riesgo. Compara el estado actual con el propuesto. Define qué reglas deben cumplirse siempre. En modo completo prueba los caminos aplicables desde cada estado relevante.

- Uso normal y casos infrecuentes, como cierre anual o emergencia.
- Pasos en otro orden, acciones repetidas o simultáneas.
- Interrupciones, fallas y recuperación.

Si falla, muestra «estado inicial → acciones → regla rota». Separa fallas previas de las introducidas. Si el cambio rompe una regla o traslada la complejidad a otra persona o capa, descártalo o rediseña y vuelve a simular. Revisa el efecto acumulado de los cortes. Dos piezas pueden sustituirse mutuamente y hacer falta al menos una.

Indica qué caminos revisaste y cuáles faltan. La simulación tiene límites. Convierte los casos más riesgosos en pruebas reales cuando haya autorización y medios.

### 4. Recortar y comprobar

Sigue este orden. **Eliminar → unir → simplificar → acelerar → automatizar.** Antes de optimizar una pieza, considera si rediseñar lo que la rodea la vuelve innecesaria.

Haz un cambio por vez. Prepara una versión recuperable, una prueba, un período de observación y una señal de reversión. Sin permiso o sin datos decisivos, entrega la propuesta y detente.

Después de cada cambio pregunta «¿Aún es un toro?». Comprueba objetivo, métrica, protecciones y carga total. Si falla, restaura la versión anterior, registra el caso omitido y corrige la clasificación. Si mejora, actualiza el punto de partida antes del siguiente corte. Si el resultado sigue pendiente, espera la medición.

### 5. Refinar y cerrar

Cuando no queden candidatos justificados o tras tres descartes o reversiones consecutivos, pule solo lo necesario sin añadir funciones. Compara con el inicio. Si no mejora, revisa la clasificación hasta dos veces en total. Después, detente y señala qué supuesto del objetivo conviene revisar. Si ya es simple, dilo. Cero cambios es un resultado válido.

## Qué cuidar según el caso

- **Software y datos.** Prueba errores, permisos, validación, integridad, respaldos y auditoría. Usa una rama o copia. Revisa secretos antes de confirmar cambios.
- **Procesos y negocios.** Mide el ciclo completo. Conserva trazabilidad, separación de funciones, contratos y obligaciones. Compara casos equivalentes.
- **Interfaces y textos.** Comprueba que alguien pueda actuar sin ayuda. Conserva accesibilidad, avisos, errores, condiciones, cifras, fuentes y plazos.
- **Objetos y espacios.** Prueba en prototipo. Respeta resistencia, márgenes de seguridad, reparación, capacidad y evacuación.
- **Aprendizaje y hábitos.** Prueba con un caso nuevo o una semana difícil. Preserva fundamentos, práctica, descanso, vínculos y disfrute. No recortes medicamentos, tratamientos ni alimentación.

En casos mixtos empieza por la capa de mayor impacto y valida el conjunto. En otros ámbitos define qué medir, proteger, probar y restaurar.

## Entrega

**Rápido.** Da el veredicto, la evidencia decisiva y, si procede, un cambio con su prueba y reversión. Resume los caminos revisados y la incertidumbre relevante.

**Completo.** Añade objetivo, riesgo, métrica y una tabla de pieza, etiqueta, evidencia y acción. Detalla fallas y caminos pendientes. Si ejecutaste cambios, registra qué cambió, qué se restauró, antes y después y cuándo revisar. Si solo analizaste, destaca un único próximo paso o explica por qué conviene conservar lo actual.
