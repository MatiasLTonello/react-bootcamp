# Creando tu primer proyecto con Vite — Presentation

## Slide 01 — Title Slide: Creando tu primer proyecto con Vite
**Content:**
- Módulo 01 — Bienvenida a React
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy dejamos la teoría y arrancamos a escribir/correr código de verdad.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos la clase pasada
**Content:**
- React es declarativo: describimos cómo se ve la UI, React la actualiza
- Un componente = pieza reutilizable de interfaz
- Hoy: primer proyecto de React funcionando

**Visual note:** Ninguno.
**Talking points:** Conectar rápido con la lección anterior sin extenderse — hoy es un día muy práctico.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a tener tu primer proyecto de React corriendo, y vas a saber para qué sirve cada archivo principal."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: ¿Qué es Vite?
**Content:**
- Herramienta que arma y "traduce" nuestro proyecto de React
- Nos da un servidor local para ver la app mientras programamos
- Actualiza los cambios al instante (Hot Module Reload)

**Visual note:** Ninguno.
**Talking points:** No hace falta explicar el funcionamiento interno — alcanza con la idea de "nos deja escribir React y verlo rápido, sin configurar nada a mano".
**Timing:** 3 min

---

## Slide 05 — Content Slide: Creando el proyecto
**Content:**
- `npm create vite@latest mi-primer-proyecto`
- Elegir: React + TypeScript
- `cd mi-primer-proyecto && npm install`
- `npm run dev`

**Visual note:** Snippet de terminal con los 4 comandos en orden.
**Talking points:** Aclarar que TypeScript por ahora casi no se va a notar — solo cambia la extensión de archivo (`.tsx`).
**Timing:** 4 min

---

## Slide 06 — Content Slide: Recorriendo la estructura del proyecto
**Content:**
- `index.html` → tiene el `<div id="root">`
- `src/main.tsx` → conecta React con ese div
- `src/App.tsx` → nuestro primer componente
- `src/` → donde va a vivir casi todo nuestro código

**Visual note:** Árbol de carpetas simplificado, resaltando `index.html`, `main.tsx` y `App.tsx`.
**Talking points:** Frase ancla: "`main.tsx` conecta React con el HTML, `App.tsx` es donde empieza nuestra app real."
**Timing:** 5 min

---

## Slide 07 — Demo Slide: Creando y corriendo el proyecto en vivo
**Content:**
1. Crear el proyecto con Vite (React + TypeScript)
2. Instalar y correr (`npm install`, `npm run dev`)
3. Modificar el texto de bienvenida en `App.tsx` y ver el cambio en vivo
4. Mostrar la conexión `index.html` → `main.tsx` → `App.tsx`

**Visual note:** Pantalla compartida con terminal + editor + navegador visibles a la vez.
**Talking points:** Remarcar el Hot Module Reload cuando el navegador se actualiza solo al guardar.
**Timing:** 10 min

---

## Slide 08 — Practice Slide: Ejercicio 1 — Creá tu proyecto
**Content:**
- Creá tu propio proyecto con Vite (React + TypeScript)
- Instalalo y corré `npm run dev`
- Confirmá que ves la pantalla de bienvenida en tu navegador

**Visual note:** Badge verde "Fijación".
**Talking points:** Circular ayudando con errores comunes de instalación (versión de Node, permisos, etc.).
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 2 — Hacé tuyo el proyecto
**Content:**
- Cambiá el texto de bienvenida en `App.tsx`
- Cambiá al menos 2 propiedades visuales en el CSS
- Confirmá que se actualiza solo en el navegador

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 3 — Explorando App.tsx
**Content:**
- Abrí `App.tsx` con calma
- Identificá el `return` que "dibuja" lo que se ve en pantalla
- Buscá partes que se parezcan a HTML conocido

**Visual note:** Badge púrpura "Integración".
**Talking points:** Aclarar que no hace falta entender la sintaxis exacta todavía — eso es la próxima lección.
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Desafío opcional — Personalización extra
**Content:**
- Cambiá el ícono de la pestaña del navegador (carpeta `public/`)
- Agregá una imagen propia a la app

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 12 — Summary Slide: Ideas clave
**Content:**
- Vite arma el proyecto y nos da un servidor local con recarga instantánea
- Se crea con `npm create vite@latest`, se instala y se corre con `npm run dev`
- `index.html` + `main.tsx` conectan React con el navegador; `App.tsx` es nuestro punto de partida
- De acá en más, casi todo pasa dentro de `src/`

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 13 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — JSX y tu primer componente
- Vamos a entender la sintaxis de `App.tsx` y escribir un componente propio

**Visual note:** Logo/marca de cierre.
**Talking points:** Conectar con el Ejercicio 3 de hoy — hoy solo miraron `App.tsx`, mañana lo escriben desde cero.
**Timing:** 1 min
