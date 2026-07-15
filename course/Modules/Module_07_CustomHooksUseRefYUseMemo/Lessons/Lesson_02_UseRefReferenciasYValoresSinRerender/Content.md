# useRef: referencias y valores sin re-render

**Módulo:** Módulo 07 — Custom Hooks, useRef y useMemo
**Lección:** 02
**Objetivo de aprendizaje:** Poder usar `useRef` para acceder directamente a un elemento del DOM y para guardar un valor que se mantiene entre renders sin disparar uno nuevo.

---

## Repaso

En la lección anterior aprendieron a empaquetar lógica de estado en sus propios custom hooks, combinando `useState`, `useEffect` y `useContext`. Hoy vamos a sumar una herramienta distinta a esa familia: `useRef`. A diferencia de `useState`, que sirve para datos que **sí** queremos que actualicen la pantalla cuando cambian, `useRef` sirve para los casos en los que necesitamos "recordar algo" sin que eso dispare un nuevo render.

## Introducción

Pensá en un formulario para agregar tareas: el usuario escribe el texto, aprieta "Agregar", y lo lógico sería que el cursor vuelva automáticamente al input para poder escribir la siguiente tarea sin tener que hacer clic de nuevo. Ese tipo de acción —"poné el foco acá", "hacé scroll hasta este elemento"— requiere acceder **directamente** al elemento del DOM, algo que hasta ahora no hicimos: dejamos que React se encargue de todo el DOM por nosotros.

También puede pasar que necesitemos guardar un valor que cambia con el tiempo, pero que no tiene sentido que dispare un re-render cada vez que cambia — por ejemplo, el identificador de un `setInterval` que arrancamos, para poder detenerlo más adelante. Si usáramos `useState` para eso, cada cambio disparía un render innecesario.

Para estos dos casos —acceder al DOM directamente, y guardar valores "silenciosos" que no afectan la pantalla— existe `useRef`. Al terminar esta lección vas a poder usarlo para ambas cosas.

## Explicación guiada

### `useRef` para acceder a un elemento del DOM

```tsx
import { useRef } from "react";

function FormularioTarea() {
  const inputRef = useRef<HTMLInputElement>(null);

  function enfocarInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Nueva tarea" />
      <button onClick={enfocarInput}>Enfocar input</button>
    </div>
  );
}
```

`useRef(null)` crea un objeto con una sola propiedad, `.current`, que arranca en `null`. Cuando se lo pasamos al atributo especial `ref` de un elemento JSX, React se encarga de que `inputRef.current` termine apuntando al elemento real del DOM una vez que se dibuja en pantalla. A partir de ahí, `inputRef.current` nos da acceso a los métodos reales del elemento — como `.focus()`, `.scrollIntoView()` o `.value`.

El `?.` antes de `.focus()` es importante: antes de que el componente termine de dibujarse, `inputRef.current` todavía puede ser `null`, así que conviene chequearlo.

### `useRef` para guardar un valor que no dispara render

La segunda utilidad de `useRef` no tiene nada que ver con el DOM: sirve como una "cajita" para guardar cualquier valor que necesitemos que **sobreviva entre renders**, pero sin que ese cambio actualice la pantalla.

```tsx
function Cronometro() {
  const [segundos, setSegundos] = useState(0);
  const [corriendo, setCorriendo] = useState(false);
  const intervaloRef = useRef<number | null>(null);

  function iniciar() {
    if (corriendo) return;
    setCorriendo(true);
    intervaloRef.current = setInterval(() => {
      setSegundos((actual) => actual + 1);
    }, 1000);
  }

  function detener() {
    if (intervaloRef.current !== null) {
      clearInterval(intervaloRef.current);
      intervaloRef.current = null;
    }
    setCorriendo(false);
  }

  return (
    <div>
      <p>{segundos} segundos</p>
      <button onClick={iniciar}>Iniciar</button>
      <button onClick={detener}>Detener</button>
    </div>
  );
}
```

Acá `intervaloRef` guarda el identificador que devuelve `setInterval`, para poder usarlo después en `clearInterval`. Si guardáramos ese identificador con `useState`, cada vez que lo actualizáramos dispararíamos un render de más, completamente innecesario, porque a la pantalla no le importa "cuál es el identificador del intervalo" — solo le importan `segundos` y `corriendo`, que sí siguen siendo `useState`.

### La diferencia clave entre `useState` y `useRef`

