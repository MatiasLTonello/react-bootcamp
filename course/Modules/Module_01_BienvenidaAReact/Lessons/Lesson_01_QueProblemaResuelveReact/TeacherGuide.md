# ¿Qué problema resuelve React? — Teacher Guide

## Lesson Summary
Esta es la primera lección de todo el bootcamp y es puramente conceptual: no se escribe código React todavía. El objetivo es que los alumnos sientan, a través de una demo concreta con una TODO List en JavaScript puro, el problema real que React viene a resolver — mantener la interfaz sincronizada con los datos a medida que la app crece. A partir de ahí se introducen dos ideas ancla que van a sostener todo el curso: la diferencia entre programación imperativa y declarativa, y la idea de "componente" como pieza reutilizable de interfaz. Es una lección de mentalidad, no de sintaxis, y su éxito se mide en si los alumnos empiezan a "ver" componentes en las interfaces que usan a diario.

## Common Mistakes

- **Confundir "declarativo" con "más fácil" o "mágico".** Algunos alumnos van a asumir que React "hace todo solo" sin entender que siguen siendo ellos los que describen cómo se ve la interfaz. Aclarar que React no adivina nada: nosotros seguimos escribiendo la lógica, solo que describimos el resultado en vez del paso a paso.
- **Pensar que un componente es simplemente "un pedazo de HTML".** Es común que lo reduzcan a la parte visual y no vean que un componente también tiene lógica y datos propios. Reforzar con el ejemplo de la tarea: no es solo el `<li>`, es también "sabe si está completada o no".
- **No detectar el problema de sincronización en el Ejercicio 2 porque el código de la demo es corto.** Si el código de ejemplo es muy simple, el dolor de la sincronización manual no se siente tanto. Conviene que el código de la demo tenga al menos 3 o 4 puntos de actualización manual para que el ejercicio tenga sustancia.
- **Elegir componentes "demasiado grandes" en el Ejercicio 1** (por ejemplo, decir que "toda la TODO List" es un componente, en vez de identificar que cada tarea individual lo es). Repreguntar: "¿esa parte se repite varias veces con la misma forma, o aparece una sola vez?"

## Facilitation Tips

- Arrancar por la experiencia, no por la definición: mostrar el dolor (demo del bug de sincronización) antes de nombrar "imperativo vs. declarativo". Si se da la definición primero, se vuelve abstracta y pierde impacto.
- La Slide 06 (imperativo vs. declarativo) es la más densa conceptualmente — vale la pena pausar ahí y pedir que alguien lo explique con sus propias palabras antes de seguir.
- Usar la frase ancla "los datos mandan, la interfaz se dibuja sola en base a ellos" más de una vez a lo largo de la clase — repetirla ayuda a que quede instalada antes de ver código real en la Lección 02.
- Durante la demo en vivo, exagerar un poco el error a propósito (dejar el contador mal actualizado varios segundos) para que el grupo lo note y lo verbalice antes de que el docente lo señale.
- No dejar que la Slide 08 (demo) se extienda más de 8-10 minutos — es tentador seguir mostrando variantes del bug, pero el valor está en un solo ejemplo bien remarcado.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (diseño de componentes para una red social) apenas terminan el Ejercicio 2, sin esperar al resto.
- Pedirles que además piensen qué pasaría si dos componentes necesitan mostrar el mismo dato (por ejemplo, el contador y la lista ambos dependen de la cantidad de tareas) — sin resolverlo todavía, solo para que empiecen a intuir el problema que van a resolver con estado y props más adelante.

**Alumnos que se traban:**
- Si la distinción imperativo/declarativo no cierra, usar una analogía más cotidiana: pedir un café diciendo "calentá el agua, poné el café, revolvé" (imperativo) vs. simplemente pedir "quiero un café con leche" y que alguien más se encargue de los pasos (declarativo).
- Para el Ejercicio 1, si les cuesta identificar componentes, empezar solo con la TODO List (que ya conocen bien) antes de pasar a las cards de producto/perfil.
- Reducir el Ejercicio 2 a que listen solo 2 puntos de sincronización (en vez de todos) si el tiempo o la comprensión no dan para más.

## Materials Needed

- [ ] Código de la TODO List en JavaScript puro (HTML + CSS + JS) funcionando, para la demo en vivo.
- [ ] Una segunda versión del mismo código con el bug de sincronización ya preparado (o comentarios marcando dónde romperlo en vivo), por si el docente prefiere no improvisar el error.
- [ ] Mockups o capturas de las 3 interfaces de referencia para el Ejercicio 1 (TODO List, card de producto, card de perfil).
- [ ] Mockup de la app de red social simple para el desafío opcional.
- [ ] Slides de la lección (`Presentation.md`) proyectadas o impresas según el formato del aula.
- [ ] Espacio en el pizarrón o documento compartido para anotar los "puntos de sincronización" que encuentren entre todos.

## Q&A Prep

- **"¿Entonces ya no vamos a usar `querySelector` ni `addEventListener` nunca más?"**
  No es que esas herramientas desaparezcan — React las sigue usando "por debajo". Lo que cambia es que nosotros ya no las llamamos a mano constantemente: se lo delegamos a React, que decide cuándo y cómo tocar el DOM real.

- **"¿React reemplaza a JavaScript?"**
  No, React está escrito en JavaScript y se usa junto con JavaScript. Es una librería que nos da herramientas y una forma de organizar el código, no un lenguaje nuevo.

- **"¿Por qué no arreglamos el bug del contador directamente en JavaScript puro, en vez de aprender algo nuevo?"**
  Se puede arreglar ese bug puntual, sí — pero el problema reaparece cada vez que agregamos una funcionalidad nueva. React no resuelve "ese" bug particular, resuelve la clase entera de bugs de sincronización, de forma sistemática.

- **"¿Todo tiene que ser un componente?"**
  No necesariamente todo, pero sí conviene pensar en componentes para cualquier parte de la interfaz que se repite, o que tiene su propia lógica clara. Con la práctica van a desarrollar el criterio de cuándo conviene dividir algo en un componente nuevo.
