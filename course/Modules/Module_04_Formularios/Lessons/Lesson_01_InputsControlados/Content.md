# Inputs controlados

**Módulo:** Módulo 04 — Formularios
**Lección:** 01
**Objetivo de aprendizaje:** Poder crear un input de texto "controlado" por `useState`, entendiendo la relación entre `value`, `onChange` y el estado, y usarlo para capturar en tiempo real lo que escribe el usuario.

---

## Repaso

En el Módulo 03 aprendimos a guardar datos que cambian con `useState`, a reaccionar a clics, a mostrar u ocultar partes de la interfaz según el estado, y a generar una `Tarea` por cada elemento de un array con `.map()`. Con todo eso, la TODO List ya puede mostrar una lista dinámica de tareas y marcarlas como completadas — pero para "agregar" una tarea nueva todavía estábamos haciendo trampa: usábamos un texto fijo como `"Nueva tarea"` escrito a mano en el código, porque no teníamos forma de que el usuario escriba el texto de la tarea. Hoy resolvemos exactamente eso.

## Introducción

Piensen en cualquier campo de texto que usaron en la vida: el buscador de una tienda online, el campo de nombre en un formulario de registro, la caja de mensaje de un chat. En todos esos casos, mientras vos escribís, algo en la pantalla reacciona: aparecen sugerencias, se habilita un botón, se cuenta la cantidad de caracteres. Nada de eso pasa "solo" — alguien programó que la interfaz esté atenta a lo que hay en ese input, en todo momento.

En HTML puro, un `<input>` guarda lo que el usuario escribe **por su cuenta**, en su propia memoria interna del navegador. Si quisiéramos leer ese valor con JavaScript, tendríamos que ir a buscarlo con `document.querySelector(...).value` cada vez que lo necesitemos. En React, vamos a hacer algo distinto y mucho más poderoso: vamos a hacer que el input **no tenga memoria propia**, y que su valor viva enteramente en el estado de React, que ya conocemos. A esto se lo llama **input controlado**, y es la pieza que nos falta para que el usuario pueda escribir el texto de una tarea nueva y que nuestra app lo sepa, letra por letra, mientras escribe.

## Explicación guiada

### El problema: un input "suelto" no le cuenta nada a React

Si escribimos un input común en JSX, sin conectarlo a nada, funciona — el usuario puede escribir en él con total normalidad — pero React no tiene ni idea de qué hay adentro:

```tsx
function CampoSuelto() {
  return <input type="text" placeholder="Escribí algo..." />;
}
```

Esto se llama un input **no controlado**: el navegador es el que guarda el valor, no React. Para muchos casos simples de HTML puro esto alcanzaba, pero en React perdemos justo lo que más nos interesa: la posibilidad de reaccionar en el momento, mostrar ese valor en otro lado de la pantalla, o validarlo antes de usarlo.

### La idea de input controlado: `value` + `onChange`

Un input controlado tiene dos partes conectadas al estado:

- **`value`**: le dice al input "esto es lo que tenés que mostrar en todo momento" — el valor viene de una variable de estado, no de lo que el usuario tipeó libremente.
- **`onChange`**: se ejecuta cada vez que el usuario escribe (o borra) un caracter, y ahí actualizamos el estado con el nuevo valor.

```tsx
import { useState } from "react";

function CampoControlado() {
  const [texto, setTexto] = useState("");

  return (
    <input
      type="text"
      value={texto}
      onChange={(e) => setTexto(e.target.value)}
    />
  );
}
```

Esto crea un "círculo" muy prolijo: el usuario escribe → se dispara `onChange` → actualizamos `texto` con `setTexto` → React vuelve a dibujar el input con `value={texto}`, que ahora es el nuevo valor → en pantalla se ve exactamente lo que el usuario acaba de escribir. React "controla" el input en todo momento: si nosotros no actualizáramos el estado en `onChange`, el input ni siquiera dejaría escribir, porque siempre mostraría el valor viejo.

### Tipando el evento `onChange`

El parámetro `e` que recibe `onChange` es un **evento de cambio**. En TypeScript, cuando definimos la función del manejador por separado (en vez de una función flecha en línea), conviene tipar ese evento como `React.ChangeEvent<HTMLInputElement>`:

```tsx
function CampoControlado() {
  const [texto, setTexto] = useState("");

  function manejarCambio(e: React.ChangeEvent<HTMLInputElement>) {
    setTexto(e.target.value);
  }

  return <input type="text" value={texto} onChange={manejarCambio} />;
}
```

`React.ChangeEvent<HTMLInputElement>` le dice a TypeScript "esto es un evento de cambio que ocurrió sobre un elemento `<input>`", y gracias a eso `e.target.value` queda tipado como `string` automáticamente, sin que tengamos que escribirlo a mano. Cuando usamos una función flecha directamente adentro del JSX (como en el primer ejemplo), TypeScript infiere el tipo solo — no hace falta escribirlo en ese caso.

### Mostrar el valor en tiempo real en otro lado

La gran ventaja de tener el valor en el estado es que lo podemos usar en cualquier parte del componente, no solo dentro del input:

```tsx
function CampoConVistaPrevia() {
  const [texto, setTexto] = useState("");

  return (
    <div>
      <input
        type="text"
        value={texto}
        onChange={(e) => setTexto(e.target.value)}
        placeholder="Escribí tu nombre"
      />
      <p>Vista previa: {texto || "(vacío)"}</p>
      <p>Caracteres escritos: {texto.length}</p>
    </div>
  );
}
```

