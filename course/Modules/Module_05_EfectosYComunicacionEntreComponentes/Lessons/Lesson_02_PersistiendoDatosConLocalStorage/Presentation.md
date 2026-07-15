# Persistiendo datos con localStorage — Presentation

## Slide 01 — Title Slide: Persistiendo datos con localStorage
**Content:**
- Módulo 05 — Efectos y Comunicación entre Componentes
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy la TODO List del TP deja de perder las tareas al recargar la página — un cambio muy visible para ellos.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- useEffect: sincronizar el componente con algo externo
- Array de dependencias: cuándo se re-ejecuta el efecto
- Cleanup: frenar lo que el efecto arrancó

**Visual note:** Ninguno.
**Talking points:** Hoy usamos exactamente esas tres ideas, pero aplicadas a un problema real del TP.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección tu TODO List va a guardar las tareas en localStorage y recuperarlas al recargar la página."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema — F5 y las tareas desaparecen
**Content:**
- El estado de useState vive solo en memoria del navegador
- Al recargar la página, React arranca desde cero
- Necesitamos algo que persista entre recargas: localStorage

**Visual note:** Captura o mockup mostrando la TODO List antes y después de un F5, con la lista vacía.
**Talking points:** Pedir que alguien pruebe esto ahora mismo en su propia TODO List para sentir el problema.
**Timing:** 3 min

---

## Slide 05 — Content Slide: localStorage solo guarda strings
**Content:**
- `JSON.stringify(tareas)` para guardar un array/objeto como texto
- `JSON.parse(texto)` para recuperarlo como array/objeto
- `localStorage.getItem` devuelve `null` si no hay nada guardado

**Visual note:** Snippet con las 4 líneas de guardar/leer.
**Talking points:** Recordarles que esto ya lo vieron en JS puro — hoy solo lo combinamos con React.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Guardar automáticamente con useEffect
**Content:**
- `useEffect(() => { localStorage.setItem(...) }, [tareas])`
- Cualquier cambio en `tareas` dispara el guardado, sin acordarnos a mano
- Misma idea de "sincronizar" de la clase pasada, aplicada al TP

**Visual note:** Snippet del useEffect de guardado.
**Talking points:** Conectar con la Lección 01: esto es exactamente el mismo patrón que actualizar `document.title`.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Leer al montar — useState con función inicializadora
**Content:**
- `useState(leerTareasGuardadas)` — se ejecuta una sola vez, al montar
- Evita el parpadeo de mostrar "lista vacía" antes de los datos reales
- Alternativa (con parpadeo): leer en un useEffect con array vacío

**Visual note:** Snippet de `leerTareasGuardadas` + `useState(leerTareasGuardadas)`.
**Talking points:** Remarcar la diferencia: pasar la función sin ejecutarla (sin paréntesis).
**Timing:** 5 min

---

## Slide 08 — Demo Slide: Persistiendo la TODO List real
**Content:**
1. Mostrar el bug del F5 en la TODO List del TP
2. Agregar `leerTareasGuardadas` + `useState` inicializador
3. Agregar el useEffect de guardado con `[tareas]`
4. Recargar la página y confirmar que persiste
5. Abrir DevTools → Application → Local Storage para ver el JSON guardado

**Visual note:** Código de la TODO List proyectado, con DevTools abiertas.
**Talking points:** Marcar y celebrar el momento en que recargan y las tareas siguen ahí — es el punto más satisfactorio de la clase.
**Timing:** 12 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Persistir un contador
**Content:**
- Starter: `Contador.tsx` con botón +1
- Guardá el valor en localStorage y recuperalo al recargar

**Visual note:** Badge verde "Fijación".
**Talking points:** Este ejercicio aísla el patrón antes de aplicarlo al TP, que es más grande.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Persistiendo la TODO List
**Content:**
- Sobre tu propio proyecto del TP: aplicá el patrón visto en la demo
- Verificá agregando, completando y eliminando tareas, y recargando

**Visual note:** Badge púrpura "Integración".
**Talking points:** Circular revisando la pestaña de Local Storage de cada alumno para confirmar que el formato es correcto.
**Timing:** 15 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Persistir una preferencia
**Content:**
- Agregá un filtro "Solo pendientes / Todas"
- Guardalo en localStorage con su propia clave, independiente de las tareas

**Visual note:** Badge púrpura "Integración".
**Talking points:** Reforzar que cada clave de localStorage es independiente — no hay que mezclar tareas y preferencias en la misma clave.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Desafío opcional — Vaciar todo
**Content:**
- Botón que borra todas las tareas del estado y de localStorage
- ¿Alcanza con `setTareas([])`? Probalo y confirmá mirando Local Storage

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** El objetivo es que descubran que `setTareas([])` sí dispara el useEffect y actualiza localStorage solo, sin pasos extra.
**Timing:** 8 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- El estado de useState se pierde al recargar la página
- localStorage guarda strings: JSON.stringify para guardar, JSON.parse para leer
- useEffect con [tareas] guarda automáticamente en cada cambio
- useState con función inicializadora lee los datos guardados sin parpadeo
- La TODO List ya se comporta como una app real

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 14 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — Prop drilling: el dolor de pasar props
- Un problema nuevo que aparece cuando la TODO List crece en componentes

**Visual note:** Logo/marca de cierre.
**Talking points:** Anticipar que van a "sufrir" un poco el problema antes de resolverlo con useContext en el Módulo 06.
**Timing:** 1 min
