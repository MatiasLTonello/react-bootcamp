# Persistiendo datos con localStorage

**Módulo:** Módulo 05 — Efectos y Comunicación entre Componentes
**Lección:** 02
**Objetivo de aprendizaje:** Poder usar `useEffect` junto con `localStorage` para que los datos de un componente sobrevivan a recargar la página, aplicándolo directamente a la persistencia de la TODO List.

---

## Repaso

La clase pasada conocimos `useEffect`: aprendimos que sirve para sincronizar un componente con algo externo a React, que su segundo argumento (el array de dependencias) controla cuándo se re-ejecuta, y que algunos efectos necesitan una función de cleanup para frenar lo que arrancaron. Hoy vamos a usar todo eso para resolver un problema muy concreto de nuestra TODO List: **que las tareas no desaparezcan cada vez que recargamos la página**.

## Introducción

Probá esto ahora mismo: abrí la TODO List que vienen construyendo, agreguen un par de tareas, y recarguen la página (F5). ¿Qué pasó? Las tareas desaparecieron. Esto tiene una explicación simple: el estado de React (`useState`) vive solamente en la memoria del navegador mientras la página está abierta. Apenas recargamos, React vuelve a arrancar desde cero, y ese estado se pierde.

Ya conocen `localStorage` de JavaScript puro: un espacio del navegador donde se puede guardar información como texto, que persiste incluso si cerramos la pestaña. Hoy vamos a combinar `localStorage` con `useEffect` para que la TODO List:
1. Al abrirse, **lea** las tareas guardadas la última vez (si las hay).
2. Cada vez que la lista de tareas **cambie** (se agregue, elimine o marque una tarea), la **guarde** automáticamente en `localStorage`.

Al terminar esta lección, tu TODO List del TP va a sobrevivir a un F5 — un salto enorme en que se sienta como una aplicación real.

## Explicación guiada

### Repaso rápido de localStorage

`localStorage` guarda únicamente strings. Como nuestras tareas van a ser un array de objetos, necesitamos convertirlas a texto antes de guardarlas, y convertirlas de vuelta a un array de objetos al leerlas:

```ts
// Guardar: de array de objetos a string
localStorage.setItem("tareas", JSON.stringify(tareas));

// Leer: de string a array de objetos
const tareasGuardadas = localStorage.getItem("tareas");
const tareas = tareasGuardadas ? JSON.parse(tareasGuardadas) : [];
```

`JSON.stringify` convierte un valor de JavaScript/TypeScript a texto en formato JSON, y `JSON.parse` hace el camino inverso. Si no hay nada guardado todavía (por ejemplo, la primera vez que alguien abre la app), `localStorage.getItem` devuelve `null`, así que hay que contemplar ese caso con un array vacío por defecto.

### Guardar automáticamente cada vez que cambian las tareas

Queremos que, cada vez que el estado `tareas` cambie, se guarde solo en `localStorage`, sin que nosotros tengamos que acordarnos de hacerlo en cada función que agrega, elimina o marca una tarea. Ahí es donde entra `useEffect` con `tareas` como dependencia:

```tsx
interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

function TodoApp() {
  const [tareas, setTareas] = useState<Tarea[]>([]);

  useEffect(() => {
    localStorage.setItem("tareas", JSON.stringify(tareas));
  }, [tareas]);

  // ...resto del componente
}
```

Con esto, ya no importa si la tarea se agregó, se eliminó o se marcó como completada: cualquier cambio en `tareas` dispara este efecto, que guarda la versión actualizada. Es la misma idea de "sincronizar" que vimos la clase pasada, aplicada a un caso real del TP.

### Leer los datos guardados al abrir la app

Ahora necesitamos el camino inverso: que, apenas se abre la app, se lean las tareas guardadas (si existen) y se usen como estado inicial. Para esto, `useState` acepta una **función inicializadora**: en vez de pasarle un valor fijo, le pasamos una función que React ejecuta una sola vez, al montar el componente, para calcular el estado inicial.

```tsx
function leerTareasGuardadas(): Tarea[] {
  const guardado = localStorage.getItem("tareas");
  return guardado ? JSON.parse(guardado) : [];
}

function TodoApp() {
  const [tareas, setTareas] = useState<Tarea[]>(leerTareasGuardadas);

  useEffect(() => {
    localStorage.setItem("tareas", JSON.stringify(tareas));
  }, [tareas]);

  // ...
}
```

Fijate que le pasamos `leerTareasGuardadas` (la función, sin ejecutarla con paréntesis) directamente a `useState`. React se encarga de ejecutarla una única vez, la primera vez que el componente se monta, y usa lo que devuelve como valor inicial del estado. Esto evita leer `localStorage` en cada render — solo lo leemos al arrancar.

### ¿Por qué no usar un useEffect para leer también?