Cada letra que el usuario escribe dispara un re-render, y el párrafo de "vista previa" y el contador de caracteres se actualizan solos — la misma idea declarativa del Módulo 01, aplicada ahora a texto que escribe el usuario en vivo.

### Un detalle importante: el valor inicial del estado debe coincidir con el tipo del input

Cuando inicializamos el estado de un input de texto, siempre arrancamos con un string vacío (`useState("")`), nunca con `undefined` ni sin inicializar. Si el valor inicial fuera `undefined`, React tira una advertencia de "input no controlado que pasó a ser controlado", porque el input arrancaría sin dueño (sin `value` real) y después, en algún momento, empezaría a tener uno. Para evitar ese problema, el estado de un input de texto siempre arranca en `""`.

## Demo en vivo

El docente va a:

1. Crear un componente nuevo `CampoDeBusqueda.tsx` con un input **no controlado** primero (sin `value` ni `onChange`), y mostrar que el usuario puede escribir con normalidad, pero que no hay forma de "leer" ese valor desde React sin ir a buscarlo al DOM.
2. Conectar el input al estado agregando `useState("")`, `value` y `onChange`, mostrando en un `<p>` debajo el mismo texto en tiempo real, letra por letra.
3. Provocar el error clásico: agregar `value={texto}` pero olvidarse del `onChange`. Mostrar que el input queda "trabado" — no deja escribir nada, porque siempre vuelve al valor que dice el estado (que nunca cambia sin el `onChange`). Corregirlo agregando el `onChange`.
4. Ir al proyecto de la TODO List y crear un input controlado `nuevaTarea` en `App.tsx` (todavía sin botón de agregar ni formulario — eso es la próxima lección), solo para mostrar el texto escrito en un `<p>` de vista previa arriba de la lista de tareas.
5. Cerrar remarcando: "el input ya no tiene memoria propia — todo lo que se ve en pantalla sale del estado de React. Eso es lo que nos va a permitir, en la próxima lección, tomar ese texto y agregarlo como una tarea nueva."

## Práctica guiada y ejercicios

**Ejercicio 1 — Tu primer input controlado (fijación)**
Creá un componente `SaludoEnVivo.tsx` con un input de texto controlado por un estado `nombre` (inicial en `""`). Debajo del input, mostrá un `<h2>` que diga "¡Hola, {nombre}!" que se actualice en tiempo real mientras el usuario escribe. Si el campo está vacío, mostrá "¡Hola, desconocido!" en su lugar (podés usar `nombre || "desconocido"`).
*Pista: acordate de inicializar el estado con `useState("")`, no sin valor inicial, para que el input arranque controlado desde el primer render.*

**Ejercicio 2 — Contador de caracteres con límite (fijación)**
Creá un componente `CampoConLimite.tsx` con un input controlado por un estado `mensaje`, y mostrá debajo cuántos caracteres lleva escritos sobre un máximo de 50 (por ejemplo: "23 / 50"). Si supera los 50 caracteres, mostrá el contador en rojo usando un estilo condicional (`style={{ color: mensaje.length > 50 ? "red" : "black" }}`).

**Ejercicio 3 — Input controlado en la TODO List (integración)**
En tu proyecto de la TODO List, agregá en `App.tsx` un estado `nuevaTarea` (string, inicial `""`) y un input de texto controlado conectado a ese estado, ubicado arriba de `ListaDeTareas`. Todavía no hace falta agregar la tarea a la lista (eso lo resolvemos en la Lección 02) — por ahora, alcanza con mostrar debajo del input un `<p>` de vista previa que diga: "Vas a agregar: {nuevaTarea}".

**Desafío opcional — Selector de color en vivo**
Creá un componente `SelectorDeColor.tsx` con un input de tipo `type="color"` (un selector de color nativo de HTML) controlado por un estado `color` (inicial en un valor hexadecimal como `"#4B286D"`). Mostrá un `<div>` cuyo `backgroundColor` (vía `style`) cambie en tiempo real según el color elegido. Esto los obliga a aplicar la misma idea de input controlado a un tipo de input distinto al de texto.

## Resumen

- Un input **no controlado** guarda su valor en el navegador; React no se entera de lo que hay adentro.
- Un input **controlado** conecta `value` (lo que se muestra) y `onChange` (qué hacer cuando cambia) al estado de React — el estado es la única fuente de verdad.
- El evento de `onChange` sobre un input de texto se tipa, cuando hace falta, como `React.ChangeEvent<HTMLInputElement>`, y `e.target.value` da el nuevo valor como `string`.
- El estado de un input de texto siempre debe inicializarse con un valor del tipo correcto (por ejemplo, `useState("")`), nunca sin inicializar, para evitar que el input pase de no controlado a controlado a mitad de camino.
- Tener el valor del input en el estado nos permite usarlo en cualquier parte del componente — mostrarlo, validarlo o, como vamos a ver a continuación, usarlo para crear algo nuevo.

## Qué sigue

En la próxima lección — **Lección 02: Formularios y el evento submit** — vamos a envolver este input dentro de un `<form>` de verdad, manejar el evento `onSubmit` (incluyendo el infaltable `preventDefault`), agregar más de un campo (por ejemplo, la prioridad de la tarea) y, finalmente, usar todo eso para agregar tareas reales al array de la TODO List — el momento en que la app deja de tener datos fijos y empieza a crecer con lo que el usuario escribe.
