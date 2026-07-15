# useState y manejo de eventos

**Módulo:** Módulo 03 — Estado e Interactividad
**Lección:** 01
**Objetivo de aprendizaje:** Poder usar el hook `useState` para guardar un valor que cambia con el tiempo, y manejar eventos de clic para actualizar ese valor, entendiendo por qué el componente se vuelve a dibujar solo cuando el estado cambia.

---

## Repaso

En el Módulo 02 armaron toda la base visual de la TODO List: `Encabezado`, `ListaDeTareas`, `TarjetaTarea` y `Footer`, comunicados entre sí con props. El problema es que todo estaba "congelado": las tres tareas de ejemplo estaban escritas a mano en `App.tsx`, y el número de `Footer` también lo contaban ustedes mismos. Nada cambiaba al hacer clic en ningún lado. Hoy eso se termina: vamos a aprender a guardar datos que **cambian con el tiempo dentro de un componente**, y a reaccionar a las acciones del usuario para actualizarlos.

## Introducción

Piensen en el botón de "me gusta" de cualquier red social: lo tocás, el corazón se pinta y el contador sube en el momento, sin recargar la página. Hasta ahora, en React, no tenemos forma de lograr eso — un componente solo sabe dibujar en base a las props que recibe desde afuera, y las props no cambian solas.

Lo que nos falta es una forma de decir: "este componente tiene un dato propio, que puede cambiar mientras la app está funcionando, y cuando cambia, quiero que la pantalla se actualice sola". Eso es exactamente el **estado** (`state`), y la herramienta para manejarlo es el hook `useState`. Junto con el manejo de eventos (reaccionar a un clic, por ejemplo), vamos a lograr hoy que una `TarjetaTarea` se pueda marcar como completada con solo tocarla — el primer pedacito de interactividad real de todo el curso.

## Explicación guiada

### ¿Qué es un hook?

Un **hook** es una función especial de React que empieza con la palabra `use` (`useState`, `useEffect`, etc.) y que nos permite "engancharnos" a funcionalidades internas de React desde un componente funcional — en este caso, la capacidad de recordar un valor entre renders. No hace falta entender la magia interna: alcanza con saber que los hooks se llaman siempre **adentro de un componente**, y siempre **al principio de la función**, nunca dentro de un `if` o un bucle.

### useState: guardar un valor que cambia

`useState` nos da dos cosas: el valor actual de un dato, y una función para actualizarlo. Se usa así:

```tsx
import { useState } from "react";

function Contador() {
  const [cantidad, setCantidad] = useState(0);

  return (
    <div>
      <p>Cantidad: {cantidad}</p>
      <button onClick={() => setCantidad(cantidad + 1)}>Sumar</button>
    </div>
  );
}
```

Desglosemos esto:

- `useState(0)` inicializa el estado con el valor `0`. Ese valor inicial solo se usa la primera vez que el componente se dibuja.
- Nos devuelve un **array con dos elementos**: el valor actual (`cantidad`) y una función para cambiarlo (`setCantidad`). Por convención, siempre se nombran así: `[valor, setValor]`.
- Cuando llamamos a `setCantidad(cantidad + 1)`, le decimos a React: "el nuevo valor de `cantidad` es este". React guarda ese nuevo valor y **vuelve a ejecutar el componente completo**, esta vez con el valor actualizado.

Con TypeScript, en la mayoría de los casos ni hace falta escribir el tipo a mano — TypeScript lo infiere solo a partir del valor inicial (`useState(0)` ya sabe que `cantidad` es `number`). Cuando el valor inicial no alcanza para inferir el tipo (por ejemplo, un estado que puede ser `string` o `null`), se puede indicar explícitamente entre `< >`:

```tsx
const [nombre, setNombre] = useState<string>("");
```

### Re-renderizado: la idea clave para entender React

