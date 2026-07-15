# Renderizado condicional — Presentation

## Slide 01 — Title Slide: Renderizado condicional
**Content:**
- Módulo 03 — Estado e Interactividad
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy no solo cambian estilos, sino que aparecen y desaparecen partes enteras de la interfaz.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos la clase pasada
**Content:**
- `useState` guarda datos que cambian; los eventos los actualizan
- Ya logramos tachar una tarea completada con un estilo condicional
- Hoy: mostrar u ocultar elementos enteros, no solo estilos

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder mostrar u ocultar partes de la interfaz según el estado, usando ternario y `&&`."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Timing:** 1 min

---

## Slide 04 — Content Slide: El operador ternario en JSX
**Content:**
- `condicion ? A : B`, igual que en JS puro
- Se usa adentro de `{ }`
- Puede elegir entre dos textos, estilos o elementos JSX completos

**Visual note:** Snippet de `EstadoTarea` con `{completada ? "✅ Completada" : "⏳ Pendiente"}`.
**Timing:** 4 min

---

## Slide 05 — Content Slide: El operador `&&` — mostrar o no mostrar nada
**Content:**
- `condicion && <algo />` — se muestra solo si la condición es verdadera
- Si es falsa, no se muestra nada
- Cuidado: si la condición es un número que puede ser `0`, ¡se muestra el `0`!

**Visual note:** Snippet con el bug del `0` y su corrección (`cantidad > 0 && ...`).
**Talking points:** Este es uno de los errores más comunes de React en principiantes — vale la pena remarcarlo bien.
**Timing:** 5 min

---

## Slide 06 — Content Slide: Más de dos casos — variables intermedias
**Content:**
- Cuando hay 3+ casos, mejor calcular el JSX en una variable antes del `return`
- `if/else` armando una variable `mensaje`, después usada en el JSX

**Visual note:** Snippet de `ListaDeTareas` con la variable `mensaje`.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Aplicándolo a la TODO List
**Content:**
- `ListaDeTareas`: mensaje de "¡No tenés tareas!" cuando `cantidadTareas === 0`
- `TarjetaTarea`: botón "Ver detalles" con su propio estado `mostrarDetalles`
- Dos estados independientes en el mismo componente: `completada` y `mostrarDetalles`

**Visual note:** Snippet de `TarjetaTarea` con ambos estados y sus botones.
**Timing:** 5 min

---

## Slide 08 — Demo Slide: Condicionales en vivo
**Content:**
1. Mensaje condicional con `&&` en el `Contador` ("🎉 ¡Llegaste a 10!")
2. Mostrar el bug del `0` a propósito y corregirlo
3. Mensaje de "lista vacía" con ternario en `ListaDeTareas`
4. Botón "Ver detalles" con estado propio en `TarjetaTarea`

**Visual note:** Editor + navegador visibles a la vez.
**Talking points:** Cerrar remarcando que no hay herramientas nuevas de React acá — es JavaScript que ya conocían, aplicado dentro del JSX.
**Timing:** 12 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Semáforo de estado
**Content:**
- Estado `color`: `"rojo" | "amarillo" | "verde"`
- Botón que avanza al siguiente color en el ciclo
- Texto distinto según el color, con `if/else`

**Visual note:** Badge verde "Fijación".
**Timing:** 10 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Mensaje según cantidad
**Content:**
- `AvisoStock` recibe `cantidad: number`
- "Sin stock" / "¡Últimas unidades!" / "Disponible" según el valor
- Variables intermedias, no ternario anidado

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Detalles expandibles
**Content:**
- `TarjetaTarea`: estado `mostrarDetalles` + botón que alterna
- `ListaDeTareas`: mensaje de "¡No tenés tareas!" cuando `cantidadTareas === 0`

**Visual note:** Badge púrpura "Integración".
**Timing:** 12 min

---

## Slide 12 — Practice Slide: Desafío opcional — Insignia de urgencia
**Content:**
- Mostrar "🔥 Urgente" solo si `prioridad === "alta"` Y no está completada
- Combinar dos condiciones con `&&`

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 8 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- Renderizado condicional = `if/else`, ternario y `&&` de JS, dentro del JSX
- Ternario elige entre dos opciones; `&&` muestra o no muestra nada
- Cuidado con condiciones numéricas que pueden ser `0`
- 3+ casos → variable intermedia con `if/else` antes del `return`
- Un componente puede tener varios estados independientes

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 14 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — Renderizado de listas
- Vamos a generar las tarjetas de tareas automáticamente con `.map()`

**Visual note:** Logo/marca de cierre.
**Talking points:** Anticipar que ahí van a poder agregar y eliminar tareas de verdad, por primera vez.
**Timing:** 1 min
