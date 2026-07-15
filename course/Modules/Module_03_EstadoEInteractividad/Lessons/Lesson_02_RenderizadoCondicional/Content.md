# Renderizado condicional

**Módulo:** Módulo 03 — Estado e Interactividad
**Lección:** 02
**Objetivo de aprendizaje:** Poder mostrar u ocultar partes de la interfaz según el valor del estado, usando el operador ternario y el operador `&&`, sin recurrir a manipular el DOM a mano.

---

## Repaso

En la lección anterior aprendimos `useState` para guardar datos que cambian, y manejo de eventos para reaccionar a clics. Con eso logramos que cada `TarjetaTarea` pueda marcarse como completada y tachar su texto. Hoy vamos a llevar esa idea más lejos: no solo cambiar un estilo, sino **mostrar u ocultar elementos enteros de la interfaz** según el valor del estado.

## Introducción

Piensen en cualquier app de tareas real: cuando la lista está vacía, aparece un mensaje tipo "¡No tenés tareas pendientes!"; cuando marcás una tarea como completada, a veces aparece un ícono de check que antes no estaba; si tocás "ver más", se despliega información adicional que estaba oculta. Ninguna de esas cosas se resuelve agregando o sacando elementos del DOM a mano con `document.createElement` — en React, se resuelve describiendo: "si la condición es tal, mostrá esto; si no, mostrá esto otro (o nada)".

A eso se lo llama **renderizado condicional**, y es la pieza que nos faltaba para que la interfaz reaccione de forma completa a los cambios de estado, no solo con estilos sino con la estructura misma de lo que se ve. Al final de esta lección van a poder mostrar mensajes, iconos y secciones enteras de forma condicional, usando herramientas que ya conocen de JavaScript: el operador ternario y el operador `&&`.

## Explicación guiada

### El operador ternario: elegir entre dos opciones

Ya usaron el operador ternario en JavaScript puro: `condicion ? valorSiVerdadero : valorSiFalso`. Dentro de JSX, se usa exactamente igual, adentro de las llaves `{ }`:

```tsx
function EstadoTarea({ completada }: { completada: boolean }) {
  return (
    <span>{completada ? "✅ Completada" : "⏳ Pendiente"}</span>
  );
}
```

Esto funciona porque, como vimos en el Módulo 01, cualquier expresión de JavaScript que devuelva un valor se puede insertar dentro de `{ }` — y un ternario devuelve exactamente un valor (uno de los dos posibles). Podemos usarlo para elegir entre dos textos, dos estilos, o incluso entre dos elementos JSX completos:

```tsx
{completada ? (
  <p style={{ textDecoration: "line-through" }}>{texto}</p>
) : (
  <p>{texto}</p>
)}
```

### El operador `&&`: mostrar algo, o directamente nada

Muchas veces no queremos elegir entre dos opciones, sino mostrar algo **solo si se cumple una condición, y no mostrar nada en caso contrario**. Ahí es más cómodo el operador `&&`:

```tsx
function Aviso({ hayTareasVencidas }: { hayTareasVencidas: boolean }) {
  return (
    <div>
      {hayTareasVencidas && <p>⚠️ Tenés tareas vencidas</p>}
    </div>
  );
}
```

Esto funciona por cómo evalúa JavaScript el operador `&&`: si el primer valor (`hayTareasVencidas`) es `false`, el resultado completo de la expresión es `false`, y React simplemente no dibuja nada (`false`, igual que `null` o `undefined`, no se muestra en pantalla). Si es `true`, el resultado de la expresión es lo que está después del `&&` — en este caso, el `<p>`.

**Cuidado con un error clásico:** si la condición es un número y ese número puede ser `0`, React sí va a mostrar el `0` en pantalla, porque `0` es un valor "mostrable" (a diferencia de `false`). Por ejemplo:

```tsx
{cantidadTareas && <p>Tenés tareas pendientes</p>}
```

Si `cantidadTareas` es `0`, esto muestra literalmente el número `0` en la pantalla, ¡no nada! Para evitar esto, hay que convertir la condición a un booleano explícito, comparando: `{cantidadTareas > 0 && <p>...</p>}`.

### Condicionales más largos: variables intermedias

Cuando la condición o el contenido son más complejos, meter todo dentro de las llaves puede ensuciar el JSX. Una alternativa prolija es calcular el contenido **antes** del `return`, en una variable, y después usarla dentro del JSX:

```tsx
function ListaDeTareas({ cantidadTareas }: { cantidadTareas: number }) {
  let mensaje;
  if (cantidadTareas === 0) {
    mensaje = <p>¡No tenés tareas! Agregá la primera 🎉</p>;
  } else {
    mensaje = <p>Tenés {cantidadTareas} tarea(s) pendiente(s)</p>;
  }

  return <div>{mensaje}</div>;
}
```

Esta forma es especialmente útil cuando hay **más de dos** casos posibles (por ejemplo, "sin tareas", "algunas pendientes", "todas completadas"), donde un ternario anidado se vuelve difícil de leer.

### Aplicándolo a la TODO List: mensaje de lista vacía y detalles expandibles

Vamos a combinar todo esto en `ListaDeTareas` y en `TarjetaTarea`:

```tsx
interface ListaDeTareasProps {
  titulo: string;
  cantidadTareas: number;
  children: React.ReactNode;
}

function ListaDeTareas({ titulo, cantidadTareas, children }: ListaDeTareasProps) {
  return (
    <div>
      <h2>{titulo}</h2>
      {cantidadTareas === 0 ? (
        <p>¡No tenés tareas! Agregá la primera 🎉</p>
      ) : (
        <div>{children}</div>
      )}
    </div>
  );
}
```