Se podría leer con otro `useEffect` de array vacío `[]` que haga un `setTareas(leerTareasGuardadas())`, pero eso implicaría que el componente se renderiza primero con un array vacío, y recién después (una vez ejecutado el efecto) se actualiza con los datos reales — se vería un parpadeo de "lista vacía" antes de mostrar las tareas guardadas. Usar la función inicializadora de `useState` evita ese parpadeo, porque el valor correcto está disponible desde el primer render.

## Demo en vivo

El docente va a trabajar directamente sobre el proyecto de la TODO List del TP (o una copia de práctica con la misma estructura):

1. Mostrar el problema en vivo: agregar tareas, recargar la página, y que desaparezcan.
2. Escribir la función `leerTareasGuardadas` y conectarla como inicializador de `useState`.
3. Agregar el `useEffect` que guarda `tareas` en `localStorage` cada vez que cambia, con `[tareas]` como dependencia.
4. Recargar la página en vivo y mostrar que ahora las tareas persisten.
5. Abrir las herramientas de desarrollador del navegador (pestaña Application → Local Storage) para que vean el JSON guardado con sus propios ojos.
6. Marcar una tarea como completada, eliminar otra, y mostrar cómo el `localStorage` se actualiza solo en cada cambio, sin tener que llamar a `localStorage.setItem` manualmente en cada función.

Código final de referencia para la demo:

```tsx
import { useEffect, useState } from "react";

interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

function leerTareasGuardadas(): Tarea[] {
  const guardado = localStorage.getItem("tareas");
  return guardado ? JSON.parse(guardado) : [];
}

function TodoApp() {
  const [tareas, setTareas] = useState<Tarea[]>(leerTareasGuardadas);

  useEffect(() => {
    localStorage.setItem("tareas", JSON.stringify(tareas));
  }, [tareas]);

  function agregarTarea(texto: string, prioridad: "alta" | "media" | "baja") {
    setTareas([...tareas, { id: Date.now(), texto, prioridad, completada: false }]);
  }

  function alternarCompletada(id: number) {
    setTareas(
      tareas.map((t) => (t.id === id ? { ...t, completada: !t.completada } : t))
    );
  }

  function eliminarTarea(id: number) {
    setTareas(tareas.filter((t) => t.id !== id));
  }

  return (
    <div>
      {/* formulario y lista de tareas */}
    </div>
  );
}

export default TodoApp;
```

## Práctica guiada y ejercicios

**Ejercicio 1 — Persistir un contador (fijación)**
Starter code: un `Contador.tsx` con un botón de "+1" que usa `useState`. Consigna: hacé que el valor del contador se guarde en `localStorage` cada vez que cambia (con `useEffect`), y que al recargar la página el contador arranque desde el último valor guardado (usando la función inicializadora de `useState`).

**Ejercicio 2 — Persistiendo la TODO List (integración)**
Sobre tu propio proyecto del TP: aplicá lo visto en la demo para que las tareas de tu TODO List persistan en `localStorage`. Verificá que funcione recargando la página después de agregar, completar y eliminar tareas. Pista: revisá la pestaña "Application → Local Storage" del navegador para confirmar que los datos se están guardando con el formato esperado.

**Ejercicio 3 — Persistir una preferencia simple (integración)**
Agregá a tu TODO List un filtro de "Mostrar solo pendientes" / "Mostrar todas" (podés usar un estado booleano o un string). Hacé que esa preferencia también se guarde en `localStorage` con su propia clave (por ejemplo, `"filtro"`), independiente de la clave de las tareas, y que se recupere al recargar la página.

**Desafío opcional — Botón de "Vaciar todo" (desafío)**
Agregá un botón que borre todas las tareas, tanto del estado como de `localStorage` (usando `localStorage.removeItem` o guardando un array vacío). Pensá y probá: ¿alcanza con hacer `setTareas([])`, o hace falta algo más para que `localStorage` también quede vacío? Confirmá tu respuesta mirando la pestaña de Local Storage del navegador.

## Resumen

- El estado de `useState` vive solo en memoria mientras la página está abierta — se pierde al recargar, a menos que lo persistamos.
- `localStorage` guarda únicamente strings: hay que usar `JSON.stringify` para guardar objetos/arrays y `JSON.parse` para recuperarlos.
- Un `useEffect` con `[tareas]` como dependencia guarda automáticamente en `localStorage` cada vez que las tareas cambian, sin tener que acordarnos en cada función.
- Pasarle una **función inicializadora** a `useState` (en vez de un valor fijo) permite leer el dato guardado una sola vez, al montar, evitando el parpadeo de mostrar una lista vacía antes de tiempo.
- Con esto, la TODO List del TP ya se comporta como una aplicación real: los datos sobreviven a recargar la página.

## Qué sigue

En la próxima lección — **Lección 03: Prop drilling, el dolor de pasar props** — vamos a dejar `useEffect` de lado por un momento y vamos a mirar un problema distinto que aparece a medida que la TODO List crece en componentes: pasar información a través de varios niveles de componentes que ni siquiera la necesitan, solo para que llegue a quien sí la necesita. Vamos a sentir ese dolor en carne propia antes de resolverlo con `useContext` en el Módulo 06.
