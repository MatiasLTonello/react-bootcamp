# Buenas Prácticas: Estructura, Nombres y Lectura de Errores — Presentation

## Slide 01 — Title Slide: Buenas Prácticas: Estructura, Nombres y Lectura de Errores
**Content:**
- Módulo 08 — Ecosistema y Buenas Prácticas
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Marcar que hoy no hay conceptos técnicos nuevos de React — es la lección de "criterio", que van a usar todos los días durante el proyecto final.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya tenés en la caja de herramientas
**Content:**
- Componentes, props, estado, eventos, listas y formularios
- useEffect, useContext, custom hooks, useRef, useMemo
- Con esto ya podés construir toda la lógica de la TODO List

**Visual note:** Ninguno.
**Talking points:** Aclarar que técnicamente ya tienen todo lo necesario — lo que falta es orden y criterio, no más sintaxis.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder organizar tu proyecto en carpetas, nombrar tus componentes con claridad y leer un error de React sin entrar en pánico."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Section Header Slide: Estructura de carpetas
**Content:**
- Un lugar para cada cosa

**Visual note:** Fondo primario, ícono de carpeta grande.
**Talking points:** Transición hacia el primer bloque de la explicación guiada.
**Timing:** 1 min

---

## Slide 05 — Content Slide: Una estructura simple que alcanza
**Content:**
- `components/` → componentes reutilizables
- `hooks/` → custom hooks
- `context/` → contextos
- `App.jsx` y `main.jsx` sueltos en `src/`

**Visual note:** Árbol de carpetas de ejemplo a la derecha.
**Talking points:** Regla de oro: si dos personas no se ponen de acuerdo en dónde va un archivo, la estructura es demasiado compleja para el tamaño del proyecto.
**Timing:** 4 min

---

## Slide 06 — Section Header Slide: Nombres claros
**Content:**
- Que el código se explique solo

**Visual note:** Fondo primario, ícono de etiqueta grande.
**Talking points:** Transición hacia el segundo bloque.
**Timing:** 1 min

---

## Slide 07 — Content Slide: Convenciones de nombres
**Content:**
- Componentes en PascalCase (`Tarea`, `ListaDeTareas`)
- Funciones y variables en camelCase descriptivo (`agregarTarea`, no `data`)
- Props claras, no genéricas (`texto`, no `a`)
- Hooks siempre empiezan con `use`
- Booleanos que se leen como pregunta (`estaCompletada`, `esValido`)

**Visual note:** Ejemplo de código "antes/después" (nombres pobres vs. nombres claros).
**Talking points:** Pregunta ancla: "¿alguien que nunca vio este código entendería qué hace solo con el nombre?"
**Timing:** 5 min

---

## Slide 08 — Section Header Slide: Lectura de errores
**Content:**
- Leer sin pánico

**Visual note:** Fondo primario, ícono de mensaje de error grande.
**Talking points:** Transición hacia el tercer bloque.
**Timing:** 1 min

---

## Slide 09 — Content Slide: Cómo leer un error de React
**Content:**
1. ¿Es `Error` (rompe la app) o `Warning` (funciona, pero algo no está bien)?
2. Leer el mensaje principal completo
3. Revisar el stack trace: archivo y línea señalados

**Visual note:** Captura de consola de navegador con un error real, con las 3 partes señaladas.
**Talking points:** Insistir: leer todo el mensaje antes de tocar código.
**Timing:** 4 min

---

## Slide 10 — Content Slide: Errores comunes que vas a ver seguido
**Content:**
- `Cannot read properties of undefined` → acceso a algo que no existe todavía
- `Each child in a list should have a unique "key" prop` → falta `key` en un `.map()`
- `Too many re-renders` → estado actualizado directamente en el render
- `useEffect has a missing dependency` → warning del linter, revisar el array de dependencias
- `Objects are not valid as a React child` → intentar renderizar un objeto directo

**Visual note:** Lista con cada mensaje y un ícono de "causa típica" al lado.
**Talking points:** No pedir que los memoricen — el objetivo es que los reconozcan cuando aparezcan.
**Timing:** 5 min

---

## Slide 11 — Demo Slide: Ordenando y depurando en vivo
**Content:**
1. Reorganizar una carpeta desordenada en `components/`, `hooks/`, `context/`
2. Renombrar un componente y una función mal nombrados
3. Provocar y leer, uno por uno, tres errores comunes en la consola

**Visual note:** Snippet de la carpeta antes/después y captura de consola con los tres errores.
**Talking points:** Leer cada error en voz alta con el grupo antes de corregirlo.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 1 — Renombrar para que se entienda
**Content:**
- Archivo `Componente1.jsx` con nombres pobres (`f()`, `x`, prop `a`)
- Renombrar todo siguiendo las convenciones, sin cambiar el comportamiento

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que el comportamiento del componente no debe cambiar, solo los nombres.
**Timing:** 8 min

---

## Slide 13 — Practice Slide: Ejercicio 2 — Ordenar una carpeta desordenada
**Content:**
- Mini proyecto con 6 archivos sueltos en `src/`
- Crear `components/`, `hooks/`, `context/` y mover cada archivo
- Actualizar los imports para que siga funcionando

**Visual note:** Badge verde "Fijación".
**Talking points:** Circular para ayudar con errores de import tras mover archivos (ruta relativa mal actualizada).
**Timing:** 10 min

---

## Slide 14 — Practice Slide: Ejercicio 3 — Cazar y arreglar errores
**Content:**
- Mini TODO List con 3 bugs intencionales
- Leer cada error en consola, anotar la causa en un comentario, corregirlo

**Visual note:** Badge púrpura "Integración".
**Talking points:** Pista: si el error menciona un componente desconocido, revisar primero el stack trace.
**Timing:** 12 min

---

## Slide 15 — Practice Slide: Desafío opcional — Tu checklist de code review
**Content:**
- Escribir 5 a 8 puntos propios para revisar antes de dar por terminado un componente

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Esta lista la van a reutilizar durante el proyecto final — vale la pena que sea genuinamente propia.
**Timing:** 8 min (solo para quienes lleguen)

---

## Slide 16 — Summary Slide: Ideas clave
**Content:**
- Una estructura simple (`components/`, `hooks/`, `context/`) alcanza para este proyecto
- Un buen nombre se entiende sin leer el resto del código
- Los errores de React casi siempre dicen qué pasó y dónde: leer todo antes de tocar código
- Reconocer de memoria: falta de `key`, acceso a `undefined`, "too many re-renders"
- Orden y nombres claros reducen bugs y facilitan trabajar en equipo

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 17 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Ecosistema React y Flujo de Trabajo con GitHub
- Vistazo liviano a librerías del ecosistema y consolidación del flujo con GitHub

**Visual note:** Logo/marca de cierre.
**Talking points:** Los criterios de orden y nombres de hoy son justo lo que se va a revisar en cada commit del proyecto final.
**Timing:** 1 min