Esta es la idea más importante de la lección: **cada vez que llamamos a la función `set...`, React vuelve a ejecutar la función del componente de punta a punta**, calcula el nuevo JSX, y actualiza en el navegador solo lo que cambió. A esto se lo llama **re-render**.

Esto explica por qué, en el ejemplo de arriba, el `<p>` con `{cantidad}` se actualiza solo: no hay ningún código que diga "cambiá el texto de este párrafo". Nosotros solo describimos "el párrafo muestra el valor de `cantidad`", y cada vez que `cantidad` cambia, React vuelve a calcular ese párrafo automáticamente. Esta es la idea de "declarativo" que vimos en la Lección 01 del curso, ahora aplicada con datos que realmente cambian.

Un detalle importante: **nunca hay que modificar una variable de estado directamente** (por ejemplo, `cantidad = cantidad + 1`). Eso no dispara un re-render, porque React no se entera del cambio. Siempre hay que usar la función `set...` que `useState` nos da.

### Manejo de eventos: reaccionar a lo que hace el usuario

Ya usaron `addEventListener` en JavaScript puro. En React, los eventos se manejan directamente como props especiales sobre los elementos JSX, en camelCase: `onClick`, `onChange`, `onSubmit`, etc. Reciben una función que se ejecuta cuando ocurre el evento:

```tsx
<button onClick={() => setCantidad(cantidad + 1)}>Sumar</button>
```

Ojo con un error muy común: `onClick={setCantidad(cantidad + 1)}` (sin la función flecha) **ejecuta la función inmediatamente al dibujar el componente**, no cuando se hace clic. Por eso siempre envolvemos la llamada en una función flecha: `onClick={() => ...}` significa "cuando se haga clic, ejecutá esto", en vez de "ejecutá esto ahora y usá el resultado como manejador".

También podemos definir el manejador como una función aparte, algo útil cuando la lógica es más larga:

```tsx
function Contador() {
  const [cantidad, setCantidad] = useState(0);

  function manejarClic() {
    setCantidad(cantidad + 1);
  }

  return <button onClick={manejarClic}>Sumar</button>;
}
```

Notá que acá sí pasamos `manejarClic` sin paréntesis (`onClick={manejarClic}`, no `onClick={manejarClic()}`) — le pasamos la función para que React la ejecute cuando corresponda, no el resultado de ejecutarla ya mismo.

### Aplicándolo a la TODO List: una tarea que se puede completar

Vamos a hacer que `TarjetaTarea` tenga su propio estado interno para saber si está completada:

```tsx
interface TarjetaTareaProps {
  texto: string;
  prioridad: "alta" | "media" | "baja";
}

function TarjetaTarea({ texto, prioridad }: TarjetaTareaProps) {
  const [completada, setCompletada] = useState(false);

  function alternarCompletada() {
    setCompletada(!completada);
  }

  return (
    <div className="tarjeta-tarea" onClick={alternarCompletada}>
      <p style={{ textDecoration: completada ? "line-through" : "none" }}>
        {texto}
      </p>
      <span>{prioridad}</span>
    </div>
  );
}
```

Cada `TarjetaTarea` maneja su propio `completada` de forma **independiente**: si hay tres tarjetas en pantalla, cada una tiene su propia "cajita" de estado, y tocar una no afecta a las demás. Esto es clave: el estado vive **adentro** del componente que lo declara, no se comparte automáticamente entre instancias distintas del mismo componente.

## Demo en vivo

El docente va a:

