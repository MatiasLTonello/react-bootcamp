# Practicando props y composición

**Módulo:** Módulo 02 — Componentes y Props
**Lección:** 03
**Objetivo de aprendizaje:** Poder construir una interfaz compuesta por varios componentes que reciben datos mediante props, combinando composición y props para armar la base visual de la TODO List.

---

## Repaso

En las últimas dos clases aprendiste a pasarle datos a un componente mediante **props** tipadas con TypeScript, y a combinar componentes entre sí mediante **composición**, incluyendo la prop especial `children` para armar contenedores reutilizables. Hoy no vemos ningún concepto nuevo: vamos a usar todo eso junto para construir, de punta a punta, la base visual completa de nuestro proyecto final — la TODO List.

## Introducción

Hasta ahora practicamos props y composición por separado, con ejemplos chicos y sueltos. Hoy los juntamos en un solo proyecto: vamos a construir la pantalla de una TODO List que se ve completa —con encabezado, una lista de tareas, y un pie con el total— pero todavía sin ningún tipo de interactividad. No vas a poder tocar un botón para agregar o completar una tarea; todas las tareas van a estar "escritas a mano" en el código, pasadas como props a mano, tal como hicimos hasta ahora.

Puede sonar raro construir algo que "no hace nada" todavía, pero es exactamente el paso que necesitamos: primero construimos bien la estructura visual con componentes bien pensados, y recién en el próximo módulo —cuando aprendamos `useState`, eventos y renderizado de listas— le damos vida real. Al terminar esta lección vas a tener la base completa de tu TODO List lista para conectarle interactividad.

## Explicación guiada

Como dijimos, no hay conceptos nuevos hoy — pero antes de meternos de lleno en la práctica, repasemos un plan claro de qué vamos a construir y algunas buenas costumbres a tener en cuenta.

### El plan de componentes de hoy

Vamos a construir estas piezas:

- **`TarjetaTarea`**: un componente que recibe props (`texto: string`, `prioridad: "alta" | "media" | "baja"`) y muestra una tarea individual.
- **`ListaDeTareas`**: un componente contenedor que recibe `titulo: string` y `children`, y envuelve varias `TarjetaTarea` adentro.
- **`Encabezado`** y **`Footer`**: componentes simples con props propias, para darle marco a la pantalla completa.

La idea es que `App.tsx` combine todo esto: un `Encabezado`, un `ListaDeTareas` que contenga varias `TarjetaTarea` como `children`, y un `Footer`.

### Buenas costumbres para tener en cuenta

- **Un componente, una responsabilidad clara.** `TarjetaTarea` solo se preocupa por mostrar una tarea; no le importa cuántas tareas hay en total ni cómo se combinan entre sí.
- **Nombrá las props de forma clara y consistente.** Si `texto` es el nombre de la prop en `TarjetaTarea`, no lo llames `descripcion` en otro componente parecido sin una buena razón — la consistencia ayuda a leer el código de todo el proyecto.
- **Los datos "de mentira" (hardcodeados) están bien por ahora.** No hace falta ningún array ni ningún `.map()` todavía — eso lo vamos a ver recién en el Módulo 03. Hoy, cada `TarjetaTarea` se escribe a mano, una por una, con sus propias props.

## Demo en vivo

El docente va a construir la base de la TODO List paso a paso:

1. Crear `TarjetaTarea.tsx` con la interface `TarjetaTareaProps` (`texto: string`, `prioridad: "alta" | "media" | "baja"`), mostrando el texto de la tarea y la prioridad en un `<div>`.
2. Crear `ListaDeTareas.tsx` como contenedor, con props `titulo: string` y `children: React.ReactNode`, mostrando el título y luego el contenido envuelto en un `<div className="lista-de-tareas">`.
3. En `App.tsx`, usar `<ListaDeTareas titulo="Mis tareas">` envolviendo tres `<TarjetaTarea />` con distinto texto y prioridad cada una.
4. Agregar un `Encabezado` (con prop `nombreApp: string`) arriba, y un `Footer` (con prop `totalTareas: number`, pasado "a mano" como el número 3) abajo.
5. Mostrar el resultado completo en el navegador y remarcar: "esto ya se ve como una app real, aunque todavía no hace nada al hacer clic en ningún lado — eso viene en el próximo módulo".

