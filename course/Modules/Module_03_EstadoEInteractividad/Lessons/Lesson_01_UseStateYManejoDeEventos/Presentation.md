# useState y manejo de eventos — Presentation

## Slide 01 — Title Slide: useState y manejo de eventos
**Content:**
- Módulo 03 — Estado e Interactividad
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy los componentes "cobran vida" — es el primer día de interactividad real del curso.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya tenemos
**Content:**
- `Encabezado`, `ListaDeTareas`, `TarjetaTarea` y `Footer`, comunicados con props (Módulo 02)
- Todo estaba "congelado": tareas escritas a mano, nada cambiaba con un clic
- Hoy: datos que cambian con el tiempo, y reacción a eventos del usuario

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder usar `useState` para guardar un valor que cambia, y manejar clics para actualizarlo."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Timing:** 1 min

---

## Slide 04 — Content Slide: ¿Qué es un hook?
**Content:**
- Función especial de React que empieza con `use`
- Se llama siempre adentro de un componente, al principio de la función
- Nunca dentro de un `if` o un bucle

**Visual note:** Ninguno.
**Timing:** 2 min

---

## Slide 05 — Content Slide: useState — la sintaxis básica
**Content:**
- `const [valor, setValor] = useState(inicial)`
- Devuelve un array: el valor actual y la función para cambiarlo
- TypeScript infiere el tipo solo a partir del valor inicial

**Visual note:** Snippet de `Contador` completo (`useState(0)`, botón que suma).
**Talking points:** Remarcar la convención de nombres `[valor, setValor]`.
**Timing:** 5 min

---

## Slide 06 — Content Slide: Re-renderizado, la idea clave
**Content:**
- Llamar a `set...` dispara un re-render: React re-ejecuta el componente completo
- El JSX se recalcula solo — nadie escribe "actualizá este texto"
- Nunca mutar el estado directamente (`cantidad = cantidad + 1` ❌)

**Visual note:** Diagrama simple: estado cambia → componente se re-ejecuta → JSX nuevo → React actualiza el DOM.
**Talking points:** Conectar con la idea de "declarativo" de la Lección 01 del curso.
**Timing:** 5 min

---

## Slide 07 — Content Slide: Manejo de eventos
**Content:**
- Eventos en camelCase: `onClick`, `onChange`, `onSubmit`
- `onClick={() => setCantidad(cantidad + 1)}` — función flecha, no llamada directa
- Error clásico: `onClick={setCantidad(cantidad + 1)}` ejecuta ya mismo, no al hacer clic

**Visual note:** Dos snippets lado a lado: correcto vs. incorrecto, marcando el error con ❌.
**Timing:** 5 min

---

## Slide 08 — Content Slide: Aplicándolo — TarjetaTarea completable
**Content:**
- `useState(false)` para `completada` dentro de `TarjetaTarea`
- `onClick` alterna el valor con `setCompletada(!completada)`
- Cada tarjeta tiene su propia "cajita" de estado, independiente de las demás

**Visual note:** Snippet de `TarjetaTarea` con `useState` y `textDecoration` condicional.
**Timing:** 5 min

---

## Slide 09 — Demo Slide: Contador y TarjetaTarea completable en vivo
**Content:**
1. Crear `Contador.tsx` con `useState(0)` y botón de sumar
2. Provocar el error de `onClick={sumar()}` y corregirlo
3. Agregar `useState(false)` a `TarjetaTarea` para completar tareas
4. Mostrar varias tarjetas, cada una independiente

**Visual note:** Editor + navegador visibles a la vez.
**Talking points:** Cerrar preguntando por qué el `Footer` no se actualiza solo todavía (gancho para próximas lecciones).
**Timing:** 12 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Tu primer contador
**Content:**
- `Contador.tsx` con `useState(0)`
- Botón que suma 1 y botón que resta 1

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Botón de "me gusta"
**Content:**
- Estado `meGusta` (booleano) y `cantidadLikes` (número)
- El texto del botón cambia según el estado con un ternario

**Visual note:** Badge verde "Fijación".
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Tarea completable
**Content:**
- `TarjetaTarea` con `useState(false)` para `completada`
- Clic alterna el estado y tacha el texto
- Probar con las 3 tarjetas del Módulo 02, cada una independiente

**Visual note:** Badge púrpura "Integración".
**Timing:** 12 min

---

## Slide 13 — Practice Slide: Desafío opcional — Contador con paso configurable
**Content:**
- Agregar estado `paso` (entre 1 y 5)
- El botón "Sumar" ahora suma `paso`, no siempre 1

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Un hook se llama adentro del componente, al principio de la función
- `useState` devuelve `[valor, setValor]`
- Llamar a `set...` dispara un re-render; nunca mutar el estado directamente
- Eventos en camelCase, con función flecha para no ejecutar antes de tiempo
- Cada instancia de un componente tiene su propio estado independiente

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 15 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Renderizado condicional
- Vamos a decidir qué se muestra u oculta según el estado

**Visual note:** Logo/marca de cierre.
**Talking points:** Conectar con la pregunta abierta sobre el `Footer`.
**Timing:** 1 min
