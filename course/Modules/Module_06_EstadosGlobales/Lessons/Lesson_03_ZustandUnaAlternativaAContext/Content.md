# Zustand: una alternativa a Context

**Módulo:** Módulo 06 — Estados Globales
**Lección:** 03
**Objetivo de aprendizaje:** Poder explicar qué costo tiene Context en la práctica (ceremonia y re-renders innecesarios), crear/consumir un store simple de Zustand con `create()` y selectors, y migrar una copia de la TODO List del TP de Context a Zustand sin modificar el proyecto original.

---

## Repaso

Ayer migraron la TODO List del TP de props manuales a Context: crearon un `TareasContext`, un `TareasProvider` propio, y un hook `useTareas()` para consumirlo desde cualquier componente sin prop drilling. Funciona bien y es una arquitectura totalmente válida — de hecho, va a seguir siendo la base de referencia del resto del curso.

Hoy vamos a mirar esa misma solución con más detalle, notar dos cosas que Context no resuelve tan bien, conocer una herramienta pensada para eso, y aplicarla directamente sobre el código real del TP.

## Introducción

Para llegar a la versión de ayer escribieron bastante código que no tiene que ver con la lógica de negocio en sí: un archivo para el contexto, un componente Provider, un hook propio con su chequeo de `undefined`... eso es "ceremonia" — código necesario para que el patrón funcione, pero que no resuelve nada del problema real (agregar, completar o eliminar una tarea).

Hay algo más sutil, y para verlo pensemos en el ejemplo del tema visual que practicaron en la Lección 01: imaginate que ese `TemaContext` también guardara el idioma de la app (`{ tema: "claro" | "oscuro", idioma: "es" | "en" }`). Un componente que solo usa `useTema()` para leer `tema` **también se vuelve a renderizar** cuando cambia `idioma`, aunque no le importe en absoluto. Eso pasa porque `useContext` no sabe "qué parte" del valor le interesa a cada componente — le entrega el objeto entero, y si el objeto cambió (aunque sea en un campo que ese componente ni lee), React lo vuelve a renderizar.

Context es la herramienta que React trae **incluida** para resolver "compartir estado sin pasar props" — es la versión nativa. Pero no es la única, y hoy vamos a conocer **Zustand**, una librería (no viene con React, hay que instalarla) pensada para resolver este mismo problema con mucho menos código de ceremonia y mucho mejor control de qué se re-renderiza. Vamos a entender la idea con ejemplos livianos, y después vamos a aplicarla directamente a la TODO List del TP.

Una aclaración importante antes de arrancar: **esto es una decisión, no una obligación**. La versión de Context que armaron ayer sigue siendo completamente válida y va a seguir siendo la referencia principal del curso, incluido el proyecto final del Módulo 09. Por eso, hoy **no van a tocar ese proyecto directamente**: van a hacer una copia completa de la carpeta y van a refactorizar esa copia. Así, pase lo que pase durante el ejercicio, la versión de Context que ya armaron queda intacta, y al final de la clase van a tener las dos versiones funcionando en paralelo para decidir con cuál seguir.

## Explicación guiada

### Parte 1 — Qué es Zustand y cómo se usa

**¿Qué es Zustand?**

Zustand es una librería externa de manejo de estado para React (el nombre significa "estado" en alemán). No reemplaza a `useState` ni a React en general — reemplaza específicamente el trabajo que hoy hace Context: compartir estado entre componentes que no tienen una relación directa de padre-hijo.

Para usarla, primero hay que instalarla (a diferencia de `useContext`, que ya viene con React):

```bash
npm install zustand
```

**Crear un store con `create()`**

Un **store** de Zustand es un objeto que agrupa estado y las funciones que lo modifican, todo en un mismo lugar — sin separar "contexto" de "provider":

```tsx
// contadorStore.ts
import { create } from "zustand";

type ContadorState = {
  contador: number;
  incrementar: () => void;
};

export const useContadorStore = create<ContadorState>((set) => ({
  contador: 0,
  incrementar: () => set((estado) => ({ contador: estado.contador + 1 })),
}));
```

Notá la diferencia con Context: no hay `createContext`, no hay un componente `Provider` separado, no hay un `useContext` propio que armar. `create()` te devuelve directamente un hook (`useContadorStore`) listo para usar. La función `set` es la que Zustand te da para actualizar el estado — funciona parecido al actualizador funcional de `useState` (`estado => nuevoEstado`), pero combinando el resultado con el resto del store en vez de reemplazarlo entero.

