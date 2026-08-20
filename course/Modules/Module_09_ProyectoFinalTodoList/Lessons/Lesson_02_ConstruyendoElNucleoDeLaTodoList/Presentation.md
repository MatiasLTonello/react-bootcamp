# Construyendo el núcleo de la TODO List — Presentation

## Slide 01 — Title Slide: Construyendo el núcleo de la TODO List
**Content:**
- Módulo 09 — Proyecto Final: TODO List
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Hoy las casillas vacías de la lección anterior empiezan a funcionar de verdad.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que dejamos listo la clase pasada
**Content:**
- Requisitos funcionales definidos
- Árbol de componentes con esqueletos vacíos
- Estructura inicial del proyecto ya lista

**Visual note:** Miniatura del árbol de componentes de la Lección 01.
**Talking points:** Hoy llenamos esas casillas con lógica real, empezando por el contexto.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder agregar, completar y eliminar tareas de punta a punta en tu TODO List."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El estado central en el contexto
**Content:**
```tsx
const [tareas, setTareas] = useState<Tarea[]>([]);
```
- Vive en `TareasProvider`, no en un componente puntual
- Se expone a través de un custom hook: `useTareas()`

**Visual note:** Diagrama del contexto irradiando hacia varios componentes hijos.
**Talking points:** Conectar con el Módulo 07: esto es un custom hook aplicado en un caso real.
**Timing:** 4 min

---

## Slide 05 — Content Slide: Agregar, completar y eliminar sin mutar
**Content:**
```tsx
setTareas(prev => [...prev, nuevaTarea]);        // agregar (id: Date.now())
setTareas(prev => prev.map(t =>
  t.id === id ? { ...t, completada: !t.completada } : t
));                                                // completar
setTareas(prev => prev.filter(t => t.id !== id)); // eliminar
```

**Visual note:** Snippet de código con las tres funciones lado a lado.
**Talking points:** Remarcar: ninguna mutación directa, siempre se devuelve un array nuevo.
**Timing:** 5 min

---

## Slide 06 — Content Slide: El formulario controlado
**Content:**
- Estado local: el texto en edición
- Al confirmar: valida que no esté vacío, llama a `agregarTarea`, limpia el input

**Visual note:** Snippet de `FormularioTarea` completo.
**Talking points:** Es el mismo patrón del Módulo 04 — el input nunca tiene memoria propia.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Lista, tarea y contador
**Content:**
- `ListaDeTareas`: si no hay tareas, muestra mensaje; si hay, mapea con `key`
- `TarjetaTarea`: checkbox, texto tachado si está completada, etiqueta de prioridad, botón eliminar
- `Contador`: se recalcula solo, nadie lo actualiza a mano

**Visual note:** Tres columnas, un snippet corto por componente.
**Talking points:** El contador es la prueba viva de la idea declarativa de la Lección 01 del curso.
**Timing:** 5 min

---

## Slide 08 — Demo Slide: Integrando todo en vivo
**Content:**
1. Implementar `TareasProvider` completo
2. Implementar `FormularioTarea`
3. Implementar `ListaDeTareas` y `TarjetaTarea`
4. Implementar `Contador`
5. Commit: "feat: agregar, completar y eliminar tareas con contexto"

**Visual note:** Editor de código + navegador lado a lado, mostrando la app funcionando en vivo.
**Talking points:** Ir probando en el navegador después de cada paso, no solo al final.
**Timing:** 18 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Completar `alternarCompletada`
**Content:**
- Starter code con la función incompleta
- Completá el `map` siguiendo el patrón visto

**Visual note:** Badge verde "Fijación".
**Talking points:** Verificar que devuelvan un array nuevo, no que modifiquen el original.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Validar texto vacío
**Content:**
- Starter code de `FormularioTarea` sin validación
- Agregá la validación de texto vacío o solo espacios

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar `trim()` para detectar espacios en blanco.
**Timing:** 6 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Tu propia integración completa
**Content:**
- Implementá los 5 componentes en tu propio proyecto
- Probá: agregar, completar, eliminar, revisar el contador
- Hacé un commit cuando funcione

**Visual note:** Badge púrpura "Integración".
**Talking points:** Circular activamente — este es el ejercicio más largo y más importante de la lección.
**Timing:** 30 min

---

## Slide 12 — Practice Slide: Desafío opcional — Editar una tarea
**Content:**
- Función `editarTarea(id, nuevoTexto)` en el contexto
- Doble click sobre el texto → input editable

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que no hay que resolverlo con `useRef` necesariamente — puede ser con `useState` simple.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- El estado central vive en el contexto, expuesto con un custom hook
- Las funciones de actualización nunca mutan el array anterior
- El formulario mantiene su propio estado local hasta confirmar
- Componentes como el contador se recalculan solos, sin actualización manual
- Integrar varias piezas exige el mismo patrón que ya conocen, aplicado en conjunto

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 2 min

---

## Slide 14 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — Integrando contexto y hooks avanzados
- Filtros, persistencia en localStorage, useRef y useMemo

**Visual note:** Logo/marca de cierre.
**Talking points:** El núcleo de hoy queda estable — ahora se le suma funcionalidad encima.
**Timing:** 1 min
