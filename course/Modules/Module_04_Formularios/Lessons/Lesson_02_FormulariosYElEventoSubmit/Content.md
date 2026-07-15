# Formularios y el evento submit

**Módulo:** Módulo 04 — Formularios
**Lección:** 02
**Objetivo de aprendizaje:** Poder armar un formulario con varios campos controlados, manejar el evento `onSubmit` (incluyendo `preventDefault`), y usar los datos capturados para agregar una tarea nueva al array de estado de la TODO List.

---

## Repaso

En la lección anterior aprendimos a conectar un `<input>` al estado con `value` y `onChange`, logrando que React sepa en todo momento qué escribió el usuario. Ya tenemos, en `App.tsx`, un input controlado por `nuevaTarea` que muestra una vista previa de lo que se va a agregar — pero todavía no lo agregamos a ningún lado. Hoy cerramos ese círculo: vamos a envolver el input en un formulario de verdad, y vamos a usar ese texto para hacer crecer la lista de tareas.

## Introducción

Piensen en cualquier formulario que completaron alguna vez: un registro, un login, un buscador con varios filtros. Casi siempre son varios campos juntos, con un botón de "Enviar" al final, y al tocarlo (o apretar Enter) pasa algo con todos los datos juntos, no campo por campo. En HTML puro, envolver los campos en una etiqueta `<form>` tiene un comportamiento particular: al enviarlo, el navegador **recarga la página** por defecto — algo que casi nunca queremos en una aplicación React, donde toda la lógica vive en JavaScript y no necesitamos ni queremos que la página se recargue.

Hoy vamos a aprender a domar ese comportamiento con el evento `onSubmit` y su infaltable compañero `preventDefault`, vamos a combinar varios inputs controlados dentro de un mismo formulario, y vamos a usar todo lo capturado para agregar una tarea nueva a nuestro array de tareas en estado. Al terminar esta lección, tu TODO List va a poder crecer con tareas reales que el usuario escribe, no con datos fijos en el código — el corazón mismo del TP final.

## Explicación guiada

### La etiqueta `<form>` y el evento `onSubmit`

En React, seguimos usando la etiqueta `<form>` de HTML, pero manejamos su envío con la prop `onSubmit`, en vez de dejar que el navegador decida qué hacer:

```tsx
function FormularioSimple() {
  function manejarEnvio(e: React.FormEvent) {
    console.log("¡Formulario enviado!");
  }

  return (
    <form onSubmit={manejarEnvio}>
      <input type="text" placeholder="Escribí algo" />
      <button type="submit">Enviar</button>
    </form>
  );
}
```

`onSubmit` se dispara tanto si el usuario toca el botón de tipo `submit` como si aprieta la tecla Enter dentro de un input del formulario — a diferencia de manejar el evento a mano sobre el botón, `onSubmit` nos cubre los dos casos con una sola función.

### `preventDefault`: frenar la recarga de página

Si probamos el código de arriba tal cual, vamos a ver que la página se recarga apenas se envía el formulario — eso es el comportamiento por defecto del navegador con cualquier `<form>`, heredado de la web "de toda la vida", donde un formulario mandaba los datos a un servidor y la página se recargaba con la respuesta. En una aplicación de React eso rompe todo: perderíamos el estado, y la app "parpadearía". Por eso, casi siempre lo primero que hacemos dentro del manejador de `onSubmit` es:

```tsx
function manejarEnvio(e: React.FormEvent) {
  e.preventDefault();
  console.log("¡Formulario enviado, sin recargar la página!");
}
```

`e.preventDefault()` le dice al navegador "no hagas lo que harías normalmente con este evento" — en este caso, no recargues la página. `e` acá es del tipo `React.FormEvent` (o, más específico, `React.FormEvent<HTMLFormElement>`), el evento que se dispara al enviar un formulario.

### Combinando varios campos controlados

Un formulario real casi siempre tiene más de un campo. Cada uno necesita su propio estado, con su propio par `value`/`onChange` (o `checked`/`onChange` para checkboxes):

```tsx
function FormularioDeTarea() {
  const [texto, setTexto] = useState("");
  const [prioridad, setPrioridad] = useState<"alta" | "media" | "baja">("media");

  function manejarEnvio(e: React.FormEvent) {
    e.preventDefault();
    console.log({ texto, prioridad });
  }

  return (
    <form onSubmit={manejarEnvio}>
      <input
        type="text"
        value={texto}
        onChange={(e) => setTexto(e.target.value)}
        placeholder="¿Qué hay que hacer?"
      />

      <select
        value={prioridad}
        onChange={(e) => setPrioridad(e.target.value as "alta" | "media" | "baja")}
      >
        <option value="alta">Alta</option>
        <option value="media">Media</option>
        <option value="baja">Baja</option>
      </select>

      <button type="submit">Agregar tarea</button>
    </form>
  );
}
```

