# Buenas Prácticas: Estructura, Nombres y Lectura de Errores

**Módulo:** Módulo 08 — Ecosistema y Buenas Prácticas
**Lección:** 01
**Objetivo de aprendizaje:** Poder organizar un proyecto React en carpetas con criterio, elegir nombres claros para componentes, funciones y variables, y leer un mensaje de error de React para entender qué está fallando y dónde.

---

## Repaso

Vienen de la Lección 07 (Custom Hooks, useRef y useMemo), donde terminaron de sumar herramientas técnicas a la caja: estado, props, eventos, listas, formularios, efectos, contexto, referencias y memoización. Con esto ya tienen **todo** lo que necesitan técnicamente para construir la TODO List del proyecto final. Lo que falta no es más sintaxis, sino criterio: cómo organizar el código para que no se vuelva un caos, cómo nombrar las cosas para que se entiendan sin tener que releerlas tres veces, y cómo leer los errores que React tira en la consola sin entrar en pánico.

## Introducción

Seguramente ya les pasó con JavaScript puro: escriben una función, la llaman `funcion2` porque no se les ocurrió un nombre mejor, guardan todos los archivos sueltos en una sola carpeta, y dos días después ni ustedes mismos se acuerdan qué hace cada cosa. Con React ese problema no desaparece — al contrario, como el proyecto tiene más archivos (componentes, hooks, estilos), si no hay algo de orden desde el principio, se vuelve mucho más difícil de mantener.

Además, seguramente ya se cruzaron con mensajes de error en rojo en la consola del navegador que dan ganas de cerrar la compu. La buena noticia es que los errores de React, en su gran mayoría, dicen exactamente qué está mal y hasta te dicen en qué archivo y línea. El problema no es que los errores sean crípticos — es que todavía no aprendimos a leerlos con calma. Al terminar esta lección van a poder mirar una carpeta de proyecto y saber si está bien organizada, van a nombrar sus componentes y funciones de forma que se entiendan solos, y van a leer un error de React sin que les genere pánico.

## Explicación guiada

### Estructura de carpetas: un lugar para cada cosa

Un proyecto de Vite con React arranca simple: todo el código vive en `src/`. Pero a medida que el proyecto crece (como va a pasar con la TODO List), conviene separar por tipo de archivo. Una estructura simple y suficiente para este curso es:

```
src/
  components/       → componentes reutilizables (Tarea.tsx, BotonAgregar.tsx)
  hooks/            → custom hooks (useTareas.ts, useLocalStorage.ts)
  context/          → contextos (TareasContext.tsx)
  App.tsx           → componente raíz que arma la pantalla
  main.tsx          → punto de entrada de la app
```

No hace falta nada más sofisticado que esto: una carpeta para componentes, una para hooks, una para contexto (si la usan), y los archivos raíz sueltos. La regla de oro es: **si dos personas del equipo no se ponen de acuerdo en dónde va un archivo nuevo, la estructura es demasiado compleja para el tamaño del proyecto**. Para proyectos chicos como la TODO List, "por tipo de archivo" alcanza y sobra; organizar "por funcionalidad" (una carpeta por feature, con sus propios componentes y hooks adentro) es una alternativa válida en proyectos más grandes, pero está fuera del alcance de este curso — alcanza con que sepan que existe.

### Nombres claros: que el código se explique solo

Un buen nombre ahorra minutos de relectura cada vez que alguien (incluido uno mismo, una semana después) abre ese archivo. Algunas convenciones simples que vamos a seguir:

