# Renderizado condicional — Teacher Guide

## Lesson Summary
Esta lección extiende la idea de estado de la clase anterior hacia la estructura misma de la interfaz: no solo cambiar un estilo, sino decidir qué elementos existen o no en pantalla. El mensaje central para transmitir es que no hay ninguna herramienta nueva de React acá — es puro JavaScript (ternario, `&&`, `if/else`) aplicado dentro del JSX. El riesgo pedagógico principal es que los alumnos perciban esto como "magia nueva" en vez de reconocer herramientas que ya usaban; conviene remarcar activamente esa conexión durante toda la clase. El bug del `&&` con condiciones numéricas (`0` que se muestra en pantalla) es un clásico de React que vale la pena que vean romperse al menos una vez.

## Common Mistakes

- **El bug del `0` con `&&`.** Si la condición es un número que puede ser `0` (por ejemplo `cantidadTareas && <p>...</p>`), React va a mostrar el `0` literal en pantalla en vez de nada. Mostrarlo a propósito en la demo y corregirlo con una comparación explícita (`cantidadTareas > 0 && ...`).
- **Anidar demasiados ternarios dentro del JSX** (`a ? (b ? x : y) : z`) intentando resolver 3 o más casos en una sola expresión. El código se vuelve ilegible rápido. Redirigir hacia la técnica de variable intermedia con `if/else` apenas aparezca un tercer caso.
- **Confundir cuándo usar ternario y cuándo `&&`.** Es común que usen un ternario con `null` en la rama falsa (`condicion ? <X /> : null`) cuando `&&` alcanza y es más corto. No es un error grave, pero vale la pena mostrarles la forma más idiomática.
- **Olvidar que `false`, `null` y `undefined` no se muestran en JSX, pero `0` y `""` sí.** Esto genera sorpresa cuando aparece un `0` o comillas vacías inesperadas en pantalla. Aclarar esta lista corta de "valores que no se dibujan" de forma explícita.

## Facilitation Tips

- Arrancar conectando con ejemplos cotidianos (mensaje de carrito vacío, ícono de notificación que aparece solo si hay novedades) antes de mostrar código — ayuda a que la utilidad quede clara antes de la sintaxis.
- Al mostrar el bug del `0`, dejar que la clase vea el número feo en pantalla antes de explicar por qué pasa — es más memorable que anticiparlo.
- La Slide 06 (variables intermedias para 3+ casos) puede sentirse redundante si ya vieron ternario y `&&` — enmarcarla como "una herramienta para cuando las otras dos ensucian el código", no como un concepto totalmente nuevo.
- En el Ejercicio 3, remarcar que el `cantidadTareas={0}` se pasa "a mano" solo por ahora — es un placeholder intencional hasta que en la próxima lección tengan un array real cuya longitud calcule ese número solo.
- No dejar que el desafío opcional (insignia de urgencia) se extienda de más — es un ejercicio de combinar condiciones, no de agregar funcionalidad nueva de peso.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (insignia de urgencia) apenas terminen el Ejercicio 3.
- Proponerles que agreguen una segunda insignia condicional (por ejemplo, "🕒 Reciente" si la tarea se creó hace poco, usando un valor simulado) para practicar combinar más condiciones.

**Alumnos que se traban:**
- Si el operador `&&` no cierra, mostrar la equivalencia explícita con un ternario: `condicion && <X />` es lo mismo que `condicion ? <X /> : null`, y algunos entienden mejor partiendo del ternario que ya vieron primero.
- Para el Ejercicio 1 (semáforo), si el objeto de mapa para rotar colores se siente abstracto, permitir resolverlo con un `if/else` explícito comparando el color actual contra cada uno de los tres valores posibles.
- Si el Ejercicio 3 completo abruma, dividirlo: primero solo el botón "Ver detalles" con su estado, después el párrafo condicional con `&&`, y recién al final el mensaje de lista vacía en `ListaDeTareas`.

## Materials Needed

- [ ] Proyecto de la TODO List con `useState` y manejo de eventos ya funcionando (de la Lección 01).
- [ ] Editor de código con el proyecto abierto y corriendo.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Snippet preparado del bug del `0` con `&&`, listo para mostrar y corregir en vivo.

## Q&A Prep

- **"¿Por qué `false` no se muestra en pantalla pero `0` sí?"**
  Es una decisión de diseño de React: valores como `false`, `null` y `undefined` se tratan como "nada que mostrar", pensando en el uso típico de `&&` para renderizado condicional. Pero `0` es un valor válido y mostrable (por ejemplo, un contador en cero es un dato real), así que React sí lo dibuja. Por eso hay que convertir la condición a un booleano explícito cuando pueda ser `0`.

- **"¿Cuándo uso ternario y cuándo `&&`?"**
  Si necesitás mostrar una cosa u otra (dos opciones siempre visibles), usá ternario. Si necesitás mostrar algo solo en un caso, y nada en el otro, `&&` es más corto y más claro.

- **"¿Puedo poner un `if` completo dentro de las llaves `{ }` del JSX?"**
  No directamente — las llaves solo aceptan una expresión que devuelva un valor, y un `if` no es una expresión. Para lógica más compleja, se resuelve antes del `return`, calculando una variable, y esa variable sí se usa dentro de las llaves.

- **"¿Por qué a veces se envuelve el JSX de un ternario entre paréntesis `( )`?"**
  Es solo por legibilidad, especialmente cuando el JSX ocupa varias líneas — evita errores de indentación y deja más claro dónde empieza y termina cada rama del ternario. No cambia el comportamiento.

- **"¿Esto reemplaza a los `if/else` que ya conocíamos de JavaScript?"**
  No, es la misma herramienta aplicada dentro de JSX. Fuera del `return` (por ejemplo, para calcular una variable), pueden seguir usando `if/else` normal, como ya lo hacían.
