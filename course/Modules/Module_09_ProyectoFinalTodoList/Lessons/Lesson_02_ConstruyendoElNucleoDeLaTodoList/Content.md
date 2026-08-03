# Construyendo el núcleo de la TODO List

**Módulo:** Módulo 09 — Proyecto Final: TODO List
**Lección:** 02
**Objetivo de aprendizaje:** Poder implementar la lógica funcional completa de agregar, completar, descompletar y eliminar tareas, integrando estado, un formulario controlado y renderizado condicional de listas en un solo proyecto.

---

## Repaso

En la lección anterior planificaron todo el proyecto: definieron los 7 requisitos funcionales, diseñaron el árbol de componentes (`App`, `TareasProvider`, `FormularioTarea`, `ListaDeTareas`, `TarjetaTarea`, `Contador`, `FiltrosTareas`), decidieron dónde vive cada estado, y dejaron la estructura inicial y los esqueletos vacíos listos. Hoy esas casillas vacías empiezan a llenarse de verdad: vamos a programar el corazón de la aplicación.

## Introducción

Hasta ahora, cada vez que practicaron `useState`, renderizado de listas o formularios controlados, lo hicieron en ejercicios chicos, pensados para practicar una sola cosa. Hoy es distinto: van a tener que hacer que varias piezas trabajen juntas dentro del mismo componente y entre componentes distintos, tal como pasa en cualquier aplicación real.

Al terminar esta lección, su TODO List va a poder agregar tareas escribiendo en un input, mostrarlas en una lista, marcarlas como completadas con un click, y eliminarlas — todo funcionando de punta a punta, con los datos viviendo en el lugar correcto según lo que planificaron. Es, probablemente, el salto más grande de todo el módulo: de "casillas vacías" a "aplicación que responde".

## Explicación guiada

### El estado central: la lista de tareas

Como definieron en la planificación, la lista de tareas vive en el contexto, porque varios componentes la necesitan. El primer paso es crear ese estado dentro de `TareasProvider`:

```tsx
// context/TareasProvider.tsx
import { createContext, useState, useContext, type ReactNode } from "react";
import type { Tarea } from "../types/Tarea";

interface TareasContextType {
  tareas: Tarea[];
  agregarTarea: (texto: string, prioridad?: "alta" | "media" | "baja") => void;
  alternarCompletada: (id: number) => void;
  eliminarTarea: (id: number) => void;
}

const TareasContext = createContext<TareasContextType | undefined>(undefined);

export function TareasProvider({ children }: { children: ReactNode }) {
  const [tareas, setTareas] = useState<Tarea[]>([]);

  function agregarTarea(texto: string, prioridad: "alta" | "media" | "baja" = "media") {
    const nuevaTarea: Tarea = {
      id: Date.now(),
      texto,
      prioridad,
      completada: false,
    };
    setTareas((tareasPrevias) => [...tareasPrevias, nuevaTarea]);
  }

  function alternarCompletada(id: number) {
    setTareas((tareasPrevias) =>
      tareasPrevias.map((tarea) =>
        tarea.id === id ? { ...tarea, completada: !tarea.completada } : tarea
      )
    );
  }

  function eliminarTarea(id: number) {
    setTareas((tareasPrevias) => tareasPrevias.filter((tarea) => tarea.id !== id));
  }

  return (
    <TareasContext.Provider value={{ tareas, agregarTarea, alternarCompletada, eliminarTarea }}>
      {children}
    </TareasContext.Provider>
  );
}

export function useTareas() {
  const contexto = useContext(TareasContext);
  if (!contexto) {
    throw new Error("useTareas debe usarse dentro de un TareasProvider");
  }
  return contexto;
}
```

Fijate que esto ya es, en sí mismo, un **custom hook**: `useTareas()` es la forma en que cualquier componente va a leer y modificar la lista de tareas, sin tener que importar `useContext` y `TareasContext` en cada lugar. Es exactamente el patrón que practicaron de forma acotada en el Módulo 07, ahora aplicado en un caso real.

