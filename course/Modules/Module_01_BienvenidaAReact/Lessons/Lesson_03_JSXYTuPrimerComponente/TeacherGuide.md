# JSX y tu primer componente — Teacher Guide

## Lesson Summary
Esta lección cierra el Módulo 01 y es la primera donde los alumnos escriben código React "de verdad": componentes funcionales con JSX. El foco está en desmitificar la sintaxis (que a primera vista se parece a HTML pero tiene reglas propias) y en que cada alumno construya al menos dos o tres componentes propios durante la clase. La tarjeta de perfil que arman hoy es intencionalmente la semilla del componente `Tarea` que van a construir para la TODO List, así que vale la pena remarcar esa conexión.

## Common Mistakes

- **Olvidar envolver varios elementos en un padre común.** Es el error más común y más temprano: escribir `return <h1>...</h1> <p>...</p>;` sin un `<div>` o fragmento que los contenga. Vale la pena mostrarlo a propósito en la demo para que lo reconozcan cuando les pase (y les va a pasar).
- **Escribir `class` en vez de `className`.** Como vienen de HTML/CSS puro, es un reflejo automático. El error de consola en este caso no es muy claro para principiantes, así que conviene aclarar de entrada que React va a "funcionar" pero no va a aplicar el estilo, y por eso hay que estar atentos.
- **Confundir cuándo usar `{ }` y cuándo no.** Algunos van a poner llaves alrededor de texto plano (`{Hola}` en vez de `Hola`) o van a olvidarse de las llaves cuando necesitan insertar una variable. Repetir la regla simple: "si es texto fijo, va tal cual; si es una variable o cálculo de JavaScript, va con `{ }`".
- **Pensar que JSX es HTML y tratar de usar atributos que no existen en camelCase** (por ejemplo, seguir escribiendo `onclick` en minúscula). Mostrar el mensaje de advertencia de React cuando esto pasa, para que aprendan a leerlo.

## Facilitation Tips

- Arrancar por la lectura antes que por la escritura: mostrar `App.tsx` de nuevo (que ya vieron por encima la clase pasada) y ahora sí leerlo línea por línea, nombrando cada parte.
- Provocar el error de "elementos sin padre" en la demo es más efectivo que solo explicarlo — que lo vean romperse y arreglarse en vivo genera más memoria que la teoría sola.
- El Ejercicio 3 (tarjeta de perfil) es el más largo y el más importante — no apurarlo. Si el tiempo aprieta, es mejor recortar el desafío opcional que este ejercicio.
- Remarcar varias veces la frase ancla de hoy: "JSX se parece a HTML, pero no es HTML — tiene sus propias reglas". Ayuda a que no arrastren reflejos de HTML puro sin darse cuenta.
- Al cerrar, conectar explícitamente el `TarjetaPerfil` de hoy con la TODO List: "hoy los datos están escritos adentro del componente; en el próximo módulo van a aprender a recibirlos desde afuera, que es exactamente lo que necesita cada tarea de la lista".

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional de combinar varios componentes apenas terminen el Ejercicio 3.
- Proponerles que agreguen un cuarto componente propio y lo combinen también, o que exploren qué pasa si un componente usa a otro componente adentro (por ejemplo, `TarjetaPerfil` usando un componente `Boton`).

**Alumnos que se traban:**
- Si el error de "elementos sin padre" los frustra, mostrarles la solución concreta (envolver todo en un `<div>`) como una regla fija a aplicar siempre, sin necesidad de entender el porqué técnico todavía.
- Para el Ejercicio 3, si armar la tarjeta completa es mucho de una vez, dividirlo: primero solo el título y la descripción, después agregar la imagen, después el estilo.
- Si `className` con CSS externo se complica, permitirles usar estilos inline simples (`style={{ color: 'blue' }}`) como alternativa temporal, aclarando que no es la forma habitual pero sirve para no trabarse hoy.

## Materials Needed

- [ ] Proyecto de Vite + React + TypeScript de la Lección 02 (propio o el de backup del docente).
- [ ] Editor de código con el proyecto abierto.
- [ ] Slides de la lección (`Presentation.md`).
- [ ] Una imagen de referencia (URL o archivo) para usar en el Ejercicio 3, por si algún alumno no tiene una imagen propia a mano.
- [ ] Snippet de código preparado para provocar el error de "elementos sin padre" en la demo.

## Q&A Prep

- **"¿Por qué no puedo devolver dos elementos separados desde un componente?"**
  Porque React necesita un único "árbol" de elementos para poder dibujarlo en pantalla. Si querés varios elementos, hay que envolverlos en un contenedor (un `<div>`) o en un fragmento vacío (`<>...</>`) que no agrega nada al HTML final.

- **"¿Por qué se usa `className` y no `class`?"**
  Porque `class` ya es una palabra reservada en JavaScript (se usa para definir clases de programación orientada a objetos). Para no chocar con eso, React eligió `className`.

- **"¿Puedo poner cualquier cosa dentro de las llaves `{ }`?"**
  Cualquier **expresión** de JavaScript que devuelva un valor (una variable, una suma, el resultado de una función). No podés poner ahí adentro cosas como un `if` completo o un bucle `for` — eso se resuelve de otras formas que vamos a ver más adelante.

- **"¿Esto que estamos escribiendo es HTML o JavaScript?"**
  Es JSX: una sintaxis que combina las dos cosas. El archivo entero es JavaScript/TypeScript, pero dentro del `return` podemos escribir algo que se ve como HTML gracias a JSX.

- **"¿Todos los componentes tienen que estar en su propio archivo?"**
  No es obligatorio, pero es una buena práctica para mantener el código ordenado a medida que el proyecto crece — es lo que vamos a hacer durante todo el curso.
