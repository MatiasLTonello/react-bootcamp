# JSX y tu primer componente — Presentation

## Slide 01 — Title Slide: JSX y tu primer componente
**Content:**
- Módulo 01 — Bienvenida a React
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy escriben su primer componente propio desde cero.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos la clase pasada
**Content:**
- Creamos un proyecto con Vite (React + TypeScript)
- Vimos `index.html`, `main.tsx` y `App.tsx` por encima
- Hoy: entender esa sintaxis rara de `App.tsx` y escribir la propia

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder leer y escribir JSX, y vas a crear tu propio componente funcional desde cero."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Timing:** 1 min

---

## Slide 04 — Content Slide: ¿Qué es un componente funcional?
**Content:**
- Una función de JS/TS que devuelve algo para mostrar en pantalla
- El nombre empieza con mayúscula
- Se "usa" como si fuera una etiqueta HTML: `<Saludo />`

**Visual note:** Snippet de código con `function Saludo() { return <h1>¡Hola, React!</h1>; }`.
**Timing:** 4 min

---

## Slide 05 — Content Slide: ¿Qué es JSX?
**Content:**
- Sintaxis que mezcla JavaScript con marcado parecido a HTML
- No es HTML real — se transforma por detrás en código JS
- Nos deja describir la estructura visual dentro del componente

**Visual note:** Ninguno.
**Talking points:** Aclarar que no hace falta entender la transformación interna, solo saber usarlo.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Reglas clave de JSX
**Content:**
- Un componente devuelve un único elemento padre (`<div>` o `<>...</>`)
- `class` → `className`
- Atributos en camelCase (`onClick`, `tabIndex`)
- JavaScript adentro del JSX con `{ }`

**Visual note:** 4 snippets cortos, uno por regla, en formato de tarjetas.
**Timing:** 6 min

---

## Slide 07 — Content Slide: TypeScript en un componente simple
**Content:**
- Por ahora, un componente sin props es casi igual en JS y TS
- La diferencia real llega cuando empecemos a tipar datos (próximas lecciones)
- Por ahora: acostumbrarse a que los archivos terminan en `.tsx`

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 08 — Demo Slide: Creando y usando un componente en vivo
**Content:**
1. Recorrer `App.tsx` señalando qué es JSX
2. Crear `Saludo.tsx` con un componente funcional simple
3. Importarlo y usarlo dentro de `App.tsx`
4. Meter una variable de JS dentro del JSX con `{ }`
5. Provocar el error de "elementos sin padre" y solucionarlo

**Visual note:** Editor + navegador visibles a la vez.
**Talking points:** El error de JSX sin padre es un clásico — vale la pena mostrarlo a propósito para que lo reconozcan después.
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Tu primer componente
**Content:**
- Creá `MiPresentacion.tsx`
- `<h2>` con tu nombre, `<p>` con una oración sobre vos
- Usalo dentro de `App.tsx`

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — JavaScript adentro del JSX
**Content:**
- Declará una variable (edad u otro dato numérico)
- Mostrala en el JSX usando `{ }`
- Agregá una operación simple dentro de las llaves

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Tarjeta de perfil
**Content:**
- Creá `TarjetaPerfil.tsx`: contenedor, título, descripción, imagen
- Aplicá al menos un estilo con `className`
- Esta va a ser la base del componente `Tarea` más adelante

**Visual note:** Badge púrpura "Integración".
**Timing:** 12 min

---

## Slide 12 — Practice Slide: Desafío opcional — Combinando componentes
**Content:**
- Creá 2-3 componentes (ej: `Encabezado`, `Footer`, `TarjetaPerfil`)
- Combinalos todos dentro de `App.tsx`

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- Un componente funcional es una función que devuelve JSX
- JSX mezcla JavaScript con marcado parecido a HTML
- Un componente devuelve un único elemento padre
- `className` en vez de `class`, camelCase en atributos
- Se puede meter JS dentro del JSX con `{ }`

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 14 — What's Next Slide: Cierre del Módulo 01
**Content:**
- Fin del Módulo 01 — Bienvenida a React
- Módulo 02 — Componentes y Props: pasar información entre componentes

**Visual note:** Logo/marca de cierre.
**Talking points:** Conectar con `TarjetaPerfil`: hoy tiene los datos "fijos" adentro, en el próximo módulo va a recibirlos desde afuera.
**Timing:** 1 min
