# useMemo: evitando cálculos innecesarios — Presentation

## Slide 01 — Title Slide: useMemo: evitando cálculos innecesarios
**Content:**
- Módulo 07 — Custom Hooks, useRef y useMemo
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Última lección del módulo — cierra el trío custom hooks / useRef / useMemo.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Custom hooks para reutilizar lógica de estado
- useRef para acceder al DOM y guardar valores sin re-render
- useEffect ya conocido: función + array de dependencias

**Visual note:** Ninguno.
**Talking points:** Adelantar que useMemo comparte forma con useEffect, pero no propósito.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder evitar que un cálculo costoso se repita sin necesidad en cada render."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema — recalcular de más
**Content:**
- Buscador en la TODO List: filtramos la lista en cada render
- Si el componente se re-renderiza por otro motivo (ej: abrir un menú), el filtrado se repite igual
- Con listas chicas no se nota, con listas grandes sí

**Visual note:** Diagrama simple: render → filtrado se ejecuta, aunque solo cambió "menuAbierto".
**Talking points:** Conectar con algo cotidiano: repetir una cuenta que ya hiciste, solo porque alguien te preguntó de nuevo.
**Timing:** 3 min

---

## Slide 05 — Content Slide: Código sin useMemo
**Content:**
- `ListaDeTareas` con `tareas.filter(...)` directo en el cuerpo del componente
- Se re-ejecuta en cada render, sin importar qué cambió

**Visual note:** Snippet de código completo, resaltando la línea del `.filter()`.
**Talking points:** Preguntar: "¿en qué casos este código se re-ejecuta sin necesidad?"
**Timing:** 3 min

---

## Slide 06 — Content Slide: useMemo al rescate
**Content:**
- `useMemo(() => calculo, [dependencias])`
- Guarda el resultado y solo recalcula si cambian las dependencias
- Se parece a useEffect en forma, pero devuelve un valor en vez de ejecutar un efecto

**Visual note:** Snippet de código con `useMemo` aplicado, resaltando el array de dependencias.
**Talking points:** Frase ancla: "useEffect hace algo, useMemo calcula algo."
**Timing:** 5 min

---

## Slide 07 — Content Slide: ¿Cuándo conviene usarlo?
**Content:**
- Cuando el cálculo es realmente costoso (listas grandes, operaciones repetidas)
- Cuando el componente se re-renderiza seguido por otros motivos
- No hace falta envolver todo — para cálculos simples, no aporta nada

**Visual note:** Ninguno.
**Talking points:** Bajar la ansiedad de "tengo que usarlo siempre" — es una herramienta puntual, no una regla general.
**Timing:** 3 min

---

## Slide 08 — Demo Slide: Viendo el recálculo en la consola
**Content:**
1. Agregar console.log dentro del filtrado, sin useMemo
2. Abrir/cerrar un menú no relacionado y ver que el log aparece igual
3. Envolver en useMemo y repetir — el log ya no aparece
4. Cambiar el texto de búsqueda — el log vuelve a aparecer

**Visual note:** Editor de código en vivo + consola del navegador abierta.
**Talking points:** El paso 4 es clave: useMemo no evita el cálculo para siempre, solo cuando no hace falta.
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Memoizar un cálculo simple
**Content:**
- `ResumenTareas` recalcula "pendientes" cada vez que cambia el tema
- Agregá un console.log, comprobalo, y aplicá useMemo con la dependencia correcta

**Visual note:** Badge verde "Fijación". Starter code disponible.
**Talking points:** Insistir en comprobar el problema con el log antes de aplicar la solución.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Filtrando productos
**Content:**
- Lista de productos filtrada por categoría con useMemo
- Comprobar con un estado no relacionado que el filtrado no se repite de más

**Visual note:** Badge verde "Fijación".
**Talking points:** Circular para chequear que el array de dependencias esté completo.
**Timing:** 10 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Búsqueda y orden en la TODO List
**Content:**
- Combinar filtro por texto y orden (pendientes primero) con useMemo
- Incluir todas las dependencias necesarias

**Visual note:** Badge púrpura "Integración".
**Talking points:** Pista: si el resultado no se actualiza, revisar primero las dependencias.
**Timing:** 12 min

---

## Slide 12 — Practice Slide: Desafío opcional — Midiendo la diferencia
**Content:**
- Función costosa (primos o Fibonacci) con y sin useMemo
- Medir con console.time / console.timeEnd

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Solo para quienes terminaron antes — el objetivo es ver números reales, no solo teoría.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- useMemo(funcion, dependencias) guarda un resultado y lo reutiliza si no cambiaron las dependencias
- Útil para cálculos costosos que se repiten sin necesidad
- Comparte forma con useEffect, pero calcula un valor en vez de ejecutar un efecto
- No hace falta usarlo en todos los cálculos, solo en los pesados
- El objetivo es reconocer el patrón, no dominar optimización avanzada

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 14 — What's Next Slide: Cierre del módulo
**Content:**
- Módulo 08 — Ecosistema y Buenas Prácticas
- Panorama del ecosistema de React y buenas prácticas para pulir la TODO List

**Visual note:** Logo/marca de cierre.
**Talking points:** Recapitular brevemente todo el módulo: custom hooks, useRef, useMemo — ya tienen todas las herramientas para el TP final.
**Timing:** 1 min
