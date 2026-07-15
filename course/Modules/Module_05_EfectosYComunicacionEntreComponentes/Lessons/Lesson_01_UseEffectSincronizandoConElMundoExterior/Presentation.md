# useEffect: sincronizando con el mundo exterior — Presentation

## Slide 01 — Title Slide: useEffect: sincronizando con el mundo exterior
**Content:**
- Módulo 05 — Efectos y Comunicación entre Componentes
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anticipar que hoy aparece un hook nuevo, `useEffect`, y que lo vamos a necesitar para que la TODO List "recuerde" las tareas al recargar la página.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- `useState` para manejar estado y disparar re-renders
- Formularios controlados: el estado manda, el input obedece
- El cuerpo del componente se ejecuta en cada render

**Visual note:** Ninguno.
**Talking points:** Marcar que hoy vamos a ver qué hacer cuando algo no encaja en "calcular el JSX" — como guardar datos o actualizar el título de la pestaña.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder usar useEffect para reaccionar a cambios de estado y ejecutar código al montar un componente."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema — código que no es "dibujar la UI"
**Content:**
- Guardar tareas al abrir la app, actualizar el título de la pestaña, un timer...
- Eso no es "calcular qué se ve en pantalla" — es un efecto secundario
- Ponerlo directo en el cuerpo del componente mezcla responsabilidades

**Visual note:** Snippet corto mostrando `document.title = ...` directamente en el cuerpo del componente, marcado con una advertencia.
**Talking points:** Preguntar: "¿alguna vez modificaron algo del navegador directamente en medio de su código y les trajo bugs raros?"
**Timing:** 3 min

---

## Slide 05 — Content Slide: useEffect — sintaxis básica
**Content:**
- `useEffect(() => { ...efecto... }, [dependencias])`
- Primer argumento: función con el código del efecto
- Segundo argumento: array de dependencias — cuándo se vuelve a ejecutar

**Visual note:** Snippet del ejemplo de `document.title` con `[tareas]`.
**Talking points:** Frase ancla: "el cuerpo del componente calcula el JSX; el efecto sincroniza con el mundo de afuera."
**Timing:** 4 min

---

## Slide 06 — Content Slide: Las tres formas del array de dependencias
**Content:**
- Sin array → se ejecuta en cada render
- `[]` → se ejecuta una sola vez, al montar
- `[valor]` → se ejecuta al montar y cuando cambia ese valor

**Visual note:** Tabla comparativa de las 3 variantes con un ícono distinto para cada una.
**Talking points:** Remarcar que la variante más común en este curso va a ser `[]` y `[valor]` — "sin array" casi no se usa.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Cleanup — limpiar lo que el efecto empezó
**Content:**
- Algunos efectos "arrancan algo" (timer, listener) que hay que frenar
- La función del efecto puede devolver otra función: el cleanup
- React la ejecuta al desmontar o antes de repetir el efecto

**Visual note:** Snippet del `setInterval` + `clearInterval` en el `return`.
**Talking points:** Anticipar la demo del reloj, donde van a ver el "fantasma" del intervalo sin cleanup.
**Timing:** 4 min

---

## Slide 08 — Demo Slide: Construyendo un Reloj con useEffect
**Content:**
1. `useState` con la hora actual + `useEffect` con `setInterval` (array vacío)
2. Mostrar el bug: sin cleanup, el intervalo sigue corriendo aunque el componente desaparezca
3. Agregar `clearInterval` en el cleanup y confirmar que se frena
4. Segundo `useEffect` que sincroniza `document.title` con la hora

**Visual note:** Código completo del `Reloj.tsx` proyectado.
**Talking points:** Dejar que el grupo note el `console.log` "fantasma" antes de señalarlo el docente.
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Título de la pestaña
**Content:**
- Starter: `ContadorClicks.tsx` con un botón que suma clicks
- Agregá un useEffect que actualice `document.title` con la cantidad de clicks

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que el array de dependencias tiene que incluir `clicks`.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Efecto al montar
**Content:**
- Starter: `Bienvenida.tsx`
- useEffect con array vacío que loguea "Componente montado" una sola vez

**Visual note:** Badge verde "Fijación".
**Talking points:** Sugerir forzar un re-render con un botón extra para comprobar que el efecto no se repite.
**Timing:** 7 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Temporizador con cleanup
**Content:**
- Starter: `CuentaRegresiva.tsx` con prop `segundosIniciales`
- setInterval que decrementa cada segundo + cleanup con clearInterval

**Visual note:** Badge púrpura "Integración".
**Talking points:** Extra: que el propio intervalo se detenga al llegar a 0.
**Timing:** 12 min

---

## Slide 12 — Practice Slide: Desafío opcional — Efecto con varias dependencias
**Content:**
- Dos estados (`ancho`, `alto`) con inputs controlados
- useEffect que calcula el área cuando cambia cualquiera de los dos
- Probar qué pasa si falta una dependencia en el array

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** El objetivo es que experimenten el bug de dependencias faltantes con sus propias manos.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- useEffect sincroniza el componente con algo externo a React
- El array de dependencias controla cuándo se re-ejecuta el efecto
- Todas las dependencias usadas adentro del efecto deben estar en el array
- El cleanup frena lo que el efecto arrancó (timers, listeners)
- No todo va en un efecto — solo lo que "sale" de React hacia afuera

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 14 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Persistiendo datos con localStorage
- Vamos a aplicar useEffect directo a la TODO List del TP final

**Visual note:** Logo/marca de cierre.
**Talking points:** Lo de hoy (montar, dependencias, cleanup) es exactamente lo que van a necesitar para que la TODO List no pierda las tareas al recargar la página.
**Timing:** 1 min