Notá que un `<select>` también es un input controlado: se conecta con `value` y `onChange`, igual que el `<input>` de texto. Como el `value` de un `<select>` siempre llega como `string`, cuando necesitamos que sea uno de los valores exactos de nuestro tipo (`"alta" | "media" | "baja"`), usamos `as` para indicarle a TypeScript que confíe en que ese string es uno de esos valores permitidos (esto se llama una **aserción de tipo**, y se usa con cuidado, solo cuando estamos seguros de que el valor va a ser uno de los esperados — en este caso, porque nosotros mismos escribimos las `<option>`).

### Limpiar el formulario después de enviarlo

Después de usar los datos del formulario (por ejemplo, para agregar la tarea), lo prolijo es "vaciar" los campos para que el usuario pueda cargar la próxima tarea sin tener que borrar el texto anterior a mano:

```tsx
function manejarEnvio(e: React.FormEvent) {
  e.preventDefault();
  console.log({ texto, prioridad });
  setTexto("");
  setPrioridad("media");
}
```

Como el input y el select son controlados, alcanza con volver a poner el estado en su valor inicial — React actualiza el formulario solo, sin que tengamos que "resetear" nada en el DOM a mano.

### Validación simple: evitar tareas vacías

Antes de agregar la tarea, conviene chequear que el texto no esté vacío (o solo tenga espacios). Alcanza con un `if` simple, usando `.trim()` para ignorar espacios en blanco:

```tsx
function manejarEnvio(e: React.FormEvent) {
  e.preventDefault();

  if (texto.trim() === "") {
    return;
  }

  // acá agregamos la tarea
  setTexto("");
}
```

Esto no es una validación "avanzada" (esas quedan fuera del alcance de este curso) — es simplemente usar un `if`, como ya sabían hacer, para no dejar pasar datos vacíos.

### Aplicándolo a la TODO List: agregar una tarea real

Ahora sí, el paso final: usar el texto del formulario para **agregar un elemento nuevo al array de tareas** que tenemos en estado (armado en la lección de renderizado de listas del Módulo 03). La clave es no modificar el array existente, sino crear uno nuevo con `[...tareasAnteriores, tareaNueva]` — el operador spread que ya conocen de JavaScript:

```tsx
interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

function App() {
  const [tareas, setTareas] = useState<Tarea[]>([]);
  const [nuevaTarea, setNuevaTarea] = useState("");
  const [prioridad, setPrioridad] = useState<"alta" | "media" | "baja">("media");

  function manejarEnvio(e: React.FormEvent) {
    e.preventDefault();

    if (nuevaTarea.trim() === "") {
      return;
    }

    const tarea: Tarea = {
      id: Date.now(),
      texto: nuevaTarea,
      prioridad,
      completada: false,
    };

    setTareas([...tareas, tarea]);
    setNuevaTarea("");
    setPrioridad("media");
  }

  return (
    <div>
      <form onSubmit={manejarEnvio}>
        <input
          type="text"
          value={nuevaTarea}
          onChange={(e) => setNuevaTarea(e.target.value)}
          placeholder="¿Qué hay que hacer?"
        />
        <select
          value={prioridad}
          onChange={(e) => setPrioridad(e.target.value as "alta" | "media" | "baja")}
        >
          <option value="alta">Alta</option>
          <option value="media">Media</option>
          <option value="baja">Baja</option>
        </select>
        <button type="submit">Agregar tarea</button>
      </form>

      <ListaDeTareas tareas={tareas} />
    </div>
  );
}
```

Usamos `Date.now()` como una forma simple de generar un `id` distinto para cada tarea (el número de milisegundos actual, que prácticamente nunca se repite entre dos clics). Con esto, cada vez que el formulario se envía, `tareas` pasa a ser un array nuevo con una tarea más, `ListaDeTareas` recibe ese array actualizado por props, y `.map()` dibuja automáticamente una tarjeta nueva — sin que nosotros tengamos que tocar el DOM en ningún momento.

## Demo en vivo

El docente va a:

