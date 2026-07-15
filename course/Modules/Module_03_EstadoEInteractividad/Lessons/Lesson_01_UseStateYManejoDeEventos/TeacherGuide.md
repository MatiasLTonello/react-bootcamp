# useState y manejo de eventos — Teacher Guide

## Lesson Summary
Esta es la lección bisagra del curso: hasta ahora los alumnos construyeron interfaces estáticas con componentes y props; hoy sus componentes cobran vida por primera vez. El foco pedagógico es doble: entender `useState` como "una cajita de memoria propia del componente" y entender el manejo de eventos como el disparador que la actualiza. La idea de re-render (React vuelve a ejecutar el componente entero cuando el estado cambia) es la más importante de la clase y va a sostener todo lo que viene en el módulo. Es intencional que cada `TarjetaTarea` maneje su propio estado local todavía — recién en la Lección 03 vamos a centralizarlo en un array en `App`, así que no hace falta anticipar eso hoy.

## Common Mistakes

- **Escribir `onClick={funcion()}` en vez de `onClick={funcion}` o `onClick={() => funcion()}`.** Es el error más frecuente y más temprano de toda la lección. Conviene mostrarlo a propósito en la demo (el contador que sube solo al cargar la página) para que lo reconozcan cuando les pase.
- **Mutar el estado directamente** (`cantidad = cantidad + 1` en vez de `setCantidad(cantidad + 1)`). El código "no tira error" pero tampoco actualiza la pantalla, lo cual es más confuso que un error explícito. Aclarar que React nunca se entera si no se usa la función `set...`.
- **Creer que `useState` "recuerda" el valor entre distintas instancias del mismo componente.** Algunos van a sorprenderse de que cada `TarjetaTarea` tenga su propio `completada` independiente. Vale la pena remarcarlo activamente: "cada vez que usás `<TarjetaTarea />`, es una cajita de estado nueva y separada".
- **Llamar a un hook condicionalmente** (por ejemplo, adentro de un `if`). Aunque no es común que lo intenten espontáneamente en ejercicios simples, si preguntan por qué no se puede, alcanza con decir "los hooks siempre se llaman en el mismo orden, en cada render — React depende de eso para llevar la cuenta de cuál estado es cuál".

## Facilitation Tips

- Antes de mostrar código, hacer la analogía del botón de "me gusta" de una red social (que se menciona en la Introducción) y preguntar: "¿cómo creen que hace la app para que el corazón cambie sin recargar la página?" — dejarlos especular antes de nombrar `useState`.
- La Slide 06 (re-renderizado) es la más conceptual y densa de la lección — no apurarla. Si hace falta, repetir la frase ancla ("llamar a `set...` hace que React vuelva a ejecutar el componente completo") más de una vez.
- Al provocar el error de `onClick={funcion()}` en la demo, dejar que el grupo note que el número sube solo, sin que nadie haga clic, antes de explicar por qué pasa — genera más impacto que explicarlo antes de mostrarlo.
- El Ejercicio 3 (tarea completable) es el más importante de la clase porque conecta directamente con el TP — no dejar que se recorte por tiempo. Si hace falta, sacrificar el desafío opcional antes que este ejercicio.
- Cerrar con la pregunta abierta sobre el `Footer` (por qué no se actualiza solo) sin responderla del todo — es el gancho intencional hacia las próximas lecciones del módulo.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (contador con paso configurable) apenas terminen el Ejercicio 3.
- Proponerles que agreguen a `TarjetaTarea` un tercer estado, por ejemplo un contador de "cuántas veces se tocó esta tarjeta" (sin necesidad de mostrarlo, solo para practicar manejar más de un estado en simultáneo).

**Alumnos que se traban:**
- Si `useState` no cierra conceptualmente, usar la metáfora de "una libreta que el componente tiene guardada, que solo él puede leer y escribir, y que cuando escribe algo nuevo, recalcula todo el dibujo de la pantalla".
- Para el error de `onClick={funcion()}` vs `onClick={funcion}`, dar una regla mecánica simple: "si ves paréntesis `()` al final dentro de las llaves de `onClick`, seguramente está mal, salvo que sea una función flecha completa como `() => ...`".
- Si el Ejercicio 3 se siente pesado, dividirlo: primero solo agregar el estado `completada` y el `onClick` que lo alterna (sin el estilo tachado), y recién después sumar el `textDecoration` condicional.

## Materials Needed

- [ ] Proyecto de la TODO List del Módulo 02, con `Encabezado`, `ListaDeTareas`, `TarjetaTarea` y `Footer` ya armados.
- [ ] Editor de código con el proyecto abierto y corriendo (`npm run dev`).
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Snippet preparado del error `onClick={funcion()}` para provocarlo en vivo sin improvisar.

## Q&A Prep

- **"¿Por qué `useState` devuelve un array y no un objeto?"**
  Porque un array nos permite ponerle a las dos partes (el valor y la función) el nombre que queramos con destructuring (`const [cantidad, setCantidad] = ...`), algo más incómodo con un objeto (donde los nombres estarían fijos). No hace falta profundizar más que eso.

- **"¿Puedo tener varios `useState` en el mismo componente?"**
  Sí, y es totalmente normal — cada `useState` maneja un dato distinto, de forma independiente. Vamos a verlo en la próxima lección con `completada` y `mostrarDetalles` conviviendo en la misma `TarjetaTarea`.

- **"¿Por qué cada `TarjetaTarea` tiene su propio estado y no comparten uno solo?"**
  Porque el estado vive "adentro" de la instancia del componente que lo declara. Cada vez que usamos `<TarjetaTarea />` en el JSX, React crea una instancia nueva con su propia memoria interna, separada de las demás.

- **"¿Qué pasa si llamo a `setCantidad` con el mismo valor que ya tenía?"**
  React es lo suficientemente inteligente como para no volver a dibujar nada si el valor no cambió realmente (evita trabajo innecesario). No es algo que necesiten manejar ustedes: React lo optimiza solo.

- **"¿Por qué el `Footer` no se actualiza cuando completo una tarea?"**
  Porque `completada` vive solo dentro de cada `TarjetaTarea` — el `Footer` ni se entera de que existe. Para que ambos "vean" el mismo dato, vamos a necesitar centralizar el estado en un lugar común, que es justamente lo que vamos a hacer en la Lección 03 con el array de tareas en `App`.
