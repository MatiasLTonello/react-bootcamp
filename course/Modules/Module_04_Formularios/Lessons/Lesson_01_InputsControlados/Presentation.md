# Inputs controlados — Presentation

## Slide 01 — Title Slide: Inputs controlados
**Content:**
- Módulo 04 — Formularios
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy resolvemos la trampa que venían arrastrando: agregar tareas "a mano" con texto fijo en el código.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- `useState` para guardar datos que cambian, y manejo de eventos con `onClick`
- Renderizado condicional con ternarios y `&&`
- Renderizado de listas con `.map()` para generar una `Tarea` por elemento

**Visual note:** Ninguno.
**Talking points:** Señalar el hueco pendiente: hasta ahora, el texto de una tarea nueva siempre estuvo escrito a mano en el código.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder conectar un input de texto al estado de React y capturar en tiempo real lo que escribe el usuario."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema del input "suelto"
**Content:**
- Un `<input>` sin conectar guarda su valor en el navegador, no en React
- React no tiene forma de "saber" qué hay adentro sin ir a buscarlo al DOM
- Perdemos justo lo que más nos interesa: reaccionar en el momento

**Visual note:** Diagrama simple: input con un candado que dice "el navegador es dueño de este valor".
**Talking points:** Conectar con ejemplos cotidianos: buscadores, contadores de caracteres, formularios de registro.
**Timing:** 3 min

---

## Slide 05 — Content Slide: La idea de input controlado
**Content:**
- `value`: le dice al input qué mostrar en todo momento (viene del estado)
- `onChange`: se dispara en cada tecla, actualiza el estado con el nuevo valor
- El estado es la única fuente de verdad — React "controla" el input

**Visual note:** Diagrama circular: usuario escribe → onChange → setEstado → re-render → value actualizado.
**Talking points:** Usar la frase ancla: "el input ya no tiene memoria propia, todo sale del estado de React."
**Timing:** 4 min

---

## Slide 06 — Content Slide: Tipando el evento onChange
**Content:**
- `React.ChangeEvent<HTMLInputElement>` cuando el manejador es una función aparte
- `e.target.value` da el nuevo valor como `string`
- Con función flecha en línea, TypeScript infiere el tipo solo

**Visual note:** Snippet de código comparando función flecha en línea vs. función aparte tipada.
**Talking points:** Aclarar que no hace falta memorizar el tipo — con autocompletado del editor alcanza para recordarlo.
**Timing:** 3 min

---

## Slide 07 — Content Slide: Mostrar el valor en tiempo real
**Content:**
- El valor en estado se puede usar en cualquier parte del componente
- Ejemplo: vista previa en vivo, contador de caracteres
- Mismo principio declarativo del Módulo 01, ahora con texto que escribe el usuario

**Visual note:** Captura simulada de un input con un `<p>` de vista previa debajo actualizándose letra por letra.
**Talking points:** Recordar: "nadie escribió código que diga actualizá este párrafo — React lo hace solo."
**Timing:** 3 min

---

## Slide 08 — Content Slide: El valor inicial importa
**Content:**
- Un input de texto siempre arranca con `useState("")`, nunca sin inicializar
- Si arranca en `undefined`, React avisa "input no controlado que pasó a ser controlado"
- Elegir siempre un valor inicial del tipo correcto

**Visual note:** Captura del warning típico de la consola del navegador.
**Talking points:** Mostrar el warning real la primera vez que aparece, para que lo reconozcan si les pasa.
**Timing:** 2 min

---

## Slide 09 — Demo Slide: Del input suelto al input controlado
**Content:**
1. Input sin `value` ni `onChange` — funciona, pero React no sabe nada
2. Se agrega `useState`, `value` y `onChange` — vista previa en tiempo real
3. Error a propósito: `value` sin `onChange` → input "trabado"
4. Aplicado a la TODO List: input de `nuevaTarea` con vista previa arriba de la lista

**Visual note:** Editor de código en vivo, proyecto de la TODO List.
**Talking points:** Cerrar con: "esto es lo que nos va a permitir, la próxima clase, agregar la tarea de verdad."
**Timing:** 10 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Tu primer input controlado
**Content:**
- Componente `SaludoEnVivo.tsx` con input controlado por `nombre`
- `<h2>` que salude en tiempo real, con "desconocido" si está vacío

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar la pista del valor inicial `useState("")`.
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Contador de caracteres con límite
**Content:**
- Componente `CampoConLimite.tsx` con estado `mensaje`
- Mostrar "X / 50" y ponerlo en rojo si se pasa del límite

**Visual note:** Badge verde "Fijación".
**Talking points:** Ninguno adicional.
**Timing:** 8 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Input controlado en la TODO List
**Content:**
- Agregar estado `nuevaTarea` en `App.tsx`
- Input controlado arriba de `ListaDeTareas`
- Vista previa: "Vas a agregar: {nuevaTarea}"

**Visual note:** Badge púrpura "Integración".
**Talking points:** Aclarar que todavía no se agrega la tarea a la lista — eso es la próxima lección.
**Timing:** 10 min

---

## Slide 13 — Practice Slide: Desafío opcional — Selector de color en vivo
**Content:**
- Componente `SelectorDeColor.tsx` con `input type="color"`
- Un `<div>` que cambia de color de fondo en tiempo real

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Mostrar que la misma idea de input controlado aplica a cualquier tipo de input, no solo texto.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Input no controlado = el navegador es dueño del valor
- Input controlado = `value` + `onChange` conectados al estado
- El evento se tipa como `React.ChangeEvent<HTMLInputElement>` cuando hace falta
- El valor inicial del estado siempre debe ser del tipo correcto
- Tener el valor en estado permite usarlo en cualquier parte del componente

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 15 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Formularios y el evento submit
- Vamos a envolver el input en un `<form>` real y agregar tareas de verdad a la TODO List

**Visual note:** Logo/marca de cierre.
**Talking points:** El input de hoy es la mitad del camino — la próxima clase cerramos el círculo.
**Timing:** 1 min
