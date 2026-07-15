# Practicando props y composición — Presentation

## Slide 01 — Title Slide: Practicando props y composición
**Content:**
- Módulo 02 — Componentes y Props
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Aclarar desde el arranque: hoy no hay conceptos nuevos, es una clase de práctica integradora.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Pasar datos a un componente mediante props tipadas
- Combinar componentes con composición
- Usar `children` para armar contenedores reutilizables

**Visual note:** Ninguno.
**Talking points:** Hoy juntamos las dos últimas clases en un solo proyecto real.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a tener armada la base visual completa de tu TODO List, combinando props y composición."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Qué vamos a construir hoy
**Content:**
- Una TODO List que se ve completa, pero todavía no hace nada al hacer clic
- Todas las tareas están "escritas a mano" como props, no generadas dinámicamente
- La interactividad real llega en el Módulo 03

**Visual note:** Captura o mockup de la pantalla final de la TODO List estática.
**Talking points:** Bajar expectativas de "por qué construir algo que no funciona" — es un paso intermedio necesario.
**Timing:** 3 min

---

## Slide 05 — Content Slide: El plan de componentes
**Content:**
- `TarjetaTarea`: props `texto`, `prioridad`
- `ListaDeTareas`: contenedor con `titulo` + `children`
- `Encabezado` y `Footer`: props propias
- `App.tsx` combina todo

**Visual note:** Diagrama de árbol: App → Encabezado, ListaDeTareas (con varias TarjetaTarea adentro), Footer.
**Talking points:** Este diagrama es el mapa de toda la clase — volver a él si alguien se pierde.
**Timing:** 4 min

---

## Slide 06 — Content Slide: Buenas costumbres de hoy
**Content:**
- Un componente, una responsabilidad clara
- Nombres de props consistentes entre componentes
- Datos hardcodeados están bien por ahora — el `.map()` llega en el Módulo 03

**Visual note:** Ninguno.
**Talking points:** Aclarar explícitamente por qué no usamos arrays todavía, para que no se sientan "atrasados".
**Timing:** 3 min

---

## Slide 07 — Demo Slide: Construyendo la TODO List estática
**Content:**
1. Crear `TarjetaTarea.tsx` (texto, prioridad)
2. Crear `ListaDeTareas.tsx` (titulo + children)
3. Combinar 3 TarjetaTarea dentro de ListaDeTareas en App.tsx
4. Agregar Encabezado y Footer
5. Ver el resultado completo en el navegador

**Visual note:** Código de los 4 archivos, y el resultado final en pantalla.
**Talking points:** Cerrar remarcando: "ya se ve como una app real, aunque no reacciona a nada todavía."
**Timing:** 15 min

---

## Slide 08 — Practice Slide: Ejercicio 1 — TarjetaTarea
**Content:**
- Props `texto: string`, `prioridad: "alta" | "media" | "baja"`
- Usala tres veces con datos distintos

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar la sintaxis de tipo unión (`"alta" | "media" | "baja"`) si hace falta.
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 2 — ListaDeTareas
**Content:**
- Props `titulo: string`, `children: React.ReactNode`
- Envolvé las tres TarjetaTarea del Ejercicio 1

**Visual note:** Badge verde "Fijación".
**Talking points:** Ninguno adicional.
**Timing:** 10 min

---

## Slide 10 — Practice Slide: Ejercicio 3 — Pantalla completa
**Content:**
- Combiná Encabezado + ListaDeTareas + Footer en App.tsx
- `totalTareas` se pasa "a mano" contando las tarjetas

**Visual note:** Badge púrpura "Integración".
**Talking points:** Es el ejercicio central de todo el módulo — dar tiempo generoso y circular activamente.
**Timing:** 20 min

---

## Slide 11 — Practice Slide: Desafío opcional — EtiquetaPrioridad
**Content:**
- Componente con color de fondo según `prioridad`, usando un objeto de mapeo
- Sin if/else, sin renderizado condicional todavía

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que esto es solo una probadita de "valor de prop decide un estilo" — el tema completo viene en el Módulo 03.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 12 — Summary Slide: Ideas clave
**Content:**
- Props y composición se combinan libremente en un proyecto real
- Un buen plan de componentes divide la pantalla en piezas con responsabilidad clara
- Todavía no usamos arrays ni `.map()` — eso viene en el próximo módulo
- Ya tenés la base visual completa de tu TODO List
- Nombres de props consistentes ayudan a mantener el código legible

**Visual note:** Ícono de check por bullet.
**Talking points:** Cerrar celebrando que ya tienen una pantalla que "se ve" como una app real.
**Timing:** 3 min

---

## Slide 13 — What's Next Slide: Próximo módulo
**Content:**
- Módulo 03 — Estado e Interactividad
- useState, eventos, renderizado condicional y de listas
- Tu TODO List va a empezar a funcionar de verdad

**Visual note:** Logo/marca de cierre.
**Talking points:** Generar expectativa: la próxima clase por fin van a poder hacer clic y ver que algo cambia.
**Timing:** 1 min
