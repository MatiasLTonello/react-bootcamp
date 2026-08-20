# useContext aplicado a la TODO List — Presentation

## Slide 01 — Title Slide: useContext aplicado a la TODO List
**Content:**
- Módulo 06 — Estados Globales
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy trabajan directamente sobre el código del TP, no sobre ejemplos sueltos.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos ayer
**Content:**
- Patrón de tres pasos: createContext → Provider → useContext
- Practicado con contador, tema y carrito
- Hoy: aplicarlo al código real de la TODO List

**Visual note:** Ícono de flecha conectando "ejemplos de práctica" con "TP final".
**Talking points:** Preguntar si alguien ya intentó anticiparse y tocar el código del TP por su cuenta.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder crear un TareasContext propio y eliminar el prop drilling de tu TODO List."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema en nuestra propia app
**Content:**
- `App` tiene `tareas` y las funciones de agregar/completar/eliminar
- `FormularioTarea`, `ListaDeTareas`, `TarjetaTarea`, `Contador` las necesitan
- Algunas viajan por componentes intermedios que no las usan

**Visual note:** Diagrama del árbol real de la TODO List, resaltando en rojo las props "de paso".
**Talking points:** Pedir que identifiquen en su propio código cuáles de sus props son "de paso".
**Timing:** 3 min

---

## Slide 05 — Content Slide: Paso 1 — Qué viaja por el contexto
**Content:**
- `tareas`: array de tareas
- `agregarTarea`, `alternarCompletada`, `eliminarTarea`
- Todo agrupado en un mismo contexto, no uno por dato

**Visual note:** Lista simple con los 4 elementos.
**Talking points:** Remarcar por qué van agrupados: pertenecen conceptualmente juntos.
**Timing:** 2 min

---

## Slide 06 — Content Slide: Paso 2 — Crear el TareasContext
**Content:**
- `createContext<TareasContextType | undefined>(undefined)`
- Tipo `Tarea` y tipo `TareasContextType`
- Hook propio `useTareas()`

**Visual note:** Snippet de `TareasContext.tsx`.
**Talking points:** Mismo patrón que ayer, aplicado a un caso real.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Paso 3 — TareasProvider propio
**Content:**
- Componente que encapsula el `useState` y las 3 funciones
- También se muda acá la persistencia con `localStorage` del Módulo 05 (función inicializadora + `useEffect`)
- Recibe `children` y envuelve con `TareasContext.Provider`
- Toda la lógica de estado vive acá, no en `App`

**Visual note:** Snippet de `TareasProvider.tsx` completo.
**Talking points:** Explicar brevemente qué es `children` si no lo vieron antes con ese nombre. Remarcar que el `useEffect` de `localStorage` no es código nuevo, es el que ya tenían en `App` desde el Módulo 05.
**Timing:** 5 min

---

## Slide 08 — Content Slide: Paso 4 y 5 — Envolver y consumir
**Content:**
- `App` envuelve todo con `<TareasProvider>` y queda mucho más simple
- Cada componente usa `useTareas()` en vez de recibir props
- `TarjetaTarea` sigue recibiendo `tarea` como prop directa — eso no es prop drilling

**Visual note:** Snippet de `App.tsx`, `FormularioTarea.tsx` y `TarjetaTarea.tsx` lado a lado.
**Talking points:** Insistir en la distinción: Context saca las props "de paso", no todas las props.
**Timing:** 5 min

---

## Slide 09 — Demo Slide: Refactorizando la TODO List en vivo
**Content:**
1. Mostrar props "de paso" en el código actual del TP
2. Crear TareasContext y TareasProvider (moviendo también la persistencia con localStorage del Módulo 05)
3. Envolver App, sacar props componente por componente
4. Correr la app entre cada paso, confirmando que las tareas siguen persistiendo

**Visual note:** Código real de la TODO List (versión previa al refactor) en pantalla completa.
**Talking points:** Correr la app antes y después del refactor completo para mostrar que el comportamiento no cambió.
**Timing:** 15 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Migrar tu propia TODO List
**Content:**
- Aplicar los 5 pasos a tu propio código del TP
- Crear contexto, provider, envolver, reemplazar props, verificar
- Llevar también la persistencia con localStorage del Módulo 05 al Provider

**Visual note:** Badge púrpura "Integración".
**Talking points:** Recomendar hacerlo de a un componente por vez, probando en cada paso. Aclarar que el `useEffect` de localStorage no es nuevo — es el que ya tienen, y también se muda al Provider.
**Timing:** 25 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Función editarTarea
**Content:**
- Agregar `editarTarea(id, nuevoTexto)` al contexto
- Botón "Editar" en el componente TarjetaTarea

**Visual note:** Badge púrpura "Integración".
**Talking points:** Recordar el patrón de `map` que ya usaron en `alternarCompletada`.
**Timing:** 15 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Filtro de tareas
**Content:**
- Estado `filtro` y función `cambiarFiltro` en el contexto
- Componente `FiltrosTareas` con 3 botones
- Ningún componente intermedio recibe el filtro como prop

**Visual note:** Badge púrpura "Integración".
**Talking points:** Verificar en cada grupo que el filtrado se haga leyendo directamente del contexto, sin estado duplicado.
**Timing:** 15 min

---

## Slide 13 — Practice Slide: Desafío opcional — Sincronizar pestañas abiertas
**Content:**
- Escuchar el evento `storage` de `window` dentro de `TareasProvider`
- Actualizar `tareas` cuando otra pestaña modifica la clave `"tareas"`
- Recordar remover el listener en el cleanup del efecto

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que la persistencia con localStorage ya la tienen (viene del Módulo 05, migrada al Provider); este desafío suma sincronización entre pestañas como concepto nuevo.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Agrupar en un contexto los datos y funciones que pertenecen juntos
- Un TareasProvider propio encapsula el useState y la lógica de actualización
- Context saca las props "de paso", no todas las props
- Migrar de a un componente por vez, probando en cada paso
- La TODO List queda con una arquitectura más cercana a apps reales

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 15 — What's Next Slide: Qué sigue
**Content:**
- Context resolvió el prop drilling, pero tiene ceremonia y re-renderiza de más
- Mañana: Zustand, una alternativa más simple (no viene con React)
- En esa misma clase: elegir si migran su TODO List o se quedan con Context

**Visual note:** Logo/marca de cierre.
**Talking points:** Aclarar que la versión de Context que armaron hoy sigue siendo válida y va a ser la base de referencia del curso — Zustand es una alternativa, no un reemplazo obligatorio.
**Timing:** 2 min
