# Zustand: una alternativa a Context — Presentation

## Slide 01 — Title Slide: Zustand: una alternativa a Context
**Content:**
- Módulo 06 — Estados Globales
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy conocen Zustand con un ejemplo liviano y después lo aplican directamente a la TODO List del TP — todo en el mismo día.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos ayer
**Content:**
- TareasContext + TareasProvider + useTareas() eliminaron el prop drilling
- Es una arquitectura válida, sigue siendo la base de referencia del curso
- Hoy: dos costos ocultos de Context, una alternativa, y la aplicamos al TP

**Visual note:** Ícono de flecha conectando "Context ayer" con "alternativa hoy".
**Talking points:** Preguntar si alguien notó que su app se re-renderiza "de más" al usar Context.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder crear un store de Zustand con selectors y migrar tu TODO List a esa versión."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Una decisión, no una obligación
**Content:**
- La versión de Context (Lección 02) sigue siendo válida
- El Módulo 09 (TP final) va a seguir usando Context como referencia escrita
- Por eso hoy trabajamos sobre una COPIA del proyecto — el original no se toca

**Visual note:** Dos cajas lado a lado, "Context (original, intacto)" y "Zustand (copia, hoy)", ambas con un check verde.
**Talking points:** Insistir en este punto antes de tocar código — es el mensaje más importante de la clase.
**Timing:** 2 min

---

## Slide 05 — Content Slide: El costo oculto de Context
**Content:**
- Ceremonia: contexto + Provider + hook propio, solo para "cablear" el patrón
- Un `TemaContext` con `{ tema, idioma }`: cambiar idioma re-renderiza también a quien solo lee tema
- useContext entrega el valor completo, sin distinguir qué le importa a cada componente

**Visual note:** Diagrama simple: un objeto `{ tema, idioma }` con flechas hacia dos componentes, ambos resaltados en rojo al cambiar cualquiera de los dos campos.
**Talking points:** Conectar con el ejemplo de tema de la Lección 01.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Qué es Zustand y create()
**Content:**
- Librería externa (no viene con React): `npm install zustand`
- `create()` devuelve directamente un hook — sin createContext ni Provider
- `set` actualiza el estado, parecido al actualizador funcional de useState

**Visual note:** Snippet de `contadorStore.ts`.
**Talking points:** Comparar con cuántos archivos/pasos hacía falta para lo mismo con Context.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Selectors — la pieza clave
**Content:**
- `useContadorStore((estado) => estado.contador)`: el selector dice qué parte importa
- El componente solo se re-renderiza si cambia lo que el selector devuelve
- Context no tiene esto: siempre entrega el valor completo

**Visual note:** Comparación lado a lado: `useTareas()` (todo el valor) vs. `useContadorStore(selector)` (solo un campo).
**Talking points:** Este es el concepto que la demo del Tramo 1 muestra en vivo con la consola.
**Timing:** 3 min

---

## Slide 08 — Demo Slide: Tramo 1 — Granularidad con la consola
**Content:**
1. Store con dos campos sin relación: contador y nombreUsuario
2. Dos componentes, cada uno con console.log al renderizar
3. Incrementar el contador → solo loguea un componente; cambiar el nombre → solo el otro

**Visual note:** Consola del navegador en pantalla completa.
**Talking points:** Contrastar en voz alta: "si esto fuera Context, los dos hubieran logueado siempre".
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — El contador con Zustand
**Content:**
- Recrear el contador de la Lección 01, pero con Zustand
- Instalar zustand, crear el store, un componente con selector

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar el mismo ejemplo de ayer para que el contraste de código sea directo.
**Timing:** 12 min

---

## Slide 10 — Content Slide: Aplicándolo a la TODO List — Paso 0, 1 y 2
**Content:**
- Paso 0 (obligatorio): duplicar la carpeta del proyecto — todo lo que sigue va sobre la copia
- Paso 1: mover tareas + las 3 funciones a un store con create()
- Paso 2: persist reemplaza la función inicializadora + useEffect de localStorage