**Usar el store — sin Provider**

```tsx
function ContadorDisplay() {
  const contador = useContadorStore((estado) => estado.contador);
  return <p>Contador: {contador}</p>;
}

function App() {
  return <ContadorDisplay />; // sin ningún Provider envolviendo nada
}
```

`App` no envuelve nada en ningún Provider — cada componente importa el hook del store directamente. Eso es posible porque el store no vive "dentro" del árbol de componentes como el value de un Context: vive en un módulo aparte, y cualquier componente que lo importe puede leerlo o actualizarlo.

**Selectors: la pieza clave de la granularidad**

Fijate que no escribimos `useContadorStore()` a secas — escribimos `useContadorStore((estado) => estado.contador)`. Esa función que le pasamos se llama **selector**: le dice a Zustand exactamente qué parte del store le importa a ese componente.

Gracias al selector, `ContadorDisplay` **solo** se vuelve a renderizar cuando cambia `contador` — si el store tuviera otro campo más (por ejemplo, `nombreUsuario`) y ese campo cambiara, `ContadorDisplay` no se entera, porque nunca "se suscribió" a esa parte. Esa es la diferencia central con `useContext`: Context te da el valor completo y no hay forma de decirle "solo avisame si cambia esta parte"; con Zustand, el selector hace exactamente eso.

### Parte 2 — Aplicando Zustand a la TODO List

Ahora vamos a hacer, sobre el código real del TP, lo mismo que acabamos de practicar con el contador. Pero antes de tocar una sola línea, hay un paso obligatorio.

**Paso 0: Copiar el proyecto**

Duplicá la carpeta completa de tu TODO List (por ejemplo, con el explorador de archivos de tu sistema, o con `cp -r todo-list todo-list-zustand` desde la terminal) y ponele un nombre distinto que la identifique, como `todo-list-zustand`. A partir de acá, **todo el resto de esta lección se hace sobre esa copia** — la carpeta original con la versión de Context no se vuelve a abrir hoy. Este nuevo ejercicio (migrar la copia a Zustand) es independiente del TP que ya vienen construyendo: es una práctica aparte para experimentar la migración sin ningún riesgo sobre lo que ya armaron.

**Paso 1: Crear el store de tareas**

Todo lo que hoy vive en `TareasProvider` — el estado `tareas` y las tres funciones — se muda a un store:

```tsx
// tareasStore.ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

export type Tarea = {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
};

type TareasState = {
  tareas: Tarea[];
  agregarTarea: (texto: string, prioridad: "alta" | "media" | "baja") => void;
  alternarCompletada: (id: number) => void;
  eliminarTarea: (id: number) => void;
};

export const useTareasStore = create<TareasState>()(
  persist(
    (set) => ({
      tareas: [],
      agregarTarea: (texto, prioridad) =>
        set((estado) => ({
          tareas: [...estado.tareas, { id: Date.now(), texto, prioridad, completada: false }],
        })),
      alternarCompletada: (id) =>
        set((estado) => ({
          tareas: estado.tareas.map((tarea) =>
            tarea.id === id ? { ...tarea, completada: !tarea.completada } : tarea
          ),
        })),
      eliminarTarea: (id) =>
        set((estado) => ({
          tareas: estado.tareas.filter((tarea) => tarea.id !== id),
        })),
    }),
    { name: "tareas" }
  )
);
```

Fijate que la lógica de cada función (`map`, `filter`, armar el objeto de la tarea nueva) es **idéntica** a la que ya tenían en `TareasProvider` — lo único que cambia es el "envoltorio": en vez de `useState` + funciones sueltas dentro de un componente, todo vive dentro de `create()`.

**Paso 2: Persistencia con el middleware `persist`**

En la Lección 02, para guardar las tareas en `localStorage` escribieron una función inicializadora (`leerTareasGuardadas`) y un `useEffect` que guardaba en cada cambio. Con Zustand, ese trabajo lo hace el middleware `persist` que ya usamos arriba: envolvimos el store con `persist(configuración, { name: "tareas" })`, y automáticamente restaura el estado guardado al cargar la página y lo vuelve a guardar en cada cambio. Es el mismo comportamiento de siempre, con una sola línea de configuración en vez de una función inicializadora y un `useEffect` escritos a mano.

**Paso 3: Consumir el store en cada componente**

Reemplazamos cada `useTareas()` por `useTareasStore()` con el selector correspondiente:

