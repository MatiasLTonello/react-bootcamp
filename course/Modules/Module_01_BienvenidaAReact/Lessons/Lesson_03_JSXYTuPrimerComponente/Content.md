# JSX y tu primer componente

**Módulo:** Módulo 01 — Bienvenida a React
**Lección:** 03
**Objetivo de aprendizaje:** Poder leer y escribir JSX básico, entender cómo se mezcla JavaScript con marcado similar a HTML, y crear un componente funcional propio desde cero.

---

## Repaso

La clase pasada armamos nuestro primer proyecto con Vite y exploramos por encima el archivo `App.tsx`, sin entender todavía su sintaxis exacta. Vimos que `main.tsx` conecta React con el `index.html`, y que `App.tsx` es nuestro primer componente. Hoy abrimos ese archivo en detalle y aprendemos a escribir lo mismo desde cero.

## Introducción

Cuando abriste `App.tsx` la clase pasada, seguramente notaste algo raro: dentro de una función de JavaScript, aparecía algo que se parecía a HTML, mezclado con código. Eso no es HTML de verdad — es **JSX**, una extensión de sintaxis que nos permite escribir la estructura visual de un componente directamente en JavaScript (o TypeScript).

Al final de esta lección vas a poder leer JSX sin que te resulte extraño, y vas a escribir tu propio componente funcional desde cero — el primer ladrillo real de todo lo que vamos a construir en este curso.

## Explicación guiada

### ¿Qué es un componente funcional?

Un **componente funcional** en React es, ni más ni menos, una función de JavaScript/TypeScript que devuelve algo que se va a mostrar en pantalla. Por convención, el nombre de la función empieza con mayúscula:

```tsx
function Saludo() {
  return <h1>¡Hola, React!</h1>;
}
```

Esta función `Saludo` es un componente. Cuando la "usamos" en otro lugar, se escribe como si fuera una etiqueta HTML: `<Saludo />`. React se encarga de ejecutar la función y mostrar en pantalla lo que devuelve.

### ¿Qué es JSX?

Fijate que el `return` de la función de arriba no devuelve un string ni un objeto común: devuelve algo que se parece a HTML (`<h1>¡Hola, React!</h1>`). Eso es **JSX**. No es HTML real — es una sintaxis especial que, por detrás, se transforma en llamadas a funciones de JavaScript. Nosotros no necesitamos ver esa transformación: alcanza con saber que JSX nos deja escribir la estructura visual de forma parecida a HTML, pero dentro de nuestro código JavaScript/TypeScript.

Algunas reglas importantes de JSX que lo diferencian del HTML de toda la vida:

- **Un componente solo puede devolver un único elemento "padre".** Si necesitás varios elementos, hay que envolverlos en un `<div>` o en un fragmento vacío `<>...</>`.
  ```tsx
  function Tarjeta() {
    return (
      <div>
        <h2>Título</h2>
        <p>Descripción</p>
      </div>
    );
  }
  ```
- **`class` se escribe `className`.** Como `class` es una palabra reservada en JavaScript, React usa `className` para aplicar clases de CSS.
  ```tsx
  <div className="tarjeta">...</div>
  ```
- **Podés meter JavaScript adentro del JSX usando llaves `{ }`.** Cualquier expresión de JavaScript (una variable, una operación, el resultado de una función) se puede insertar así:
  ```tsx
  const nombre = "Valentina";
  return <h1>Hola, {nombre}!</h1>;
  ```
- **Los atributos que en HTML son "kebab-case" pasan a ser "camelCase".** Por ejemplo, `onclick` pasa a ser `onClick`, `tabindex` pasa a ser `tabIndex`.

### TypeScript en un componente simple

Por ahora, en un componente sin datos que recibir de afuera (sin props todavía, eso lo vemos en la próxima lección), TypeScript casi no agrega nada extra: seguimos escribiendo funciones normales, solo que el archivo se llama `.tsx` para que la herramienta sepa que puede contener JSX. La diferencia real con TypeScript va a aparecer cuando empecemos a recibir datos y a tipar variables — por ahora, alcanza con acostumbrarse a que los archivos de componentes terminan en `.tsx`.

## Demo en vivo

El docente va a:

1. Abrir el `App.tsx` del proyecto de la demo anterior y señalar, línea por línea, las partes que son JSX.
2. Crear un archivo nuevo `src/Saludo.tsx` con un componente funcional simple (`function Saludo() { return <h1>...</h1>; }`).
3. Importar y usar `<Saludo />` dentro de `App.tsx`, mostrando cómo aparece en pantalla.
4. Meter una variable de JavaScript dentro del JSX usando `{ }` (por ejemplo, mostrar la hora actual o un nombre) para que vean en vivo cómo se combina JS con el marcado.
5. Provocar a propósito el error típico de "Adjacent JSX elements must be wrapped" (devolver dos elementos sin un padre común) para mostrar el mensaje de error y cómo solucionarlo con un `<div>` o un fragmento `<>`.

## Práctica guiada y ejercicios

**Ejercicio 1 — Tu primer componente (fijación)**
Creá un archivo nuevo `MiPresentacion.tsx` con un componente funcional que devuelva un `<h2>` con tu nombre y un `<p>` con una oración corta sobre vos. Importalo y usalo dentro de `App.tsx`.

**Ejercicio 2 — JavaScript adentro del JSX (fijación)**
En el componente anterior, declará una variable con tu edad o con algún dato numérico, y mostralo dentro del JSX usando `{ }`. Agregá también una operación simple dentro de las llaves (por ejemplo, mostrar el año en que vas a cumplir 20 años, calculado con una resta o suma).

**Ejercicio 3 — Armando una tarjeta de perfil (integración)**
Creá un componente `TarjetaPerfil.tsx` que combine varios elementos (un `<div>` como contenedor, un `<h2>` con un nombre, un `<p>` con una descripción, y una imagen con `<img>`). Usá `className` para aplicarle al menos un estilo CSS. Esta tarjeta va a ser la base del componente `Tarea` que vamos a construir para la TODO List más adelante.

**Desafío opcional — Varios componentes combinados**
Creá dos o tres componentes distintos (por ejemplo, `Encabezado`, `Footer` y tu `TarjetaPerfil`) y combinalos todos dentro de `App.tsx`, formando una mini página con varias secciones.

## Resumen

- Un **componente funcional** es una función que devuelve JSX, y su nombre empieza con mayúscula.
- **JSX** es una sintaxis que mezcla JavaScript con marcado parecido a HTML; no es HTML real, pero se le parece mucho.
- Un componente solo puede devolver **un elemento padre**; para agrupar varios, se usa un `<div>` o un fragmento `<>...</>`.
- `class` se escribe `className`, y los atributos se escriben en camelCase.
- Se puede insertar JavaScript dentro del JSX usando llaves `{ }`.

## Qué sigue

Con esto cerramos el Módulo 01. En el **Módulo 02 — Componentes y Props** vamos a aprender a pasar información entre componentes (por ejemplo, que `TarjetaPerfil` reciba el nombre y la descripción desde afuera, en vez de tenerlos escritos adentro) y a componer varios componentes entre sí de forma más flexible.
