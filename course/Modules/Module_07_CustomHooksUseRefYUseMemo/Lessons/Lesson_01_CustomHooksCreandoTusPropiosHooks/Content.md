# Custom Hooks: creando tus propios hooks

**Módulo:** Módulo 07 — Custom Hooks, useRef y useMemo
**Lección:** 01
**Objetivo de aprendizaje:** Poder identificar lógica de estado repetida entre componentes y extraerla a un custom hook propio, simple y reutilizable.

---

## Repaso

Hasta acá ya usaron `useState` para manejar datos que cambian, `useEffect` para sincronizar con cosas externas (como `localStorage`), y `useContext` para compartir estado entre componentes sin pasar props de forma manual. Son las tres herramientas con las que un componente "recuerda cosas" y "reacciona a cambios". Hoy no vamos a aprender un hook nuevo de React — vamos a aprender a **empaquetar** la lógica que ya construimos con esos hooks, para poder reutilizarla sin copiar y pegar código de un componente a otro.

## Introducción

Imaginate que en la TODO List necesitás, en dos lugares distintos, un interruptor de "mostrar/ocultar": uno para mostrar u ocultar un formulario de tarea nueva, y otro para mostrar u ocultar un panel de filtros. En los dos casos, la lógica es idéntica: un estado booleano que arranca en `false`, y una función que lo invierte (`true` pasa a `false`, `false` pasa a `true`).

Si escribís esa lógica dos veces, con `useState` en cada componente, funciona — pero ahora tenés el mismo código duplicado en dos lugares. Si mañana querés cambiar cómo funciona ese interruptor (por ejemplo, que además loguee en consola cada vez que cambia), tenés que acordarte de cambiarlo en los dos lugares.

Un **custom hook** te permite escribir esa lógica **una sola vez**, en una función propia, y usarla en cualquier componente que la necesite — exactamente igual que reutilizás una función común de JavaScript, pero con el plus de que puede usar `useState`, `useEffect` o `useContext` por dentro. Al terminar esta lección vas a poder escribir tus propios hooks para dejar de repetir lógica de estado entre componentes.

## Explicación guiada

### ¿Qué es un custom hook, en criollo?

Un custom hook **es una función de JavaScript común**, con dos particularidades:

1. Su nombre empieza con `use` (por convención, y porque React lo necesita para aplicar sus reglas internas).
2. Por dentro, puede llamar a otros hooks: `useState`, `useEffect`, `useContext`, u otros custom hooks.

Eso es todo. No hay sintaxis especial, no es una clase nueva ni un concepto mágico: es una forma de **agrupar lógica que usa hooks de React** para poder reutilizarla.

```tsx
// Un custom hook simple: un interruptor on/off
function useToggle(valorInicial: boolean = false) {
  const [valor, setValor] = useState(valorInicial);

  function alternar() {
    setValor((actual) => !actual);
  }

  return { valor, alternar };
}
```

Y se usa así, dentro de cualquier componente:

```tsx
function FormularioTarea() {
  const { valor: mostrarFormulario, alternar: alternarFormulario } = useToggle(false);

  return (
    <div>
      <button onClick={alternarFormulario}>
        {mostrarFormulario ? "Ocultar formulario" : "Nueva tarea"}
      </button>
      {mostrarFormulario && <form>{/* ...campos del formulario... */}</form>}
    </div>
  );
}
```

Notá que `FormularioTarea` no sabe (ni le importa) que por dentro hay un `useState`. Solo le importa que `useToggle` le da un `valor` y una función `alternar`. Ese es el punto clave: **el custom hook esconde el "cómo" y expone solo el "qué"**.

### La regla de oro: los hooks siempre se llaman igual

Los custom hooks siguen las mismas reglas que ya usan con `useState` y `useEffect`:

- Se llaman siempre en el nivel superior del componente o del hook, nunca adentro de un `if`, un `for` o una función anidada.
- Se llaman siempre en el mismo orden en cada render.

Esto no cambia por ser un hook "propio" — React necesita que el orden de los hooks sea siempre predecible para poder llevar la cuenta de cuál `useState` es cuál.

### ¿Cuándo conviene crear un custom hook?

Una buena señal para extraer un custom hook es cuando notás que **el mismo bloque de `useState` + `useEffect` (o alguna combinación de hooks) se repite en más de un componente**, o cuando un componente tiene tanta lógica de estado que cuesta leer qué hace visualmente. No hace falta crear un custom hook para todo — si la lógica se usa una sola vez y es corta, está bien dejarla directamente en el componente.

### Ejemplo: extrayendo `useLocalStorage`

En el Módulo 05 escribieron un `useEffect` para guardar las tareas en `localStorage` cada vez que cambiaban. Esa lógica —leer un valor inicial de `localStorage` y guardarlo cada vez que cambia— es un candidato perfecto para un custom hook, porque la podríamos necesitar para guardar tareas, pero también para guardar un filtro elegido, un tema de color, etc.

