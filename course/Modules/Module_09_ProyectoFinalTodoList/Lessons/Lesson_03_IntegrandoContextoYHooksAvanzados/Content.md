# Integrando contexto y hooks avanzados

**Módulo:** Módulo 09 — Proyecto Final: TODO List
**Lección:** 03
**Objetivo de aprendizaje:** Poder sumar filtros de tareas, persistencia en `localStorage` con `useEffect`, y aplicar `useRef` y `useMemo` en un caso real donde efectivamente resuelven un problema concreto del proyecto.

---

## Repaso

En la lección anterior construyeron el núcleo funcional de la TODO List: agregar, completar y eliminar tareas, todo viviendo en el contexto y expuesto a través del custom hook `useTareas`. Ya tienen una aplicación que responde de punta a punta. Hoy le vamos a sumar tres cosas que le faltan para sentirse una aplicación completa: poder filtrar qué tareas se ven, que las tareas no se pierdan al recargar la página, y aplicar `useRef` y `useMemo` donde realmente aporten algo, no solo porque los vimos en el curso.

## Introducción

Piensen en cualquier app de tareas que usaron alguna vez en el celular: seguramente permite ver "todas", "pendientes" o "completadas", y si cierran la app y la vuelven a abrir, las tareas siguen ahí. Esas dos cosas — filtrar y persistir — son las que le faltan a nuestra TODO List para sentirse una aplicación real y no un ejercicio de clase.

Además, vamos a aprovechar esta lección para usar `useRef` y `useMemo` en un lugar donde tengan sentido real. En el Módulo 07 los practicaron en ejercicios acotados y quizás un poco artificiales; hoy van a ver por qué existen, en un contexto donde resuelven un problema concreto y no un ejercicio inventado para practicarlos.

## Explicación guiada

### Filtrando las tareas

Como planificaron en la Lección 01, el filtro (`"todas" | "pendientes" | "completadas"`) puede vivir como estado local en el componente `Filtros`, pero como `ListaTareas` también necesita saber cuál está activo para decidir qué mostrar, tiene más sentido subirlo al contexto:

```tsx
// dentro de TareasProvider, sumamos:
const [filtro, setFiltro] = useState<Filtro>("todas");

const tareasFiltradas = tareas.filter((tarea) => {
  if (filtro === "pendientes") return !tarea.completada;
  if (filtro === "completadas") return tarea.completada;
  return true; // "todas"
});
```

Y el valor expuesto por el contexto pasa a incluir `tareasFiltradas` y `filtro`/`setFiltro`, además de lo que ya teníamos. `ListaTareas` ahora usa `tareasFiltradas` en vez de `tareas` directamente, y `ContadorPendientes` sigue usando `tareas` completo (el contador de pendientes no debería cambiar según el filtro seleccionado — sigue contando pendientes reales).

```tsx
// components/Filtros.tsx
import { useTareas } from "../context/TareasProvider";

const opciones: { valor: Filtro; etiqueta: string }[] = [
  { valor: "todas", etiqueta: "Todas" },
  { valor: "pendientes", etiqueta: "Pendientes" },
  { valor: "completadas", etiqueta: "Completadas" },
];

export function Filtros() {
  const { filtro, setFiltro } = useTareas();

  return (
    <div>
      {opciones.map((opcion) => (
        <button
          key={opcion.valor}
          onClick={() => setFiltro(opcion.valor)}
          disabled={filtro === opcion.valor}
        >
          {opcion.etiqueta}
        </button>
      ))}
    </div>
  );
}
```

### Persistiendo en localStorage con useEffect

Ya usaron `useEffect` para sincronizar con el mundo exterior en el Módulo 05. Acá el "mundo exterior" es `localStorage`. Necesitamos dos cosas: guardar las tareas cada vez que cambian, y leerlas al arrancar la aplicación.

```tsx
// dentro de TareasProvider

// Leer al arrancar: usamos una función de inicialización en useState
const [tareas, setTareas] = useState<Tarea[]>(() => {
  const guardadas = localStorage.getItem("tareas");
  return guardadas ? JSON.parse(guardadas) : [];
});

// Guardar cada vez que las tareas cambian
useEffect(() => {
  localStorage.setItem("tareas", JSON.stringify(tareas));
}, [tareas]);
```

Dos detalles importantes acá:
- Usar una **función** como valor inicial de `useState` (en vez de llamar a `localStorage.getItem` directamente) evita que se lea `localStorage` en cada render — React solo ejecuta esa función una vez, en el primer render.
- El array de dependencias `[tareas]` le dice a React: "ejecutá este efecto cada vez que `tareas` cambie". Como todas nuestras funciones (`agregarTarea`, `alternarCompletada`, `eliminarTarea`) actualizan `tareas`, el guardado en `localStorage` se dispara automáticamente después de cada cambio, sin que tengamos que acordarnos de llamarlo a mano en cada función.

### useRef: enfocar el input después de agregar una tarea

Un buen lugar real para `useRef` es mejorar la experiencia del formulario: después de agregar una tarea, conviene que el foco vuelva automáticamente al input, para que el usuario pueda seguir escribiendo tareas sin tener que hacer click de nuevo.

