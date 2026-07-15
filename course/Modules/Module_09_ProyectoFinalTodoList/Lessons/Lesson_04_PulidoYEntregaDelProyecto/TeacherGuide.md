# Pulido y entrega del proyecto — Teacher Guide

## Lesson Summary
Esta es la última lección de todo el bootcamp, y a propósito no suma funcionalidad nueva: el objetivo es que los alumnos aprendan a revisar su propio trabajo con criterio de buenas prácticas (nombres, código repetido, casos límite, historial de commits) y completen una entrega real a través de GitHub, incluyendo un `README.md`. Es una lección tanto técnica como emocional — cierra el curso completo, no solo el módulo, así que además de la revisión práctica hay que dejar espacio para el cierre motivador del grupo. La sección "Qué sigue" del contenido no apunta a otra lección: es el cierre de todo el recorrido, y conviene sostener ese tono en la clase en vivo.

## Common Mistakes

- **Confundir "pulir" con "agregar funcionalidad nueva".** Es común que, entusiasmados, algunos alumnos quieran seguir sumando features en vez de revisar lo que ya tienen. Redirigir con claridad: hoy es revisión y entrega, las mejoras nuevas van en el desafío opcional, y solo si el resto está pulido.
- **Dejar `node_modules/` versionado en el repositorio** porque no configuraron el `.gitignore` desde el principio. Si aparece, es un buen momento para explicar por qué esa carpeta no debería subirse (se regenera con `npm install`, y ocupa muchísimo espacio innecesario).
- **Mensajes de commit genéricos retroactivos** ("arreglos", "cambios", "asdf") que quedaron de lecciones anteriores. No hace falta reescribir el historial pasado (evitar operaciones destructivas de Git), pero sí asegurarse de que los commits de hoy en adelante sean claros.
- **No probar el proyecto clonado en limpio**, y descubrir recién en el momento de mostrarlo a alguien más que falta un paso no documentado (una variable de entorno, una dependencia no registrada). Insistir en que el clonado en limpio es el paso no negociable de la lección.
- **Subestimar el tiempo que lleva escribir un buen README.** Suele hacerse apurado al final; conviene dejarlo con tiempo dedicado real, no como una tarea de dos minutos.

## Facilitation Tips

- Arrancar la clase reconociendo explícitamente que es la última del curso — genera un marco emocional distinto al resto de las lecciones y ayuda a que el cierre de la Slide 15 tenga más peso.
- Usar la demo de revisión de código repetido con un ejemplo preparado de antemano (no buscarlo en vivo en el código de un alumno), para no exponer a nadie frente al grupo.
- El momento de "clonar en limpio" es más potente si se hace con el propio repositorio de un alumno voluntario, proyectado, en vez de siempre usar el del docente — genera más conexión con la actividad.
- Reservar los últimos minutos de la clase, sin apuro, para el cierre. No conviene que la lección termine abruptamente con el último commit del ejercicio — el cierre motivador merece su propio espacio, sin la presión de pasar al siguiente tema (porque no hay siguiente tema).
- Si la organización del curso lo permite, considerar un breve momento de "mostrar y contar" donde cada alumno o grupo pequeño muestre su TODO List terminada al resto — refuerza el sentido de logro colectivo del cierre.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional de mejora final apenas terminan la auditoría del Ejercicio 3.
- Pedirles que ayuden a compañeros que van más atrasados con la revisión de nombres o la escritura del README, como forma de reforzar su propio aprendizaje explicándoselo a otro.

**Alumnos que se traban:**
- Si la checklist de auditoría se siente abrumadora, priorizar tres ítems no negociables (nombres claros, casos límite probados, README existente) y dejar el resto como mejora deseable pero no bloqueante para la entrega.
- Si el clonado en limpio falla y no se encuentra la causa rápido, permitir que se documente el paso faltante en el README como solución temporal (por ejemplo, "recordar crear la carpeta X") en vez de perder mucho tiempo depurando en el momento — se puede resolver después de la entrega si hace falta.
- Para quienes tengan ansiedad por "no llegar" con todo perfecto, recordar explícitamente que el criterio de éxito del curso es haber recorrido el camino completo, no tener un proyecto sin ninguna imperfección.

## Materials Needed

- [ ] Proyecto de referencia de las lecciones anteriores, con un ejemplo de código repetido preparado de antemano para la demo.
- [ ] Plantilla de README de ejemplo, editable en vivo.
- [ ] Checklist de auditoría impresa o en documento compartido (nombres, repetición, casos límite, consola, commits, README).
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Espacio o mecanismo para que los alumnos compartan el link a su repositorio final (documento compartido, formulario, o el canal que use la organización del curso).
- [ ] Si se hace un cierre de "mostrar y contar": proyector o pantalla compartida disponible para que los alumnos muestren su proyecto.

## Q&A Prep

- **"¿Tengo que rehacer todos los commits de las lecciones anteriores para que tengan mensajes prolijos?"**
  No hace falta, y de hecho no conviene reescribir el historial de Git de forma destructiva. Lo importante es que de acá en adelante los mensajes sean claros, y que el estado final del proyecto esté bien pulido.

- **"¿Qué pasa si mi proyecto no tiene todas las funcionalidades opcionales de las lecciones anteriores?"**
  No es un problema — los desafíos opcionales eran exactamente eso, opcionales. Lo que se espera para la entrega es que los 7 requisitos funcionales base (Lección 01) estén cumplidos y funcionando.

- **"¿El README tiene que ser muy largo?"**
  No, todo lo contrario — un README breve y claro (qué es el proyecto, qué hace, cómo correrlo) es mejor que uno largo y desordenado. La claridad importa más que la extensión.

- **"¿Esto es todo? ¿Qué hago después de esta clase?"**
  Es una pregunta genuina y vale la pena responderla con calidez: lo que sigue depende de cada uno — seguir construyendo proyectos propios, animarse a explorar temas que quedaron fuera del alcance de este curso (routing, testing, librerías del ecosistema), o simplemente seguir practicando lo que ya aprendieron. La base que construyeron en estas tres semanas alcanza para seguir aprendiendo por cuenta propia, que es en definitiva la habilidad más importante de todas.