1. Crear un componente `Contador.tsx` desde cero, con `useState(0)` y un botón que suma de a uno. Mostrarlo funcionando y remarcar que ningún código dice "actualizá el texto" — React lo hace solo.
2. Provocar el error clásico de `onClick={sumar()}` (sin función flecha) y mostrar cómo el contador sube "solo" apenas se carga la página, sin haber tocado el botón. Corregirlo a `onClick={() => sumar()}` o `onClick={sumar}` (según cómo esté escrita la función) y explicar la diferencia.
3. Abrir el proyecto de la TODO List del Módulo 02 y modificar `TarjetaTarea.tsx` para agregar `useState(false)` para `completada`, con el `onClick` que alterna el valor y aplica `textDecoration: "line-through"` cuando está completada.
4. Poner varias `TarjetaTarea` en pantalla y marcar unas cuantas como completadas, mostrando que cada una es independiente de las demás.
5. Cerrar preguntando: "¿por qué el `Footer` de abajo no se actualiza solo aunque completemos tareas?" — dejar la pregunta abierta como gancho para las próximas lecciones (donde vamos a centralizar el estado).

## Práctica guiada y ejercicios

**Ejercicio 1 — Tu primer contador (fijación)**
Creá un componente `Contador.tsx` con `useState(0)` y dos botones: uno que suma 1 y otro que resta 1. Usalo dentro de `App.tsx`.
*Pista: acordate de que la función que va en `onClick` tiene que ser una función flecha (`() => ...`) si necesita usar el valor actual del estado.*

**Ejercicio 2 — Botón de "me gusta" (fijación)**
Creá un componente `BotonMeGusta.tsx` con un estado booleano `meGusta` (inicial en `false`) y un estado numérico `cantidadLikes` (inicial en `0`). Al hacer clic en el botón: si `meGusta` es `false`, pasalo a `true` y sumá 1 a `cantidadLikes`; si es `true`, pasalo a `false` y restá 1. Mostrá el texto del botón cambiando entre "❤️ Me gusta" y "💔 Ya no me gusta" según el estado (podés usar un operador ternario dentro del JSX: `{meGusta ? "💔 Ya no me gusta" : "❤️ Me gusta"}`).

**Ejercicio 3 — Tarea completable (integración)**
En tu proyecto de la TODO List, modificá `TarjetaTarea.tsx` para que tenga su propio estado `completada` (booleano, inicial `false`). Al hacer clic sobre la tarjeta, tiene que alternar entre completada y no completada, aplicando `textDecoration: "line-through"` al texto cuando está completada. Probá con las tres tarjetas que ya tenías del Módulo 02 y confirmá que cada una se comporta de forma independiente.

**Desafío opcional — Contador con paso configurable**
Extendé el `Contador` del Ejercicio 1 para que tenga un tercer estado, `paso` (inicial en `1`), y dos botones adicionales que aumenten o disminuyan el valor de `paso` (por ejemplo, entre 1 y 5). El botón de "Sumar" ahora debería sumar la cantidad indicada por `paso`, no siempre 1. Esto los obliga a manejar dos estados relacionados dentro del mismo componente.

## Resumen

- Un **hook** es una función especial de React (empieza con `use`) que se llama siempre adentro de un componente, al principio de la función.
- `useState(valorInicial)` devuelve un array `[valor, setValor]`: el valor actual del estado y la función para actualizarlo.
- Llamar a la función `set...` dispara un **re-render**: React vuelve a ejecutar el componente y actualiza en pantalla solo lo que cambió.
- Nunca se modifica el estado directamente (`cantidad = cantidad + 1`) — siempre se usa la función que `useState` provee.
- Los eventos en JSX se manejan con props en camelCase (`onClick`, `onChange`) que reciben una función, generalmente envuelta en una función flecha para que se ejecute recién cuando ocurre el evento, no antes.
- Cada instancia de un componente tiene su propia "cajita" de estado, independiente de las demás instancias del mismo componente.

## Qué sigue

En la próxima lección — **Lección 02: Renderizado condicional** — vamos a usar el estado `completada` que armamos hoy (y otros parecidos) para decidir **qué mostrar y qué no** en la interfaz: mensajes que aparecen solo si se cumple una condición, botones que cambian de texto, secciones que se muestran u ocultan. Es el paso natural después de tener estado que cambia: ahora que sabemos *que* algo cambia, falta decidir *qué se ve* en cada caso.
