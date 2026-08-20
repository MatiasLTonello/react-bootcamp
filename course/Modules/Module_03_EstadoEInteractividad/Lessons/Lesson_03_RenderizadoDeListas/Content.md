# Renderizado de listas

**Módulo:** Módulo 03 — Estado e Interactividad
**Lección:** 03
**Objetivo de aprendizaje:** Poder guardar un array en estado y generar automáticamente un componente por cada elemento usando `.map()`, agregando y eliminando elementos del array de forma correcta (sin mutar el estado directamente).

---

## Repaso

Ya sabemos guardar datos que cambian (`useState`), reaccionar a eventos, y mostrar u ocultar partes de la interfaz según el estado (renderizado condicional). Pero seguimos con una limitación que arrastramos desde el Módulo 02: cada `TarjetaTarea` de la TODO List está escrita a mano en `App.tsx`, una por una. Si quisiéramos agregar una tarea nueva, tendríamos que escribir código de nuevo. Hoy eso se termina.

## Introducción

En el Módulo 02 usaron `.map()` en JavaScript puro para transformar arrays. Hoy vamos a usar esa misma herramienta para una de las cosas más comunes en cualquier interfaz: tomar un array de datos (tareas, productos, comentarios, lo que sea) y generar automáticamente un componente por cada elemento, sin escribir cada uno a mano.

Esto, combinado con `useState`, nos permite guardar **un array completo como estado** — por ejemplo, el array de tareas de la TODO List — y hacer que la interfaz se regenere sola cada vez que agregamos, eliminamos o modificamos un elemento. Al final de esta lección, tu TODO List va a poder agregar y eliminar tareas de verdad, con clics reales, por primera vez en todo el curso.

## Explicación guiada

### De componentes fijos a un array en estado

Hasta ahora teníamos algo así, con tareas escritas una por una:

```tsx
function App() {
  return (
    <ListaDeTareas titulo="Mis tareas" cantidadTareas={3}>
      <TarjetaTarea texto="Estudiar React" prioridad="alta" />
      <TarjetaTarea texto="Pasear al perro" prioridad="media" />
      <TarjetaTarea texto="Leer un libro" prioridad="baja" />
    </ListaDeTareas>
  );
}
```

Ahora vamos a guardar esas tareas como un **array dentro de un estado**, usando un `interface` para describir la forma de cada tarea:

```tsx
interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

function App() {
  const [tareas, setTareas] = useState<Tarea[]>([
    { id: 1, texto: "Estudiar React", prioridad: "alta", completada: false },
    { id: 2, texto: "Pasear al perro", prioridad: "media", completada: false },
    { id: 3, texto: "Leer un libro", prioridad: "baja", completada: false },
  ]);

  // ...
}
```

Fijate que cada tarea ahora tiene un `id` único. Esto va a ser fundamental en un momento: cuando generemos las tarjetas con `.map()`, React necesita una forma de identificar a cada una.

### Generando componentes con `.map()`

Para transformar el array de tareas en un array de elementos JSX, usamos `.map()` exactamente como en JavaScript puro:

```tsx
<ListaDeTareas titulo="Mis tareas" cantidadTareas={tareas.length}>
  {tareas.map((tarea) => (
    <TarjetaTarea
      key={tarea.id}
      texto={tarea.texto}
      prioridad={tarea.prioridad}
    />
  ))}
</ListaDeTareas>
```

Por cada objeto `tarea` del array, generamos un `<TarjetaTarea />` con sus props correspondientes. El resultado de `.map()` es un array de elementos JSX, y React sabe dibujar un array de elementos igual que dibujaría uno solo.

### La prop `key`: por qué React la necesita

Notaste el `key={tarea.id}` en el ejemplo de arriba. **Siempre que generamos una lista de elementos con `.map()`, cada elemento necesita una prop `key` única.** Esto le permite a React identificar qué elemento es cuál entre un render y el siguiente — por ejemplo, si eliminamos la tarea del medio, React necesita saber exactamente cuál sacar del DOM, en vez de recalcular las tres de nuevo desde cero.