También noten las tres funciones clave: `agregarTarea` crea un objeto nuevo (incluyendo su `prioridad`, con `"media"` como valor por defecto hasta que el formulario la capture explícitamente en la Lección 03) y lo agrega al array con spread (sin mutar el array anterior); `alternarCompletada` usa `map` para crear un array nuevo donde solo la tarea con el `id` correspondiente cambia; `eliminarTarea` usa `filter` para quedarse con todas las tareas menos la buscada. Ninguna de las tres modifica el array original directamente — todas devuelven uno nuevo, que es la forma correcta de actualizar estado en React. Noten también que el `id` ahora es un `number` generado con `Date.now()`, en vez de un string generado con `crypto.randomUUID()` — es la misma convención que ya usaron en los Módulos 05 y 06.

### El formulario controlado

`FormularioTarea` tiene su propio estado local para el texto que se está escribiendo, y usa `useTareas()` para agregar la tarea cuando se confirma. Por ahora, la prioridad no se captura todavía en el formulario — `agregarTarea` la completa con `"media"` por defecto — y eso lo vamos a resolver en la Lección 03, cuando sumemos un `<select>` para elegirla:

```tsx
// components/FormularioTarea.tsx
import { useState, type FormEvent } from "react";
import { useTareas } from "../context/TareasProvider";

export function FormularioTarea() {
  const [texto, setTexto] = useState("");
  const { agregarTarea } = useTareas();

  function manejarEnvio(evento: FormEvent) {
    evento.preventDefault();
    const textoLimpio = texto.trim();
    if (textoLimpio === "") return;

    agregarTarea(textoLimpio);
    setTexto("");
  }

  return (
    <form onSubmit={manejarEnvio}>
      <input
        type="text"
        value={texto}
        onChange={(evento) => setTexto(evento.target.value)}
        placeholder="¿Qué hay que hacer?"
      />
      <button type="submit">Agregar</button>
    </form>
  );
}
```

Este es el mismo patrón de formulario controlado del Módulo 04: el input no tiene "memoria propia", su valor siempre viene del estado `texto`, y cada tecla dispara `onChange` para actualizarlo.

### La lista y el renderizado condicional

`ListaDeTareas` lee las tareas del contexto y decide qué mostrar: la lista de tareas, o el mensaje de lista vacía.

```tsx
// components/ListaDeTareas.tsx
import { useTareas } from "../context/TareasProvider";
import { TarjetaTarea } from "./TarjetaTarea";

export function ListaDeTareas() {
  const { tareas } = useTareas();

  if (tareas.length === 0) {
    return <p>No tenés tareas todavía. ¡Agregá la primera!</p>;
  }

  return (
    <ul>
      {tareas.map((tarea) => (
        <TarjetaTarea key={tarea.id} tarea={tarea} />
      ))}
    </ul>
  );
}
```

Y `TarjetaTarea` recibe una tarea por props y usa las funciones del contexto para completar o eliminar. Ya que aprovechamos, mostramos también la `prioridad` con una pequeña etiqueta de texto:

```tsx
// components/TarjetaTarea.tsx
import { useTareas } from "../context/TareasProvider";
import type { Tarea } from "../types/Tarea";

export function TarjetaTarea({ tarea }: { tarea: Tarea }) {
  const { alternarCompletada, eliminarTarea } = useTareas();

  return (
    <li style={{ textDecoration: tarea.completada ? "line-through" : "none" }}>
      <input
        type="checkbox"
        checked={tarea.completada}
        onChange={() => alternarCompletada(tarea.id)}
      />
      <span>{tarea.texto}</span>
      <span className="etiqueta-prioridad">Prioridad: {tarea.prioridad}</span>
      <button onClick={() => eliminarTarea(tarea.id)}>Eliminar</button>
    </li>
  );
}
```

Fijate que la prop ya no necesita llamarse `TareaType` para no colisionar con el nombre del componente — como el componente ahora se llama `TarjetaTarea`, el tipo puede seguir llamándose simplemente `Tarea`, sin alias.

### El contador de pendientes

`Contador` también lee del contexto y calcula cuántas tareas quedan sin completar:

```tsx
// components/Contador.tsx
import { useTareas } from "../context/TareasProvider";

export function Contador() {
  const { tareas } = useTareas();
  const pendientes = tareas.filter((tarea) => !tarea.completada).length;

  return <p>Tenés {pendientes} tarea{pendientes !== 1 ? "s" : ""} pendiente{pendientes !== 1 ? "s" : ""}</p>;
}
```

Noten que **ningún componente actualiza el contador manualmente** — se recalcula solo, cada vez que el contexto cambia. Esa es, literalmente, la idea declarativa que vieron en la primera lección de todo el curso: describimos cómo se calcula el contador según los datos, y React se encarga de mantenerlo actualizado.