**Visual note:** Snippet de `tareasStore.ts` con persist; ícono de dos carpetas (original + copia) antes del snippet.
**Talking points:** No avanzar sin confirmar que todos tienen la copia hecha. Pedir que comparen mentalmente esta función con la de su TareasProvider — deberían ser casi idénticas.
**Timing:** 5 min

---

## Slide 11 — Content Slide: Aplicándolo a la TODO List — Pasos 3, 4 y 5
**Content:**
- Paso 3: cada useTareas() se reemplaza por useTareasStore(selector)
- Paso 4: se borran TareasContext.tsx y TareasProvider.tsx, App ya no envuelve nada
- Paso 5: verificar que el comportamiento visual quede exactamente igual

**Visual note:** Snippet de `App.tsx` antes/después.
**Talking points:** TarjetaTarea sigue recibiendo tarea como prop directa — eso no cambia.
**Timing:** 5 min

---

## Slide 12 — Demo Slide: Tramo 2 — Migrando la TODO List en vivo
**Content:**
1. Partir del código de la Lección 02 (Context) y duplicar la carpeta primero
2. Crear tareasStore.ts con create() + persist
3. Reemplazar useTareas() componente por componente
4. Borrar Context/Provider, correr y confirmar comportamiento idéntico

**Visual note:** Código real de la TODO List (versión Context) en pantalla completa al arrancar.
**Talking points:** Contar cuántos archivos/líneas ocupaba la versión Context vs. la de Zustand al cerrar.
**Timing:** 15 min

---

## Slide 13 — Practice Slide: Ejercicio 2 — Migrar una copia de tu TODO List
**Content:**
- El ejercicio central del día: nuevo y separado del TP
- Paso 0 obligatorio: duplicar la carpeta, trabajar solo sobre la copia
- Al final: dos carpetas funcionando en paralelo, Context intacto + Zustand nuevo

**Visual note:** Badge púrpura "Integración".
**Talking points:** Confirmar con todo el grupo que la copia está hecha antes de dejarlos avanzar. Recomendar migrar de a una función por vez, probando en cada paso.
**Timing:** 40 min

---

## Slide 14 — Practice Slide: Ejercicio 3 — Cuantificar el ahorro de código
**Content:**
- Contar líneas de TareasContext.tsx + TareasProvider.tsx (original) vs. tareasStore.ts (copia)
- Compartir y comparar con un compañero

**Visual note:** Badge púrpura "Integración".
**Talking points:** Usar como pie para la puesta en común final.
**Timing:** 8 min

---

## Slide 15 — Practice Slide: Desafío opcional — Medir la diferencia
**Content:**
- Mismo ejemplo (tema + idioma) armado con Context y con Zustand
- console.log en un componente que solo lee tema
- Confirmar con la consola: Context re-renderiza siempre, Zustand no

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Solo para quienes terminen todo lo anterior.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 16 — Summary Slide: Ideas clave
**Content:**
- Zustand es una librería externa, alternativa a Context, con menos ceremonia
- create() + selectors: sin Provider, y cada componente re-renderiza solo si le corresponde
- persist reemplaza el useEffect manual de localStorage
- Migrar entre Context y Zustand es mecánico: la lógica de negocio no cambia
- Se hizo sobre una copia: el original con Context quedó intacto
- Elegí con cuál de las dos carpetas seguís para el TP

**Visual note:** Ícono de check por bullet.
**Talking points:** Pedir que cada alumno diga con qué versión decidió seguir.
**Timing:** 3 min

---

## Slide 17 — What's Next Slide: Próximo módulo
**Content:**
- Módulo 07 — Custom Hooks, useRef y useMemo
- Aplica igual sin importar si elegiste Context o Zustand

**Visual note:** Logo/marca de cierre.
**Talking points:** Anticipar que la TODO List sigue creciendo con estas herramientas nuevas.
**Timing:** 1 min
