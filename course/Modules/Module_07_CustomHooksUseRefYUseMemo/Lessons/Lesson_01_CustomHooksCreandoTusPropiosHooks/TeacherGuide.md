# Custom Hooks: creando tus propios hooks — Teacher Guide

## Lesson Summary
Esta lección le da nombre y estructura a algo que los alumnos ya intuyen: que repetir el mismo `useState` o `useEffect` en varios componentes es incómodo. La idea central es que un custom hook no es una herramienta nueva de React, sino una función común de JavaScript que agrupa lógica de hooks para reutilizarla. Se trabaja con dos ejemplos progresivos —`useToggle` (simple) y `useLocalStorage` (ya visto antes como `useEffect` suelto, ahora empaquetado)— para que el salto conceptual sea chico. El éxito de la lección se mide en si los alumnos logran mirar un componente y preguntarse "¿esta lógica se repite en otro lado? ¿la saco a un hook propio?".

## Common Mistakes

- **Pensar que un custom hook necesita sintaxis especial de React.** Muchos van a esperar un `createHook()` o algo similar. Insistir en que es una función de JavaScript común, con una sola convención de nombre (`use...`).
- **Olvidar el prefijo `use` en el nombre de la función.** Si el nombre no empieza con `use`, React no puede aplicar las reglas de hooks correctamente y algunos linters no lo van a detectar como hook. Remarcarlo como una regla no negociable.
- **Llamar al custom hook (o a los hooks internos) dentro de un condicional.** Es un error común replicar el mismo problema que ya vieron con `useState`/`useEffect`, ahora dentro del cuerpo del custom hook.
- **En el Ejercicio 2, perder el valor inicial al reiniciar.** Es frecuente que guarden `valorInicial` como si fuera parte del estado mutable, o que lo hardcodeen en `0`. Preguntar: "si alguien llama `useContador(5)`, ¿reiniciar debería volver a 5 o a 0?".
- **Sobre-extraer lógica que se usa una sola vez.** Algunos van a querer convertir cada `useState` en un hook propio "porque se puede". Recordarles el criterio de la Slide 07: extraer solo cuando se repite o cuando aporta claridad.

## Facilitation Tips

- Arrancar siempre mostrando el dolor de la duplicación (Slide 04) antes de dar la definición formal — igual que en la Lección 01 del Módulo 01, la definición sola es abstracta sin el problema que la motiva.
- En la demo, hacer explícito el paso de "cortar y pegar" la lógica del componente hacia la función nueva, para que se vea que es un refactor mecánico, no magia.
- Para `useLocalStorage`, no repetir la explicación completa del `useEffect` del Módulo 05 — apoyarse en que ya lo vieron y enfocar la novedad en el empaquetado, no en la lógica de persistencia en sí.
- El Ejercicio 3 (`SelectorDeTema`) suele generar curiosidad por hacer que el tema realmente cambie los estilos — está bien dejarlo como una mejora opcional para quienes terminen rápido, pero aclarar que no es parte de la consigna.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (`useArray`) en cuanto terminen el Ejercicio 3.
- Proponerles adaptar `useArray` para que también acepte una función de comparación al `quitar` (por ejemplo, quitar por `id` en vez de por índice), como puente hacia el manejo real de tareas en la TODO List.

**Alumnos que se traban:**
- Si `useToggle` no cierra, hacerlos escribir primero la versión "a mano" con `useState` dentro del componente, y recién después mover ese mismo código, sin cambiarlo, a una función aparte.
- Para el Ejercicio 2, si se traban con el `reiniciar`, sugerir que hagan un console.log de `valorInicial` en cada render para que vean si ese valor se mantiene constante o no.
- Permitir que el Ejercicio 3 se resuelva usando directamente `useState` + `useEffect` "a mano" (sin extraer el hook) si el tiempo no da, y dejar `useLocalStorage` como algo para retomar en la práctica autoguiada.

## Materials Needed

- [ ] Código starter de `PanelFiltros` y `FormularioTarea` para la demo en vivo.
- [ ] Código starter de `TarjetaInfo` para el Ejercicio 1.
- [ ] Enunciado y esqueleto de `useContador` para el Ejercicio 2.
- [ ] Código de referencia de `useLocalStorage` (puede ser el mismo del Módulo 05 o una versión ya empaquetada) para el Ejercicio 3.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Acceso al código actual de la TODO List de cada alumno, por si llegan al desafío opcional de `useArray`.

## Q&A Prep

- **"¿Un custom hook es lo mismo que una función normal?"**
  Es una función normal de JavaScript. La única diferencia es que, por convención, empieza con `use` y puede llamar a otros hooks (`useState`, `useEffect`, etc.) por dentro — algo que una función común no podría hacer de forma segura fuera de un componente.

- **"¿Puedo tener un custom hook adentro de otro custom hook?"**
  Sí, es perfectamente válido. Es habitual que un custom hook más complejo use por dentro uno o más custom hooks más simples.

- **"¿Por qué tiene que empezar con `use`? ¿Qué pasa si no le pongo ese prefijo?"**
  Técnicamente el código puede funcionar, pero React y las herramientas de análisis de código (linters) usan ese prefijo para saber que ahí adentro hay hooks y aplicar sus reglas de validación. Sin el prefijo, se pierden esas verificaciones y es más fácil cometer errores sin darse cuenta.

- **"¿Tengo que crear un custom hook para cada `useState` que uso?"**
  No. Si la lógica se usa en un solo lugar y es corta, no aporta nada extraerla. Los custom hooks brillan cuando hay repetición o cuando ayudan a que el componente se lea mejor.