## Demo en vivo

El docente arma, en vivo, la integración completa a partir de los esqueletos de la Lección 01:

1. Reemplazar el placeholder de `TareasProvider` por la implementación completa con `useState` y las tres funciones (`agregarTarea`, `alternarCompletada`, `eliminarTarea`).
2. Implementar `FormularioTarea` y mostrar cómo, al escribir y confirmar, la tarea aparece en la lista (aunque `ListaDeTareas` todavía esté como placeholder, se puede loguear el array por consola primero para verificarlo).
3. Implementar `ListaDeTareas` y `TarjetaTarea`, y mostrar la lista funcionando: agregar varias tareas, marcarlas como completadas (ver el tachado), eliminarlas.
4. Implementar `Contador` y mostrar cómo se actualiza automáticamente al agregar, completar y eliminar tareas, sin tocar ese componente para nada.
5. Hacer un commit con un mensaje claro, por ejemplo: `"feat: agregar, completar y eliminar tareas con contexto"`.
6. Cerrar remarcando: "esto que acaban de ver es la unión de casi todo el curso funcionando junto: contexto, estado, formularios, listas y renderizado condicional."

## Práctica guiada y ejercicios

**Ejercicio 1 — Completar la función `alternarCompletada` (fijación)**
Starter code con `TareasProvider` casi completo, pero la función `alternarCompletada` solo tiene el nombre y el parámetro `id`, sin el `map` implementado. Tienen que completarla siguiendo el patrón mostrado en la explicación.

**Ejercicio 2 — Validar el formulario contra texto vacío (fijación)**
Starter code de `FormularioTarea` sin la validación de `textoLimpio === ""`. Tienen que agregarla para que no se puedan crear tareas vacías o que sean solo espacios.

**Ejercicio 3 — Integrar los cuatro componentes en tu propio proyecto (integración)**
Usando el proyecto que armaron en la Lección 01, implementen `TareasProvider`, `FormularioTarea`, `ListaDeTareas`, `TarjetaTarea` y `Contador` siguiendo el código de la demo (pueden copiar la estructura, pero tienen que escribirlo ellos mismos). Al final, prueben: agregar tres tareas, completar una, eliminar otra, y verificar que el contador siempre esté correcto. Hagan un commit cuando funcione.

*Pista:* si el contador no se actualiza, revisen que `Contador` esté usando `useTareas()` y no un array copiado o desactualizado.

**Desafío opcional — Editar el texto de una tarea existente**
Agreguen una función `editarTarea(id: number, nuevoTexto: string)` al contexto, y en el componente `TarjetaTarea`, al hacer doble click sobre el texto, transformen el `<span>` en un input editable que, al confirmar (por ejemplo con Enter o al perder el foco), actualice el texto de esa tarea.

## Resumen

- El estado central de la aplicación (la lista de tareas) vive en el contexto, y se expone a través de un custom hook (`useTareas`) para que cualquier componente lo use sin importar `useContext` directamente.
- Las funciones que modifican el estado (`agregarTarea`, `alternarCompletada`, `eliminarTarea`) siempre devuelven un array nuevo — nunca mutan el array anterior directamente.
- El formulario controlado mantiene su propio estado local para el texto en edición, y solo interactúa con el contexto al confirmar.
- Componentes como `Contador` no necesitan que nadie los actualice manualmente: se recalculan solos cada vez que cambian los datos de los que dependen. Esa es la idea declarativa en acción.
- Integrar varias piezas del curso en un solo flujo es más exigente que resolver ejercicios aislados, pero el patrón de cada pieza es el mismo que ya practicaron.
- La tarea ya viaja con su `prioridad` de punta a punta: el contexto la guarda con un valor por defecto y `TarjetaTarea` la muestra — en la próxima lección el formulario va a poder elegirla de verdad.

## Qué sigue

En la próxima lección — **Lección 03: Integrando contexto y hooks avanzados** — vamos a sumarle a esta base funcional el filtro de tareas, la persistencia en `localStorage` con `useEffect`, y vamos a usar `useRef` y `useMemo` donde tengan sentido real dentro del proyecto. La lógica del núcleo que armaron hoy no se vuelve a tocar demasiado — se la usa como base sólida para seguir sumando funcionalidad.
