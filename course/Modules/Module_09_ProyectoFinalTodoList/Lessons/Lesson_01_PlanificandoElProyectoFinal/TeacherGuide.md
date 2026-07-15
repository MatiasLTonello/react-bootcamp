# Planificando el proyecto final — Teacher Guide

## Lesson Summary
Esta lección abre el módulo de cierre del curso y marca un cambio de modo: de acá en adelante los alumnos no resuelven ejercicios aislados, sino que construyen el TP final completo. El foco no es escribir lógica funcional todavía, sino planificar: definir los requisitos de la TODO List, diseñar el árbol de componentes completo, decidir dónde vive cada estado, definir los tipos de TypeScript, y dejar el repositorio de GitHub con la estructura inicial. Es una lección de diseño y organización, deliberadamente con poco código nuevo, para que el resto del módulo se apoye en un plan sólido en vez de ir improvisando sobre la marcha.

## Common Mistakes

- **Querer arrancar a programar la lógica ya en esta lección.** Es esperable que algunos alumnos, entusiasmados, quieran hacer que el botón "Agregar" funcione hoy mismo. Está bien canalizar esa energía hacia dejar el esqueleto lo más prolijo posible, pero conviene frenar la tentación de programar la lógica real — eso es literalmente el contenido de la Lección 02, y adelantarlo sin la planificación completa suele generar código desordenado que después hay que rehacer.
- **Diseñar un árbol de componentes demasiado plano** (por ejemplo, un solo componente `App` con todo adentro) o **demasiado fragmentado** (un componente por cada `<div>`). Repreguntar con el criterio de "¿esto se repite o tiene lógica propia?" para encontrar un punto medio razonable.
- **Poner toda la lógica de estado en el contexto "por las dudas"**, incluso cosas que claramente son locales (como el texto del input mientras se escribe). Recordarles la pregunta guía del Módulo 06: ¿lo necesitan varios componentes que no son padre-hijo directo?
- **Subestimar el paso de GitHub** y dejarlo para el final de la clase con apuro. Conviene reservar tiempo real para esto, porque errores de configuración de Git (usuario, permisos, remoto mal configurado) son comunes y consumen tiempo si se dejan para último momento.

## Facilitation Tips

- Empezar escribiendo los 7 requisitos en el pizarrón o documento compartido antes de mostrar el árbol de componentes propuesto — dejar que el grupo intente proponer sus propios componentes antes de revelar la Slide 06. Genera mucho más compromiso que mostrar la respuesta directamente.
- Aprovechar esta lección para hacer explícito el mensaje: "de acá en adelante, ustedes toman las decisiones de diseño — nosotros dejamos de decirles qué herramienta usar en cada paso." Es un cambio de rol importante para la motivación del cierre del curso.
- Durante la demo, mostrar el primer commit real en GitHub proyectado (el mensaje de commit, los archivos agregados) para que quede como referencia concreta de cómo se ve un buen primer commit.
- Si el grupo es grande, conviene que cada alumno arranque su propio repositorio individual para el TP, aunque trabajen todos sobre el mismo árbol de referencia — así cada uno tiene su propia entrega al final del módulo.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional de auditar la prioridad de tareas de punta a punta apenas terminan el Ejercicio 3.
- Pedirles que, además, piensen un requisito propio (por ejemplo, "editar el texto de una tarea existente") y lo sumen a su documento de planificación, justificando qué componente se vería afectado.

**Alumnos que se traban:**
- Si el árbol de componentes no cierra, arrancar solo con los componentes de nivel superior (`FormularioNuevaTarea`, `ListaTareas`, `ContadorPendientes`) y dejar `Filtros` y el detalle de `Tarea` para después.
- Si la configuración de GitHub genera fricción, tener preparado un repositorio "esqueleto" ya creado por el docente que puedan clonar y usar como punto de partida, ajustando solo lo necesario.
- Para la definición de tipos en TypeScript, si el union type de `Filtro` no queda claro, mostrar primero un ejemplo más simple y cotidiano (por ejemplo `type Semaforo = "rojo" | "amarillo" | "verde"`) antes de aplicarlo al caso real.

## Materials Needed

- [ ] Documento o pizarrón compartido con los 7 requisitos funcionales, editable en vivo.
- [ ] Proyecto de referencia armado por el docente (estructura de carpetas y esqueleto) para mostrar en la demo.
- [ ] Repositorio "esqueleto" de respaldo en GitHub, por si algún alumno necesita partir de una base ya armada.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Acceso verificado de cada alumno a GitHub (usuario creado, Git configurado localmente) — confirmar antes de la clase si es posible.
- [ ] Mockup visual de referencia de cómo se ve la TODO List terminada (aunque sea un dibujo o wireframe simple), para dar un norte visual al diseño de componentes.

## Q&A Prep

- **"¿Por qué no arrancamos directamente a programar? Total ya sabemos todo esto por separado."**
  Porque un proyecto real falla más por falta de planificación que por falta de conocimiento técnico. Ya vimos todas las piezas — lo que falta practicar es decidir cómo se combinan, y eso se hace mejor pensando antes de escribir código.

- **"¿Tengo que usar exactamente el mismo árbol de componentes que el de la demo?"**
  No, mientras puedan justificar sus decisiones. Lo que se evalúa no es que coincida con un modelo único, sino que cada componente tenga una responsabilidad clara y que el diseño resuelva los 7 requisitos.

- **"¿Puedo agregar funcionalidades que no están en la lista de requisitos?"**
  Sí, siempre que primero completen los 7 requisitos base. Cualquier extra (como profundizar en la auditoría de la prioridad del desafío opcional) es bienvenido una vez que lo esencial esté resuelto.

- **"¿Qué pasa si más adelante me doy cuenta de que el árbol que diseñé hoy no funciona bien?"**
  Es normal y esperable — el diseño inicial casi nunca es el definitivo. Parte de trabajar con software es poder ajustar la estructura cuando se descubre algo nuevo, y eso también lo van a practicar en las próximas lecciones.
