# useContext aplicado a la TODO List

**Módulo:** Módulo 06 — useContext en la Práctica
**Lección:** 02
**Objetivo de aprendizaje:** Poder diseñar y aplicar un `TareasContext` propio que centralice el estado de las tareas y sus funciones (agregar, completar, eliminar) en la TODO List del TP final, eliminando el prop drilling entre sus componentes.

---

## Repaso

En la lección anterior aprendieron el patrón de tres pasos de Context — `createContext`, `Provider`, `useContext` — y lo practicaron con ejemplos como un contador, un tema visual y un carrito de compras. Vieron que Context sirve para compartir tanto datos como funciones que actualizan el estado, sin pasarlos por props a través de componentes intermedios que no los necesitan.

Hoy dejamos los ejemplos de práctica y vamos directo al código real de nuestro TP: la TODO List.

## Introducción

Si ya armaron su TODO List con un componente `App` que maneja el estado de las tareas con `useState`, seguramente se encontraron con esto: `App` tiene el array de tareas y las funciones `agregarTarea`, `completarTarea` y `eliminarTarea`, pero quien realmente necesita usarlas está en componentes como `FormularioTarea`, `ListaDeTareas`, `Tarea` o `Contador` — algunos anidados dentro de otros. Para que esos datos y funciones lleguen, probablemente terminaron pasando props a través de componentes que ni siquiera las usan directamente, solo para que sigan "bajando" hasta donde hacen falta.

Hoy vamos a resolver ese problema de una vez por todas para el TP: vamos a crear un `TareasContext` que centralice el estado de las tareas y todas sus funciones, y vamos a hacer que cualquier componente de la TODO List pueda leerlas y modificarlas directamente, sin heredar nada de sus padres. Al terminar esta lección, la TODO List del TP va a tener una arquitectura mucho más prolija, y ustedes van a entender por qué Context es una herramienta tan usada en apps reales de React.

## Explicación guiada

### Paso 1: Identificar qué necesita viajar por el contexto

Antes de escribir código, conviene listar qué datos y funciones necesitan varios componentes de la TODO List al mismo tiempo. Para nuestro TP, típicamente es:

- `tareas`: el array de tareas (`{ id, texto, completada }[]`).
- `agregarTarea(texto: string)`: agrega una tarea nueva.
- `completarTarea(id: string)`: alterna el estado `completada` de una tarea.
- `eliminarTarea(id: string)`: saca una tarea del array.

Todo esto hoy vive con `useState` en `App`, y es exactamente lo que va a viajar por el `TareasContext`.

### Paso 2: Crear el TareasContext

```tsx
// TareasContext.tsx
import { createContext, useContext } from "react";

export type Tarea = {
  id: string;
  texto: string;
  completada: boolean;
};

type TareasContextType = {
  tareas: Tarea[];
  agregarTarea: (texto: string) => void;
  completarTarea: (id: string) => void;
  eliminarTarea: (id: string) => void;
};

export const TareasContext = createContext<TareasContextType | undefined>(undefined);

export function useTareas() {
  const contexto = useContext(TareasContext);
  if (!contexto) {
    throw new Error("useTareas debe usarse dentro de un TareasContext.Provider");
  }
  return contexto;
}
```

Fijate que agrupamos **todo** lo relacionado a las tareas en un mismo contexto, en vez de crear uno separado por cada función. Eso es intencional: son datos y operaciones que conceptualmente pertenecen juntos.

### Paso 3: Mover la lógica de estado a un componente Provider propio

En vez de armar el `value` del Provider directamente adentro de `App`, conviene crear un componente `TareasProvider` que encapsule toda la lógica de estado:

```tsx
// TareasProvider.tsx
import { useState, type ReactNode } from "react";
import { TareasContext, type Tarea } from "./TareasContext";

export function TareasProvider({ children }: { children: ReactNode }) {
  const [tareas, setTareas] = useState<Tarea[]>([]);

  const agregarTarea = (texto: string) => {
    const nuevaTarea: Tarea = { id: crypto.randomUUID(), texto, completada: false };
    setTareas((tareasActuales) => [...tareasActuales, nuevaTarea]);
  };

  const completarTarea = (id: string) => {
    setTareas((tareasActuales) =>
      tareasActuales.map((tarea) =>
        tarea.id === id ? { ...tarea, completada: !tarea.completada } : tarea
      )
    );
  };

  const eliminarTarea = (id: string) => {
    setTareas((tareasActuales) => tareasActuales.filter((tarea) => tarea.id !== id));
  };

  return (
    <TareasContext.Provider value={{ tareas, agregarTarea, completarTarea, eliminarTarea }}>
      {children}
    </TareasContext.Provider>
  );
}
```

