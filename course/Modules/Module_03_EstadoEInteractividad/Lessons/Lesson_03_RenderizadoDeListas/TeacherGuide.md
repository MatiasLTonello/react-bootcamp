# Renderizado de listas — Teacher Guide

## Lesson Summary
Esta es la lección de cierre del Módulo 03 y probablemente la más satisfactoria del módulo: los alumnos ven, por primera vez, una TODO List que agrega y elimina tareas de verdad, con clics reales. El concepto técnico central es que un array puede vivir dentro de `useState`, que `.map()` genera un componente por cada elemento, y que **nunca se muta el array de estado directamente** — siempre se crea uno nuevo con spread, `.filter()` o `.map()`. La prop `key` es un tema aparte que merece tiempo propio, porque los bugs que genera un `key` mal puesto (o ausente) son sutiles y confusos para principiantes. Es importante cerrar la clase conectando explícitamente las tres lecciones del módulo en un solo resultado funcionando, porque es el primer momento del curso donde la TODO List se siente como una app real.

## Common Mistakes

- **Usar `.push()` sobre el array de estado.** Es el error conceptual más importante de la lección: el código "parece funcionar" en algunos casos (a veces la pantalla igual se actualiza por otro re-render coincidente) pero es una mala práctica que genera bugs impredecibles. Insistir en la regla fija: "el array de estado nunca se toca directamente, siempre se reemplaza por uno nuevo".
- **Olvidar la prop `key`, o usar el índice del array como `key`.** Sin `key`, React tira un warning en consola (que muchos van a ignorar si no se les señala). Usando el índice, pueden aparecer bugs sutiles al eliminar un elemento del medio (por ejemplo, que el estado de "mostrando detalles" de una tarjeta salte a otra tarea). Vale la pena mostrar este bug en vivo si el tiempo lo permite.
- **Confundir `.filter()` con `.find()`.** Como ambos reciben una función que compara, algunos van a usar `.find()` para "eliminar", sin darse cuenta de que devuelve un solo elemento en vez de un array filtrado. Recordarles la diferencia: `.filter()` devuelve todos los que cumplen la condición; `.find()` devuelve el primero que la cumple, o nada.
- **Olvidar el spread de objetos al actualizar un elemento con `.map()`** (por ejemplo, escribir `tarea.completada = !tarea.completada; return tarea;` en vez de `return { ...tarea, completada: !tarea.completada }`). Esto muta el objeto original en vez de crear uno nuevo, un error más sutil que el de mutar el array porque el array técnicamente "sí" es nuevo (por `.map()`), pero contiene el mismo objeto interno mutado.

## Facilitation Tips

- Presentar el `id` de cada tarea como una decisión de diseño intencional desde el principio, no como un detalle menor — va a evitar mucha confusión más adelante cuando hablemos de `key`.
- Al explicar `key`, no quedarse solo en la teoría: mostrar en vivo el warning de consola cuando falta, y si el tiempo alcanza, mostrar el bug sutil de usar el índice como `key` (eliminar una tarea del medio y ver cómo el estado de otra tarjeta "salta").
- Dedicar tiempo real a diferenciar spread para arrays (`[...tareas, nueva]`) de spread para objetos (`{...tarea, completada: true}`) — son la misma sintaxis pero aplicada a estructuras distintas, y es común que las confundan al principio.
- El Ejercicio 3 es el más largo y el más importante de todo el módulo — dejarle tiempo de sobra y estar disponible para debug en vivo, ya que integra prácticamente todo lo visto en las tres lecciones.
- Cerrar la clase (y el módulo) haciendo el puente explícito hacia Formularios: "hoy agregamos tareas con texto autogenerado porque todavía no sabemos leer lo que el usuario escribe — eso es exactamente lo que resolvemos la próxima clase".

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (filtro de tareas) apenas terminen el Ejercicio 3.
- Proponerles que agreguen una función `editarTexto(id, nuevoTexto)` que use `.map()` para actualizar solo el texto de una tarea puntual, reforzando el patrón de actualización sin mutación antes de llegar a formularios.

**Alumnos que se traban:**
- Si `.map()` para generar JSX se confunde con el `.map()` que ya conocían para transformar datos, aclarar que es exactamente la misma función — antes transformaban números o strings, ahora transforman objetos de datos en elementos JSX, pero la lógica de "por cada elemento, devolvé algo" es idéntica.
- Para `.filter()` en eliminar, si cuesta escribir la condición inversa ("todos menos el que tiene este id"), practicar primero en la consola del navegador o en papel con un array simple de números antes de aplicarlo a las tareas.
- Si el Ejercicio 3 completo abruma, dividirlo en el orden del Content: primero migrar a array + `.map()` + `key` (sin agregar ni eliminar todavía), después agregar el botón "Agregar", después "Eliminar", y al final la actualización de completar con `.map()`.

## Materials Needed

- [ ] Proyecto de la TODO List con estado y renderizado condicional ya funcionando (de las Lecciones 01 y 02).
- [ ] Editor de código con el proyecto abierto y corriendo.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Consola del navegador visible durante la demo, para mostrar el warning de `key` faltante.
- [ ] Un array simple de ejemplo (números o strings) preparado para practicar `.filter()` y `.map()` en un contexto más chico, si algún alumno necesita ese paso intermedio.

## Q&A Prep

- **"¿Por qué no puedo simplemente hacer `tareas.push(nuevaTarea)` y listo?"**
  Porque `.push()` modifica el array que ya existe, y React necesita detectar que el estado "cambió" comparando la referencia anterior con la nueva. Si seguís usando el mismo array (aunque tenga un elemento más adentro), React puede no darse cuenta del cambio y no actualizar la pantalla. Crear un array nuevo con spread garantiza que React sí lo note.

- **"¿Por qué no puedo usar el índice del array como `key`?"**
  Podés, y a veces funciona sin problemas visibles — pero si la lista cambia de orden, o se elimina un elemento del medio, los índices de los elementos que quedan se corren, y React puede asociar mal el estado interno de cada componente con la tarjeta equivocada. Usar el `id` de los datos evita ese problema porque no cambia aunque la lista se reordene.

- **"¿`.map()` para generar JSX es distinto del `.map()` que ya usábamos en JavaScript?"**
  Es exactamente la misma función de arrays. Lo único que cambia es qué devolvemos dentro de la función que le pasamos: antes devolvíamos números o strings transformados, ahora devolvemos elementos JSX. React sabe dibujar un array de elementos JSX tal cual sabe dibujar uno solo.

- **"¿Cómo genero un `id` único para cada tarea nueva?"**
  Usamos `Date.now()` como forma simple (devuelve un número que representa el momento exacto, prácticamente imposible que se repita en este contexto). En proyectos más grandes se suelen usar librerías dedicadas a generar identificadores únicos, pero para nuestro caso alcanza y sobra con esto.

- **"¿Por qué `{ ...tarea, completada: !tarea.completada }` y no simplemente `tarea.completada = !tarea.completada`?"**
  Porque la segunda forma modifica el objeto original directamente (lo muta), mismo problema conceptual que mutar un array. La primera forma crea un objeto nuevo, copiando todas las propiedades de `tarea` y sobrescribiendo solo `completada`, dejando el objeto original intacto — así React puede detectar el cambio de forma confiable.
