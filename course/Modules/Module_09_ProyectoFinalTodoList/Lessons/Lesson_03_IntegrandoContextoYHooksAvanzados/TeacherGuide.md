# Integrando contexto y hooks avanzados — Teacher Guide

## Lesson Summary
Esta lección suma tres capas de funcionalidad sobre el núcleo que ya funciona: filtrado de tareas (nuevo estado en el contexto), persistencia en `localStorage` mediante `useEffect`, y aplicación honesta de `useRef` y `useMemo` en lugares donde efectivamente resuelven algo. El objetivo pedagógico central es que los alumnos vean estos dos últimos hooks, que en el Módulo 07 practicaron en ejercicios acotados, funcionando en un contexto real — y que entiendan con criterio cuándo aportan valor y cuándo no. Al terminar, la TODO List tiene prácticamente toda la funcionalidad de una aplicación real, y solo falta el pulido final de la Lección 04.

## Common Mistakes

- **Guardar en localStorage solo el texto de las tareas, sin el resto de las propiedades** (id, completada, prioridad), lo que hace que al recargar la página se pierda si una tarea estaba completada, o cuál era su prioridad. Recordar que hay que guardar el array completo con `JSON.stringify(tareas)`.
- **Leer `localStorage.getItem` directamente como valor inicial de `useState`**, en vez de pasar una función (`useState(() => ...)`). Esto genera una lectura innecesaria de `localStorage` en cada render, aunque el efecto visual no siempre sea evidente para los alumnos — vale la pena mostrarlo con un `console.log` dentro de la función de inicialización para que vean cuántas veces se ejecutaría cada forma.
- **Olvidar el array de dependencias en el useEffect de guardado**, o poner un array vacío `[]`, lo que hace que las tareas se guarden solo una vez (al montar) y nunca más se actualicen en localStorage.
- **Usar `useRef` para guardar el texto del input en vez de `useState`.** Es un error conceptual común: si el valor de `useRef` afecta lo que se renderiza (como el texto que se ve en el input), tiene que ser estado, no una ref. La ref acá solo sirve para llamar a `.focus()`, no para guardar el texto.
- **Aplicar `useMemo` a cualquier cálculo "porque sí"**, sin poder explicar qué se está evitando. Usarlo como oportunidad para reforzar que memoizar tiene sentido cuando el cálculo es costoso o el array de dependencias cambia poco, no como regla automática.

## Facilitation Tips

- Al mostrar la persistencia en localStorage, dejar que el grupo vea las DevTools con la pestaña de Application/Storage abierta — ver el JSON guardado ahí, en vivo, suele ser un momento de mucho impacto ("¡ahí están mis tareas guardadas como texto!").
- Ser explícitamente honestos sobre `useMemo`: no vender la optimización como necesaria en este proyecto. El objetivo pedagógico es que sepan reconocer el patrón y el criterio para usarlo, no que crean que siempre hace falta.
- Para `useRef`, conviene mostrar primero qué pasa **sin** el ref (el usuario tiene que hacer click en el input después de cada tarea agregada) antes de agregarlo, para que se sienta la mejora real de experiencia de usuario.
- Recordar explícitamente la diferencia entre `useState`, `useRef` y `useMemo` con una frase ancla simple: "estado es lo que se ve, ref es lo que tocás sin que se vea, memo es lo que no querés recalcular de más."

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional del contador por filtro con `useMemo` apenas terminan el Ejercicio 3.
- Pedirles que investiguen (con ayuda del docente si hace falta) qué pasaría si dos pestañas del navegador tienen la misma TODO List abierta a la vez — como disparador de curiosidad sobre los límites de `localStorage`, sin necesidad de resolverlo.

**Alumnos que se traban:**
- Si el `useEffect` de persistencia no cierra, aislarlo en un ejercicio mínimo aparte: un componente de prueba con un solo botón que guarda un número en localStorage y lo muestra, antes de aplicarlo al proyecto completo.
- Para `useRef`, si la sintaxis de `inputRef.current?.focus()` genera dudas por el operador `?.`, recordar que es el mismo optional chaining que ya vieron en JavaScript — `current` puede ser `null` antes de que el input se monte.
- Si el filtro en el contexto se siente complejo, permitir que primero lo implementen como estado local en `FiltrosTareas` y que `ListaDeTareas` filtre por su cuenta recibiendo el filtro por props, como paso intermedio antes de subirlo al contexto.

## Materials Needed

- [ ] Proyecto de la Lección 02 (núcleo funcional completo) como punto de partida.
- [ ] Starter code de los Ejercicios 1 y 2 con las piezas incompletas.
- [ ] Solución de referencia completa de `TareasProvider` con filtro y persistencia, `FiltrosTareas`, y `FormularioTarea` con el `<select>` de prioridad y `useRef`.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Navegador con DevTools accesibles para mostrar la pestaña de Application/Storage en vivo.

## Q&A Prep

- **"¿Por qué el contador de pendientes no cambia cuando cambio el filtro?"**
  Porque el contador siempre debería reflejar la cantidad real de tareas pendientes, sin importar qué esté viendo el usuario en pantalla en ese momento. Por eso usa `tareas` completo y no `tareasFiltradas`.

- **"¿Qué pasa si borro las tareas manualmente desde las DevTools (localStorage)?"**
  La próxima vez que carguen la página, `localStorage.getItem("tareas")` va a devolver `null`, y como definimos que en ese caso se use un array vacío, la aplicación arranca sin tareas, como si fuera la primera vez.

- **"¿localStorage sirve para guardar cualquier cosa, como objetos complejos?"**
  localStorage solo guarda texto. Por eso usamos `JSON.stringify` para convertir el array de tareas en texto antes de guardarlo, y `JSON.parse` para convertirlo de vuelta en un array de objetos al leerlo.

- **"¿Si no uso useMemo, mi código está mal?"**
  No. useMemo es una herramienta para casos puntuales donde un cálculo es costoso y se repite innecesariamente. En proyectos chicos como este, no usarlo no es un error — lo importante es que sepan reconocer cuándo podría hacer falta en un proyecto más grande.
