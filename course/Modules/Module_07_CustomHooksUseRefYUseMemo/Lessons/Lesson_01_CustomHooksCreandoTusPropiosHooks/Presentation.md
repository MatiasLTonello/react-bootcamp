# Custom Hooks: creando tus propios hooks — Presentation

## Slide 01 — Title Slide: Custom Hooks: creando tus propios hooks
**Content:**
- Módulo 07 — Custom Hooks, useRef y useMemo
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Aclarar que hoy no aprenden un hook nuevo de React, sino a organizar y reutilizar los hooks que ya conocen.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- `useState` para datos que cambian
- `useEffect` para sincronizar con lo externo (ej: localStorage)
- `useContext` para compartir estado sin prop drilling

**Visual note:** Ninguno.
**Talking points:** Remarcar que hoy vamos a combinar estas herramientas, no a sumar una nueva.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder extraer lógica de estado repetida a tu propio custom hook."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El problema — lógica duplicada
**Content:**
- Dos componentes, misma necesidad: un interruptor "mostrar/ocultar"
- Escribir el mismo `useState` dos veces = duplicación
- Si cambia la lógica, hay que acordarse de cambiarla en los dos lugares

**Visual note:** Dos bloques de código lado a lado, casi idénticos, resaltando la duplicación.
**Talking points:** Conectar con la idea ya conocida de "no repetir código" que vieron en JavaScript con funciones.
**Timing:** 3 min

---

## Slide 05 — Content Slide: ¿Qué es un custom hook?
**Content:**
- Una función común de JavaScript
- Su nombre empieza con `use`
- Puede llamar a otros hooks por dentro (`useState`, `useEffect`, `useContext`)

**Visual note:** Código de `useToggle` completo, resaltando el `return`.
**Talking points:** Frase ancla: "esconde el cómo, expone el qué".
**Timing:** 4 min

---

## Slide 06 — Content Slide: Mismas reglas de siempre
**Content:**
- Se llama siempre en el nivel superior del componente/hook
- Nunca dentro de un `if`, un `for` o una función anidada
- Siempre en el mismo orden en cada render

**Visual note:** Ninguno.
**Talking points:** Recordar que esto no es nuevo — son las mismas reglas que ya respetan con `useState` y `useEffect`.
**Timing:** 2 min

---

## Slide 07 — Content Slide: ¿Cuándo conviene crear uno?
**Content:**
- Cuando la misma lógica de estado se repite en más de un componente
- Cuando un componente tiene tanta lógica que cuesta leerlo
- No hace falta extraer todo — a veces conviene dejarlo en el componente

**Visual note:** Ninguno.
**Talking points:** Evitar el extremo de "un hook para cada cosa" — se busca criterio, no regla estricta.
**Timing:** 2 min

---

## Slide 08 — Content Slide: Ejemplo real — useLocalStorage
**Content:**
- Extraído del `useEffect` de guardar tareas en localStorage (Módulo 05)
- Se usa igual que `useState`, pero con memoria persistente
- `const [tareas, setTareas] = useLocalStorage("tareas", [])`

**Visual note:** Código completo de `useLocalStorage`, con el `useState` y el `useEffect` resaltados por separado.
**Talking points:** No profundizar en el genérico `<T>` ni en `as const` — alcanza con que entiendan el comportamiento.
**Timing:** 4 min

---

## Slide 09 — Demo Slide: Extrayendo useToggle en vivo
**Content:**
1. Partir de `PanelFiltros` con `useState<boolean>` manual
2. Extraer la lógica a `useToggle` y reemplazarla en el componente
3. Aplicar el mismo hook a un segundo componente sin reescribir nada

**Visual note:** Editor de código en vivo, split antes/después.
**Talking points:** Remarcar que el comportamiento visual no cambia — solo cambia dónde vive la lógica.
**Timing:** 10 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — useToggle propio
**Content:**
- Reescribí `TarjetaInfo` para usar `useToggle` en vez de `useState` manual
- El comportamiento visual debe quedar igual

**Visual note:** Badge verde "Fijación". Starter code disponible.
**Talking points:** Circular para asegurarse de que devuelven tanto el valor como la función.
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — useContador
**Content:**
- `useContador(valorInicial)` con incrementar, decrementar y reiniciar
- `reiniciar` vuelve al valor inicial original, no a 0 fijo

**Visual note:** Badge verde "Fijación".
**Talking points:** Pista: cuidado con dónde se guarda el "valor inicial" para que `reiniciar` funcione bien.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — useLocalStorage aplicado
**Content:**
- `SelectorDeTema` que recuerda "claro" u "oscuro" al recargar la página
- Reutilizando el hook `useLocalStorage` de la demo

**Visual note:** Badge púrpura "Integración".
**Talking points:** No hace falta aplicar estilos reales — el foco está en la persistencia del dato.
**Timing:** 12 min

---

## Slide 13 — Practice Slide: Desafío opcional — useArray
**Content:**
- `useArray(inicial)` con `agregar`, `quitar` y `limpiar`
- Aplicarlo para manejar el array de tareas de la TODO List

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Solo para quienes terminaron antes — no es obligatorio para avanzar.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Un custom hook es una función común que empieza con `use`
- Sirve para extraer lógica de estado repetida entre componentes
- Sigue las mismas reglas que cualquier hook de React
- No hace falta crear uno para todo — solo cuando aporta claridad o reutilización
- El componente que lo usa no necesita saber cómo funciona por dentro

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 15 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — useRef: referencias y valores sin re-render
- Acceder al DOM directamente y guardar valores que no disparan un nuevo render

**Visual note:** Logo/marca de cierre.
**Talking points:** Los custom hooks de hoy se van a poder combinar más adelante con useRef.
**Timing:** 1 min
