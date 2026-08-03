# Construyendo el núcleo de la TODO List — Teacher Guide

## Lesson Summary
Esta es la lección donde el proyecto pasa de ser un esqueleto a ser una aplicación que responde de verdad. Se implementa el contexto central de tareas (con sus tres operaciones: agregar, completar y eliminar), el formulario controlado que lo alimenta, y los componentes que lo consumen (`ListaDeTareas`, `TarjetaTarea`, `Contador`). Es una lección técnicamente densa porque integra estado, contexto, formularios y renderizado condicional de listas en simultáneo, así que el tiempo de práctica guiada es el más largo de todo el módulo. El resultado esperado es una TODO List funcional de punta a punta, aunque todavía sin filtros ni persistencia — eso llega en la Lección 03.

## Common Mistakes

- **Mutar el array de tareas directamente**, por ejemplo con `tareas.push(nuevaTarea)` en vez de `setTareas(prev => [...prev, nuevaTarea])`. Es el error más común y el más importante de corregir, porque puede "funcionar" a veces pero rompe la detección de cambios de React de forma silenciosa.
- **Olvidar la prop `key` en el `map` de `ListaDeTareas`**, o usar el índice del array como `key` en vez del `id` de la tarea — esto genera bugs sutiles al eliminar o reordenar tareas. Repasar por qué `id` es mejor que el índice.
- **Llamar a `useTareas()` fuera de un componente envuelto por `TareasProvider`**, lo que dispara el error controlado que armamos a propósito ("useTareas debe usarse dentro de un TareasProvider"). Usarlo como oportunidad para explicar por qué ese chequeo es útil, no un error molesto.
- **No validar el texto vacío en el formulario**, permitiendo crear tareas sin contenido. Suele pasar desapercibido hasta que alguien aprieta "Agregar" sin escribir nada.
- **Confundir el estado local del input con el estado global de tareas** — algunos alumnos intentan guardar el texto de la tarea directamente en el contexto mientras se escribe, en vez de mantenerlo local en `FormularioTarea` hasta confirmar.

## Facilitation Tips

- Antes de escribir código, pedir a alguien que explique en voz alta por qué `alternarCompletada` necesita un `map` y no un `find` — ayuda a consolidar la diferencia entre "buscar un elemento" y "generar un array nuevo con un elemento modificado".
- Ir probando cada pieza en el navegador inmediatamente después de implementarla, no esperar a tener todo listo para probar por primera vez. Esto ayuda a ubicar errores rápido y a que la clase se sienta con progreso constante.
- Cuando se implemente `Contador`, hacer una pausa y remarcar explícitamente que nadie llamó a ninguna función para "avisarle" al contador que algo cambió — es la prueba concreta y tangible de la idea declarativa que vieron el primer día del curso. Vale la pena conectar esto con la Lección 01 del Módulo 01.
- El Ejercicio 3 (integración completa) es largo — conviene dar señales de tiempo intermedias ("en 10 minutos deberían tener el formulario funcionando") para que el grupo no se quede atascado en una sola pieza.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional de edición de tareas apenas terminan el Ejercicio 3.
- Pedirles que agreguen una pequeña animación o transición CSS al tachar una tarea completada, como forma de aplicar CSS ya conocido sobre el nuevo comportamiento.

**Alumnos que se traban:**
- Si `TareasProvider` genera confusión, mostrar primero una versión mínima con una sola función (`agregarTarea`) funcionando de punta a punta, y recién después sumar `alternarCompletada` y `eliminarTarea`.
- Para quienes se traben con el `map` de `alternarCompletada`, proponer primero resolverlo con un `for` tradicional que arme un array nuevo, y después traducirlo a `map` — a veces el paso intermedio ayuda a visualizarlo.
- Si el error de contexto ("useTareas debe usarse dentro de un TareasProvider") aparece y genera pánico, usarlo como demo rápida en el pizarrón de por qué el `Provider` tiene que envolver a todos los componentes que lo usan.

## Materials Needed

- [ ] Proyecto de la Lección 01 (con esqueletos vacíos) como punto de partida de cada alumno.
- [ ] Starter code de los Ejercicios 1 y 2 con las funciones incompletas.
- [ ] Solución de referencia completa del `TareasProvider`, `FormularioTarea`, `ListaDeTareas`, `TarjetaTarea` y `Contador`, para comparar al final.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Consola del navegador disponible para debugging en vivo durante la demo.

## Q&A Prep

- **"¿Por qué usamos `Date.now()` para el id en vez de, por ejemplo, `crypto.randomUUID()`?"**
  Los dos funcionan para este proyecto. Usamos `Date.now()` (que devuelve un `number`, el timestamp actual en milisegundos) para mantener la misma convención que ya vieron en los Módulos 05 y 06 al practicar con la TODO List. `crypto.randomUUID()` genera un string único con menos probabilidad de colisión, y es una alternativa válida en proyectos donde se crean muchos elementos por segundo — pero para nuestra TODO List, con un usuario agregando tareas de a una, `Date.now()` alcanza de sobra.

- **"¿Por qué no puedo simplemente hacer `tareas.push(...)` y listo?"**
  Porque React necesita detectar que el array cambió para volver a renderizar. Si mutás el array existente, la referencia sigue siendo la misma y React puede no notar el cambio. Crear un array nuevo con spread, `map` o `filter` es lo que garantiza que React se entere.

- **"¿El custom hook `useTareas` es obligatorio, no podría usar `useContext(TareasContext)` directo en cada componente?"**
  Técnicamente sí se podría, pero tendrían que importar `TareasContext` en cada componente y repetir el chequeo de `undefined`. El custom hook centraliza esa lógica en un solo lugar — es exactamente la ventaja de los custom hooks que vieron en el Módulo 07.

- **"¿Por qué el contador no necesita su propio estado?"**
  Porque se puede calcular directamente a partir de la lista de tareas cada vez que el componente se renderiza. Si guardáramos el contador en un estado aparte, tendríamos que acordarnos de actualizarlo manualmente cada vez — y ese es justo el problema que React vino a resolver.