```tsx
// FormularioTarea.tsx
function FormularioTarea() {
  const [texto, setTexto] = useState("");
  const [prioridad, setPrioridad] = useState<"alta" | "media" | "baja">("media");
  const agregarTarea = useTareasStore((estado) => estado.agregarTarea);

  const manejarSubmit = (evento: React.FormEvent) => {
    evento.preventDefault();
    if (texto.trim() === "") return;
    agregarTarea(texto, prioridad);
    setTexto("");
  };

  return (
    <form onSubmit={manejarSubmit}>
      <input value={texto} onChange={(e) => setTexto(e.target.value)} />
      <button type="submit">Agregar</button>
    </form>
  );
}

// ListaDeTareas.tsx
function ListaDeTareas() {
  const tareas = useTareasStore((estado) => estado.tareas);
  if (tareas.length === 0) return <p>No hay tareas todavía.</p>;
  return (
    <ul>
      {tareas.map((tarea) => (
        <TarjetaTarea key={tarea.id} tarea={tarea} />
      ))}
    </ul>
  );
}

// TarjetaTarea.tsx
function TarjetaTarea({ tarea }: { tarea: Tarea }) {
  const alternarCompletada = useTareasStore((estado) => estado.alternarCompletada);
  const eliminarTarea = useTareasStore((estado) => estado.eliminarTarea);
  return (
    <li style={{ textDecoration: tarea.completada ? "line-through" : "none" }}>
      <span onClick={() => alternarCompletada(tarea.id)}>{tarea.texto}</span>
      <button onClick={() => eliminarTarea(tarea.id)}>Eliminar</button>
    </li>
  );
}

// Contador.tsx
function Contador() {
  const pendientes = useTareasStore((estado) => estado.tareas.filter((t) => !t.completada).length);
  return <p>Tareas pendientes: {pendientes}</p>;
}
```

`TarjetaTarea` sigue recibiendo `tarea` como prop directa de `ListaDeTareas` — eso no cambia, sea Context o Zustand: sigue siendo la relación normal padre-hijo, no un caso de estado global.

**Paso 4: Sacar el Context de en medio**

Con el store ya funcionando, `TareasContext.tsx` y `TareasProvider.tsx` quedan sin uso — se pueden borrar. Y `App` ya no necesita envolver nada:

```tsx
// App.tsx
function App() {
  return (
    <div>
      <FormularioTarea />
      <Contador />
      <ListaDeTareas />
    </div>
  ); // sin TareasProvider
}
```

**Paso 5: Verificar que nada cambió (para el usuario)**

El comportamiento visual y funcional de la app debe quedar exactamente igual que con Context: agregar, completar, eliminar tareas, y que sigan ahí después de recargar la página (F5). Lo único que cambió es cómo está organizado el código por dentro.

## Demo en vivo

El docente hace la demo en dos tramos cortos:

**Tramo 1 — Granularidad con console.log (10 min)**
1. Crear un store con dos campos sin relación: `contador` (con `incrementar`) y `nombreUsuario` (con `cambiarNombre`).
2. Dos componentes, cada uno con un `console.log("<Componente> renderizó")`, cada uno seleccionando solo su campo.
3. Incrementar el contador en la UI → solo loguea el componente del contador. Cambiar el nombre → solo loguea el otro.
4. Cerrar con la comparación: "si esto fuera Context, los dos hubieran logueado siempre, sin importar el selector."

**Tramo 2 — Migrando la TODO List (15 min)**
1. Partir del código final de la Lección 02 (`TareasContext` + `TareasProvider` + `useTareas()`) y, primero que nada, duplicar la carpeta del proyecto — mostrar en vivo que se sigue trabajando sobre la copia, nunca sobre el original.
2. Crear `tareasStore.ts` con `create()` + `persist`, moviendo el estado y las tres funciones.
3. Reemplazar `useTareas()` por `useTareasStore(selector)` componente por componente.
4. Borrar `TareasContext.tsx` y `TareasProvider.tsx`, sacar `<TareasProvider>` de `App`.
5. Correr la app entre cada paso, confirmando que las tareas siguen persistiendo al recargar.
6. Cerrar mostrando lado a lado cuántos archivos/líneas ocupaba la versión Context contra la versión Zustand, y recordar que las dos carpetas siguen existiendo, cada una funcionando por su cuenta.

## Práctica guiada y ejercicios

**Ejercicio 1 — El contador con Zustand (fijación)**

Consigna: recreá el ejemplo de contador que practicaste con Context en la Lección 01, pero con Zustand: instalar la librería, crear `contadorStore.ts` con `create()`, y un componente que lo consuma con un selector. Confirmá que `App` no necesita ningún Provider.

