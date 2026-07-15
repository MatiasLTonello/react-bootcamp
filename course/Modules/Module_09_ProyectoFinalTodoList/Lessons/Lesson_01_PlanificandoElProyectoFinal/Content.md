# Planificando el proyecto final

**Módulo:** Módulo 09 — Proyecto Final: TODO List
**Lección:** 01
**Objetivo de aprendizaje:** Poder definir los requisitos funcionales completos de la TODO List, diseñar su árbol de componentes de punta a punta antes de escribir código, y dejar el repositorio de GitHub listo con la estructura inicial del proyecto.

---

## Repaso

Llegaron hasta acá habiendo recorrido, en ejercicios independientes, casi todas las piezas que necesita una aplicación de React real: componentes y props (Módulo 02), estado y eventos (Módulo 03), formularios controlados (Módulo 04), `useEffect` y el problema del prop drilling (Módulo 05), `useContext` aplicado puntualmente a una TODO List (Módulo 06), custom hooks, `useRef` y `useMemo` (Módulo 07), y buenas prácticas de estructura, nombres y GitHub (Módulo 08). Hasta ahora cada pieza vivió en su propio ejercicio, separada de las demás. A partir de hoy, todas esas piezas se juntan en un solo proyecto: el TP final.

## Introducción

Todo lo que programaron hasta ahora fueron ejercicios de práctica: cada uno enseñaba una herramienta a la vez, en un contexto chico y controlado. Un proyecto real es distinto. Nadie te dice "acá usá `useState`" o "acá te toca `useContext`" — vos tenés que mirar un problema completo y decidir, con criterio propio, qué herramienta corresponde en cada parte.

Por eso, antes de escribir una sola línea de código de la versión final, vamos a hacer lo que hace cualquier equipo de desarrollo profesional antes de empezar a programar: **planificar**. Vamos a definir con precisión qué tiene que hacer la aplicación, vamos a diseñar en papel (o en un documento) qué componentes va a tener y cómo se relacionan entre sí, y vamos a dejar el repositorio de GitHub listo para trabajar. Esta lección no tiene casi código nuevo — es la lección donde pensamos antes de construir, y es la que va a hacer que las próximas lecciones sean mucho más fluidas.

## Explicación guiada

### Paso 1: definir los requisitos funcionales

Antes de pensar en componentes, tenemos que tener clarísimo **qué tiene que poder hacer** la aplicación. Estos son los requisitos funcionales de nuestra TODO List final:

1. El usuario puede **agregar una tarea nueva** escribiendo un texto y confirmando (con un botón o con Enter).
2. Cada tarea muestra su texto y se puede **marcar como completada** (y desmarcar).
3. El usuario puede **eliminar una tarea**.
4. Se muestra un **contador de tareas pendientes** (las que no están completadas).
5. Si no hay tareas, se muestra un **mensaje de lista vacía**.
6. El usuario puede **filtrar la vista**: ver todas las tareas, solo las pendientes, o solo las completadas.
7. Las tareas se **guardan en `localStorage`**, así que si el usuario recarga la página, no las pierde.

Fijate que cada uno de estos requisitos ya lo trabajaron, por separado, en algún módulo anterior. Lo nuevo hoy es que tienen que convivir todos juntos, en la misma aplicación.

### Paso 2: diseñar el árbol de componentes

Con los requisitos claros, el siguiente paso es preguntarnos: **¿en qué piezas dividimos esta interfaz?** Una forma útil de encontrar componentes es buscar partes que se repiten, partes que tienen su propia lógica, o partes que se podrían mostrar o esconder de forma independiente.

Para esta TODO List, un árbol de componentes razonable es:

```
App
└── TareasProvider (contexto: guarda la lista de tareas y las funciones para modificarlas)
    └── PaginaTodoList
        ├── ContadorPendientes
        ├── FormularioNuevaTarea
        ├── Filtros
        └── ListaTareas
            └── Tarea (uno por cada tarea)
```

- **`App`** es el punto de entrada. Se encarga de envolver todo con el `TareasProvider`.
- **`TareasProvider`** es el componente de contexto (lo que armaron de forma acotada en el Módulo 06) que va a guardar el estado global: la lista de tareas y las funciones para agregar, completar y eliminar.
- **`PaginaTodoList`** organiza visualmente las piezas de la pantalla principal.
- **`ContadorPendientes`** muestra cuántas tareas quedan sin completar.
- **`FormularioNuevaTarea`** es un formulario controlado (Módulo 04) con un input y un botón.
- **`Filtros`** son botones o tabs para elegir qué tareas se muestran.
- **`ListaTareas`** recorre el array de tareas (ya filtrado) y renderiza un componente `Tarea` por cada una — acá aplican el renderizado de listas y la prop `key` del Módulo 03.
- **`Tarea`** es el componente repetido: muestra el texto, el checkbox de completada y el botón de eliminar.

No existe un único árbol "correcto" — lo importante es que cada componente tenga una responsabilidad clara y que puedan explicar por qué separaron las cosas así.

### Paso 3: decidir dónde vive cada estado

Con el árbol definido, el último paso de planificación es decidir **qué estado va en cada lugar**:

- La **lista de tareas completa** (con su texto, su id y si está completada) vive en el contexto (`TareasProvider`), porque varios componentes lejanos entre sí la necesitan: `ContadorPendientes`, `ListaTareas` y, en el futuro, cualquier otro componente que agreguemos.
- El **texto que el usuario está escribiendo** en el formulario (antes de confirmar) es estado **local** de `FormularioNuevaTarea` — nadie más lo necesita hasta que se confirma la tarea.
- El **filtro seleccionado** (todas / pendientes / completadas) puede vivir como estado local en `Filtros`, o en el contexto si `ListaTareas` necesita leerlo directamente. Ambas son válidas; lo importante es justificar la decisión.