Una regla simple: **usá un `id` estable de tus datos como `key` (no el índice de la posición en el array, salvo que no tengas otra opción)**. Si usás el índice (`tareas.map((tarea, indice) => ... key={indice})`) y la lista cambia de orden o se eliminan elementos del medio, React puede confundir qué tarjeta es cuál, generando bugs sutiles (por ejemplo, que el estado interno de "completada" de una tarjeta "salte" a otra tarea después de eliminar algo). Por eso, en la TODO List, cada tarea tiene su propio `id` desde que se crea.

### Agregando elementos: nunca mutar el array directamente

Un error muy común es intentar agregar un elemento así:

```tsx
tareas.push(nuevaTarea); // ❌ nunca hacer esto
```

Esto **modifica el array original directamente** (lo "muta"), y React no se entera de que el estado cambió — no dispara un re-render, porque la variable `tareas` sigue "siendo la misma" desde la perspectiva de React. La forma correcta es crear un **array nuevo**, usando el operador spread (`...`) que ya conocen de JavaScript, y pasárselo a `setTareas`:

```tsx
function agregarTarea() {
  const nuevaTarea: Tarea = {
    id: Date.now(), // una forma simple de generar un id único
    texto: `Tarea nueva #${tareas.length + 1}`,
    prioridad: "media",
    completada: false,
  };
  setTareas([...tareas, nuevaTarea]);
}
```

`[...tareas, nuevaTarea]` crea un array nuevo con todos los elementos anteriores más el nuevo al final. React compara que `tareas` "cambió" (es un array distinto al anterior) y dispara el re-render, regenerando la lista con `.map()`.

> Como todavía no vimos formularios (eso es el próximo módulo), por ahora vamos a agregar tareas con texto generado automáticamente (`Tarea nueva #N`). En el Módulo 04 vamos a reemplazar esto por un input real donde el usuario escribe el texto de la tarea.

### Eliminando elementos: `.filter()`

Para eliminar una tarea, usamos `.filter()` para crear un array nuevo que excluya al elemento que queremos sacar:

```tsx
function eliminarTarea(id: number) {
  setTareas(tareas.filter((tarea) => tarea.id !== id));
}
```

`.filter()` recorre el array y se queda solo con los elementos donde la condición es verdadera — en este caso, "todos menos el que tiene ese `id`". El resultado es un array nuevo, sin mutar el original, exactamente lo que `useState` necesita para detectar el cambio.

### Actualizando un elemento puntual: `.map()` de nuevo

Para marcar una tarea como completada dentro de un array (en vez de manejarlo con estado local en cada tarjeta, como hicimos en la Lección 01), usamos `.map()` para crear un array nuevo donde solo el elemento que nos interesa cambia:

```tsx
function alternarCompletada(id: number) {
  setTareas(
    tareas.map((tarea) =>
      tarea.id === id ? { ...tarea, completada: !tarea.completada } : tarea
    )
  );
}
```

Acá combinamos varias herramientas que ya conocen: `.map()` recorre todo el array; el ternario decide si ese elemento es el que hay que cambiar; y `{ ...tarea, completada: !tarea.completada }` usa spread de objetos para copiar todas las propiedades de la tarea y **sobrescribir solo `completada`**. El resto de las tareas se devuelven sin cambios.

## Demo en vivo

El docente va a:

1. En el proyecto de la TODO List, reemplazar las tres `TarjetaTarea` escritas a mano por un array `tareas` en estado (`useState<Tarea[]>`), con un `interface Tarea` que incluya `id`.
2. Usar `.map()` dentro de `ListaDeTareas` para generar las tarjetas dinámicamente, agregando `key={tarea.id}`.
3. Sacar el `key` a propósito y mostrar el warning en la consola del navegador ("Each child in a list should have a unique key prop"), para que aprendan a reconocerlo.
4. Agregar un botón "Agregar tarea" en `App.tsx` que llame a `agregarTarea` usando spread, mostrando cómo aparece una tarjeta nueva en pantalla sin recargar nada.
5. Agregar un botón "Eliminar" dentro de cada `TarjetaTarea` que reciba `onEliminar` como prop (una función) y la llame con su propio `id`, mostrando cómo `.filter()` saca la tarea de la lista.
6. Cerrar mostrando el mensaje de "¡No tenés tareas!" de la lección anterior apareciendo solo cuando se eliminan todas las tareas — conectando las tres lecciones del módulo en un solo resultado funcionando.

