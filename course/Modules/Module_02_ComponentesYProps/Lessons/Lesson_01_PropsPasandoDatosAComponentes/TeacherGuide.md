# Props: pasando datos a un componente — Teacher Guide

## Lesson Summary
Esta lección introduce las props como mecanismo central para reutilizar componentes con datos distintos. Es la primera vez que TypeScript aporta un valor tangible y visible para los alumnos (marcar errores de tipo antes de correr la app), así que conviene aprovechar ese momento para reforzar por qué lo estamos usando. El eje pedagógico es la analogía del "molde y el relleno": un componente es una forma fija que puede rellenarse con datos distintos cada vez que se usa. La lección cierra con la idea de que las props viajan en un solo sentido — una idea que hoy es solo una regla a seguir, pero que se vuelve crítica cuando aparezca el estado en el próximo módulo.

## Common Mistakes

- **Escribir `props.nombre` y `{ nombre }` mezclados en el mismo componente**, olvidando que si se usa destructuring en los parámetros, ya no hace falta (ni corresponde) escribir `props.` adentro del JSX. Mostrar el error de TypeScript/editor que aparece (`nombre is not defined`) como pista de que algo está mal escrito.
- **Confundir la interface de props con el componente en sí**, por ejemplo escribiendo la interface dentro de la función o repitiendo el nombre de las props de forma inconsistente entre la interface y la desestructuración. Reforzar el patrón fijo: interface arriba, función abajo, mismos nombres en ambos lugares.
- **Pensar que hay que "declarar" las props antes de usarlas en JSX**, como si fueran variables sueltas. Aclarar que la interface solo describe la forma esperada — las props llegan automáticamente en el parámetro del componente.
- **Intentar modificar una prop dentro del componente** (por ejemplo, `nombre = nombre.toUpperCase()` reasignando la variable) sin darse cuenta de que eso rompe la regla de "las props no se tocan". Si aparece, no es grave para el ejercicio de hoy, pero conviene señalarlo como una mala costumbre a evitar desde ya.
- **Olvidarse el tipo `?` en props opcionales** y forzar a pasar todas las props siempre, incluso cuando el ejercicio pide dejar alguna sin usar (como en la demo con `esFavorito`).

## Facilitation Tips

- Instalar la analogía del molde y el relleno (Slide 04) desde el principio y volver a ella cada vez que alguien se confunda con la diferencia entre "el componente" y "los datos que le paso".
- El momento de la Slide 07 (tipando con TypeScript) es el punto más importante de venta de TypeScript en todo el curso hasta ahora — dedicarle tiempo real a mostrar el error en el editor, no solo describirlo.
- Durante la demo, provocar el error de tipos de forma visible y lenta: escribir `nombre={21}`, esperar a que el editor lo marque en rojo, y recién ahí explicar qué pasó. El impacto es mayor si lo ven aparecer en tiempo real.
- No profundizar en el `{enOferta && <span>...}` de la Slide 08 — es solo un adelanto. Si alguien pregunta cómo funciona exactamente, decir que lo van a estudiar a fondo en el próximo módulo y seguir.
- El Ejercicio 3 (refactorizar `TarjetaPerfil`) es el más importante de la clase porque conecta directamente con el proyecto final — darle prioridad de tiempo por sobre el desafío opcional.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional apenas terminan el Ejercicio 3.
- Pedirles que agreguen una cuarta prop a `TarjetaPerfil` que sea una función (por ejemplo, `onClick: () => void`) sin necesidad de usarla todavía — solo para que vean que las props también pueden ser funciones, algo que vamos a explotar cuando lleguemos a eventos.

**Alumnos que se traban:**
- Si la sintaxis de destructuring en los parámetros no cierra, mostrar primero la versión con `props.nombre` (Slide 05) y recién después la versión corta, dejando ambas visibles una al lado de la otra.
- Para el Ejercicio 1, si cuesta arrancar, dar el esqueleto completo de la interface y que solo completen el cuerpo del componente.
- Si TypeScript se siente como una traba más que una ayuda, recordar que pueden seguir escribiendo el componente sin tipar por un momento y agregar la interface al final, una vez que el componente ya funciona.

## Materials Needed

- [ ] Proyecto de Vite del Módulo 01 con el componente `TarjetaPerfil.tsx` ya creado, para refactorizar en la demo.
- [ ] Editor con TypeScript configurado, mostrando errores en rojo en tiempo real (para el momento clave de la Slide 07/10).
- [ ] Starter code de `Saludo.tsx` y `TarjetaProducto.tsx` (esqueletos vacíos o con comentarios guía) para el Ejercicio 1 y 2.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Lista de nombres de compañeros o personajes para usar como datos de ejemplo en los ejercicios.

## Q&A Prep

- **"¿Puedo pasarle a un componente cualquier cantidad de props?"**
  Sí, no hay un límite técnico. Pero si un componente empieza a recibir muchísimas props, generalmente es una señal de que conviene dividirlo en componentes más chicos — algo que vamos a practicar en la próxima lección con composición.

- **"¿Por qué props y no simplemente variables globales que todos los componentes puedan leer?"**
  Porque así sabemos exactamente qué datos necesita cada componente con solo mirar su interface, y podemos reutilizar el mismo componente con datos completamente distintos sin que se pisen entre sí. Las variables globales generan el mismo problema de sincronización que vimos en la primerísima clase del curso.

- **"¿Las props pueden cambiar con el tiempo, por ejemplo si el usuario hace clic en algo?"**
  Las props en sí no cambian por su cuenta — vienen fijas desde quien usa el componente. Lo que sí puede pasar es que el componente que las está pasando decida pasar un valor distinto en otro momento. Cómo lograr eso de forma dinámica es exactamente lo que vamos a ver en el próximo módulo con `useState`.

- **"¿Qué pasa si me olvido de pasar una prop obligatoria?"**
  TypeScript te lo va a marcar como error antes de que puedas correr la app — por eso es tan útil tipar las props. Si la prop es opcional (`?`), en cambio, el componente tiene que estar preparado para que a veces no llegue ningún valor.
