# Zustand: una alternativa a Context — Teacher Guide

## Lesson Summary
Esta es una clase densa: en un solo día, el grupo conoce por qué existe una alternativa a Context (ceremonia de código y re-renders sin selectors), practica la sintaxis básica de Zustand (`create()`, `set`, selectors) con un ejemplo liviano, y migra de verdad la TODO List del TP de `TareasContext`/`TareasProvider` a un store de Zustand con persistencia. El ejercicio central (Ejercicio 2) es **nuevo y separado del TP**: antes de tocar código, cada alumno duplica la carpeta completa de su proyecto y migra esa copia — el proyecto original con Context nunca se modifica durante esta clase. El mensaje central, que hay que repetir varias veces durante la clase, es que **esto es una elección, no un reemplazo obligatorio**: la versión de Context de la Lección 02 sigue siendo válida y va a seguir siendo la referencia escrita del resto del curso, incluido el Módulo 09. El valor pedagógico no es "Zustand es mejor", sino que el grupo experimente que el mismo problema se puede resolver con dos arquitecturas distintas, sin ningún riesgo sobre lo que ya construyeron, y que migrar entre ellas es mecánico una vez que se entiende el patrón.

Por el tiempo acotado de un solo día, la práctica quedó deliberadamente enfocada en un ejercicio de fijación corto (contador) y el ejercicio de integración central (migrar la TODO List real) — no hay ejercicios adicionales de tema visual o carrito de compras como en la Lección 01. Si un grupo particular tiene tiempo de sobra, esos ejemplos siguen siendo válidos para practicar selectors extra (ver Differentiation).

## Common Mistakes

- **Empezar a migrar directamente sobre la carpeta original, sin copiarla primero.** Es el error más costoso posible en esta clase: si algo sale mal a mitad de la migración, se pierde la versión de Context que funcionaba. Verificar, antes de que alguien toque código, que cada alumno tenga efectivamente dos carpetas (la original y la copia) y que esté trabajando sobre la copia.
- **Presionar (aunque sea sin querer) para que todos migren a Zustand.** Es el riesgo más grande de esta clase: si el grupo percibe que "la versión buena" es la de hoy, se pierde el mensaje de que ambas son válidas. Repetir explícitamente que la decisión es personal y que no hay una opción "correcta".
- **Olvidarse de instalar Zustand antes de importar `create`.** A diferencia de `useContext`, Zustand no viene con React — es un error de "no instalé la dependencia", no un error de código.
- **Usar `useContadorStore()` o `useTareasStore()` sin selector.** Sigue funcionando (devuelve el store entero), pero pierde el beneficio central de la lección: sin selector, el componente se re-renderiza ante cualquier cambio del store, igual que con Context.
- **Mutar el estado directamente dentro de `set`** (por ejemplo, intentar `estado.contador++`) en vez de devolver un objeto nuevo con el campo actualizado.
- **Migrar la lógica de negocio de forma distinta a como estaba en Context** al hacer el Ejercicio 2 (por ejemplo, reescribir `alternarCompletada` con una lógica ligeramente distinta). El objetivo es una migración 1 a 1: la función interna no cambia, solo cambia dónde vive.
- **Olvidarse de que `persist` necesita el nombre de clave (`{ name: "tareas" }`)**, y sorprenderse de que el estado no se guarda.
- **Migrar a medias: dejar algunos componentes usando `useTareas()` (Context) y otros usando `useTareasStore()` (Zustand) al mismo tiempo**, generando dos fuentes de verdad para las mismas tareas. Si la app "se comporta raro" (una tarea agregada no aparece en todos lados), esa es la señal — ayudarlos a identificar qué componentes quedaron sin migrar.

## Facilitation Tips

