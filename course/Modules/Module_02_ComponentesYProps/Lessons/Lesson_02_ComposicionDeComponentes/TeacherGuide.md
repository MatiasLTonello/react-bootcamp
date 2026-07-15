# Composición de componentes — Teacher Guide

## Lesson Summary
Esta lección da nombre y estructura a algo que los alumnos ya vienen haciendo de forma intuitiva desde el Módulo 01: combinar componentes dentro de otros. El foco está en dos ideas: pensar la interfaz como un árbol de componentes, y usar la prop especial `children` para construir contenedores genéricos y reutilizables (como una tarjeta que puede envolver cualquier contenido). Es una lección bisagra hacia la Lección 03, que es puramente práctica — por eso conviene no acelerar la Explicación guiada ni la Demo, ya que los conceptos de hoy (children + props combinadas) son la base directa de los ejercicios integradores de mañana.

## Common Mistakes

- **Olvidarse de tipar `children` en la interface**, o tipar mal (por ejemplo, como `string` en vez de `React.ReactNode`), lo que genera errores de TypeScript confusos si adentro del componente hay elementos JSX y no solo texto. Mostrar el error en la demo para que lo reconozcan cuando les pase a ellos.
- **Confundir `children` con una prop que hay que pasar explícitamente**, escribiendo `<Tarjeta children={<p>Hola</p>} />` en vez de anidar el contenido entre las etiquetas. Aclarar que `children` es automático: se llena solo con lo que se escribe entre `<Tarjeta>` y `</Tarjeta>`.
- **Pensar que un componente contenedor "necesita saber" qué hay adentro.** Si un alumno escribe lógica dentro de `Tarjeta` que depende del tipo específico de contenido, repreguntar: "¿tu `Tarjeta` funcionaría igual si en vez de esto pusiéramos cualquier otra cosa adentro?"
- **Armar árboles de componentes demasiado profundos o forzados en el Ejercicio 3**, anidando componentes solo para practicar sin que tenga sentido visual. Recordar que la composición sirve para organizar, no es un objetivo en sí mismo — si algo queda raro visualmente, probablemente no hacía falta anidarlo tanto.

## Facilitation Tips

- Dedicar un momento real a dibujar el árbol de componentes en el pizarrón o una slide (Slide 04 y durante la demo) — es una herramienta mental que van a seguir usando en el resto del curso, no solo hoy.
- Presentar `children` primero con un ejemplo bien simple (un `Recuadro` sin ninguna otra prop) antes de combinarlo con props normales — no saltar directo al ejemplo combinado.
- Durante la demo, remarcar explícitamente que `Tarjeta` no sabe si adentro hay texto simple o todo un `TarjetaProducto` — ese es el momento clave de la clase donde "cae la ficha" de por qué `children` es poderoso.
- El Ejercicio 3 (mini página compuesta) es más largo que los anteriores a propósito — no apurar el cierre de este ejercicio para llegar al desafío opcional. Es más valioso que todos completen bien la integración que pocos lleguen al desafío.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional (`Boton` con `variante`) apenas terminan el Ejercicio 3.
- Pedirles que agreguen un tercer nivel de anidamiento, por ejemplo un `Tarjeta` que contenga otro `Tarjeta` adentro, solo para confirmar que entienden que la composición no tiene un límite fijo de niveles.

**Alumnos que se traban:**
- Si `children` no cierra conceptualmente, mostrar primero el paralelo con HTML: un `<div>` también "envuelve" lo que tiene adentro, sin saber qué es. `children` es la forma que tiene un componente propio de hacer lo mismo.
- Para el Ejercicio 3, si el armado de la mini página se siente abrumador, reducir el pedido a solo 3 componentes (por ejemplo, Encabezado + una Tarjeta + Footer) en vez de cuatro.
- Si aparece el error de tipos por no tipar `children`, resolverlo juntos en el momento en vez de dejar que el alumno lo busque solo — es un error nuevo que no vieron antes.

## Materials Needed

- [ ] Proyecto de Vite con los componentes de la Lección 01 (`TarjetaPerfil.tsx`, `TarjetaProducto.tsx`) disponibles para reutilizar como contenido dentro de las tarjetas de hoy.
- [ ] Starter code o esqueleto de `Recuadro.tsx` / `Tarjeta.tsx` para el Ejercicio 1 y 2.
- [ ] Pizarrón, papel o slide en blanco para dibujar árboles de componentes en vivo.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] CSS mínimo preparado (una clase `.tarjeta` con borde y padding) para que el resultado visual de la demo se vea prolijo sin perder tiempo de clase escribiendo estilos.

## Q&A Prep

- **"¿`children` es una prop como cualquier otra o es algo especial de React?"**
  Es una prop común en el sentido de que llega en el mismo objeto de props y se tipa igual que las demás. Lo especial es que React la completa automáticamente con lo que escribimos entre las etiquetas del componente — nosotros no la pasamos a mano como `children={...}`, salvo casos muy puntuales que no vamos a necesitar en este curso.

- **"¿Puedo tener más de un `children`, por ejemplo uno para el header y otro para el body?"**
  Con `children` solo tenés uno, que agrupa todo lo que pusiste adentro. Si necesitás secciones separadas dentro del mismo contenedor (como un header y un body distintos), la solución más simple a esta altura es pasar cada sección como una prop distinta (por ejemplo, `titulo` como string, y `children` para el resto). Hay técnicas más avanzadas para casos más complejos, pero quedan fuera del alcance de este curso.

- **"¿Hasta qué nivel de anidamiento conviene componer? ¿No se vuelve un quilombo tener componentes adentro de componentes adentro de componentes?"**
  No hay un número mágico, pero la señal de alarma es cuando ya no podés explicar en una oración qué hace cada componente. Si eso pasa, probablemente conviene simplificar o reorganizar, no seguir anidando.

- **"¿La composición tiene algo que ver con el prop drilling que mencionaron en el cronograma?"**
  Están relacionados pero no son lo mismo: la composición es la técnica de combinar componentes, mientras que el prop drilling es un problema que puede aparecer cuando esos componentes anidados necesitan pasarse datos a través de muchos niveles. Vamos a estudiar ese problema específico más adelante en el curso, cuando ya tengamos más herramientas para resolverlo.