```tsx
// components/FormularioNuevaTarea.tsx
import { useState, useRef, type FormEvent } from "react";
import { useTareas } from "../context/TareasProvider";

export function FormularioNuevaTarea() {
  const [texto, setTexto] = useState("");
  const { agregarTarea } = useTareas();
  const inputRef = useRef<HTMLInputElement>(null);

  function manejarEnvio(evento: FormEvent) {
    evento.preventDefault();
    const textoLimpio = texto.trim();
    if (textoLimpio === "") return;

    agregarTarea(textoLimpio);
    setTexto("");
    inputRef.current?.focus();
  }

  return (
    <form onSubmit={manejarEnvio}>
      <input
        ref={inputRef}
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

Este es un uso típico y correcto de `useRef`: acceder directamente a un elemento del DOM (el input) para algo que React no maneja por sí solo, como mover el foco. No estamos usando `useRef` para guardar datos que afectan lo que se ve en pantalla — para eso ya tenemos `useState` y el contexto.

### useMemo: evitar recalcular el filtrado innecesariamente

`useMemo` tiene sentido cuando un cálculo es costoso y no necesita rehacerse en cada render. En nuestro caso, filtrar un array de tareas no es costoso en sí (salvo que la lista crezca mucho), pero es un buen ejemplo real y honesto de cuándo se podría aplicar:

```tsx
const tareasFiltradas = useMemo(() => {
  return tareas.filter((tarea) => {
    if (filtro === "pendientes") return !tarea.completada;
    if (filtro === "completadas") return tarea.completada;
    return true;
  });
}, [tareas, filtro]);
```

Con `useMemo`, ese filtrado solo se vuelve a calcular cuando `tareas` o `filtro` cambian, no en cualquier otro render del `TareasProvider` (por ejemplo, si en el futuro agregamos algún otro estado que no tenga nada que ver con las tareas). Es importante ser honestos con el grupo: en una lista de tareas de uso normal (decenas o cientos de elementos), esta optimización casi no se nota. La aplicamos igual para practicar el patrón correctamente, en un lugar donde tiene sentido lógico, aunque el impacto de performance sea chico en este caso concreto.

## Demo en vivo

El docente suma, en vivo, las tres piezas sobre el proyecto de la Lección 02:

1. Agregar el estado `filtro` al contexto, la función `tareasFiltradas`, y el componente `Filtros`. Probar en el navegador que cambiar de filtro efectivamente esconde y muestra tareas.
2. Agregar la inicialización de `useState` con `localStorage.getItem` y el `useEffect` que guarda con `localStorage.setItem`. Mostrar en vivo: agregar tareas, recargar la página (F5), y verificar que las tareas siguen ahí. Abrir las DevTools y mostrar la pestaña de Application/Storage para ver las tareas guardadas como JSON.
3. Agregar el `useRef` en `FormularioNuevaTarea` y mostrar cómo, después de agregar una tarea, el cursor vuelve solo al input.
4. Envolver el filtrado con `useMemo` y explicar, con honestidad, en qué escenario esto importaría de verdad (una lista de miles de tareas, por ejemplo).
5. Commit: `"feat: agregar filtros, persistencia y mejoras con useRef/useMemo"`.

## Práctica guiada y ejercicios

**Ejercicio 1 — Completar el filtro de "completadas" (fijación)**
Starter code con la función de filtrado donde falta la rama de `"completadas"`. Tienen que completarla siguiendo el patrón de la rama de `"pendientes"`.

**Ejercicio 2 — Agregar la persistencia (fijación)**
Starter code de `TareasProvider` sin el `useEffect` de guardado en `localStorage` (la lectura inicial ya está armada). Tienen que agregar el efecto que guarda las tareas cada vez que cambian.

**Ejercicio 3 — Integrar todo en tu propio proyecto (integración)**
Sobre el proyecto de la Lección 02, sumen: el contexto de filtro y el componente `Filtros`, la persistencia completa con `useEffect`, y el `useRef` en el formulario. Prueben que las tres funcionalidades conviven sin romper nada de lo que ya tenían. Hagan un commit cuando funcione.

*Pista:* si al recargar la página las tareas completadas vuelven a aparecer como pendientes, revisen que estén guardando el array completo de tareas (con el campo `completada` incluido) y no solo los textos.

**Desafío opcional — Contador por filtro con useMemo**
Agreguen, al lado de cada botón de `Filtros`, un número que muestre cuántas tareas hay en esa categoría (por ejemplo, "Completadas (3)"). Calculen esos tres números usando `useMemo`, y piensen: ¿por qué en este caso el uso de `useMemo` tiene un poco más de sentido que en el filtrado simple?

## Resumen

- El filtro de tareas puede vivir en el contexto cuando más de un componente necesita saber cuál está activo.
- `useEffect` con una dependencia de `[tareas]` permite sincronizar automáticamente el estado con `localStorage`, sin tener que acordarse de guardar manualmente en cada función que modifica tareas.
- Inicializar `useState` con una función (en vez de llamar a `localStorage.getItem` directo) evita lecturas innecesarias en cada render.
- `useRef` es la herramienta correcta para interactuar con el DOM directamente (como mover el foco), no para guardar datos que afectan lo que se renderiza.
- `useMemo` evita recalcular algo costoso en cada render, pero hay que ser honestos sobre cuándo el impacto real es chico — usarlo con criterio, no por costumbre.

## Qué sigue

En la última lección del módulo — **Lección 04: Pulido y entrega del proyecto** — vamos a revisar el proyecto completo con ojo crítico: nombres, estructura de carpetas, código repetido, mensajes de commit, y vamos a preparar la entrega final del proyecto. La aplicación ya funciona de punta a punta — lo que queda es dejarla prolija y lista para mostrar.