*Pista:* si te confunde el tipo del store, mirá el ejemplo de `ContadorState` de la Explicación guiada — es solo un `type` con los campos y sus tipos, igual que hacías con `TareasContextType`.

**Ejercicio 2 — Migrar una copia de tu TODO List a Zustand (integración)**

Consigna: es el ejercicio central de la clase, y es un ejercicio **nuevo y separado** del TP que vienen construyendo — no se hace sobre el proyecto original:
1. Copiá la carpeta completa de tu proyecto y ponele un nombre distinto (por ejemplo, `todo-list-zustand`). De acá en adelante, trabajá exclusivamente sobre esa copia.
2. En la copia, crear `tareasStore.ts` con `create()` y `persist`, moviendo el estado y las tres funciones desde `TareasProvider`.
3. Reemplazar cada `useTareas()` por `useTareasStore()` con el selector correspondiente.
4. Borrar `TareasContext.tsx` y `TareasProvider.tsx`, y sacar `<TareasProvider>` de tu componente raíz.
5. Verificar que la app siga funcionando exactamente igual que con Context, incluyendo la persistencia al recargar.

Al terminar, vas a tener dos carpetas funcionando de forma independiente: la original (Context, intacta desde ayer) y la copia (Zustand, recién armada). Ninguna reemplaza a la otra todavía.

*Pista:* migrá de a una función por vez (primero `tareas` y `agregarTarea`, después las demás) y probá la app en cada paso.

**Ejercicio 3 — Cuantificar el ahorro de código (integración)**

Consigna: contá cuántas líneas ocupaban juntos `TareasContext.tsx` y `TareasProvider.tsx` en la carpeta original (Context), y cuántas líneas ocupa `tareasStore.ts` en la copia (Zustand). Compartí el resultado con un compañero y comparen: ¿la diferencia fue grande o chica? ¿por qué creen que pasó eso?

**Desafío opcional — Medir la diferencia de re-renders**

Consigna: tomá el ejemplo de tema + idioma mencionado en la Introducción (un mismo objeto con dos campos sin relación) y construilo dos veces: una con `useContext` (como en la Lección 01) y otra con Zustand. Agregá un `console.log` en un componente que solo lee el `tema` en ambas versiones, y cambiá el `idioma` desde afuera. Confirmá con tus propios ojos: en la versión Context, el componente se re-renderiza igual; en la versión Zustand (con selector), no.

*Pista:* para la versión Context alcanza con que funcione para la comparación, no hace falta que sea código prolijo.

## Resumen

- Zustand es una librería externa (no viene con React) para compartir estado entre componentes, pensada como alternativa a Context.
- Un store se crea con `create()` y devuelve directamente un hook para usar en cualquier componente — no hace falta Provider.
- Los **selectors** (`useStore((estado) => estado.campo)`) le dicen a Zustand qué parte del estado le importa a cada componente, y por eso ese componente solo se re-renderiza cuando esa parte cambia.
- El middleware `persist` reemplaza el `useEffect` manual de `localStorage` con una sola línea de configuración.
- Migrar entre Context y Zustand es mecánico: la lógica de negocio no cambia, solo el "envoltorio" que la contiene.
- El ejercicio se hizo sobre una copia del proyecto, nunca sobre el original — así la versión de Context quedó intacta mientras se experimentaba con Zustand.
- Elegir Context o Zustand es una decisión de arquitectura válida en ambos sentidos; ninguna de las dos es "la correcta". Las guías escritas del resto del curso (incluido el Módulo 09) van a asumir Context como referencia — si elegiste Zustand, la traducción es directa: `TareasProvider` → tu store, `useTareas()` → tu hook de store.

## Qué sigue

Terminada la clase, tenés dos carpetas funcionando: la original con Context y la copia con Zustand. Elegí con cuál de las dos vas a seguir para el TP, y a partir de la próxima lección trabajá solo sobre esa — podés archivar o borrar la otra cuando quieras.

En el próximo módulo — **Módulo 07: Custom Hooks, useRef y useMemo** — van a formalizar como **custom hook** el patrón que ya usaron sin nombrarlo del todo (tanto `useTareas()` como el hook que te devuelve `create()` en Zustand son, en el fondo, hooks que encapsulan lógica de estado), y van a sumar `useRef` y `useMemo` para casos puntuales. Esto aplica exactamente igual sin importar con qué versión de la TODO List sigan: Context o Zustand.