Esta pregunta — "¿este estado lo necesita un solo componente, o varios que no son padre-hijo directo?" — es la misma que usaron para decidir cuándo conviene contexto en el Módulo 06, y de acá en adelante van a tener que hacérsela ustedes mismos, sin que nadie se las señale.

### Paso 4: definir los tipos en TypeScript

Como venimos usando TypeScript liviano desde el Módulo 01, conviene definir desde el arranque el tipo que representa una tarea:

```ts
interface Tarea {
  id: string;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

type Filtro = "todas" | "pendientes" | "completadas";
```

Tener esto definido antes de escribir componentes ayuda a que las props de cada componente queden claras desde el principio (por ejemplo, `ListaTareas` va a recibir `tareas: Tarea[]`).

## Demo en vivo

El docente hace, en vivo y frente al grupo, el arranque real del proyecto:

1. Crear el proyecto con Vite + TypeScript (repaso rápido del Módulo 01: `npm create vite@latest`, elegir la plantilla de React + TS).
2. Crear la estructura de carpetas: una carpeta `components/` con un archivo vacío por cada componente del árbol (`ContadorPendientes.tsx`, `FormularioNuevaTarea.tsx`, `Filtros.tsx`, `ListaTareas.tsx`, `Tarea.tsx`), una carpeta `context/` para `TareasProvider.tsx`, y una carpeta `types/` con `Tarea.ts` conteniendo las interfaces definidas arriba.
3. En cada archivo de componente, dejar un esqueleto mínimo que compile:

```tsx
// components/ContadorPendientes.tsx
export function ContadorPendientes() {
  return <p>Contador (placeholder)</p>;
}
```

4. Armar `App.tsx` importando y anidando los componentes según el árbol diseñado, aunque todavía no hagan nada real.
5. Inicializar el repositorio de Git, crear el repo en GitHub, y hacer el primer commit: `"chore: estructura inicial del proyecto TODO List"`.
6. Cerrar mostrando cómo, con el esqueleto ya armado, cada componente es una casilla vacía lista para llenar en las próximas lecciones — el trabajo de hoy fue pensar, no programar la lógica final.

## Práctica guiada y ejercicios

**Ejercicio 1 — Mapear requisito a componente (fijación)**
Se les da la lista de 7 requisitos funcionales de la sección de Explicación guiada, desordenada. Para cada uno, tienen que escribir qué componente del árbol es el principal responsable de cumplirlo. Por ejemplo: "mostrar mensaje de lista vacía" → `ListaTareas`.

**Ejercicio 2 — Escribir los tipos en TypeScript (fijación)**
Starter code con la interfaz `Tarea` incompleta (le falta el campo `completada`). Tienen que completarla y además escribir el tipo `Filtro` con sus tres valores posibles (`"todas" | "pendientes" | "completadas"`).

**Ejercicio 3 — Armar el árbol de componentes propio (integración)**
Usando el proyecto creado en la demo (o uno propio si prefieren empezar desde cero), cada alumno tiene que:
- Crear la estructura de carpetas (`components/`, `context/`, `types/`).
- Crear un archivo por componente con un esqueleto mínimo que compile (puede devolver un `<div>` con el nombre del componente adentro, como placeholder).
- Armar `App.tsx` anidando todo según su propio árbol de componentes (puede ser igual al de la demo o tener variantes justificadas).
- Crear el repositorio en GitHub y hacer el primer commit con esta estructura.

*Pista:* si no están seguros de qué carpeta usar para algo, prioricen que el nombre del archivo y de la carpeta expliquen claramente qué contiene — eso es más importante que seguir una convención exacta.

**Desafío opcional — Auditar la prioridad de punta a punta**
La tarea ya tiene el campo **prioridad** (alta, media, baja) desde los Módulos 03 y 04 — no es un requisito nuevo. Antes de seguir con la Lección 02, hagan una auditoría por escrito de ese campo a lo largo de todo lo que van a construir en el TP final: ¿el `TareasProvider` del contexto lo guarda y lo expone igual que el resto de los campos? ¿el formulario de `FormularioNuevaTarea` lo captura al crear una tarea? ¿el componente `Tarea` lo muestra (por ejemplo, con un color distinto)? ¿sobrevive a guardarse y leerse de `localStorage`? El objetivo es confirmar, antes de programar, que ningún paso del plan "pierde" ese campo en el camino.

## Resumen

- Antes de programar el TP final, conviene planificar: definir requisitos funcionales claros, diseñar el árbol de componentes, y decidir dónde vive cada estado.
- Un buen árbol de componentes separa la interfaz en piezas con responsabilidad clara, buscando partes que se repiten o que tienen lógica propia.
- La pregunta "¿este estado lo necesita un solo componente, o varios que no son padre-hijo?" sigue siendo la guía para decidir entre estado local y contexto.
- Definir los tipos de TypeScript (como `Tarea` y `Filtro`) antes de escribir componentes ayuda a que las props queden claras desde el arranque.
- Dejar el repositorio de GitHub con la estructura inicial y un primer commit es parte del trabajo de planificación, no un paso aparte.

## Qué sigue

En la próxima lección — **Lección 02: Construyendo el núcleo de la TODO List** — vamos a dejar de lado los placeholders y vamos a programar la lógica real: agregar, completar y eliminar tareas, con el formulario controlado y el renderizado de la lista funcionando de punta a punta. El árbol de componentes y los tipos que definieron hoy van a ser el mapa que van a seguir durante el resto del proyecto.
