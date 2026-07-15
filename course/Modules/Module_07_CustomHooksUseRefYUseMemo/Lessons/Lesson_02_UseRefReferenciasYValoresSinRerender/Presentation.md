# useRef: referencias y valores sin re-render — Presentation

## Slide 01 — Title Slide: useRef: referencias y valores sin re-render
**Content:**
- Módulo 07 — Custom Hooks, useRef y useMemo
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Aclarar que hoy es un hook nuevo, distinto en espíritu a los que vieron hasta ahora.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Custom hooks para empaquetar y reutilizar lógica de estado
- `useState` dispara un render cada vez que cambia
- `useEffect` para sincronizar con el mundo externo

**Visual note:** Ninguno.
**Talking points:** Contrastar: hoy vemos algo que "recuerda" sin disparar render.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder usar useRef para acceder al DOM y para guardar valores sin re-render."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema — foco automático
**Content:**
- Después de agregar una tarea, el cursor debería volver solo al input
- Eso requiere tocar el elemento del DOM directamente
- Hasta ahora dejamos que React maneje todo el DOM por nosotros

**Visual note:** GIF o secuencia de capturas mostrando el foco volviendo automáticamente al input.
**Talking points:** Conectar con la frustración real de tener que hacer clic de nuevo cada vez.
**Timing:** 2 min

---

## Slide 05 — Section Header Slide: useRef y el DOM
**Content:**
- Primer uso de useRef: acceder a un elemento real

**Visual note:** Fondo primario, ícono de puntero/target.
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 06 — Content Slide: useRef para el DOM
**Content:**
- `useRef(null)` crea un objeto con una propiedad `.current`
- Se conecta a un elemento con el atributo `ref` en JSX
- `inputRef.current?.focus()` — acceso directo a métodos del DOM

**Visual note:** Código de `FormularioTarea` con `inputRef`, resaltando el atributo `ref` y el `.current`.
**Talking points:** Explicar el `?.` como chequeo de seguridad mientras el DOM todavía no está listo.
**Timing:** 5 min

---

## Slide 07 — Section Header Slide: useRef como "cajita" de memoria
**Content:**
- Segundo uso de useRef: guardar valores sin re-render

**Visual note:** Fondo primario, ícono de caja/contenedor.
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 08 — Content Slide: useRef para valores internos
**Content:**
- Ejemplo: guardar el id de un `setInterval` para poder detenerlo
- Ese dato no le importa a la pantalla, solo a la lógica interna
- Guardarlo con `useState` generaría renders innecesarios

**Visual note:** Código de `Cronometro`, resaltando `intervaloRef.current = setInterval(...)`.
**Talking points:** Enfatizar: "a la pantalla no le importa el id del intervalo, solo nos importa a nosotros."
**Timing:** 5 min

---

## Slide 09 — Content Slide: useState vs. useRef
**Content:**
- ¿Dispara render? useState sí, useRef no
- ¿Se mantiene entre renders? Los dos sí
- Regla simple: si el cambio debe verse en pantalla → useState; si es interno → useRef

**Visual note:** Tabla comparativa de dos columnas.
**Talking points:** Pedir ejemplos propios de cada alumno antes de seguir, para chequear comprensión.
**Timing:** 4 min

---

## Slide 10 — Demo Slide: Foco automático y cronómetro en vivo
**Content:**
1. Conectar `useRef` al input de `FormularioTarea`
2. Enfocar y limpiar el input después de agregar una tarea
3. Armar el Cronometro y mostrar en consola que actualizar `.current` no re-renderiza

**Visual note:** Editor de código en vivo + consola del navegador abierta.
**Talking points:** Remarcar el `console.log("render")` como evidencia visual del concepto.
**Timing:** 12 min

---

## Slide 11 — Practice Slide: Ejercicio 1 — Foco automático al montar
**Content:**
- `CampoBusqueda` debe recibir el foco automáticamente al aparecer en pantalla
- Combina `useRef` con `useEffect` (dependencias vacías)

**Visual note:** Badge verde "Fijación". Starter code disponible.
**Talking points:** Pista disponible si se traban con el `useEffect`.
**Timing:** 8 min

---

## Slide 12 — Practice Slide: Ejercicio 2 — Contador de clics silencioso
**Content:**
- Guardar la cantidad de clics en un useRef, no en useState
- Mostrar el valor solo cuando se consulta explícitamente (alert o texto)

**Visual note:** Badge verde "Fijación".
**Talking points:** El objetivo es que noten "en carne propia" que .current no re-renderiza.
**Timing:** 10 min

---

## Slide 13 — Practice Slide: Ejercicio 3 — Auto-foco en la TODO List
**Content:**
- Después de agregar una tarea, limpiar y re-enfocar el input
- Aplicado sobre tu propia TODO List o una versión simplificada

**Visual note:** Badge púrpura "Integración".
**Talking points:** Conectar directamente con el avance del TP final.
**Timing:** 12 min

---

## Slide 14 — Practice Slide: Desafío opcional — Cronómetro con pausa
**Content:**
- Botones Iniciar, Pausar y Reiniciar
- Pausar no debe perder los segundos acumulados

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Solo para quienes terminaron antes.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 15 — Summary Slide: Ideas clave
**Content:**
- useRef(valorInicial) devuelve un objeto con .current
- Cambiar .current no dispara un nuevo render
- Sirve para acceder al DOM (foco, scroll) usando el atributo ref
- Sirve para guardar valores internos que no afectan la pantalla
- Regla simple: si se debe ver en pantalla, useState; si es interno, useRef

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 16 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — useMemo: evitando cálculos innecesarios
- Última pieza de este módulo antes de volver de lleno al TP final

**Visual note:** Logo/marca de cierre.
**Talking points:** Anticipar que useRef y useMemo se pueden combinar con los custom hooks ya vistos.
**Timing:** 1 min
