# useEffect: sincronizando con el mundo exterior

**Módulo:** Módulo 05 — Efectos y Comunicación entre Componentes
**Lección:** 01
**Objetivo de aprendizaje:** Poder explicar para qué sirve `useEffect`, distinguirlo de la lógica que va directamente en el cuerpo del componente, y escribir efectos simples con array de dependencias y limpieza (cleanup).

---

## Repaso

Vienen de Formularios (Módulo 04), donde ya manejan inputs controlados con `useState`: cada tecla que el usuario aprieta actualiza el estado, y el estado decide qué se ve en pantalla. Ya saben que un componente se vuelve a ejecutar (se "re-renderiza") cada vez que su estado cambia. Hoy vamos a aprender qué hacer cuando necesitamos que pase algo que **no** es directamente "dibujar la interfaz" — como guardar datos, conectarnos con algo externo, o reaccionar cuando cambia un valor sin que sea el usuario quien dispare la reacción.

## Introducción

Hasta ahora, todo lo que hicieron en un componente pasaba durante el render: React ejecuta la función del componente, calcula el JSX, lo muestra en pantalla. Pero hay cosas que no encajan en ese flujo. Por ejemplo: ¿qué pasa si querés que, apenas se abre la TODO List, se lean las tareas guardadas la última vez que alguien la usó? ¿O que, cada vez que cambia la lista de tareas, se actualice el título de la pestaña del navegador para mostrar cuántas quedan pendientes?

Esas acciones no son parte de "cómo se ve la interfaz" — son acciones que necesitan pasar **en un momento particular** (cuando el componente aparece por primera vez, o cuando cambia algo puntual), y que generalmente involucran algo por fuera de React: el navegador, `localStorage`, un timer, una API. A este tipo de acciones React las llama **efectos**, y `useEffect` es el hook que nos permite decir "ejecutá este código en tal momento". Al final de esta lección vas a poder usar `useEffect` para reaccionar a cambios de estado y para ejecutar código apenas se monta un componente — la base que necesitamos antes de guardar la TODO List en `localStorage` en la próxima lección.

## Explicación guiada

### ¿Por qué no alcanza con poner el código directamente en el componente?

Imaginemos que queremos actualizar el título de la pestaña del navegador (`document.title`) cada vez que cambia la cantidad de tareas pendientes. Podríamos tener la tentación de escribir esa línea directamente en el cuerpo del componente:

```tsx
function TodoApp() {
  const [tareas, setTareas] = useState<string[]>([]);

  document.title = `Tenés ${tareas.length} tareas`; // ⚠️ esto funciona, pero no es seguro

  return <div>...</div>;
}
```

El problema es que el cuerpo de un componente se ejecuta en cada render, y modificar algo del mundo exterior (como `document.title`) directamente ahí mezcla dos responsabilidades distintas: "calcular qué se ve en pantalla" y "producir un efecto secundario sobre algo externo". A medida que el componente crece, esta mezcla genera bugs difíciles de rastrear. React necesita que el cuerpo del componente sea **predecible**: dado un estado, siempre calcula el mismo JSX, sin tocar cosas de afuera por su cuenta.

`useEffect` existe exactamente para separar esas dos cosas: el cuerpo del componente se encarga de calcular el JSX, y el efecto se encarga de todo lo que "sincroniza" el componente con algo externo (el navegador, el almacenamiento, un timer, una API).

### Sintaxis básica de useEffect

```tsx
import { useEffect, useState } from "react";

function TodoApp() {
  const [tareas, setTareas] = useState<string[]>([]);

  useEffect(() => {
    document.title = `Tenés ${tareas.length} tareas`;
  }, [tareas]);

  return <div>...</div>;
}
```

`useEffect` recibe dos argumentos:

1. **Una función** con el código del efecto (lo que querés que pase).
2. **Un array de dependencias**: la lista de valores que, cuando cambian, hacen que React vuelva a ejecutar el efecto.

En este ejemplo, `[tareas]` le dice a React: "ejecutá este efecto la primera vez que el componente se muestra, y después cada vez que `tareas` cambie". Si `tareas` no cambia entre un render y el siguiente, React se saltea el efecto — no lo ejecuta de nuevo innecesariamente.

### Las tres formas del array de dependencias

El array de dependencias tiene tres variantes, y cada una cambia completamente el comportamiento:

```tsx
// 1. Sin array: se ejecuta después de CADA render (rara vez es lo que querés)
useEffect(() => {
  console.log("Se ejecuta siempre");
});

// 2. Array vacío []: se ejecuta UNA sola vez, cuando el componente aparece por primera vez
useEffect(() => {
  console.log("Se ejecuta solo al montar el componente");
}, []);

// 3. Array con valores [valorA, valorB]: se ejecuta al montar, y cada vez que cambie alguno de esos valores
useEffect(() => {
  console.log("Se ejecuta al montar y cada vez que cambian valorA o valorB");
}, [valorA, valorB]);
```

La regla mental más importante: **el array de dependencias debe incluir todos los valores externos al efecto que se usan adentro de él** (estado, props). Si usás una variable adentro del efecto y no la ponés en el array, React (y el linter) te va a avisar, porque el efecto podría estar usando un valor "viejo" sin darse cuenta.

### Cleanup: limpiar lo que el efecto empezó

Algunos efectos "arrancan algo" que después hay que "frenar" — por ejemplo, un temporizador con `setInterval`, o un listener de eventos agregado manualmente. Si no lo frenamos, se sigue ejecutando aunque el componente ya no esté en pantalla, generando comportamientos raros o fugas de memoria.

