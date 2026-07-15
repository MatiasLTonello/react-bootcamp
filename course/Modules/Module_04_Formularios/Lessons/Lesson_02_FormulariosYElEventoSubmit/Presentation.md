# Formularios y el evento submit — Presentation

## Slide 01 — Title Slide: Formularios y el evento submit
**Content:**
- Módulo 04 — Formularios
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy la TODO List deja de tener datos fijos: va a crecer con lo que el usuario escribe.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Input controlado por `useState`, con `value` y `onChange`
- Vista previa en tiempo real de lo que escribe el usuario
- Un input `nuevaTarea` ya conectado en `App.tsx`, todavía sin usarse

**Visual note:** Ninguno.
**Talking points:** Repasar el "círculo" del input controlado antes de sumar el formulario completo.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder armar un formulario con varios campos y usarlo para agregar una tarea real a la TODO List."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El `<form>` y `onSubmit`
**Content:**
- `<form onSubmit={...}>` reemplaza el manejo manual del botón
- Se dispara al tocar "submit" o al apretar Enter en cualquier campo
- Cubre los dos casos con una sola función

**Visual note:** Snippet del formulario simple con `onSubmit`.
**Talking points:** Preguntar: "¿alguien probó qué pasa si aprietan Enter en vez de tocar el botón?".
**Timing:** 3 min

---

## Slide 05 — Content Slide: preventDefault — frenar la recarga
**Content:**
- Por defecto, un `<form>` recarga la página al enviarse
- `e.preventDefault()` evita ese comportamiento heredado de la web "de servidor"
- Casi siempre es la primera línea del manejador de `onSubmit`

**Visual note:** Antes/después: página recargándose vs. quedándose quieta.
**Talking points:** Mostrar en vivo (o recordar la demo) el efecto de la recarga sin `preventDefault`.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Varios campos controlados juntos
**Content:**
- Cada campo tiene su propio estado y su propio `value`/`onChange`
- Un `<select>` también es controlado, igual que un `<input>`
- Un checkbox usa `checked`/`onChange` en vez de `value`/`onChange`

**Visual note:** Snippet del formulario con input de texto + select de prioridad.
**Talking points:** Señalar el uso de `as` para convertir el string del select al tipo `"alta" | "media" | "baja"`.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Limpiar el formulario y validar
**Content:**
- Después de usar los datos, resetear los estados a su valor inicial
- Validación simple con `.trim()` para evitar tareas vacías
- No hace falta tocar el DOM — son campos controlados

**Visual note:** Snippet con `if (texto.trim() === "") return;` resaltado.
**Talking points:** Aclarar que esto no es "validación avanzada" — es un `if` común, aplicado a formularios.
**Timing:** 3 min

---

## Slide 08 — Content Slide: Agregando una tarea real al array
**Content:**
- Crear un objeto `Tarea` nuevo con `id`, `texto`, `prioridad`, `completada: false`
- `setTareas([...tareas, tarea])` — nunca modificar el array original
- `ListaDeTareas` recibe el array actualizado por props y `.map()` dibuja sola

**Visual note:** Snippet completo de `manejarEnvio` en `App.tsx`.
**Talking points:** Usar la frase ancla: "la lista crece sola, nosotros solo describimos cómo se arma una tarea nueva."
**Timing:** 4 min

---

## Slide 09 — Demo Slide: Cerrando el círculo en la TODO List
**Content:**
1. Formulario simple sin `preventDefault` — se recarga la página
2. Se agrega `preventDefault` — ya no se recarga
3. Se envuelve el input de `nuevaTarea` en un `<form>`, se agrega `<select>` de prioridad
4. Se escribe `manejarEnvio`: validación, creación de la tarea, spread, reseteo de campos
5. Se agregan varias tareas en vivo con distintas prioridades

**Visual note:** Editor de código en vivo, proyecto de la TODO List.
**Talking points:** Cerrar con: "hoy la TODO List dejó de tener datos fijos en el código."
**Timing:** 12 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Formulario de suscripción
**Content:**
- Componente `FormularioSuscripcion.tsx` con input `email` y `onSubmit`
- Al enviar, mostrar mensaje de éxito en vez del formulario

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que pueden usar renderizado condicional para alternar formulario/mensaje.
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Formulario con checkbox
**Content:**
- Componente `FormularioDeContacto.tsx` con `nombre` y checkbox `aceptaTerminos`
- Botón "Enviar" deshabilitado hasta aceptar términos

**Visual note:** Badge verde "Fijación".
**Talking points:** Señalar la diferencia entre `checked` y `value` para el checkbox.
**Timing:** 8 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Agregar tareas reales a la TODO List
**Content:**
- Envolver el input de `nuevaTarea` en un `<form>`, agregar `<select>` de prioridad
- Escribir `manejarEnvio` completo: validar, crear tarea, agregar al array, limpiar campos

**Visual note:** Badge púrpura "Integración".
**Talking points:** Este es el ejercicio central del módulo — dar tiempo extra si hace falta.
**Timing:** 15 min

---

## Slide 13 — Practice Slide: Desafío opcional — Evitar tareas duplicadas
**Content:**
- Chequear con `.some()` si ya existe una tarea con el mismo texto
- Mostrar un mensaje de aviso en vez de agregarla

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que combina formularios, arrays y renderizado condicional juntos.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- `onSubmit` maneja el envío del formulario, sea por botón o por Enter
- `preventDefault` evita la recarga de página por defecto del navegador
- Varios campos controlados pueden convivir en el mismo formulario
- Después de usar los datos, se resetean los estados para limpiar el formulario
- Para agregar a un array de estado, se usa spread: `setTareas([...tareas, nueva])`

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 15 — What's Next Slide: Próxima módulo
**Content:**
- Módulo 05 — Efectos y Comunicación entre Componentes
- `useEffect` para sincronizar datos, y el problema del prop drilling

**Visual note:** Logo/marca de cierre.
**Talking points:** La TODO List ya tiene su ciclo completo — ahora falta que persista los datos y que el estado se comparta mejor entre componentes.
**Timing:** 1 min
