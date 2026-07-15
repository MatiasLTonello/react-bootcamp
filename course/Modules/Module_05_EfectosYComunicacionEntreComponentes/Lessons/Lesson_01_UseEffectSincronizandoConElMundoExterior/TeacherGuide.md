# useEffect: sincronizando con el mundo exterior — Teacher Guide

## Lesson Summary
Primera lección del Módulo 05, donde se introduce `useEffect` como herramienta para separar "calcular el JSX" de "sincronizar con algo externo a React" (el navegador, timers, más adelante `localStorage` y APIs). Se trabaja con ejemplos livianos y ajenos al TP (un reloj, un contador de clicks) para que el foco esté puesto en entender el mecanismo — array de dependencias y cleanup — antes de aplicarlo directamente a la TODO List en la Lección 02. Es una lección bisagra: el concepto de "efecto secundario" es nuevo y algo abstracto para alumnos que recién vienen de formularios controlados, así que conviene sostenerla con muchos ejemplos concretos y poca teoría de más.

## Common Mistakes

- **Olvidar el array de dependencias por completo.** Sin el segundo argumento, el efecto se ejecuta en cada render, lo cual en un `setInterval` genera múltiples intervalos corriendo a la vez (el reloj "se acelera"). Es un error muy visual y útil de mostrar en la demo.
- **Poner un array de dependencias incompleto.** Por ejemplo, usar `alto` adentro del efecto pero listar solo `[ancho]`. El efecto sigue funcionando "la mayoría de las veces" pero con datos viejos, lo cual es confuso de detectar sin que alguien lo señale. El desafío opcional está diseñado justamente para que lo prueben con sus propias manos.
- **Confundir cleanup con "borrar cosas del estado".** Algunos alumnos van a pensar que el cleanup sirve para resetear el estado, cuando en realidad sirve para frenar procesos externos (timers, listeners, suscripciones). Aclarar con el ejemplo del `clearInterval`: no borra la hora, frena el reloj interno que la seguía actualizando.
- **Poner lógica de cálculo de JSX dentro de un useEffect innecesariamente.** Por ejemplo, intentar calcular un valor derivado (como un total) dentro de un efecto que actualiza otro estado, cuando alcanzaba con calcularlo directamente en el cuerpo del componente. Remarcar: si el valor se puede calcular directamente durante el render, no hace falta un efecto.

## Facilitation Tips

- Arrancar por el dolor concreto (Slide 04, código mezclado) antes de la sintaxis — igual que en la Lección 01 del Módulo 01, el patrón de "mostrar el problema antes de nombrar la solución" funciona bien con este grupo.
- La demo del reloj (Slide 08) es el corazón de la clase: vale la pena tomarse los 10 minutos completos y dejar que el grupo "vea" el bug del intervalo sin cleanup antes de arreglarlo, en vez de mostrar directamente la versión correcta.
- Cuando expliquen el array de dependencias, usar la metáfora de una "lista de vigilancia": el efecto está atento a esos valores, y solo actúa cuando alguno de ellos cambia.
- Insistir en que `useEffect` no es para todo — es fácil que el grupo empiece a "envolver todo en un useEffect" por costumbre. Repetir la pregunta ancla: "¿esto necesita tocar algo de afuera de React, o lo puedo calcular directo?".
- Si el tiempo aprieta, el Ejercicio 3 (temporizador con cleanup) es el más importante de sostener completo — es el que más prepara para la Lección 02. El desafío opcional es prescindible.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional apenas terminan el Ejercicio 3.
- Pedirles que agreguen al `Reloj.tsx` de la demo un botón de "pausar/reanudar" que controle si el `setInterval` está corriendo o no, usando un estado booleano adicional — esto los obliga a pensar en cuándo el efecto se tiene que volver a ejecutar.

**Alumnos que se traban:**
- Si el concepto de "efecto secundario" no cierra, usar una analogía cotidiana: el cuerpo del componente es como escribir la lista de compras (calcular qué hace falta), y el efecto es como efectivamente ir al supermercado (una acción que toca el mundo real, no solo pensar).
- Para el Ejercicio 1, si el array de dependencias genera confusión, hacer primero la versión sin dependencias correctas y mostrar en vivo (con la consola abierta) cuántas veces se ejecuta el efecto de más — verlo ayuda más que explicarlo.
- Reducir el Ejercicio 3 a que solo hagan la cuenta regresiva sin el "extra" de detenerse en 0, dejando ese cierre para otro momento si el tiempo no da.

## Materials Needed

- [ ] Proyecto de práctica separado del TP (por ejemplo, `demo-efectos`) con Vite + React + TypeScript ya configurado, para la demo del reloj.
- [ ] Starter code de los ejercicios 1, 2 y 3 (`ContadorClicks.tsx`, `Bienvenida.tsx`, `CuentaRegresiva.tsx`) provisto a los alumnos.
- [ ] Starter code del desafío opcional con los dos inputs controlados (`ancho`, `alto`).
- [ ] Consola del navegador visible durante toda la demo y los ejercicios — es la herramienta principal para "ver" los efectos ejecutándose.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.

## Q&A Prep

- **"¿Por qué no puedo simplemente poner `document.title = ...` directo en el componente, si total funciona?"**
  Funciona en casos simples, pero mezcla dos responsabilidades: calcular el JSX y modificar algo externo. Además, ese código se ejecutaría en cada render, incluso cuando no hace falta, lo cual puede generar efectos duplicados o inesperados a medida que el componente crece.

- **"¿Siempre hay que poner un array de dependencias?"**
  Prácticamente sí. Sin array, el efecto se ejecuta en cada render, lo cual casi nunca es lo que queremos. La única razón para omitirlo es un caso muy puntual y avanzado que no vamos a necesitar en este curso.

- **"¿Cómo sé qué poner adentro del array de dependencias?"**
  Todo valor (estado o prop) que el efecto use adentro de su función y que pueda cambiar entre renders. Si el editor o el linter marca una advertencia de "dependencia faltante", generalmente tiene razón.

- **"¿Todos los efectos necesitan un cleanup?"**
  No. Solo los que "arrancan algo" que sigue activo después de que el efecto terminó de correr (un timer, un listener, una suscripción). Guardar algo en `localStorage`, por ejemplo, no necesita cleanup.

- **"¿useEffect se ejecuta antes o después de que se vea la pantalla?"**
  Después. Primero React calcula el JSX y lo muestra, y recién después ejecuta los efectos. Por eso se llaman efectos "secundarios": pasan una vez que la interfaz ya está dibujada.