Para eso, la función que le pasamos a `useEffect` puede devolver otra función: la función de **limpieza (cleanup)**. React la ejecuta automáticamente antes de volver a correr el efecto, y también cuando el componente desaparece de la pantalla.

```tsx
useEffect(() => {
  const id = setInterval(() => {
    console.log("Tic");
  }, 1000);

  return () => {
    clearInterval(id); // se ejecuta cuando el componente se desmonta o antes de repetir el efecto
  };
}, []);
```

No todos los efectos necesitan cleanup — solo aquellos que "arrancan algo que sigue vivo" (timers, listeners, conexiones). Guardar algo en `localStorage`, por ejemplo, no necesita cleanup porque no deja nada "corriendo" de fondo.

## Demo en vivo

El docente va a construir, en un proyecto de práctica (no todavía en la TODO List real), lo siguiente:

1. Crear un componente `Reloj.tsx` con un estado `hora` (`useState<string>`).
2. Agregar un `useEffect` con array vacío `[]` que arranca un `setInterval` de 1 segundo, actualizando `hora` con `new Date().toLocaleTimeString()`.
3. Mostrar `hora` en el JSX y correr la app: el reloj se actualiza solo, cada segundo.
4. Preguntar: "¿qué pasaría si este componente desaparece de la pantalla (por ejemplo, si lo escondemos con renderizado condicional) y no limpiamos el intervalo?". Agregar el `console.log` dentro del `setInterval` para que se note que sigue corriendo "fantasma" aunque el reloj ya no se vea.
5. Agregar el `return` de cleanup con `clearInterval(id)` y mostrar cómo, al esconder el componente, el `console.log` deja de aparecer — el efecto se limpió correctamente.
6. Cerrar agregando un segundo `useEffect` simple que actualiza `document.title` con la hora actual, dependiendo de `[hora]`, para reforzar la idea de "sincronizar algo externo con el estado".

Código final de referencia para la demo:

```tsx
import { useEffect, useState } from "react";

function Reloj() {
  const [hora, setHora] = useState(new Date().toLocaleTimeString());

  useEffect(() => {
    const id = setInterval(() => {
      setHora(new Date().toLocaleTimeString());
    }, 1000);

    return () => clearInterval(id);
  }, []);

  useEffect(() => {
    document.title = `Hora: ${hora}`;
  }, [hora]);

  return <h1>{hora}</h1>;
}

export default Reloj;
```

## Práctica guiada y ejercicios

**Ejercicio 1 — Título de la pestaña (fijación)**
Starter code: un componente `ContadorClicks.tsx` con un botón que incrementa un estado `clicks` con `useState`. Consigna: agregá un `useEffect` que actualice `document.title` cada vez que `clicks` cambie, mostrando algo como `"Clickeaste 3 veces"`. Pista: pensá qué valor tiene que ir en el array de dependencias.

**Ejercicio 2 — Efecto al montar (fijación)**
Starter code: un componente `Bienvenida.tsx` vacío. Consigna: agregá un `useEffect` con array vacío `[]` que haga un `console.log("Componente montado")` una sola vez, y comprobá en la consola del navegador que efectivamente se ejecuta solo una vez aunque el componente se vuelva a renderizar por otros motivos (podés forzar un re-render agregando un botón con un estado cualquiera).

**Ejercicio 3 — Un temporizador con cleanup (integración)**
Starter code: un componente `CuentaRegresiva.tsx` que recibe una prop `segundosIniciales: number` y muestra una cuenta regresiva que baja de a uno por segundo hasta llegar a 0. Consigna: usá `useEffect` con `setInterval` para decrementar el estado cada segundo, y agregá la función de cleanup con `clearInterval`. Extra: hacé que el intervalo se detenga solo (con `clearInterval` desde adentro del propio callback) cuando el contador llega a 0.

**Desafío opcional — Efecto que depende de varios valores (desafío)**
Starter code: un componente con dos estados, `ancho` y `alto` (números, con inputs controlados para modificarlos). Consigna: agregá un `useEffect` que, cada vez que cambie `ancho` o `alto`, calcule el área y la muestre con un `console.log` con el formato `"Área actual: X"`. Reflexioná (y respondé por escrito) qué pasaría si en el array de dependencias pusieras solo `[ancho]` y no `[alto]` también — probalo y confirmá tu hipótesis.

## Resumen

- `useEffect` sirve para ejecutar código que **sincroniza** el componente con algo externo a React: el navegador, `localStorage`, timers, APIs.
- Recibe una función con el efecto y un array de dependencias que controla cuándo se vuelve a ejecutar: sin array (siempre), array vacío `[]` (solo al montar), o array con valores (al montar y cuando cambien esos valores).
- El array de dependencias debe incluir todos los valores externos que el efecto usa adentro — si falta alguno, el efecto puede trabajar con datos desactualizados.
- Si un efecto "arranca algo" (un timer, un listener), hay que devolver una función de **cleanup** que lo frene, para evitar comportamientos raros cuando el componente desaparece.
- No todo el código va adentro de un `useEffect`: solo lo que necesita sincronizar el componente con algo de afuera, no el cálculo del JSX en sí.

## Qué sigue

En la próxima lección — **Lección 02: Persistiendo datos con localStorage** — vamos a aplicar `useEffect` directamente al TP final: vamos a hacer que la TODO List guarde las tareas en `localStorage` cada vez que cambian, y que las recupere automáticamente al abrir la app de nuevo, para que nada se pierda al recargar la página.
