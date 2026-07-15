# Ecosistema React y Flujo de Trabajo con GitHub — Teacher Guide

## Lesson Summary
Esta lección cierra el Módulo 08 con dos bloques de naturaleza distinta. El primero es puramente informativo: un vistazo liviano a librerías del ecosistema React (React Router, Redux/Zustand, React Query, librerías de componentes UI) que los alumnos deben poder **reconocer y nombrar**, sin usarlas — están explícitamente fuera de alcance del curso. El segundo bloque es práctico y de alto impacto para el resto del bootcamp: consolidar un flujo de trabajo con GitHub basado en ramas simples, commits chicos y descriptivos, y Pull Requests, que los alumnos van a usar todos los días durante el Módulo 09 (Proyecto Final). El éxito de esta lección se mide en que cada alumno termine con al menos una rama, un PR y un merge reales hechos sobre su propio proyecto.

## Common Mistakes

- **Querer probar React Router "para ver cómo es".** Es esperable que algún alumno curioso quiera instalar y probar alguna de las librerías mencionadas. Está bien alentar la curiosidad fuera de la clase, pero remarcar que no es parte de la evaluación ni del proyecto final, para que no le dediquen tiempo que necesitan para el resto del contenido.
- **Confundir "rama" con "una copia distinta del proyecto en otra carpeta".** Algunos alumnos, viniendo de una idea vaga de versionado, pueden pensar que una rama es un proyecto separado. Reforzar que es el mismo repositorio, con un historial que se puede "bifurcar" y volver a unir.
- **Hacer commits gigantes de todos los cambios del día con mensajes como "cambios" o "avance".** Es el hábito más frecuente a corregir hoy. Pedir explícitamente que, durante el Ejercicio 3, hagan como mínimo dos commits separados, para forzar la práctica de dividir el trabajo en pasos.
- **Abrir el Pull Request pero no entender para qué sirve, tratándolo como un simple trámite antes del merge.** Conviene remarcar que el PR es el momento de revisar el diff antes de integrar el cambio — no es un paso burocrático, es el momento de detectar errores antes de que lleguen a `main`.
- **Bloquearse frente al primer conflicto de merge en el desafío opcional** y asumir que "rompieron algo". Aclarar de entrada que un conflicto es una situación normal y esperable cuando dos cambios tocan la misma línea, no un error propio.

## Facilitation Tips

- Empezar el bloque de ecosistema dejando muy claro, desde la primera slide, que nada de esto se evalúa ni se usa en el proyecto final — bajar la ansiedad de "tengo que aprender una librería más" permite que escuchen con curiosidad en vez de con estrés.
- Usar analogías conocidas para las librerías: React Router como "el índice de capítulos de un libro que decide qué página mostrarte", Redux/Zustand como "una pizarra central gigante que ya no alcanza a manejar `useContext` en apps enormes", React Query como "un mensajero que va y trae datos de un servidor y avisa cuando cambian".
- El bloque de GitHub es el que más tiempo merece: si el timing aprieta, recortar del bloque de ecosistema (Slides 05-07) antes que del bloque de GitHub (Slides 08-12), porque el flujo de ramas es lo que van a necesitar todos los días de acá en adelante.
- Durante la demo, mostrar explícitamente el momento en que `main` sigue funcionando mientras se trabaja en la rama nueva — es la idea clave que hace que el flujo valga la pena, y a veces pasa desapercibida si no se señala.
- Para el Ejercicio 3, circular activamente revisando que cada alumno efectivamente haya creado una rama nueva (no siga commiteando sobre `main`) antes de que avancen mucho en la implementación.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío del conflicto de merge apenas terminan el Ejercicio 3.
- Pedirles que, en su Pull Request del Ejercicio 3, escriban también una descripción breve del cambio (qué hace y por qué), simulando cómo se documentaría un PR en un equipo real.

**Alumnos que se traban:**
- Si el flujo de rama-commit-push-PR-merge se siente abrumador como secuencia completa, dividirlo en dos momentos: primero practicar solo crear la rama y comitear (sin subir a GitHub todavía), y en un segundo momento agregar el push y el PR.
- Para el Ejercicio 1 (nombrar el ecosistema), si el vocabulario nuevo abruma, reducir las 6 situaciones a 3, priorizando React Router (la más probable de escuchar mencionar pronto) y una librería de estado global.
- Si el desafío del conflicto de merge genera demasiada frustración, resolverlo en conjunto con todo el grupo en el pizarrón antes de que cada uno lo intente solo.

## Materials Needed

- [ ] Repositorio de ejemplo de una TODO List con historial previo, para la demo en vivo.
- [ ] Cada alumno con su propio repositorio de la TODO List (o un proyecto de práctica) accesible y con acceso de escritura en GitHub.
- [ ] Lista de 6 situaciones para el Ejercicio 1 (emparejar con librerías del ecosistema).
- [ ] 5 diffs de código sin mensaje de commit, para el Ejercicio 2.
- [ ] Repositorio de práctica con dos ramas en conflicto, preparado de antemano, para el desafío opcional.
- [ ] Terminal y navegador (GitHub) visibles en pantalla compartida durante la demo.
- [ ] Slides de la lección (`Presentation.md`).

## Q&A Prep

- **"¿Cuándo vamos a aprender React Router de verdad?"**
  No en este bootcamp — queda fuera de alcance. Es una excelente próxima herramienta para explorar una vez que se sientan cómodos con todo lo visto acá, pero no es necesaria para completar el proyecto final.

- **"¿Puedo perder mi trabajo si hago una rama nueva?"**
  No — la rama nueva parte de una copia del estado actual de `main`. Mientras no hagan merge de algo roto, `main` queda intacto. Es justamente una de las razones por las que este flujo da más seguridad, no menos.

- **"¿Tengo que hacer Pull Request aunque trabaje solo en mi proyecto?"**
  Para este curso, sí: es la forma de practicar el flujo que se usa en el mundo real, y le permite al docente revisar el avance de cada uno de forma ordenada, mirando cada PR.

- **"¿Qué pasa si mi commit tiene un mensaje feo, ya lo subí y quiero cambiarlo?"**
  Se puede corregir, pero no es el foco de hoy — alcanza con tomar el hábito de pensar el mensaje antes de cada commit nuevo, en vez de perfeccionar los ya subidos.

- **"¿Un conflicto de merge significa que algo se rompió?"**
  No necesariamente. Un conflicto solo indica que dos cambios tocaron la misma parte de un archivo de formas distintas, y Git necesita que una persona decida cuál de los dos cambios (o cómo combinarlos) es el correcto. Es una situación normal, no un error.
