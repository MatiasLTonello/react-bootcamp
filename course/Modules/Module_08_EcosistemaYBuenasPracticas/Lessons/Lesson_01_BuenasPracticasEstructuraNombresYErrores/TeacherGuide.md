# Buenas Prácticas: Estructura, Nombres y Lectura de Errores — Teacher Guide

## Lesson Summary
Esta lección no suma sintaxis nueva de React: técnicamente, desde la Lección 07, los alumnos ya tienen todo lo necesario para construir la TODO List. El foco acá es el criterio que va a determinar si el proyecto final se siente prolijo y mantenible, o un caos de archivos sueltos y nombres genéricos. Se trabajan tres ejes: organizar carpetas con una convención simple, elegir nombres que se expliquen solos, y leer errores de React sin pánico, identificando el tipo de mensaje, el texto principal y el stack trace. Es una lección de hábitos que se va a reforzar constantemente durante el Módulo 09 (Proyecto Final), donde el docente va a exigir estos mismos criterios al revisar el trabajo de cada alumno.

## Common Mistakes

- **Tratar la estructura de carpetas como un tema meramente estético.** Algunos alumnos van a ver esto como "prolijidad porque sí" y no como algo que les ahorra tiempo real. Conectar explícitamente con situaciones que ya vivieron: "¿alguna vez no encontraste un archivo en un proyecto de JS porque no sabías cómo lo habías llamado?".
- **Sobre-organizar para un proyecto chico.** Es común que, entusiasmados, algunos quieran crear subcarpetas dentro de subcarpetas (`components/tareas/items/TareaItem/index.tsx`) para un proyecto que tiene 6 archivos. Recordar la regla de oro: la estructura debe ser proporcional al tamaño del proyecto.
- **Entrar en pánico ante el primer error largo y cerrar la consola sin leerlo.** Es el hábito más importante a instalar hoy: parar, respirar, y leer el mensaje completo antes de tocar nada. Si un alumno cierra la consola reflexivamente, pedirle que la vuelva a abrir y lea en voz alta la primera línea.
- **Confundir un `Warning` con un `Error` que rompe todo.** Algunos van a asumir que cualquier texto en la consola significa que "está todo mal", cuando muchos warnings (como el de dependencias de `useEffect`) no impiden que la app funcione. Aclarar la diferencia explícitamente con ejemplos de la demo.
- **En el Ejercicio 3, corregir el síntoma sin entender la causa** (por ejemplo, agregar un `key={Math.random()}` para que el warning desaparezca, en vez de usar un identificador estable). Preguntar siempre "¿por qué este error apareció?" antes de aceptar una corrección.

## Facilitation Tips

- Arrancar reconociendo que "esto no es una lección de React nuevo" — bajar la expectativa de sintaxis nueva ayuda a que se relajen y presten atención al criterio, que es menos tangible que aprender un hook.
- En la Slide 05 (estructura de carpetas), mostrar en pantalla un proyecto real desorganizado (puede ser ficticio, armado para la ocasión) antes de mostrar la versión ordenada — el contraste ayuda a que el valor se sienta, no solo se explique.
- La Slide 10 (errores comunes) es la más densa: no es necesario que memoricen los 5 mensajes exactos, alcanza con que reconozcan el patrón general ("algo no existe todavía", "falta identificar cada elemento de una lista", "estoy actualizando estado en el momento equivocado").
- Durante la demo, dejar el error en pantalla varios segundos antes de explicarlo — dar tiempo a que el grupo intente leerlo por su cuenta primero, en vez de que el docente lo traduzca inmediatamente.
- El Ejercicio 3 (cazar errores) es el que más tiempo puede llevar: si el grupo viene ajustado de tiempo, priorizarlo por sobre el Ejercicio 2, ya que integra más conceptos de la clase.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío del checklist de code review apenas terminan el Ejercicio 3, y sugerirles que lo prueben aplicándolo sobre un componente propio de una lección anterior.
- Pedirles que, además de corregir los tres bugs del Ejercicio 3, propongan un cuarto bug intencional para que un compañero lo encuentre — refuerza la comprensión al tener que "fabricar" el error a propósito.

**Alumnos que se traban:**
- Si la distinción entre Error y Warning no queda clara, usar una analogía: un Warning es como una luz de advertencia en el tablero de un auto (podés seguir andando, pero conviene revisarlo pronto); un Error es como quedarte sin batería (el auto no arranca).
- Para el Ejercicio 2 (ordenar carpetas), si se traban con las rutas de import después de mover archivos, permitirles trabajar de a pares y mostrar en el pizarrón un ejemplo genérico de cómo cambia una ruta relativa al mover un archivo un nivel más adentro.
- Reducir el Ejercicio 3 a un solo bug (en vez de tres) si el grupo viene con dificultades de tiempo o comprensión, priorizando el de "falta de `key`" por ser el más frecuente en la práctica real.

## Materials Needed

- [ ] Archivo `Componente1.tsx` con nombres pobres, para el Ejercicio 1.
- [ ] Mini proyecto con 6 archivos sueltos en `src/`, para el Ejercicio 2 (estructura de carpetas antes/después preparada como referencia).
- [ ] Mini TODO List funcional con los tres bugs intencionales ya insertados, para el Ejercicio 3.
- [ ] Proyecto de ejemplo desorganizado (para la demo), con nombres genéricos y sin carpetas, más su versión ya reorganizada como referencia.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Consola del navegador y/o terminal visibles en pantalla compartida durante toda la clase.

## Q&A Prep

- **"¿Por qué no organizamos por funcionalidad (una carpeta por feature) en vez de por tipo de archivo?"**
  Es una alternativa completamente válida y muy usada en proyectos grandes, pero agrega complejidad que no se justifica para un proyecto del tamaño de la TODO List. Por ahora, "por tipo de archivo" alcanza; si en el futuro trabajan en proyectos más grandes, van a conocer esa otra forma de organizar.

- **"¿Un warning hay que arreglarlo sí o sí?"**
  No siempre de forma inmediata, pero conviene no ignorarlos sistemáticamente: muchas veces anticipan un bug real (como el de dependencias faltantes en `useEffect`, que puede causar que algo no se actualice cuando debería).

- **"¿Cómo sé si un nombre es 'lo suficientemente claro'?"**
  Una buena prueba es leer el nombre en voz alta, sin mirar el resto del código, y preguntarse si alguien más entendería qué hace. Si hace falta el contexto de las líneas de alrededor para entenderlo, probablemente conviene un nombre más específico.

- **"¿Por qué React no me dice directamente 'la línea 14 está mal', en vez de un mensaje tan largo?"**
  Muchas veces sí lo hace, dentro del stack trace — solo que aparece después del mensaje principal, no al principio. Por eso conviene leer el error completo, no solo la primera línea.

- **"¿Esto se aplica también a proyectos que no son de React?"**
  Sí — la idea de organizar el código, nombrar con claridad y leer errores con calma antes de reaccionar es una habilidad general de programación, no específica de React. Acá simplemente la estamos practicando en este contexto.