```tsx
function useLocalStorage<T>(clave: string, valorInicial: T) {
  const [valor, setValor] = useState<T>(() => {
    const guardado = localStorage.getItem(clave);
    return guardado ? JSON.parse(guardado) : valorInicial;
  });

  useEffect(() => {
    localStorage.setItem(clave, JSON.stringify(valor));
  }, [clave, valor]);

  return [valor, setValor] as const;
}
```

Y se usa exactamente como `useState`, pero con memoria persistente:

```tsx
const [tareas, setTareas] = useLocalStorage<Tarea[]>("tareas", []);
```

No hace falta entender a fondo el `as const` del final ni el genérico `<T>` — alcanza con saber que le permite a este hook funcionar tanto con arrays de tareas como con strings o números, sin tener que escribir una versión distinta para cada tipo de dato.

## Demo en vivo

El docente va a construir en vivo el hook `useToggle` y aplicarlo a dos casos distintos del mismo proyecto:

1. Partir de un componente `PanelFiltros` que ya tiene un `useState<boolean>` propio para mostrarse/ocultarse, escrito "a mano".
2. Extraer esa lógica a una función `useToggle` fuera del componente, y reemplazar el `useState` del componente por una llamada a `useToggle(false)`.
3. Mostrar que el componente sigue funcionando exactamente igual — pero ahora la lógica vive en un solo lugar.
4. Aplicar el mismo `useToggle` a un segundo componente (`FormularioTarea`), sin escribir el `useState` de nuevo, para que se vea la reutilización en acción.
5. Cerrar mostrando el hook `useLocalStorage` ya armado (código de referencia de esta lección) y comentar brevemente cómo se conecta con lo que vieron en el Módulo 05, sin reescribirlo línea por línea en vivo.

## Práctica guiada y ejercicios

**Ejercicio 1 — `useToggle` en un componente propio (fijación)**

Starter code:

```tsx
function TarjetaInfo() {
  const [expandida, setExpandida] = useState(false);

  return (
    <div>
      <button onClick={() => setExpandida(!expandida)}>
        {expandida ? "Ver menos" : "Ver más"}
      </button>
      {expandida && <p>Acá va el contenido extra de la tarjeta.</p>}
    </div>
  );
}
```

Consigna: reescribí `TarjetaInfo` para que use un custom hook `useToggle` (podés reutilizar el de la demo) en vez del `useState` manual. El comportamiento visual debe quedar exactamente igual.
*Pista:* el hook debe devolver tanto el valor actual como una función para alternarlo.

**Ejercicio 2 — `useContador` con incrementar, decrementar y reiniciar (fijación)**

Consigna: creá un custom hook `useContador(valorInicial: number)` que devuelva `{ contador, incrementar, decrementar, reiniciar }`. Usalo en un componente que muestre el contador y tres botones. `reiniciar` debe volver al `valorInicial` original, no a `0` fijo.
*Pista:* `reiniciar` necesita "recordar" cuál fue el valor inicial, aunque el contador ya haya cambiado — pensá qué variable guarda ese dato y si necesita volver a declararse en cada render.

**Ejercicio 3 — Aplicando `useLocalStorage` a un dato propio (integración)**

Consigna: usando el `useLocalStorage` de la demo, creá un componente `SelectorDeTema` que guarde en `localStorage` si el usuario prefiere tema `"claro"` u `"oscuro"`, y que al recargar la página, recuerde la última elección. No hace falta aplicar estilos reales — alcanza con mostrar en pantalla qué tema está guardado.

**Desafío opcional — `useArray` para manejar listas**

Consigna: creá un custom hook `useArray<T>(inicial: T[])` que devuelva `{ items, agregar, quitar, limpiar }`, donde:
- `agregar(item: T)` agrega un elemento al final.
- `quitar(index: number)` saca el elemento en esa posición.
- `limpiar()` vacía el array.

Después, reemplazá la lógica de agregar/eliminar tareas de tu TODO List (si ya la tenés armada) para que use este hook, en vez de manejar el array de tareas con `useState` directo en `App`.

## Resumen

- Un custom hook es una función común de JavaScript que empieza con `use` y puede llamar a otros hooks por dentro.
- Sirve para extraer lógica de estado repetida entre componentes, sin duplicar código.
- Sigue las mismas reglas que cualquier hook: se llama siempre en el nivel superior, nunca dentro de condicionales o loops.
- No hace falta crear un custom hook para todo — solo cuando la lógica se repite o cuando conviene separarla para que el componente sea más fácil de leer.
- El componente que usa el custom hook no necesita saber cómo está resuelto por dentro, solo qué le devuelve.

## Qué sigue

En la próxima lección vamos a conocer **useRef**, un hook distinto a los que vimos hasta ahora: sirve para guardar valores que no necesitan disparar un nuevo render, y para acceder directamente a elementos del DOM (por ejemplo, para poner el foco en un input). Es otra herramienta chica pero útil que vamos a poder combinar, más adelante, con los custom hooks que aprendieron hoy.