1. Sobre un formulario simple con un solo input, mostrar en vivo que al enviarlo **la página se recarga** (sin `preventDefault`), y señalar cómo se pierde cualquier estado que hubiera en pantalla.
2. Agregar `e.preventDefault()` y mostrar que ahora el envío no recarga la página, solo ejecuta el `console.log`.
3. Ir al proyecto de la TODO List y envolver el input de `nuevaTarea` (de la lección anterior) en un `<form>`, agregando un `<select>` de prioridad y un botón de tipo `submit`.
4. Escribir la función `manejarEnvio`, agregando paso a paso: `preventDefault`, la validación con `.trim()`, la creación del objeto `tarea` con `id: Date.now()`, el `setTareas([...tareas, tarea])`, y finalmente el reseteo de los campos del formulario.
5. Agregar varias tareas en vivo con distintas prioridades y mostrar cómo la lista crece sola, sin recargar la página, y cómo el formulario queda limpio después de cada envío.
6. Cerrar remarcando: "hoy la TODO List dejó de tener datos fijos en el código — ahora crece con lo que el usuario escribe, igual que cualquier app real."

## Práctica guiada y ejercicios

**Ejercicio 1 — Formulario de suscripción (fijación)**
Creá un componente `FormularioSuscripcion.tsx` con un input de tipo `email` controlado por un estado `email`, envuelto en un `<form>` con `onSubmit`. Al enviarlo, hacé `e.preventDefault()` y mostrá (con un estado booleano `enviado`) un mensaje "¡Gracias por suscribirte, {email}!" en vez del formulario. No hace falta validar el formato del email todavía.
*Pista: podés usar renderizado condicional (visto en el Módulo 03) para mostrar el formulario o el mensaje de éxito, según el valor de `enviado`.*

**Ejercicio 2 — Formulario con checkbox (fijación)**
Creá un componente `FormularioDeContacto.tsx` con un input de texto (`nombre`) y un checkbox (`aceptaTerminos`, controlado con `checked` y `onChange`, en vez de `value`). El botón de "Enviar" debe estar deshabilitado (prop `disabled`) mientras `aceptaTerminos` sea `false`. Al enviar, hacé `console.log({ nombre, aceptaTerminos })` con `preventDefault`.
*Pista: para un checkbox, el manejador de `onChange` usa `e.target.checked` (booleano), no `e.target.value`.*

**Ejercicio 3 — Agregar tareas reales a la TODO List (integración)**
En tu proyecto de la TODO List, completá el formulario de agregar tareas: envolvé el input de `nuevaTarea` en un `<form>`, agregá un `<select>` de prioridad (`"alta" | "media" | "baja"`), y escribí la función `manejarEnvio` que valide que el texto no esté vacío, cree un objeto `Tarea` nuevo (con `id`, `texto`, `prioridad` y `completada: false`), lo agregue al array `tareas` con el operador spread, y limpie los campos del formulario. Confirmá que las tareas nuevas aparecen en la lista con la prioridad correcta.

**Desafío opcional — Evitar tareas duplicadas**
Extendé el formulario de la TODO List para que, antes de agregar la tarea, chequee si ya existe una tarea con el mismo texto (ignorando mayúsculas/minúsculas y espacios extra) usando `.some()` sobre el array `tareas`. Si ya existe, no agregues la tarea y mostrá un mensaje de aviso (con un estado como `mensajeError`) en vez de agregarla. Esto combina formularios con arrays y renderizado condicional, tres piezas que ya manejan por separado.

## Resumen

- Un `<form>` en React se maneja con la prop `onSubmit`, que se dispara al tocar un botón `type="submit"` o al apretar Enter dentro de un campo del formulario.
- `e.preventDefault()` evita el comportamiento por defecto del navegador (recargar la página al enviar un formulario) — casi siempre es lo primero que hacemos dentro del manejador de `onSubmit`.
- Un formulario puede combinar varios campos controlados (`input`, `select`, `checkbox`), cada uno con su propio estado y su propio par `value`/`onChange` (o `checked`/`onChange` para checkboxes).
- Después de usar los datos del formulario, se resetean los estados a su valor inicial para "limpiar" los campos — no hace falta tocar el DOM a mano porque los campos son controlados.
- Para agregar un elemento a un array de estado sin modificar el original, se crea un array nuevo con el operador spread: `setTareas([...tareas, tareaNueva])`.

## Qué sigue

Con esto cerramos el Módulo 04 y la TODO List ya tiene su ciclo completo: se pueden agregar tareas escribiendo en un formulario, marcarlas como completadas, y verlas renderizadas dinámicamente. En el **Módulo 05 — Efectos y Comunicación entre Componentes** vamos a conocer `useEffect`, para por ejemplo guardar automáticamente las tareas en el almacenamiento del navegador cada vez que cambian, y vamos a identificar el problema del **prop drilling** — qué pasa cuando varios componentes, cada vez más lejanos entre sí, necesitan acceder a los mismos datos o funciones que hoy pasamos como props.
