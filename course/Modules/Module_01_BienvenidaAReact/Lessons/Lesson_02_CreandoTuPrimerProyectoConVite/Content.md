# Creando tu primer proyecto con Vite

**Módulo:** Módulo 01 — Bienvenida a React
**Lección:** 02
**Objetivo de aprendizaje:** Poder crear un proyecto React desde cero con Vite, entender la función de cada archivo y carpeta principal, y correr la app en el navegador.

---

## Repaso

En la lección anterior vimos *por qué* existe React: para dejar de actualizar la interfaz "a mano" y en su lugar describir cómo se ve según los datos, organizando todo en componentes reutilizables. Hoy dejamos la teoría de lado y pasamos a la práctica: vamos a crear nuestro primer proyecto de React y verlo funcionando en el navegador.

## Introducción

Hasta ahora, cuando armaban una página con HTML, CSS y JavaScript, probablemente tenían un archivo `.html`, uno `.css` y uno `.js`, y con abrir el `.html` en el navegador ya andaba. Con React el flujo es un poco distinto: necesitamos una herramienta que prepare y "arme" nuestro proyecto antes de poder verlo en el navegador. Esa herramienta se llama **Vite** (se pronuncia "vit", del francés "rápido").

Al final de esta lección vas a tener tu primer proyecto de React corriendo en tu computadora, y vas a entender para qué sirve cada archivo que Vite generó — para que no sea una carpeta misteriosa, sino un lugar donde te movés con seguridad.

## Explicación guiada

### ¿Qué es Vite y por qué lo necesitamos?

Los navegadores no entienden React de forma nativa: nosotros vamos a escribir código con una sintaxis especial (JSX, que vamos a ver en la próxima lección) que necesita ser "traducido" a JavaScript normal antes de que el navegador lo pueda ejecutar. Vite es la herramienta que se encarga de ese trabajo: arma el proyecto, lo traduce, y además nos da un servidor local para verlo en el navegador mientras programamos, actualizando los cambios al instante.

No hace falta entender los detalles internos de cómo hace esto — alcanza con saber que Vite es el que nos permite escribir código React y verlo funcionar rápido, sin configurar nada complicado a mano.

### Creando el proyecto

Para crear un proyecto nuevo, usamos una terminal y corremos:

```bash
npm create vite@latest mi-primer-proyecto
```

Esto nos va a preguntar qué "template" queremos usar. Vamos a elegir:
- Framework: **React**
- Variante: **TypeScript**

Vamos a usar TypeScript desde el día uno, pero tranquilos: por ahora casi no se va a notar la diferencia con JavaScript normal. Solo van a ver que los archivos terminan en `.tsx` en vez de `.jsx`, y de a poco, en las próximas lecciones, vamos a ir incorporando tipos simples.

Una vez creado el proyecto, entramos a la carpeta e instalamos las dependencias:

```bash
cd mi-primer-proyecto
npm install
```

Y para correr el proyecto:

```bash
npm run dev
```

Esto va a mostrar una URL (generalmente `http://localhost:5173`) que podemos abrir en el navegador para ver nuestra app funcionando.

### Recorriendo la estructura del proyecto

Vite genera una serie de carpetas y archivos. Estos son los que más nos importan por ahora:

- **`index.html`** — el único archivo HTML del proyecto. Tiene un `<div id="root"></div>` vacío: ahí es donde React va a "inyectar" toda nuestra aplicación.
- **`src/`** — acá vive todo nuestro código. Es la carpeta en la que vamos a trabajar el 99% del tiempo.
  - **`src/main.tsx`** — el punto de entrada de la aplicación. Es el archivo que toma nuestro componente principal (`App`) y lo conecta con el `<div id="root">` del `index.html`.
  - **`src/App.tsx`** — nuestro primer componente. Es el que vemos renderizado cuando abrimos la app en el navegador.
  - **`src/App.css`** e **`src/index.css`** — los estilos de la aplicación (esto ya lo conocen de CSS puro).
- **`public/`** — archivos estáticos que no necesitan ser procesados (por ejemplo, el ícono de la pestaña del navegador).
- **`package.json`** — la lista de dependencias del proyecto y los comandos disponibles (como `npm run dev`).

La idea clave para quedarnos hoy: **`main.tsx` conecta React con el HTML, y `App.tsx` es donde empieza nuestra aplicación real.** Todo lo demás lo vamos a ir usando con la práctica.

## Demo en vivo

El docente va a hacer, paso a paso y en vivo, lo siguiente:

1. Correr `npm create vite@latest demo-app`, eligiendo React + TypeScript.
2. Entrar a la carpeta, correr `npm install` y luego `npm run dev`.
3. Abrir la URL en el navegador y mostrar la pantalla de bienvenida por defecto de Vite + React.
4. Abrir `src/App.tsx` en el editor y modificar el texto de bienvenida (por ejemplo, cambiar "Vite + React" por el nombre del alumno). Mostrar cómo el navegador se actualiza solo, sin recargar la página manualmente (esto se llama Hot Module Reload).
5. Abrir `index.html` y señalar el `<div id="root">`, y luego abrir `main.tsx` para mostrar la línea donde se conecta `App` con ese div.
6. Cerrar remarcando: "de acá en adelante, casi todo nuestro trabajo va a pasar dentro de la carpeta `src/`".

## Práctica guiada y ejercicios

**Ejercicio 1 — Crear tu proyecto (fijación)**
Cada alumno crea su propio proyecto con Vite (React + TypeScript), lo instala y lo corre con `npm run dev`, hasta ver la pantalla de bienvenida en su propio navegador.

**Ejercicio 2 — Hacé tuyo el proyecto (fijación)**
En `App.tsx`, cambiá el texto de bienvenida por un mensaje propio. En `App.css` o `index.css`, cambiá al menos dos propiedades visuales (por ejemplo, el color de fondo y la tipografía). Confirmá que los cambios se ven reflejados solos en el navegador sin recargar.

**Ejercicio 3 — Explorando `App.tsx` (integración)**
Abrí `App.tsx` con calma y, con ayuda del docente si hace falta, identificá: dónde está el `return` que "dibuja" lo que se ve en pantalla, y qué partes se parecen a HTML que ya conocés. No hace falta entender todavía la sintaxis exacta (eso es la próxima lección) — el objetivo es perder el miedo a mirar el archivo.

**Desafío opcional — Personalización extra**
Cambiá el ícono que aparece en la pestaña del navegador (el archivo dentro de `public/`), y agregá una imagen propia dentro de la app usando lo que ya conocen de HTML/CSS.

## Resumen

- **Vite** es la herramienta que arma nuestro proyecto de React y nos da un servidor local para verlo mientras programamos.
- Un proyecto de Vite con React + TypeScript se crea con `npm create vite@latest`, se instala con `npm install` y se corre con `npm run dev`.
- **`index.html`** tiene el `<div id="root">` donde vive toda la app; **`main.tsx`** conecta React con ese div; **`App.tsx`** es nuestro primer componente y el punto de partida de casi todo lo que vamos a construir.
- Casi todo nuestro trabajo de acá en adelante va a suceder dentro de la carpeta `src/`.
- Los cambios que hacemos en el código se reflejan solos en el navegador gracias a Vite — no hace falta recargar la página a mano.

## Qué sigue

En la próxima lección — **Lección 03: JSX y tu primer componente** — vamos a abrir en detalle ese `return` de `App.tsx` que hoy miramos por encima. Vamos a entender la sintaxis de JSX (esa mezcla de JavaScript con algo parecido a HTML) y vamos a escribir nuestro propio componente funcional desde cero.