`children` es la prop especial de React que representa "lo que sea que pongamos adentro" de este componente cuando lo usemos como una etiqueta con contenido — es la forma estándar de escribir un componente que envuelve a otros.

### Paso 4: Envolver la app con el Provider

```tsx
// App.tsx
import { TareasProvider } from "./TareasProvider";

function App() {
  return (
    <TareasProvider>
      <FormularioTarea />
      <Contador />
      <ListaDeTareas />
    </TareasProvider>
  );
}
```

Notá que `App` ya no tiene ni `useState` ni las funciones de las tareas — toda esa responsabilidad se mudó a `TareasProvider`. `App` quedó mucho más simple: solo arma la estructura visual general.

### Paso 5: Consumir el contexto en cada componente

```tsx
// FormularioTarea.tsx
function FormularioTarea() {
  const [texto, setTexto] = useState("");
  const { agregarTarea } = useTareas();

  const manejarSubmit = (evento: React.FormEvent) => {
    evento.preventDefault();
    if (texto.trim() === "") return;
    agregarTarea(texto);
    setTexto("");
  };

  return (
    <form onSubmit={manejarSubmit}>
      <input value={texto} onChange={(e) => setTexto(e.target.value)} />
      <button type="submit">Agregar</button>
    </form>
  );
}
```

```tsx
// ListaDeTareas.tsx
function ListaDeTareas() {
  const { tareas } = useTareas();

  if (tareas.length === 0) return <p>No hay tareas todavía.</p>;

  return (
    <ul>
      {tareas.map((tarea) => (
        <Tarea key={tarea.id} tarea={tarea} />
      ))}
    </ul>
  );
}
```

```tsx
// Tarea.tsx
function Tarea({ tarea }: { tarea: TareaType }) {
  const { completarTarea, eliminarTarea } = useTareas();

  return (
    <li style={{ textDecoration: tarea.completada ? "line-through" : "none" }}>
      <span onClick={() => completarTarea(tarea.id)}>{tarea.texto}</span>
      <button onClick={() => eliminarTarea(tarea.id)}>Eliminar</button>
    </li>
  );
}
```

```tsx
// Contador.tsx
function Contador() {
  const { tareas } = useTareas();
  const pendientes = tareas.filter((t) => !t.completada).length;

  return <p>Tareas pendientes: {pendientes}</p>;
}
```

Notá algo importante: `Tarea` sigue recibiendo `tarea` como prop desde `ListaDeTareas` (eso **no** es prop drilling — es el flujo normal de "un padre le pasa a su hijo directo el dato que le corresponde"). Lo que sacamos del medio son las props que solo servían para "atravesar" componentes que no las usaban. Context no elimina las props en general; elimina las props que viajaban por niveles que no las necesitaban.

## Demo en vivo

El docente parte del código de la TODO List tal como quedó al final del módulo anterior (con prop drilling real entre `App`, `Contenedor`, `FormularioTarea`, `ListaDeTareas`, `Tarea` y `Contador`) y refactoriza en vivo:

1. Mostrar el árbol de componentes actual y señalar en el código exactamente qué props viajan "de paso" por `Contenedor` sin que ese componente las use.
2. Crear `TareasContext.tsx` con el tipo `Tarea` y `TareasContextType`.
3. Crear `TareasProvider.tsx`, moviendo el `useState` de tareas y las tres funciones (`agregarTarea`, `completarTarea`, `eliminarTarea`) desde `App` hacia el Provider.
4. Envolver `App` con `<TareasProvider>`, dejando `App` mucho más simple.
5. Ir componente por componente (`FormularioTarea`, `Contador`, `ListaDeTareas`, `Tarea`) reemplazando las props recibidas por `useTareas()`.
6. Correr la app entre cada paso para confirmar que el comportamiento visual no cambió.
7. Cerrar mostrando el "antes" y el "después" lado a lado: cuántas props viajaban por `Contenedor` antes (cero después) y cuántas líneas de código de `App` se simplificaron.

