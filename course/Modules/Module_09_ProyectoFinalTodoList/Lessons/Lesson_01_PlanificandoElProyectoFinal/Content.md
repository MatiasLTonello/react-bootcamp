# Planificando el proyecto final

**Módulo:** Módulo 09 — Proyecto Final: TODO List
**Lección:** 01
**Objetivo de aprendizaje:** Poder definir los requisitos funcionales completos de la TODO List, diseñar su árbol de componentes de punta a punta antes de escribir código, y dejar la estructura inicial del proyecto lista.

---

## Repaso

Llegaron hasta acá habiendo construido, de forma incremental y módulo a módulo, la misma TODO List que es nuestro TP final: componentes y props (Módulo 02, donde armaron su base visual completa), estado y eventos (Módulo 03), formularios controlados (Módulo 04), `useEffect` y el problema del prop drilling (Módulo 05), estados globales — `useContext` aplicado puntualmente a esa misma TODO List, con Zustand como alternativa (Módulo 06) —, custom hooks, `useRef` y `useMemo` (Módulo 07), y buenas prácticas de estructura y nombres (Módulo 08). Es decir: ya tienen un prototipo funcional, construido pieza por pieza en cada módulo. Lo que hace este último módulo no es juntar todo por primera vez, sino **consolidar, formalizar y terminar de pulir** ese prototipo hasta convertirlo en la versión final y prolija del proyecto.

## Introducción

Hasta ahora, cada módulo les fue indicando qué herramienta tocaba usar en cada paso: "acá te toca `useState`", "acá corresponde `useContext`". Eso les dio un prototipo funcional de la TODO List, pero construido guiado de cerca, módulo a módulo. Un proyecto terminado es distinto: nadie te dice qué herramienta corresponde en cada parte — vos tenés que mirarlo completo y decidir, con criterio propio, qué hay que revisar, completar o rehacer.

Por eso, antes de tocar el código de la versión final, vamos a hacer lo que hace cualquier equipo de desarrollo profesional antes de encarar la última etapa de un proyecto: **planificar**. Vamos a repasar con precisión qué tiene que hacer la aplicación terminada, vamos a diseñar en papel (o en un documento) el árbol de componentes definitivo y cómo se relacionan entre sí, y vamos a dejar la estructura del proyecto lista para esta etapa final de trabajo. Esta lección no tiene casi código nuevo — es la lección donde pensamos antes de consolidar, y es la que va a hacer que las próximas lecciones sean mucho más fluidas.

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
        ├── Contador
        ├── FormularioTarea
        ├── FiltrosTareas
        └── ListaDeTareas
            └── TarjetaTarea (uno por cada tarea)
```

- **`App`** es el punto de entrada. Se encarga de envolver todo con el `TareasProvider`.
- **`TareasProvider`** es el componente de contexto (lo que armaron de forma acotada en el Módulo 06) que va a guardar el estado global: la lista de tareas y las funciones para agregar, completar y eliminar.
- **`PaginaTodoList`** organiza visualmente las piezas de la pantalla principal.
- **`Contador`** muestra cuántas tareas quedan sin completar.
- **`FormularioTarea`** es un formulario controlado (Módulo 04) con un input y un botón.
- **`FiltrosTareas`** son botones o tabs para elegir qué tareas se muestran.
- **`ListaDeTareas`** recorre el array de tareas (ya filtrado) y renderiza un componente `TarjetaTarea` por cada una — acá aplican el renderizado de listas y la prop `key` del Módulo 03.
- **`TarjetaTarea`** es el componente repetido: muestra el texto, el checkbox de completada y el botón de eliminar.

No existe un único árbol "correcto" — lo importante es que cada componente tenga una responsabilidad clara y que puedan explicar por qué separaron las cosas así.

### Paso 3: decidir dónde vive cada estado

Con el árbol definido, el último paso de planificación es decidir **qué estado va en cada lugar**:

- La **lista de tareas completa** (con su texto, su id y si está completada) vive en el contexto (`TareasProvider`), porque varios componentes lejanos entre sí la necesitan: `Contador`, `ListaDeTareas` y, en el futuro, cualquier otro componente que agreguemos.
- El **texto que el usuario está escribiendo** en el formulario (antes de confirmar) es estado **local** de `FormularioTarea` — nadie más lo necesita hasta que se confirma la tarea.
- El **filtro seleccionado** (todas / pendientes / completadas) puede vivir como estado local en `FiltrosTareas`, o en el contexto si `ListaDeTareas` necesita leerlo directamente. Ambas son válidas; lo importante es justificar la decisión.

Esta pregunta — "¿este estado lo necesita un solo componente, o varios que no son padre-hijo directo?" — es la misma que usaron para decidir cuándo conviene contexto en el Módulo 06, y de acá en adelante van a tener que hacérsela ustedes mismos, sin que nadie se las señale.

> **Nota para quienes eligieron Zustand en el Módulo 06:** de acá en adelante, este módulo (y el resto del curso) está escrito asumiendo la versión de Context (`TareasProvider` / `useTareas()`) de la Lección 02 de ese módulo. Si en cambio te quedaste con la versión de Zustand, la traducción es directa: donde estas guías digan `TareasProvider`, es tu store (`tareasStore.ts`); donde digan `useTareas()`, es tu hook de `create()`. La lógica de negocio — qué hace cada función, qué estado vive dónde — es exactamente la misma en ambas versiones.

### Paso 4: definir los tipos en TypeScript

Como venimos usando TypeScript liviano desde el Módulo 01, conviene definir desde el arranque el tipo que representa una tarea:

```ts
interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