- Antes de escribir código, volver un momento al ejemplo de tema + idioma de la Introducción y preguntar: "¿alguien ya notó este problema al practicar Context en la Lección 01?"
- Al arrancar el Ejercicio 2, hacer una pausa explícita de "control de copia": pedir que todos muestren (levantando la mano o mostrando la pantalla) que ya tienen la carpeta duplicada antes de seguir. Es más fácil prevenir el error que repararlo después.
- Manejar bien el ritmo del día: la Parte 1 (conceptos + Ejercicio 1) no debería llevar más de un tercio de la clase — el grueso del tiempo tiene que quedar para el Ejercicio 2 (migrar la copia de la TODO List), que es el corazón pedagógico de la lección.
- La demo del Tramo 1 (granularidad con console.log) es corta a propósito — no hace falta un ejemplo elaborado, alcanza con que el "aha" quede claro antes de pasar a la TODO List.
- No hace falta git ni control de versiones para esta copia (todavía no lo vieron — eso es Módulo 08): alcanza con duplicar la carpeta desde el explorador de archivos del sistema operativo, o con `cp -r` desde la terminal.
- Ser honestos con la escala: en la TODO List del TP (decenas de tareas, no miles), la diferencia de performance entre Context y Zustand es casi imperceptible para el usuario final. El valor real que van a sentir hoy es la simplicidad del código, no la velocidad.
- Cerrar la clase pidiendo que cada alumno diga en voz alta (o levante la mano) con qué versión decidió seguir — ayuda a visibilizar que la decisión es real y personal, no retórica, y recordar que la carpeta que no eligieron puede archivarse o borrarse sin culpa.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el Desafío opcional (medir re-renders Context vs. Zustand) apenas terminen el Ejercicio 3.
- Si sobra tiempo, proponerles recrear con Zustand los ejemplos de tema visual y carrito de compras de la Lección 01 (mismos ejemplos, ahora con `create()` y selectors) para practicar más variedad de stores.
- Investigar (documentación oficial de Zustand) qué hace el middleware `devtools`, para inspeccionar el store desde las React/Redux DevTools.

**Alumnos que se traban:**
- Si la sintaxis de `create()` genera confusión, dar ya armado el `contadorStore.ts` del Ejercicio 1 y que se concentren solo en el componente que lo consume.
- Para el Ejercicio 2, dar ya armado el `tareasStore.ts` completo (sin `persist` todavía) y que se concentren primero en reemplazar `useTareas()` en los componentes; agregar `persist` después, como paso separado.
- Si migrar los 5 pasos de una sola vez resulta abrumador, sugerir migrar primero solo `tareas` y `agregarTarea`, correr la app (va a fallar para completar/eliminar, y eso está bien), y recién después migrar el resto.
- Recordar que quedarse con Context (no migrar hoy) es una opción perfectamente válida — no es necesario terminar la migración en el tiempo de clase para "aprobar" la lección.

## Materials Needed

- [ ] Conexión a internet para `npm install zustand` en cada máquina (verificar antes de la clase).
- [ ] Código de referencia de la TODO List al final de la Lección 02 (versión Context), para la demo.
- [ ] Código de referencia de la TODO List migrada a Zustand, como solución completa de consulta.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Navegador con consola de desarrollador accesible para toda la clase.

## Q&A Prep

- **"¿Por qué tenemos que copiar la carpeta? ¿No puedo migrar directamente?"**
  Porque si algo sale mal a mitad de la migración (algo bastante probable, es normal al aprender), no querés perder la versión de Context que ya te funciona. Copiar la carpeta es una red de seguridad de dos minutos.

- **"¿Zustand reemplaza a Context? ¿Ya no sirve lo que aprendimos ayer?"**
  No. Context sigue siendo válido y va a seguir siendo la base de referencia del curso. Zustand es una alternativa con otro balance de costos (menos ceremonia, mejor granularidad) — hay apps reales que usan ambos para cosas distintas.

- **"¿Tengo que migrar mi TP a Zustand sí o sí?"**
  No. Es una elección. La versión de Context de la Lección 02 sigue siendo válida y va a seguir siendo la referencia principal del curso, incluido el proyecto final.

- **"Si elijo Zustand, ¿me van a servir las guías de los próximos módulos?"**
  Sí, con una traducción directa: donde la guía diga `TareasProvider`, en tu versión es tu store; donde diga `useTareas()`, es tu hook de `create()`. La lógica de negocio es idéntica.

- **"¿Por qué el selector evita el re-render y `useContext` no puede hacer lo mismo?"**
  Porque `useContext` siempre devuelve el valor completo del contexto — no tiene forma de "recortar" antes de decidir si re-renderizar. Zustand compara específicamente el resultado del selector entre un cambio y el siguiente, y solo re-renderiza si *ese* resultado cambió.

- **"¿Por qué se llama Zustand?"**
  Es la palabra alemana para "estado" — el creador de la librería es alemán. Es solo una curiosidad de nombre.
