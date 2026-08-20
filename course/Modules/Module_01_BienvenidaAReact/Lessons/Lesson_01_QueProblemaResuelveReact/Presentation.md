# ¿Qué problema resuelve React? — Presentation

## Slide 01 — Title Slide: ¿Qué problema resuelve React?
**Content:**
- Módulo 01 — Bienvenida a React
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Dar la bienvenida al primer día de React. Aclarar que hoy no se escribe código de React todavía — es la lección de "por qué existe".
**Timing:** 1 min

---

## Slide 02 — Content Slide: ¿Qué es React?
**Content:**
- Librería de JavaScript para construir interfaces de usuario
- No es un lenguaje nuevo — se escribe con JavaScript
- Usada en producción en Instagram, Netflix y miles de productos más
- Hoy vamos a ver qué problema resuelve exactamente, quién la creó y por qué

**Visual note:** Logo de React o ícono de librería, sin código todavía.
**Talking points:** Arrancar con la definición corta, sin profundizar todavía en sintaxis. El resto de la clase va a llenar el "por qué" y el "quién" antes de volver a esta idea con más contexto.
**Timing:** 3 min

---

## Slide 03 — Content Slide: ¿Quién creó React y por qué?
**Content:**
- 2011: Jordan Walke, ingeniero de Facebook, crea un primer prototipo interno (`FaxJS`), usado en el News Feed
- 2012: se empieza a usar también en Instagram.com
- Mayo 2013: Facebook libera React como código abierto en JSConf US
- Hoy: lo mantiene Meta (el nuevo nombre de Facebook) junto a toda la comunidad open source

**Visual note:** Línea de tiempo horizontal con los 4 hitos (2011 → 2012 → 2013 → hoy).
**Talking points:** Aclarar explícitamente: "Zuckerberg no programó React con sus manos — es el fundador de la empresa donde nació. El creador real es Jordan Walke y su equipo de ingeniería." Evitar que quede la idea de que Zuckerberg lo escribió él mismo.
**Timing:** 4 min

---

## Slide 04 — Content Slide: El problema real, en Facebook
**Content:**
- Facebook (la empresa fundada por Mark Zuckerberg) tenía una interfaz gigante y en constante movimiento: News Feed, chat, notificaciones
- Bug real y famoso: el contador de mensajes sin leer del chat a veces no coincidía con la cantidad real
- La pantalla mostraba una cosa, pero los datos reales decían otra — exactamente el problema que Jordan Walke se propuso resolver

**Visual note:** Ilustración simple de una notificación de chat con un número incorrecto tachado, o un ícono de "🔴 2" al lado de "🔴 5" real.
**Talking points:** Ahora que ya saben quién creó React y cuándo, esta slide muestra el problema concreto que lo motivó — el mismo tipo de bug de sincronización que vamos a explicar en detalle hoy, pero corriendo para cientos de millones de usuarios.
**Timing:** 3 min

---

## Slide 05 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Manipular el DOM: `querySelector`, `createElement`, `addEventListener`
- Actualizar la pantalla "a mano" cuando pasa algo (click, submit, etc.)
- Trabajar con datos: arrays, objetos, fetch, async/await

**Visual note:** Ninguno.
**Talking points:** Recordarles que todo lo de hoy se apoya en JS puro que ya manejan — no es magia nueva, es una forma distinta de organizar lo que ya saben hacer.
**Timing:** 2 min

---

## Slide 06 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder explicar qué problema resuelve React y reconocer componentes en cualquier interfaz."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 07 — Content Slide: Imperativo vs. Declarativo
**Content:**
- **Imperativo:** le decimos al navegador *cómo*, paso a paso, hacer cada cambio
- **Declarativo:** describimos *cómo se ve* la interfaz para cada estado de los datos
- React se encarga de comparar y actualizar solo lo necesario

**Visual note:** Tabla de dos columnas comparando "Imperativo (JS puro)" vs "Declarativo (React)".
**Talking points:** Usar la frase ancla: "los datos mandan, la interfaz se dibuja sola en base a ellos."
**Timing:** 4 min

---

## Slide 08 — Content Slide: La idea de componentes
**Content:**
- Un componente = un pedazo de interfaz reutilizable, con su propia lógica
- Se repiten con la misma forma, cambian solo los datos
- Beneficios: escribís la lógica una vez, la cambiás en un solo lugar, dividís lo complejo en piezas manejables

**Visual note:** Ilustración tipo "piezas de Lego" combinándose en una interfaz.
**Talking points:** Anticipar que en la Lección 03 van a escribir su primer componente.
**Timing:** 3 min

---

## Slide 09 — Content Slide: Demo en vivo — el mismo botón, en JS puro
**Content:**
- Un botón de "Iniciar sesión" que pasa a "Cerrar sesión" al tocarlo (y le agrega una clase `active`)
- `getElementById` para buscarlo, un `if` que lee el texto actual, y dos ramas que tocan texto + clase por separado

**Visual note:** Fragmento de código completo (la versión JS puro del botón) visible en la slide, con los 4 puntos manuales resaltados.
**Talking points:** Marcar en voz alta cada lugar donde "nosotros" tenemos que acordarnos de algo: buscar el elemento, leer el estado actual desde el texto, y tocar dos cosas a mano en cada rama del if.
**Timing:** 4 min

---

## Slide 10 — Content Slide: Demo en vivo — el mismo botón, en React
**Content:**
- Un solo estado (`isLoggedIn`) con `useState`
- Una sola descripción de cómo se ve el botón según ese estado — sin ningún `if` manual
- Texto y clase salen los dos de la misma variable, siempre coordinados

**Visual note:** Fragmento de código completo (la versión React del botón), lado a lado o inmediatamente después de la slide anterior.
**Talking points:** Cerrar con la frase: "un estado, una descripción, cero pasos manuales." Aclarar que la sintaxis exacta (`useState`, ese `return` con HTML) se explica recién en las próximas lecciones — hoy alcanza con ver la diferencia.
**Timing:** 5 min

---

## Slide 11 — Summary Slide: Ideas clave
**Content:**
- JS puro = imperativo → muchos puntos donde algo se puede romper
- React = declarativo → describimos el resultado, React actualiza solo
- React nació en Facebook en 2011 (creado por Jordan Walke), se liberó como open source en 2013, y hoy lo mantiene Meta
- El botón de login lo demostró: un estado + una descripción reemplaza a un `if` con cuatro puntos manuales
- Un componente = pieza de interfaz reutilizable

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 12 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Creando tu primer proyecto con Vite
- Vamos a armar el proyecto y ver su estructura de carpetas

**Visual note:** Logo/marca de cierre.
**Talking points:** La mentalidad de componentes de hoy explica por qué el proyecto se organiza como se organiza.
**Timing:** 1 min