Y en `TarjetaTarea`, vamos a agregar un botón de "ver detalles" que despliega texto adicional solo cuando corresponde:

```tsx
function TarjetaTarea({ texto, prioridad }: TarjetaTareaProps) {
  const [completada, setCompletada] = useState(false);
  const [mostrarDetalles, setMostrarDetalles] = useState(false);

  return (
    <div className="tarjeta-tarea">
      <p style={{ textDecoration: completada ? "line-through" : "none" }}>
        {texto}
      </p>
      <button onClick={() => setCompletada(!completada)}>
        {completada ? "Desmarcar" : "Completar"}
      </button>
      <button onClick={() => setMostrarDetalles(!mostrarDetalles)}>
        {mostrarDetalles ? "Ocultar detalles" : "Ver detalles"}
      </button>
      {mostrarDetalles && <p>Prioridad: {prioridad}</p>}
    </div>
  );
}
```

Notá que ahora tenemos **dos estados independientes** en el mismo componente (`completada` y `mostrarDetalles`), cada uno con su propio botón que lo controla, y cada uno decidiendo una parte distinta de lo que se ve.

## Demo en vivo

El docente va a:

1. Sobre el `Contador` de la lección anterior, agregar un mensaje condicional con `&&` que diga "🎉 ¡Llegaste a 10!" solo cuando `cantidad >= 10`.
2. Mostrar el error clásico del `0`: cambiar el ejemplo para que la condición sea directamente `cantidad && <p>...</p>` con `cantidad` en 0, y mostrar cómo aparece un `0` feo en la pantalla. Corregirlo con `cantidad > 0 && ...`.
3. Sobre `ListaDeTareas`, implementar el mensaje de "lista vacía" con un ternario, primero con cero `children` y después agregando tareas para ver el cambio.
4. Sobre `TarjetaTarea`, agregar el botón de "ver detalles" con su propio estado, mostrando que ahora la tarjeta tiene dos estados independientes controlando cosas distintas.
5. Cerrar remarcando: "el renderizado condicional no es más que un `if` (o un ternario, o un `&&`) decidiendo qué JSX devolver — no hay ninguna herramienta nueva de React, estamos usando JavaScript que ya conocían".

## Práctica guiada y ejercicios

**Ejercicio 1 — Semáforo de estado (fijación)**
Creá un componente `Semaforo.tsx` con un estado `color` de tipo `"rojo" | "amarillo" | "verde"` (inicial en `"rojo"`) y un botón que, al hacer clic, pasa al siguiente color en ese orden (rojo → amarillo → verde → rojo). Mostrá un texto distinto según el color actual usando una variable intermedia con `if/else` (no hace falta ternario acá, porque son tres casos).
*Pista: para "rotar" entre tres valores, podés usar un objeto de mapa (`{ rojo: "amarillo", amarillo: "verde", verde: "rojo" }`) y acceder con `mapa[color]`, similar a lo que hicieron con `EtiquetaPrioridad` en el Módulo 02.*

**Ejercicio 2 — Mensaje según cantidad (fijación)**
Creá un componente `AvisoStock.tsx` que reciba una prop `cantidad: number` y muestre: "Sin stock" si `cantidad === 0`, "¡Últimas unidades!" si `cantidad` está entre 1 y 3, o "Disponible" si `cantidad` es mayor a 3. Usá variables intermedias con `if/else`, ya que son más de dos casos.

**Ejercicio 3 — Detalles expandibles en la TODO List (integración)**
En tu proyecto de la TODO List, agregá a `TarjetaTarea` un estado `mostrarDetalles` (booleano) y un botón "Ver detalles" / "Ocultar detalles" que alterne el texto del botón y muestre (con `&&`) un párrafo adicional con la prioridad de la tarea, solo cuando `mostrarDetalles` es `true`. Además, en `ListaDeTareas`, implementá el mensaje de "¡No tenés tareas!" cuando `cantidadTareas` sea `0` (por ahora, podés simular ese caso pasando `cantidadTareas={0}` a mano, ya que todavía no generamos las tarjetas dinámicamente).

**Desafío opcional — Insignia de urgencia**
En `TarjetaTarea`, agregá una insignia (`<span>`) que diga "🔥 Urgente" solo cuando la prioridad sea `"alta"` **y** la tarea no esté completada. Esto requiere combinar dos condiciones con el operador `&&` de JavaScript (`prioridad === "alta" && !completada && <span>🔥 Urgente</span>`), practicando cómo encadenar condiciones para un caso más específico.

## Resumen

- El **renderizado condicional** no usa herramientas nuevas: son `if/else`, ternarios y el operador `&&` de JavaScript, aplicados dentro del JSX (o antes, en una variable).
- El **ternario** (`condicion ? A : B`) sirve para elegir entre dos opciones que siempre se muestran una u otra.
- El operador **`&&`** sirve para mostrar algo solo si la condición es verdadera, y no mostrar nada en caso contrario — cuidado con condiciones numéricas que pueden ser `0`.
- Cuando hay más de dos casos posibles, conviene calcular el JSX en una variable intermedia con `if/else` antes del `return`, en vez de anidar ternarios difíciles de leer.
- Un componente puede tener varios estados independientes, cada uno controlando una parte distinta de lo que se muestra.

## Qué sigue

En la próxima lección — **Lección 03: Renderizado de listas** — vamos a resolver algo que venimos posponiendo desde el Módulo 02: en vez de escribir cada `TarjetaTarea` a mano en `App.tsx`, vamos a guardar **un array de tareas en estado** y generar automáticamente una tarjeta por cada elemento, usando `.map()`. Ahí también vamos a poder, por primera vez, agregar y eliminar tareas de verdad — el momento en que la TODO List empieza a comportarse como una app real.