- **Componentes en PascalCase**: `Tarea`, `ListaDeTareas`, `FormularioNuevaTarea` — igual que el nombre del archivo (`Tarea.tsx`).
- **Funciones y variables en camelCase**, con nombres que digan qué hacen o qué contienen: `agregarTarea`, `tareasCompletadas`, `manejarSubmit`. Evitar nombres como `data`, `info`, `cosa`, `handleClick2` que no dicen nada sobre el contenido real.
- **Props con nombres descriptivos**, no genéricos: mejor `<Tarea texto={t.texto} completada={t.completada} />` que `<Tarea a={t.texto} b={t.completada} />`.
- **Custom hooks siempre empiezan con `use`** (ya lo vieron en la Lección 07): `useTareas`, `useLocalStorage`.
- **Booleanos con prefijo que se lea como pregunta**: `estaCompletada`, `esValido`, `mostrarError`, en vez de `completada` a secas (que también sirve, pero el prefijo ayuda a distinguir de un vistazo que es un booleano).

La pregunta que conviene hacerse antes de poner un nombre es: **"¿alguien que nunca vio este código, leyendo solo el nombre, entendería qué hace?"**. Si la respuesta es no, vale la pena buscar un nombre mejor.

### Leer errores de React sin pánico

Cuando algo falla, React (y el navegador) tiran un mensaje en la consola. La mayoría de los alumnos, al ver texto rojo largo, lo primero que hacen es entrar en pánico o cerrar la consola. En cambio, conviene leerlo en este orden:

1. **El tipo de error o warning**: ¿es un `Error` (rompe la app) o un `Warning` (la app funciona pero algo no está del todo bien)?
2. **El mensaje principal**, generalmente en la primera línea: suele decir exactamente qué pasó.
3. **El "stack trace"**: la lista de archivos y líneas debajo del mensaje, que indica en qué componente y en qué línea ocurrió. React DevTools y los navegadores modernos suelen mostrar el nombre del componente involucrado.

Algunos de los errores y warnings más comunes que se van a encontrar trabajando en la TODO List:

- **`Cannot read properties of undefined (reading 'x')`**: se intentó acceder a una propiedad de algo que todavía no existe (por ejemplo, `tarea.texto` cuando `tarea` es `undefined` porque el array todavía no cargó, o el índice no existe).
- **`Each child in a list should have a unique "key" prop`**: falta (o está mal puesta) la prop `key` al renderizar una lista con `.map()`. React la necesita para saber qué elemento es cuál cuando la lista cambia.
- **`Too many re-renders. React limits the number of renders to prevent an infinite loop`**: generalmente pasa cuando se llama a una función que actualiza el estado directamente en el render, en vez de dentro de un manejador de evento (por ejemplo, `onClick={actualizarEstado()}` en vez de `onClick={() => actualizarEstado()}`).
- **`React Hook useEffect has a missing dependency`**: warning del linter que avisa que el array de dependencias de un `useEffect` no incluye alguna variable que se usa adentro. No siempre rompe la app, pero suele indicar un bug latente.
- **`Objects are not valid as a React child`**: se intentó renderizar directamente un objeto o un array donde React espera texto, número o JSX (por ejemplo, `<p>{tarea}</p>` en vez de `<p>{tarea.texto}</p>`).

La habilidad más importante no es memorizar estos mensajes, sino desarrollar el hábito de **leer el mensaje completo antes de tocar nada**, identificar el archivo y la línea señalados, y recién ahí ir a mirar el código.

## Demo en vivo

El docente trabaja sobre una versión de la TODO List de ejemplo (similar a la del proyecto final) y hace lo siguiente:

1. Muestra la carpeta del proyecto desorganizada (todos los componentes sueltos en `src/`, nombres como `Componente1.tsx`, `funcion.ts`, una variable llamada `data`) y la reorganiza en vivo siguiendo la estructura de `components/`, `hooks/`, `context/`.
2. Renombra en vivo un componente mal nombrado (`Cosa.tsx` → `Tarea.tsx`) y una función (`hacer()` → `alternarCompletada()`), mostrando cómo el código se entiende mejor de inmediato.
3. Provoca a propósito, uno por uno, tres errores comunes en la consola:
   - Saca la prop `key` del `.map()` que renderiza las tareas y muestra el warning correspondiente.
   - Escribe `tarea.texto` en un punto donde `tarea` puede ser `undefined` y muestra el `Cannot read properties of undefined`.
   - Llama a una función de actualización de estado directamente en el render (sin arrow function en el evento) y muestra el "Too many re-renders".
