# ¿Qué problema resuelve React? — Presentation

## Slide 01 — Title Slide: ¿Qué problema resuelve React?
**Content:**
- Módulo 01 — Bienvenida a React
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Dar la bienvenida al primer día de React. Aclarar que hoy no se escribe código de React todavía — es la lección de "por qué existe".
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Manipular el DOM: `querySelector`, `createElement`, `addEventListener`
- Actualizar la pantalla "a mano" cuando pasa algo (click, submit, etc.)
- Trabajar con datos: arrays, objetos, fetch, async/await

**Visual note:** Ninguno.
**Talking points:** Recordarles que todo lo de hoy se apoya en JS puro que ya manejan — no es magia nueva, es una forma distinta de organizar lo que ya saben hacer.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder explicar qué problema resuelve React y reconocer componentes en cualquier interfaz."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El escenario — una TODO List que crece
**Content:**
- Empezamos simple: agregar tarea → aparece en la lista
- Le sumamos: contador de pendientes, mensaje de "lista vacía", tachado al completar
- Cada funcionalidad nueva = un lugar más para acordarse de actualizar

**Visual note:** Diagrama simple mostrando la TODO List con las 3 piezas (lista, contador, mensaje vacío) conectadas por flechas hacia "actualizar a mano".
**Talking points:** Conectar con la demo que viene — esto es literalmente lo que van a ver en pantalla.
**Timing:** 3 min

---

## Slide 05 — Content Slide: El problema real
**Content:**
- Si te olvidás de actualizar el contador en un solo lugar → la UI queda desincronizada
- Muestra una cosa en pantalla, pero los datos reales dicen otra
- Cuantos más lugares hay que tocar a mano, más fácil es que algo se rompa

**Visual note:** Ninguno.
**Talking points:** Preguntar: "¿les pasó alguna vez que la pantalla no reflejaba lo que pensaban que tenían guardado?"
**Timing:** 2 min

---

## Slide 06 — Content Slide: Imperativo vs. Declarativo
**Content:**
- **Imperativo:** le decimos al navegador *cómo*, paso a paso, hacer cada cambio
- **Declarativo:** describimos *cómo se ve* la interfaz para cada estado de los datos
- React se encarga de comparar y actualizar solo lo necesario

**Visual note:** Tabla de dos columnas comparando "Imperativo (JS puro)" vs "Declarativo (React)".
**Talking points:** Usar la frase ancla: "los datos mandan, la interfaz se dibuja sola en base a ellos."
**Timing:** 4 min

---

## Slide 07 — Content Slide: La idea de componentes
**Content:**
- Un componente = un pedazo de interfaz reutilizable, con su propia lógica
- Se repiten con la misma forma, cambian solo los datos (ej: cada tarea de la lista)
- Beneficios: escribís la lógica una vez, la cambiás en un solo lugar, dividís lo complejo en piezas manejables

**Visual note:** Ilustración tipo "piezas de Lego" formando la TODO List (una pieza = un `Tarea`).
**Talking points:** Anticipar que en la Lección 03 van a escribir su primer componente.
**Timing:** 3 min

---

## Slide 08 — Content Slide: ¿Qué es React?
**Content:**
- Librería de JavaScript para construir interfaces de usuario, creada por Meta (Facebook) en 2013
- No es un lenguaje nuevo — se escribe con JavaScript
- Usada en producción en Instagram, Netflix y miles de productos más
- Resuelve exactamente el problema que vimos: mantiene la interfaz sincronizada con los datos, de forma automática

**Visual note:** Logo de React o ícono de librería, sin código todavía.
**Talking points:** Cerrar con la frase: "React existe para que este tipo de error no pase — nosotros describimos cómo se ve la interfaz, y React se encarga de que se actualice sola."
**Timing:** 5 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Identificar componentes
**Content:**
- En parejas: miren la TODO List, la card de producto y la card de perfil
- Señalen qué partes se repiten con la misma forma
- Pónganle nombre a ese componente (ej: `Tarea`, `TarjetaProducto`)

**Visual note:** Badge verde "Fijación". Mostrar las 3 interfaces de referencia.
**Talking points:** Circular entre las parejas para guiar si se traban.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Puntos de sincronización
**Content:**
- Se les da un fragmento de código de una TODO List en JS puro (`agregarTarea`, `eliminarTarea`, `alternarCompletada`)
- Listen todos los lugares donde el código "se acuerda" de actualizar algo a mano
- ¿Qué pasaría si una función nueva se olvida de llamar a `actualizarContador()`?

**Visual note:** Badge púrpura "Integración". Fragmento de código completo visible en la slide.
**Talking points:** El objetivo es que "vean con sus propios ojos" cuántos puntos de fallo hay — no que memoricen nada.
**Timing:** 10 min

---

## Slide 11 — Practice Slide: Desafío opcional — Diseñando componentes
**Content:**
- Mockup de una app de red social simple (posts, comentarios, likes)
- Propongan qué componentes usarían y cómo se relacionan entre sí

**Visual note:** Badge con borde punteado "Desafío opcional". Mostrar el mockup.
**Talking points:** Aclarar que no hay una única respuesta correcta — es para quienes terminaron antes.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 12 — Summary Slide: Ideas clave
**Content:**
- JS puro = imperativo → muchos puntos donde algo se puede romper
- React = declarativo → describimos el resultado, React actualiza solo
- Un componente = pieza de interfaz reutilizable
- Pensar en componentes reduce duplicación y bugs de sincronización
- Ya podés "ver" componentes en cualquier interfaz que usás todos los días

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 13 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Creando tu primer proyecto con Vite
- Vamos a armar el proyecto y ver su estructura de carpetas

**Visual note:** Logo/marca de cierre.
**Talking points:** La mentalidad de componentes de hoy explica por qué el proyecto se organiza como se organiza.
**Timing:** 1 min
