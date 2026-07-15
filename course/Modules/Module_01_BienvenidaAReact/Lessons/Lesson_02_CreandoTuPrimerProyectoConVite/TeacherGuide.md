# Creando tu primer proyecto con Vite — Teacher Guide

## Lesson Summary
Esta es la primera lección "manos en el teclado" del curso: los alumnos crean su primer proyecto de React con Vite, lo corren en el navegador, y recorren la estructura de archivos básica (`index.html`, `main.tsx`, `App.tsx`, `src/`). El objetivo no es que entiendan cada detalle técnico de Vite o de TypeScript, sino que pierdan el miedo a la carpeta del proyecto y salgan con la app corriendo en su propia máquina. Es una lección de instalación y orientación, más que de conceptos nuevos — el peso pedagógico recae en que absolutamente todos lleguen al final con el entorno andando.

## Common Mistakes

- **Problemas de instalación de Node/npm que frenan a toda la clase.** Es el riesgo más grande de esta lección: un alumno con una versión vieja de Node, sin permisos, o con un proyecto anterior mal instalado puede trabar el ritmo de toda la clase. Conviene verificar el entorno de cada alumno *antes* de esta lección (idealmente al final de la Lección 01, como tarea).
- **Confundir `npm install` con `npm run dev`**, o correr `npm run dev` antes de instalar dependencias. Aclarar explícitamente el orden y qué hace cada comando en una sola oración.
- **Pensar que hay que entender TypeScript ya mismo.** Al ver archivos `.tsx` por primera vez, algunos alumnos se van a preocupar de más. Repetir que por ahora es "igual a JavaScript" y que los tipos se van a introducir de a poco.
- **Perderse entre tantos archivos y carpetas nuevas** (`node_modules`, `vite.config.ts`, `tsconfig.json`, etc.). Ser explícito sobre qué archivos NO hace falta tocar ni entender todavía, para que no sientan que se están perdiendo algo importante.

## Facilitation Tips

- Antes de empezar la demo, confirmar que todos tienen Node instalado y funcionando — si hay un problema de entorno, mejor resolverlo antes de que la clase entera dependa de eso.
- Ir despacio en la Slide 05 (creación del proyecto): es la primera vez que corren estos comandos, conviene que todos terminen ese paso antes de avanzar a la explicación de la estructura de carpetas.
- Durante la demo, mostrar la pantalla completa (terminal + editor + navegador) para que vean la conexión entre "escribir código" → "guardar" → "ver el cambio en el navegador" de forma bien concreta.
- El Ejercicio 1 (crear el proyecto) es el más sensible en timing: dejar tiempo de sobra, porque instalar dependencias puede tardar distinto según la conexión a internet de cada uno.
- No profundizar en `vite.config.ts`, `tsconfig.json` ni `package-lock.json` — si preguntan, alcanza con "es configuración interna que no vamos a tocar por ahora".

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional (cambiar el ícono de la pestaña y agregar una imagen) apenas terminen el Ejercicio 2.
- Pedirles que exploren `App.css` y prueben cambiar más propiedades de las pedidas (por ejemplo, usar Flexbox para reordenar elementos), conectando con lo que ya saben de CSS.

**Alumnos que se traban:**
- Si tienen problemas de instalación que no se resuelven rápido, ofrecerles un proyecto ya armado por el docente para que puedan seguir el resto de la clase, y resolver la instalación en un momento aparte (recreo, después de clase).
- Para el Ejercicio 3 (explorar `App.tsx`), si el archivo se siente abrumador, guiarlos a mirar solo el bloque `return (...)` y comparar una línea puntual con HTML que ya conocen, en vez de pedirles que entiendan todo el archivo.

## Materials Needed

- [ ] Node.js instalado y verificado en cada máquina (idealmente confirmado antes de esta clase).
- [ ] Editor de código (VS Code u otro) instalado y funcionando.
- [ ] Terminal accesible en cada máquina.
- [ ] Un proyecto de Vite + React + TypeScript ya armado por el docente, de backup, por si algún alumno tiene problemas de instalación.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Conexión a internet estable (necesaria para `npm install`).

## Q&A Prep

- **"¿Por qué el archivo se llama `.tsx` y no `.jsx` o `.js`?"**
  Porque elegimos la variante de TypeScript. La `x` indica que el archivo puede contener JSX (la sintaxis que mezcla JavaScript con algo parecido a HTML, que vamos a ver en la próxima lección). Por ahora se puede usar casi igual que un archivo `.js` normal.

- **"¿Qué es `node_modules` y por qué es una carpeta tan gigante?"**
  Ahí se guardan todas las dependencias del proyecto (incluyendo React y Vite). No hace falta abrirla ni entenderla — ni siquiera se sube a GitHub (por eso está en `.gitignore`).

- **"¿Puedo tener varios proyectos de Vite en mi computadora?"**
  Sí, cada uno vive en su propia carpeta con su propio `node_modules` y sus propias dependencias, sin interferir entre sí.

- **"¿Qué pasa si cierro la terminal donde corrí `npm run dev`?"**
  El servidor local se apaga y la página deja de actualizarse. Para volver a verla, hay que abrir la terminal en la carpeta del proyecto y correr `npm run dev` de nuevo.

- **"¿Tengo que subir `node_modules` a GitHub?"**
  No — Vite genera automáticamente un archivo `.gitignore` que excluye esa carpeta. Cualquiera que clone el proyecto puede reconstruirla corriendo `npm install`.