## Práctica guiada y ejercicios

Hoy el tiempo de clase se reparte casi todo en práctica. Los ejercicios están pensados para hacerse en orden, ya que cada uno construye sobre el anterior.

**Ejercicio 1 — TarjetaTarea (fijación)**
Creá `TarjetaTarea.tsx` con props `texto: string` y `prioridad: "alta" | "media" | "baja"`. Mostrá ambos datos dentro de un `<div>`. Usalo tres veces en `App.tsx` con tareas y prioridades distintas.
*Pista: para tipar `prioridad` como uno de tres valores posibles, se escribe `prioridad: "alta" | "media" | "baja"` en la interface — TypeScript te va a marcar error si pasás cualquier otro string.*

**Ejercicio 2 — ListaDeTareas como contenedor (fijación)**
Creá `ListaDeTareas.tsx` con props `titulo: string` y `children: React.ReactNode`. Usalo para envolver las tres `TarjetaTarea` del Ejercicio 1, mostrando el título arriba de todas ellas.

**Ejercicio 3 — Armando la pantalla completa (integración)**
Combiná en `App.tsx`: un `Encabezado` (con prop `nombreApp: string`, por ejemplo "Mi TODO List"), tu `ListaDeTareas` con las tres tareas adentro, y un `Footer` (con prop `totalTareas: number`, que por ahora vas a pasar "a mano" contando cuántas `TarjetaTarea` pusiste). El resultado debería verse como una pantalla completa de una app de tareas, aunque nada sea interactivo todavía.
*Pista: `totalTareas` no se calcula solo — como no tenemos estado ni arrays todavía, simplemente contás a mano cuántas tarjetas escribiste y pasás ese número.*

**Desafío opcional — EtiquetaPrioridad con color dinámico**
Creá un componente `EtiquetaPrioridad.tsx` que reciba `prioridad: "alta" | "media" | "baja"` y muestre un pequeño texto con un color de fondo distinto según el valor. Para esto, usá un objeto de "mapa" en vez de si-entonces, por ejemplo:
```tsx
const colores = {
  alta: "#e74c3c",
  media: "#f1c40f",
  baja: "#2ecc71",
};
```
y usá `colores[prioridad]` como el color de fondo (`style={{ backgroundColor: colores[prioridad] }}`). Usá este componente adentro de cada `TarjetaTarea`, pasándole la misma prop `prioridad` que ya recibe. El objetivo es practicar cómo un valor de prop puede decidir un estilo distinto, sin necesitar todavía renderizado condicional (eso lo vamos a ver formalmente en el Módulo 03).

## Resumen

- Props y composición se pueden combinar libremente: un contenedor (`ListaDeTareas`) puede envolver varios componentes con props propias (`TarjetaTarea`).
- Un buen plan de componentes divide la pantalla en piezas con una responsabilidad clara cada una.
- Todavía no usamos arrays ni `.map()` para generar las tareas — eso es intencional, y lo vamos a incorporar recién con estado y renderizado de listas.
- Ya tenés la base visual completa de tu TODO List: encabezado, lista de tareas compuesta por tarjetas individuales, y pie de página.
- Nombrar las props de forma clara y consistente en todo el proyecto ayuda mucho a que el código se mantenga legible a medida que crece.

## Qué sigue

Con esto cerramos el **Módulo 02 — Componentes y Props**. En el **Módulo 03 — Estado e Interactividad** vamos a aprender `useState` para que los datos puedan cambiar con el tiempo, manejo de eventos para reaccionar a clics y otras acciones del usuario, y renderizado condicional y de listas para generar automáticamente una `TarjetaTarea` por cada tarea que exista, en vez de escribirlas todas a mano como hicimos hoy. Ahí es donde tu TODO List va a empezar, por primera vez, a funcionar de verdad: vas a poder agregar, completar y eliminar tareas en tiempo real.
