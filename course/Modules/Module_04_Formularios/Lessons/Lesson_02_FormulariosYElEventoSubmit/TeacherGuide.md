# Formularios y el evento submit — Teacher Guide

## Lesson Summary
Esta es la lección bisagra del módulo y, en muchos sentidos, del curso entero hasta este punto: es el momento en que la TODO List deja de tener datos fijos escritos a mano y empieza a crecer con lo que el usuario escribe en tiempo real. Se apoya directamente en el input controlado de la Lección 01 y suma tres piezas nuevas: el evento `onSubmit`, `preventDefault` para evitar la recarga de página, y la combinación de varios campos controlados (texto + select) en un mismo formulario. El cierre de la lección integra todo lo anterior del curso — estado, eventos, arrays, spread — en una sola función (`manejarEnvio`), por lo que conviene dar tiempo generoso al Ejercicio 3, que es el más largo e importante del módulo.

## Common Mistakes

- **Olvidarse de `e.preventDefault()`.** Es el error más común y el más visual: la página se recarga y cualquier estado se pierde. Vale la pena mostrarlo a propósito antes de que lo sufran, para que reconozcan el síntoma.
- **Modificar el array de tareas directamente** (por ejemplo, `tareas.push(tarea)` en vez de `setTareas([...tareas, tarea])`). Esto puede parecer que "funciona" en algunos casos porque React a veces no detecta el cambio, generando bugs confusos de "la tarea no aparece hasta que hago otra cosa". Insistir en que **siempre** se crea un array nuevo con spread, nunca se modifica el original.
- **Olvidar el `.trim()` en la validación** y dejar que se agreguen tareas vacías o solo con espacios al apretar Enter sin haber escrito nada. Recordar que `""` y `"   "` son casos distintos de "vacío" que hay que cubrir juntos.
- **No resetear los campos después de agregar la tarea**, dejando el texto anterior en el input. Señalar que como los campos son controlados, alcanza con volver a llamar al `set...` con el valor inicial — no hace falta ninguna manipulación del DOM.
- **Confundir `checked` con `value` en el checkbox del Ejercicio 2.** Es un error de patrón, no de lógica: recordar que los checkboxes se controlan con `checked` (booleano) y `e.target.checked`, mientras que el resto de los inputs usa `value` y `e.target.value`.

## Facilitation Tips

- Empezar la demo mostrando la recarga de página sin `preventDefault` en un formulario bien simple, antes de tocar la TODO List — así el concepto queda claro sin la complejidad adicional de los otros campos.
- Al llegar a la Slide 08 (agregando la tarea real al array), ir construyendo `manejarEnvio` línea por línea frente al grupo, explicando cada línea antes de escribir la siguiente, en vez de pegar la función completa de una — es la parte más densa de la lección.
- Dar tiempo extra al Ejercicio 3: es el ejercicio que efectivamente conecta este módulo con el resto del TP final, y conviene que quede bien resuelto antes de avanzar, incluso si eso significa recortar tiempo del desafío opcional.
- Aprovechar el cierre de la lección para hacer una demo grupal: pedir a dos o tres alumnos voluntarios que dicten una tarea cada uno para agregar en el proyecto del docente, reforzando que "esto ya funciona como una app real".
- Si el grupo pregunta por qué usamos `Date.now()` para el `id`, no profundizar demasiado — alcanza con explicar que es una forma simple y práctica de tener un identificador distinto para cada tarea, sin entrar en UUIDs ni generadores más sofisticados.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío de evitar tareas duplicadas apenas terminan el Ejercicio 3.
- Pedirles que agreguen un cuarto campo al formulario de la TODO List (por ejemplo, una fecha límite con `input type="date"`), aplicando el mismo patrón de input controlado a un tipo nuevo.

**Alumnos que se traban:**
- Si armar `manejarEnvio` completo de una se siente abrumador, dividirlo en pasos escritos por separado antes de juntarlos: primero solo `preventDefault` y el `console.log`, después la validación, después la creación del objeto `tarea`, y recién al final el `setTareas` con spread.
- Para el checkbox del Ejercicio 2, si `checked`/`e.target.checked` genera confusión, mostrar primero un ejemplo aislado y simple (un solo checkbox que muestra "Sí"/"No" según su estado) antes de integrarlo al formulario completo.
- Si el operador spread (`[...tareas, tarea]`) no está firme, repasarlo primero con un ejemplo de JavaScript puro sin JSX de por medio (por ejemplo, agregar un número a un array en la consola del navegador) antes de aplicarlo dentro de `setTareas`.

## Materials Needed

- [ ] Proyecto de la TODO List con el input de `nuevaTarea` ya controlado desde la Lección 01.
- [ ] Starter code de un formulario simple de un solo campo, sin `preventDefault`, para la demo inicial de la recarga de página.
- [ ] Slides de la lección (`Presentation.md`) proyectadas o impresas según el formato del aula.
- [ ] Definición de la interfaz `Tarea` ya preparada o consensuada con el grupo, para no perder tiempo de clase discutiendo su forma.
- [ ] Starter code o consigna impresa de los tres ejercicios y el desafío opcional.

## Q&A Prep

- **"¿Por qué el formulario recarga la página si ya estamos en React?"**
  Porque `<form>` sigue siendo una etiqueta HTML normal, con un comportamiento por defecto heredado de cuando los formularios se enviaban a un servidor. React no cambia ese comportamiento por sí solo — nosotros tenemos que frenarlo explícitamente con `preventDefault`.

- **"¿Por qué no puedo simplemente hacer `tareas.push(tarea)`?"**
  Porque React necesita detectar que el array "cambió" para saber que tiene que volver a dibujar el componente, y lo hace comparando la referencia del array anterior con la nueva. Si modificamos el array original con `push`, la referencia sigue siendo la misma y React puede no darse cuenta del cambio. Por eso siempre creamos un array nuevo con spread.

- **"¿Tengo que usar siempre `Date.now()` para el id?"**
  No es la única opción, pero es simple y suficiente para este curso. Lo importante es que cada tarea tenga un identificador distinto de las demás, para poder, más adelante, marcarla como completada o eliminarla sin afectar a otras.

- **"¿Por qué el checkbox usa `checked` y no `value`?"**
  Porque un checkbox no tiene un "texto" que mostrar — solo tiene dos estados posibles (marcado o no marcado), y `checked` es la prop de HTML pensada específicamente para eso. `value`, en cambio, sigue existiendo en un checkbox, pero se usa para otra cosa (el valor que se enviaría a un servidor), no para su estado visual.

- **"¿Qué pasa si dos tareas tienen exactamente el mismo texto?"**
  Con lo que vimos hoy, se agregan las dos sin problema — cada una tiene su propio `id`, así que React las trata como elementos distintos aunque el texto se repita. Si querés evitar eso, es exactamente lo que resuelve el desafío opcional de la lección.
