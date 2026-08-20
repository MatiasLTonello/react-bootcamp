# Renderizado de listas — Presentation

## Slide 01 — Title Slide: Renderizado de listas
**Content:**
- Módulo 03 — Estado e Interactividad
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy la TODO List deja de tener tareas "escritas a mano" y empieza a comportarse como una app real.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya tenemos
**Content:**
- `useState` + eventos → interactividad (Lección 01)
- Renderizado condicional → mostrar/ocultar según el estado (Lección 02)
- Falta: generar las tarjetas automáticamente en vez de escribirlas una por una

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder guardar un array en estado y generar un componente por cada elemento con `.map()`, agregando y eliminando correctamente."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Timing:** 1 min

---

## Slide 04 — Content Slide: Un array como estado
**Content:**
- `useState<Tarea[]>([...])`
- `interface Tarea { id, texto, prioridad, completada }`
- Cada tarea necesita un `id` único

**Visual note:** Snippet del `interface Tarea` y el `useState` inicial.
**Timing:** 4 min

---

## Slide 05 — Content Slide: Generando componentes con `.map()`
**Content:**
- `tareas.map((tarea) => <TarjetaTarea key={tarea.id} ... />)`
- El resultado de `.map()` es un array de JSX — React lo dibuja igual que uno solo

**Visual note:** Snippet completo del `.map()` dentro de `ListaDeTareas`.
**Timing:** 4 min

---

## Slide 06 — Content Slide: La prop `key`
**Content:**
- Cada elemento de una lista necesita una `key` única y estable
- Usar el `id` de los datos, no el índice de posición
- Sin `key`, o con índice, pueden aparecer bugs sutiles al eliminar/reordenar

**Visual note:** Consola de navegador mostrando el warning de "unique key prop".
**Timing:** 5 min

---

## Slide 07 — Content Slide: Agregar sin mutar — spread
**Content:**
- ❌ `tareas.push(nuevaTarea)` — muta el array, React no se entera
- ✅ `setTareas([...tareas, nuevaTarea])` — array nuevo
- Por ahora: texto autogenerado (`Tarea nueva #N`), inputs reales vienen en el Módulo 04

**Visual note:** Snippet de `agregarTarea` con spread.
**Timing:** 5 min

---

## Slide 08 — Content Slide: Eliminar con `.filter()` y actualizar con `.map()`
**Content:**
- `setTareas(tareas.filter((t) => t.id !== id))` — elimina un elemento
- `setTareas(tareas.map((t) => t.id === id ? {...t, completada: !t.completada} : t))` — actualiza uno solo
- Spread de objetos (`{...tarea, ...}`) para copiar y sobrescribir solo lo necesario

**Visual note:** Dos snippets lado a lado: `eliminarTarea` y `alternarCompletada`.
**Timing:** 6 min

---

## Slide 09 — Demo Slide: TODO List dinámica en vivo
**Content:**
1. Migrar las 3 tareas fijas a un array en estado con `interface Tarea`
2. Generar tarjetas con `.map()` y `key={tarea.id}`
3. Sacar el `key` a propósito y mostrar el warning
4. Botón "Agregar tarea" con spread
5. Botón "Eliminar" con `.filter()`
6. Ver el mensaje de "lista vacía" aparecer al eliminar todo

**Visual note:** Editor + navegador visibles a la vez.
**Talking points:** Este es el cierre del módulo — remarcar que las tres lecciones se juntan en un solo resultado funcionando.
**Timing:** 15 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Lista de nombres
**Content:**
- Estado `nombres: string[]`
- `.map()` para generar `<li>` dentro de un `<ul>`
- No olvidar el `key`

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Agregar y eliminar nombres
**Content:**
- Botón "Agregar nombre" con spread
- Botón "Eliminar" por nombre con `.filter()`

**Visual note:** Badge verde "Fijación".
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — TODO List dinámica completa
**Content:**
- Array de `Tarea` en estado, generado con `.map()` y `key={tarea.id}`
- Botón "Agregar tarea", botón "Eliminar" por tarjeta, completar actualizando el array
- Mensaje de "¡No tenés tareas!" cuando el array está vacío

**Visual note:** Badge púrpura "Integración".
**Timing:** 18 min

---

## Slide 13 — Practice Slide: Desafío opcional — Filtro de tareas
**Content:**
- Botones "Todas" / "Pendientes" / "Completadas"
- Estado `filtro` + `.filter()` adicional antes del `.map()`

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 12 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Un array se guarda directamente en `useState`, y `.map()` genera un componente por elemento
- Cada elemento necesita `key` única y estable (id, no índice)
- Nunca mutar el array de estado: spread para agregar, `.filter()` para eliminar, `.map()` para actualizar
- La TODO List ya agrega, elimina y completa tareas de verdad
- Estado + eventos + condicionales + listas, todo trabajando junto

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 15 — What's Next Slide: Cierre del Módulo 03
**Content:**
- Fin del Módulo 03 — Estado e Interactividad
- Módulo 04 — Formularios: inputs controlados para escribir el texto de cada tarea

**Visual note:** Logo/marca de cierre.
**Talking points:** Conectar con el texto autogenerado de hoy — el próximo módulo resuelve exactamente esa limitación.
**Timing:** 1 min