type Filtro = "todas" | "pendientes" | "completadas";
```

Tener esto definido antes de escribir componentes ayuda a que las props de cada componente queden claras desde el principio (por ejemplo, `ListaDeTareas` va a recibir `tareas: Tarea[]`).

## Demo en vivo

El docente hace, en vivo y frente al grupo, el arranque real del proyecto:

1. Crear el proyecto con Vite + TypeScript (repaso rápido del Módulo 01: `npm create vite@latest`, elegir la plantilla de React + TS).
2. Crear la estructura de carpetas: una carpeta `components/` con un archivo vacío por cada componente del árbol (`Contador.tsx`, `FormularioTarea.tsx`, `FiltrosTareas.tsx`, `ListaDeTareas.tsx`, `TarjetaTarea.tsx`), una carpeta `context/` para `TareasProvider.tsx`, y una carpeta `types/` con `Tarea.ts` conteniendo las interfaces definidas arriba.
3. En cada archivo de componente, dejar un esqueleto mínimo que compile:

```tsx
// components/Contador.tsx
export function Contador() {
  return <p>Contador (placeholder)</p>;
}
```

4. Armar `App.tsx` importando y anidando los componentes según el árbol diseñado, aunque todavía no hagan nada real.
5. Cerrar mostrando cómo, con el esqueleto ya armado, cada componente es una casilla vacía lista para llenar en las próximas lecciones — el trabajo de hoy fue pensar, no programar la lógica final.

## Práctica guiada y ejercicios

**Ejercicio 1 — Mapear requisito a componente (fijación)**
Se les da la lista de 7 requisitos funcionales de la sección de Explicación guiada, desordenada. Para cada uno, tienen que escribir qué componente del árbol es el principal responsable de cumplirlo. Por ejemplo: "mostrar mensaje de lista vacía" → `ListaDeTareas`.

**Ejercicio 2 — Escribir los tipos en TypeScript (fijación)**
Starter code con la interfaz `Tarea` incompleta (le falta el campo `completada`). Tienen que completarla y además escribir el tipo `Filtro` con sus tres valores posibles (`"todas" | "pendientes" | "completadas"`).

**Ejercicio 3 — Armar el árbol de componentes propio (integración)**
Usando el proyecto creado en la demo (o uno propio si prefieren empezar desde cero), cada alumno tiene que:
- Crear la estructura de carpetas (`components/`, `context/`, `types/`).
- Crear un archivo por componente con un esqueleto mínimo que compile (puede devolver un `<div>` con el nombre del componente adentro, como placeholder).
- Armar `App.tsx` anidando todo según su propio árbol de componentes (puede ser igual al de la demo o tener variantes justificadas).

*Pista:* si no están seguros de qué carpeta usar para algo, prioricen que el nombre del archivo y de la carpeta expliquen claramente qué contiene — eso es más importante que seguir una convención exacta.

**Desafío opcional — Auditar la prioridad de punta a punta**
La tarea ya tiene el campo **prioridad** (alta, media, baja) desde los Módulos 03 y 04 — no es un requisito nuevo. Antes de seguir con la Lección 02, hagan una auditoría por escrito de ese campo a lo largo de todo lo que van a construir en el TP final: ¿el `TareasProvider` del contexto lo va a guardar y exponer igual que el resto de los campos? ¿el formulario `FormularioTarea` lo va a capturar al crear una tarea? ¿el componente `TarjetaTarea` lo va a mostrar (por ejemplo, con un color o una etiqueta distinta)? ¿va a sobrevivir a guardarse y leerse de `localStorage`? Anoten sus respuestas ahora, como predicción, y en la Lección 02 y la Lección 03 (donde van a implementar el `TareasProvider`, el formulario y `TarjetaTarea` de verdad) van a poder confirmar si su predicción se cumplió en cada paso. El objetivo es entrenar la mirada de "¿dónde se podría perder este campo en el camino?" antes de programar, y después verificarlo con el código real.

## Resumen

- Antes de programar el TP final, conviene planificar: definir requisitos funcionales claros, diseñar el árbol de componentes, y decidir dónde vive cada estado.
- Un buen árbol de componentes separa la interfaz en piezas con responsabilidad clara, buscando partes que se repiten o que tienen lógica propia.
- La pregunta "¿este estado lo necesita un solo componente, o varios que no son padre-hijo?" sigue siendo la guía para decidir entre estado local y contexto.
- Definir los tipos de TypeScript (como `Tarea` y `Filtro`) antes de escribir componentes ayuda a que las props queden claras desde el arranque.
- Dejar la estructura inicial del proyecto lista y organizada es parte del trabajo de planificación, no un paso aparte.

## Qué sigue

En la próxima lección — **Lección 02: Construyendo el núcleo de la TODO List** — vamos a dejar de lado los placeholders y vamos a programar la lógica real: agregar, completar y eliminar tareas, con el formulario controlado y el renderizado de la lista funcionando de punta a punta. El árbol de componentes y los tipos que definieron hoy van a ser el mapa que van a seguir durante el resto del proyecto.
