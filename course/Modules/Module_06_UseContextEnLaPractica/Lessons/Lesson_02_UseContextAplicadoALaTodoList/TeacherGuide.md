# useContext aplicado a la TODO List — Teacher Guide

## Lesson Summary
Esta lección toma el patrón de Context aprendido en la Lección 01 y lo aplica directamente sobre el código real del TP final: la TODO List. El foco pasa de "entender el patrón" a "refactorizar código propio con criterio": identificar qué datos y funciones deben agruparse en un `TareasContext`, crear un `TareasProvider` que encapsule la lógica de estado, y migrar cada componente de a uno, verificando que la app siga funcionando en cada paso. Es una lección de alto valor para la confianza de los alumnos, porque ven con sus propios ojos cómo su propio proyecto (no un ejemplo de juguete) mejora en organización sin cambiar su comportamiento visual.

## Common Mistakes

- **Migrar todo de golpe sin probar en el camino.** Es la falla más común y más costosa en tiempo: si alguien reemplaza props por `useContext` en los 5 componentes a la vez y algo se rompe, es mucho más difícil encontrar dónde. Insistir en el ritmo "un componente, correr la app, siguiente componente".
- **Sacar la prop `tarea` de `TarjetaTarea`, pensando que "ahora todo viene del contexto".** Es un error conceptual importante: `TarjetaTarea` sigue recibiendo su propia tarea como prop directa de `ListaDeTareas`, porque eso no es prop drilling — es la relación normal padre-hijo. Solo las funciones y el array completo salen del contexto.
- **Dejar el `useEffect` de `localStorage` en `App` en vez de moverlo a `TareasProvider`.** Como ya persistían las tareas desde el Módulo 05, es fácil olvidarse de que ese efecto también forma parte de "la lógica de estado" que se muda al Provider junto con el `useState`. Si el efecto se queda en `App`, la persistencia deja de reflejar los cambios que ahora ocurren dentro del Provider.
- **Duplicar estado: guardar una copia filtrada de las tareas en un `useState` aparte (Ejercicio 3) en vez de derivarla en el render.** Reforzar la idea (ya vista en módulos anteriores) de que si un valor se puede calcular a partir de otro estado existente, no hace falta un estado nuevo — un simple `filter()` alcanza.
- **Poner el `useState` de las tareas en `TareasContext.tsx` en vez de en `TareasProvider.tsx`.** El contexto (`createContext`) solo declara el canal; toda la lógica de estado vive en el componente `Provider`. Mezclar ambos archivos genera confusión más adelante si necesitan reutilizar el contexto con otro provider (por ejemplo, en tests o storybook, aunque no lo vean en este curso).
- **Olvidarse de tipar `Tarea` como tipo compartido** y terminar definiéndolo de nuevo (con pequeñas diferencias) en cada componente. Recordar que el tipo se exporta una sola vez desde `TareasContext.tsx` y se importa donde haga falta.

## Facilitation Tips

- Empezar la clase pidiendo que cada alumno abra su propio código de la TODO List y señale, con sus propias palabras, cuáles de sus props hoy son "de paso" — esto ancla la lección en su propio proyecto desde el minuto uno, no en un ejemplo genérico.
- Durante la demo, ir mostrando el diff (antes/después) de cada archivo a medida que se migra, no solo el resultado final — ayuda a que el grupo entienden que es un proceso incremental, no una reescritura mágica.
- El Ejercicio 1 es el corazón de la clase y necesita la mayor parte del tiempo — no apurar el paso al Ejercicio 2 si todavía hay grupos migrando su propio código.
- Para quienes tengan una estructura de componentes distinta a la de la demo (nombres distintos, jerarquía distinta), ayudarlos a mapear "cuál es mi TareasProvider, cuál es mi App" antes de que empiecen a copiar código de la demo literalmente.
- Cerrar con una puesta en común breve: pedir a 2-3 alumnos que muestren su árbol de componentes antes/después, para reforzar el logro visual de "menos props, mismo comportamiento".

## Differentiation

**Alumnos que van más rápido:**
- Pasar directamente al desafío de sincronización entre pestañas (evento `storage`) apenas terminen el Ejercicio 3, ya que suma un concepto nuevo sobre una base (Context + localStorage) que ya dominan.
- Pedirles que agreguen validaciones adicionales al `TareasProvider` (por ejemplo, no permitir tareas con texto vacío o duplicado) directamente en `agregarTarea`, practicando que la lógica de negocio vive en el Provider, no en los componentes de UI.

**Alumnos que se traban:**
- Si migrar los 5 pasos de una sola vez resulta abrumador, dar ya armado el `TareasContext.tsx` y el `TareasProvider.tsx`, y que el alumno se concentre solo en actualizar los componentes de UI para usar `useTareas()`.
- Para el Ejercicio 3 (filtros), si la lógica de `filter` sobre el array combinado con el estado del filtro no cierra, resolverlo primero en papel con 3-4 tareas de ejemplo y decidir a mano cuáles debería mostrar cada filtro, antes de escribir el código.
- Permitir que trabajen en pareja sobre una sola versión del código si el refactor de su TP individual se traba mucho — el objetivo pedagógico es entender el patrón, no necesariamente terminar la migración en el tiempo de clase.

## Materials Needed

- [ ] Código de referencia de la TODO List "antes" del refactor (con prop drilling real), para la demo.
- [ ] Código de referencia de la TODO List "después" del refactor, como solución completa de consulta.
- [ ] Acceso al propio código del TP de cada alumno (repositorio de GitHub del curso).
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Guía impresa o digital con los 5 pasos de migración, para que puedan consultarla mientras trabajan sin depender de la pizarra.

## Q&A Prep

- **"¿Tengo que crear un contexto para cada cosa de mi TODO List, o uno solo para todo?"**
  Para este TP alcanza con un único `TareasContext` que agrupe todo lo relacionado a las tareas. Si más adelante sumaran algo totalmente distinto (como el tema visual de la app), ahí sí conviene un segundo contexto separado, como practicaron en el desafío de la Lección 01.

- **"¿Por qué `TarjetaTarea` sigue recibiendo props si ya tenemos Context?"**
  Porque esa prop (`tarea`) va directo de un padre (`ListaDeTareas`) a su hijo inmediato (`TarjetaTarea`), sin atravesar ningún componente intermedio. Eso nunca fue el problema — el problema era pasar algo *a través* de componentes que no lo usaban.

- **"¿Puedo tener el `useState` de las tareas en `App` y solo usar Context para las funciones?"**
  Se podría, pero pierde el sentido de la refactorización: si el estado se queda en `App`, headers que crezcan entre `App` y sus hijos seguirán generando el mismo problema de prop drilling para *ese* dato en particular. Conviene mover todo junto al Provider.

- **"Mi app funciona igual que antes de usar Context, ¿entonces para qué sirvió todo esto?"**
  Es la señal correcta de que el refactor salió bien: el comportamiento visual no debería cambiar. Lo que mejoró es la organización del código — menos props innecesarias, componentes intermedios más simples, y una forma más fácil de agregar funcionalidad nueva (como vieron en los Ejercicios 2 y 3) sin tener que tocar cada componente del medio.
