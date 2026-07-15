# Inputs controlados — Teacher Guide

## Lesson Summary
Esta lección cierra un hueco que los alumnos vienen notando desde el Módulo 03: la TODO List puede mostrar y renderizar tareas, pero todas fueron escritas a mano en el código. Hoy se resuelve la primera mitad del problema — conectar un `<input>` al estado de React mediante `value` y `onChange` — sin llegar todavía a agregar la tarea a la lista (eso queda para la Lección 02). Es una lección de mecánica muy concreta y de bajo riesgo conceptual: no hay ideas nuevas de React más allá de aplicar `useState` y manejo de eventos, ya conocidos, a un tipo de elemento (el input) que tiene un comportamiento particular por default. El éxito se mide en que los alumnos entiendan *por qué* hace falta `value` + `onChange` juntos, y no solo copien el patrón sin razonarlo.

## Common Mistakes

- **Poner `value` sin `onChange`.** El input queda "trabado" y no deja escribir nada — es un error muy común y muy visual, ideal para mostrarlo en la demo antes de que lo sufran solos. Explicar que sin `onChange`, el estado nunca cambia, así que el input siempre vuelve al mismo valor.
- **Olvidar el valor inicial en `useState`, o inicializar con `undefined`.** Provoca el warning de "input no controlado que pasó a ser controlado" en la consola, que es confuso de leer para alguien que recién empieza. Enfatizar que un input de texto siempre arranca con `useState("")`.
- **Confundir `e.target.value` con el nombre del estado.** Algunos van a escribir `setTexto(texto)` en vez de `setTexto(e.target.value)`, copiando mecánicamente sin razonar qué dato viene del evento. Pedirles que lean en voz alta qué significa cada parte de `e.target.value`.
- **No usar el estado en ningún otro lado del componente** y preguntarse "¿entonces para qué sirve esto si el input ya funcionaba antes?". Reforzar con el ejemplo de la vista previa: la ventaja aparece cuando usamos ese valor en otro lugar, no en el input mismo.

## Facilitation Tips

- Arrancar mostrando el input "suelto" funcionando con normalidad — es importante que vean que HTML puro también permite escribir sin problema, para que después entiendan que lo que agrega React no es "que funcione", sino "que React se entere".
- La Slide 05 (idea de input controlado) es el corazón conceptual de la lección — vale la pena dibujar el círculo completo en el pizarrón (escribir → onChange → setEstado → re-render → value) antes de pasar al código.
- Provocar el error de "input trabado" (`value` sin `onChange`) en vivo genera mucho más impacto que explicarlo de antemano — dejar que el grupo intente escribir y note que no pasa nada.
- No pasar demasiado tiempo en la Slide 06 (tipado del evento) — para la mayoría de los alumnos alcanza con reconocer el patrón `React.ChangeEvent<HTMLInputElement>` de forma superficial, sin diseccionar por qué existe ese tipo genérico.
- Si el grupo viene bien, se puede adelantar unos minutos de conversación sobre qué se va a hacer con ese texto en la próxima lección, para generar expectativa, sin resolverlo todavía.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío del selector de color apenas terminan el Ejercicio 3.
- Pedirles que agreguen un botón "Limpiar" en el Ejercicio 1 o 2 que resetee el input a `""` con un solo clic, para que empiecen a intuir la idea de "resetear un campo controlado" que se va a usar formalmente en la Lección 02.

**Alumnos que se traban:**
- Si la relación `value`/`onChange` no cierra, volver a la analogía del espejo: "el input es un espejo del estado — vos no le escribís directamente al espejo, cambiás lo que hay adelante (el estado) y el espejo lo refleja".
- Para el Ejercicio 2, si el cálculo de `mensaje.length > 50` genera confusión, separarlo en dos pasos: primero mostrar solo el contador, después agregar el color condicional como paso aparte.
- Si el tipado de `React.ChangeEvent<HTMLInputElement>` genera fricción, permitir que usen únicamente funciones flecha en línea (sin tipar nada a mano) durante toda la práctica — es una simplificación válida para este nivel.

## Materials Needed

- [ ] Proyecto de la TODO List del Módulo 03, con `ListaDeTareas` y `Tarea` ya funcionando a partir de un array de estado.
- [ ] Starter code de `CampoDeBusqueda.tsx` sin conectar (input suelto), para la demo.
- [ ] Slides de la lección (`Presentation.md`) proyectadas o impresas según el formato del aula.
- [ ] Consola del navegador visible durante la demo, para mostrar el warning de input no controlado si se da el caso.
- [ ] Starter code o consigna impresa de los tres ejercicios y el desafío opcional.

## Q&A Prep

- **"¿Por qué no puedo simplemente leer el valor del input con `document.querySelector` cuando lo necesite, como hacíamos en JavaScript puro?"**
  Se puede, mezclando React con manipulación directa del DOM, pero se pierde la ventaja principal: que el valor esté disponible como estado, reaccionando automáticamente en cualquier otra parte del componente sin tener que "ir a buscarlo" en el momento exacto en que lo necesitamos.

- **"¿Todos los inputs tienen que ser controlados?"**
  En este curso, sí, por consistencia y porque es la forma más predecible de trabajar con formularios en React. En proyectos más avanzados existen inputs no controlados con una herramienta llamada `useRef`, que van a ver más adelante en el Módulo 07, pero no es necesaria para lo que estamos construyendo ahora.

- **"¿Por qué el input queda trabado si pongo `value` sin `onChange`?"**
  Porque el input siempre muestra lo que dice el estado. Si el estado nunca cambia (porque no hay `onChange` que lo actualice), el input siempre vuelve a mostrar el mismo valor, sin importar lo que el usuario intente escribir.

- **"¿Puedo usar el mismo estado para dos inputs distintos?"**
  Técnicamente sí, pero en la práctica casi nunca conviene: cada campo del formulario debería tener su propio estado, para que cada uno se actualice de forma independiente sin pisar al otro.