## Práctica guiada y ejercicios

**Ejercicio 1 — Migrar tu propia TODO List a Context (integración)**

Consigna: tomando el código de tu propia TODO List (la que vienen construyendo como TP), aplicá los 5 pasos vistos en la Explicación guiada:
1. Crear `TareasContext.tsx` con el tipo de las tareas y el tipo del contexto.
2. Crear `TareasProvider.tsx` moviendo el `useState` y las funciones de agregar/completar/eliminar.
3. Envolver tu componente raíz con `<TareasProvider>`.
4. Reemplazar las props de tareas y funciones en cada componente por `useTareas()`.
5. Verificar que la app siga funcionando exactamente igual que antes del refactor.

*Pista:* Hacelo de a un componente por vez y probá la app después de cada cambio — es mucho más fácil detectar un error en un componente que revisar todo el árbol de una sola vez al final.

**Ejercicio 2 — Agregar una función nueva al contexto (integración)**

Consigna: agregá al `TareasContext` una función `editarTarea(id: string, nuevoTexto: string)` que permita cambiar el texto de una tarea existente, y usala desde un botón "Editar" en el componente `Tarea` (podés usar un `prompt()` simple para pedir el nuevo texto, o un input que se muestre condicionalmente).

*Pista:* Seguí el mismo patrón que `completarTarea`: usar `setTareas` con `map`, devolviendo una copia modificada solo de la tarea que coincide con el `id`.

**Ejercicio 3 — Filtro de tareas usando el contexto (integración)**

Consigna: agregá al `TareasContext` un estado `filtro: "todas" | "pendientes" | "completadas"` y una función `cambiarFiltro`. Usá `filtro` dentro de `ListaDeTareas` para mostrar solo las tareas correspondientes, y agregá tres botones (en un componente nuevo, `FiltrosTareas`) que llamen a `cambiarFiltro` con cada opción. Ningún componente entre `App` y `FiltrosTareas` o `ListaDeTareas` debería recibir el filtro como prop.

*Pista:* El filtrado en sí (`filter` sobre el array de `tareas`) puede hacerse directamente dentro de `ListaDeTareas`, usando `tareas` y `filtro` que vienen del contexto — no hace falta guardar la lista filtrada en un estado aparte.

**Desafío opcional — Persistencia con localStorage integrada al Provider**

Si ya vieron `localStorage` en JavaScript, extendé `TareasProvider` para que:
- Al iniciar, lea las tareas guardadas en `localStorage` (si existen) como valor inicial del `useState`.
- Cada vez que `tareas` cambie, guarde el array actualizado en `localStorage` usando `useEffect`.

De esta forma, recargar la página no borra las tareas del usuario. Este ejercicio combina tres herramientas que ya conocen (`useState`, `useEffect`, Context) en una sola pieza de funcionalidad real.

## Resumen

- Cuando varios componentes de una app necesitan el mismo estado y las mismas funciones para modificarlo, conviene agruparlos en un solo contexto (no uno por cada dato suelto).
- Es un buen patrón crear un componente `Provider` propio (por ejemplo `TareasProvider`) que encapsule el `useState` y toda la lógica de actualización, en vez de escribirla directamente en `App`.
- Context no elimina todas las props — solo elimina las que viajaban "de paso" por componentes que no las usaban. Un padre le sigue pasando props directamente a su hijo cuando corresponde (como `Tarea` recibiendo `tarea`).
- Migrar una app existente a Context conviene hacerlo de a un componente por vez, verificando que todo siga funcionando en cada paso.
- Con esta refactorización, la TODO List del TP queda con una arquitectura mucho más cercana a cómo se organizan apps reales de React.

## Qué sigue

En el próximo módulo — **Módulo 07: Custom Hooks, useRef y useMemo** — van a formalizar el patrón que ya usaron hoy sin nombrarlo del todo (el hook `useTareas()` que envuelve `useContext`) como un **custom hook**, y van a sumar dos herramientas nuevas para casos puntuales: `useRef` para acceder a elementos del DOM o guardar valores que no disparan un re-render, y `useMemo` para evitar recalcular cosas costosas innecesariamente. La TODO List, ahora organizada con Context, va a ser la base sobre la que sigan sumando estas mejoras.