## Práctica guiada y ejercicios

**Ejercicio 1 — Lista de nombres (fijación)**
Creá un componente `ListaDeNombres.tsx` con un estado `nombres: string[]` inicializado con al menos 4 nombres. Usá `.map()` para mostrar cada nombre dentro de un `<li>`, dentro de un `<ul>`. No te olvides del `key` (podés usar el nombre mismo como `key` si no se repiten, aunque en general es mejor usar un `id`).

**Ejercicio 2 — Agregar y eliminar nombres (fijación)**
Sobre el componente anterior, agregá un botón "Agregar nombre" que sume un nombre nuevo al array (por ejemplo, `"Invitado " + (nombres.length + 1)`) usando spread, y un botón "Eliminar" al lado de cada nombre que lo saque de la lista usando `.filter()`.
*Pista: para identificar cuál eliminar sin usar `id`, podés filtrar por el valor exacto del nombre, aunque lo ideal a largo plazo es siempre tener un identificador único.*

**Ejercicio 3 — TODO List dinámica completa (integración)**
En tu proyecto de la TODO List, migrá las tareas a un array en estado (`useState<Tarea[]>`) con un `interface Tarea` que incluya `id`, `texto`, `prioridad` y `completada`. Generá las tarjetas con `.map()` y `key={tarea.id}`. Agregá:
- Un botón "Agregar tarea" en `App.tsx` que sume una tarea nueva con texto autogenerado.
- Un botón "Eliminar" dentro de cada `TarjetaTarea` (recibido como prop `onEliminar: (id: number) => void`) que elimine esa tarea puntual.
- El botón de completar de la Lección 01, ahora actualizando el array con `.map()` en vez de un estado local aislado en cada tarjeta.
- El mensaje de "¡No tenés tareas!" de la Lección 02, mostrado cuando `tareas.length === 0`.

**Desafío opcional — Filtro de tareas**
Agregá tres botones arriba de la lista: "Todas", "Pendientes" y "Completadas". Guardá en un estado separado (`filtro: "todas" | "pendientes" | "completadas"`) cuál está seleccionado, y antes de hacer `.map()`, aplicá un `.filter()` adicional sobre `tareas` según el filtro activo. Esto combina renderizado condicional, renderizado de listas y un estado nuevo, todo junto.

## Resumen

- Un array se puede guardar directamente en `useState` (por ejemplo, `useState<Tarea[]>([...])`), y `.map()` genera un componente por cada elemento.
- Cada elemento generado con `.map()` necesita una prop `key` única y estable (idealmente un `id`, no el índice de posición).
- **Nunca se muta el array de estado directamente** (nada de `.push()` sobre el array de estado); siempre se crea un array nuevo con spread (`[...array, nuevo]`), `.filter()` (para eliminar) o `.map()` (para actualizar un elemento puntual) y se lo pasa a la función `set...`.
- Combinando `useState` de arrays, `.map()` y renderizado condicional, la TODO List ya puede agregar, eliminar y completar tareas de verdad.
- Este es el cierre natural del módulo: estado, eventos, condicionales y listas trabajando juntos en una sola pantalla funcional.

## Qué sigue

Con esto cerramos el **Módulo 03 — Estado e Interactividad**. Tu TODO List ya reacciona a clics, agrega y elimina tareas, y muestra mensajes según el estado — pero todavía agregamos tareas con texto autogenerado, porque nos falta una pieza: capturar lo que el usuario escribe. Eso es exactamente lo que vamos a resolver en el **Módulo 04 — Formularios**, donde vamos a aprender inputs controlados para que el usuario pueda escribir el texto de cada tarea nueva antes de agregarla.