| | `useState` | `useRef` |
|---|---|---|
| ¿Dispara un nuevo render al cambiar? | Sí | No |
| ¿El valor se mantiene entre renders? | Sí | Sí |
| ¿Cuándo usarlo? | Cuando el cambio debe reflejarse en pantalla | Cuando necesitás "recordar algo" sin afectar la pantalla, o acceder al DOM |

Una forma simple de decidir: si al cambiar ese valor la interfaz **debería** actualizarse (mostrar un número distinto, un mensaje distinto, etc.), usá `useState`. Si el cambio es "interno" y no necesita verse reflejado inmediatamente, `useRef` es la herramienta correcta.

## Demo en vivo

El docente va a construir en vivo, sobre un componente `FormularioTarea` ya existente:

1. Agregar un `useRef<HTMLInputElement>(null)` y conectarlo al `input` con el atributo `ref`.
2. Modificar la función que agrega la tarea para que, después de agregarla, llame a `inputRef.current?.focus()` y limpie el campo con `inputRef.current!.value = ""`.
3. Mostrar en pantalla que, después de agregar una tarea, el cursor vuelve solo al input.
4. Cambiar de ejemplo y armar el `Cronometro` de la sección anterior, remarcando en voz alta: "¿por qué `intervaloRef` es un `useRef` y no un `useState`? Porque a la pantalla no le importa ese número, solo nos importa a nosotros para poder detener el intervalo más adelante."
5. Agregar un `console.log("render")` arriba del componente para mostrar, en la consola, que actualizar `intervaloRef.current` **no** dispara un render nuevo, mientras que actualizar `segundos` sí.

## Práctica guiada y ejercicios

**Ejercicio 1 — Foco automático en un input (fijación)**

Starter code:

```tsx
function CampoBusqueda() {
  return (
    <input type="text" placeholder="Buscar..." />
  );
}
```

Consigna: modificá `CampoBusqueda` para que, apenas se muestra en pantalla (al montar el componente), el input reciba el foco automáticamente, sin que el usuario tenga que hacer clic. *Pista:* vas a necesitar combinar `useRef` con `useEffect` (con array de dependencias vacío) para que el foco se aplique una sola vez, al montar.

**Ejercicio 2 — Contador de clics "silencioso" (fijación)**

Consigna: creá un componente con un botón. Cada vez que se hace clic, guardá la cantidad de clics en un `useRef` (no en `useState`). Agregá un segundo botón "Mostrar clics" que, al presionarlo, muestre en un `alert()` o en pantalla cuántos clics hubo hasta ese momento. Verificá que hacer clic en el primer botón **no** provoca que el número se actualice solo en pantalla — solo se actualiza cuando lo consultás explícitamente.
*Pista:* esto sirve para notar en carne propia que cambiar un `.current` no dispara un render.

**Ejercicio 3 — Auto-foco después de agregar una tarea (integración)**

Consigna: aplicá lo aprendido en la demo a tu propia TODO List (o a una versión simplificada con un input y una lista): después de agregar una tarea nueva, el input debe limpiarse y volver a tener el foco automáticamente, sin que el usuario tenga que hacer clic de nuevo.

**Desafío opcional — Cronómetro completo con pausa**

Consigna: construí un cronómetro (como el de la demo) que tenga tres botones: "Iniciar", "Pausar" y "Reiniciar". "Pausar" debe detener el conteo sin perder los segundos acumulados, y "Reiniciar" debe volver a `0` y detener el conteo. Usá `useRef` para guardar el identificador del intervalo, y `useState` solo para los segundos y para saber si está corriendo.

## Resumen

- `useRef(valorInicial)` devuelve un objeto con una única propiedad `.current`, que se mantiene entre renders.
- Cambiar `.current` **no** dispara un nuevo render — a diferencia de `useState`.
- Sirve para acceder directamente a un elemento del DOM (usando el atributo `ref` en JSX), por ejemplo para poner el foco o hacer scroll.
- También sirve para guardar valores "internos" que no necesitan reflejarse en pantalla, como el identificador de un `setInterval`.
- Regla simple: si el cambio debe verse en pantalla, `useState`; si es un dato interno que solo te importa a vos, `useRef`.

## Qué sigue

En la próxima lección vamos a ver **useMemo**, otro hook liviano que sirve para evitar recalcular cosas de forma innecesaria en cada render — por ejemplo, al filtrar o buscar dentro de una lista larga de tareas. Con `useRef` y `useMemo` juntos, y los custom hooks de la lección anterior, van a tener las últimas piezas necesarias para terminar de pulir el comportamiento de la TODO List del proyecto final.