4. Para cada error, el docente lee el mensaje en voz alta con el grupo, identifica el archivo/línea señalado, y corrige el problema explicando el razonamiento antes de tocar el código.

## Práctica guiada y ejercicios

**Ejercicio 1 — Renombrar para que se entienda (fijación)**
Se entrega un archivo `Componente1.tsx` con nombres pobres: el componente se llama `Componente1`, tiene una función `f()`, una variable `x` que guarda el texto de la tarea, y una prop llamada `a` que indica si está completada. Los alumnos tienen que renombrar todo siguiendo las convenciones vistas (PascalCase para el componente, camelCase descriptivo para función y variable, prop con nombre claro) sin cambiar el comportamiento del componente.

**Ejercicio 2 — Ordenar una carpeta desordenada (fijación)**
Se entrega un mini proyecto con 6 archivos sueltos en `src/` (dos componentes, dos custom hooks, un contexto y `App.tsx`). Los alumnos tienen que crear las carpetas `components/`, `hooks/` y `context/`, mover cada archivo a donde corresponde, y actualizar los imports en `App.tsx` para que el proyecto siga funcionando.

**Ejercicio 3 — Cazar y arreglar errores (integración)**
Se entrega una mini TODO List funcional con **tres bugs intencionales**, cada uno disparando uno de los errores vistos en la explicación guiada (falta de `key`, acceso a propiedad de `undefined`, "too many re-renders"). Los alumnos tienen que:
- Abrir la consola, leer cada mensaje de error completo.
- Anotar en un comentario, arriba de la línea afectada, qué decía el error y qué causaba el problema.
- Corregir el bug.

*Pista:* si el mensaje menciona un componente que no reconocen, revisen primero el stack trace — casi siempre el archivo y la línea exacta están ahí.

**Desafío opcional — Armar el propio checklist de code review**
Para quienes terminen antes: escribir una lista de 5 a 8 puntos que ustedes mismos revisarían antes de dar por terminado un componente (por ejemplo: "¿el nombre del componente empieza con mayúscula?", "¿tiene `key` si renderiza una lista?", "¿hay algún nombre de variable que no se entiende sin leer el código de al lado?"). Esa lista la van a poder reutilizar como propia herramienta de repaso durante el proyecto final.

## Resumen

- Una estructura de carpetas simple (`components/`, `hooks/`, `context/`) alcanza y sobra para un proyecto del tamaño de la TODO List.
- Un buen nombre es el que se entiende sin tener que leer el resto del código: componentes en PascalCase, funciones y variables en camelCase descriptivo, props claras, hooks que empiezan con `use`.
- La mayoría de los errores de React dicen exactamente qué pasó y dónde — el hábito clave es leer el mensaje completo y el stack trace antes de tocar código.
- Errores comunes para reconocer de memoria: falta de `key` en listas, acceso a propiedades de `undefined`, "too many re-renders" por actualizar estado directamente en el render.
- Ordenar el código y nombrar bien no es "prolijidad por prolijidad": reduce bugs, ahorra tiempo y hace que trabajar en equipo (o retomar el propio proyecto días después) sea mucho más simple.

## Qué sigue

En la próxima lección — **Lección 02: Ecosistema React y Flujo de Trabajo con GitHub** — vamos a dar un vistazo liviano a algunas librerías conocidas del ecosistema React (sin entrar en profundidad, solo para que sepan que existen y para qué sirven) y vamos a consolidar el flujo de trabajo con GitHub que van a usar durante todo el desarrollo del proyecto final: commits chicos y claros, y ramas simples. Los criterios de orden y nombres que vimos hoy van a ser justamente lo que el resto del equipo (o el docente, al revisar) va a evaluar en cada commit.
