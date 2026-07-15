# Practicando props y composición — Teacher Guide

## Lesson Summary
Esta lección cierra el Módulo 02 y es deliberadamente distinta a las dos anteriores: no introduce conceptos nuevos, sino que dedica casi todo el tiempo a que los alumnos apliquen props y composición juntas para construir la base visual completa de la TODO List (el TP final del curso). El resultado esperado es una pantalla con encabezado, una lista de tareas compuesta por tarjetas individuales, y un pie de página — todo estático, sin ningún tipo de interactividad todavía. Es importante sostener explícitamente el marco de "esto no hace nada todavía, y está bien que así sea" para que los alumnos no sientan que algo quedó incompleto; al contrario, es el cierre correcto de este módulo y el punto de partida exacto del Módulo 03.

## Common Mistakes

- **Querer usar arrays y `.map()` antes de tiempo.** Algunos alumnos con más iniciativa van a intentar "generar" las tareas dinámicamente a partir de un array, adelantándose al Módulo 03. No hay que penalizarlo si lo logran solos, pero sí aclarar que el objetivo de hoy es practicar props y composición, no renderizado de listas — y que la próxima clase lo van a ver formalmente y de forma más prolija.
- **Confundir dónde va cada prop.** Es común que mezclen, por ejemplo, pasar `titulo` a `TarjetaTarea` en vez de a `ListaDeTareas`. Volver al diagrama de árbol (Slide 05) para ubicar visualmente qué componente es responsable de qué dato.
- **Calcular mal `totalTareas` a mano** (contar mal cuántas `TarjetaTarea` escribieron). No es grave — es justamente la incomodidad de tener que contar a mano lo que va a hacer más valioso el `.map()` que viene en el próximo módulo.
- **Intentar resolver el desafío opcional con un `if/else` o un operador ternario** en vez del objeto de mapeo sugerido. No es un error grave, pero conviene mostrarles la versión con objeto como alternativa más prolija, ya que el renderizado condicional "de verdad" se formaliza recién en el Módulo 03.

## Facilitation Tips

- Arrancar la clase remarcando fuerte que hoy no hay teoría nueva — esto baja la ansiedad de "me perdí algo" y pone el foco correctamente en la práctica.
- Circular constantemente durante los Ejercicios 1 a 3, ya que son acumulativos: un error en el Ejercicio 1 (por ejemplo, una prop mal tipada en `TarjetaTarea`) se arrastra y complica los ejercicios siguientes.
- Reservar tiempo real para que, al menos una vez, todo el grupo vea su TODO List estática corriendo en el navegador antes de que termine la clase — es un buen cierre motivador antes de pasar al Módulo 03.
- Si el grupo viene con ritmos muy distintos, priorizar que todos lleguen al Ejercicio 3 completo por sobre que algunos lleguen al desafío opcional — el Ejercicio 3 es el que deja lista la base real del TP.
- Aprovechar el cierre de la clase para pedir explícitamente que guarden y suban a GitHub el avance de hoy, ya que es la primera versión "presentable" de la interfaz del TP final.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional de `EtiquetaPrioridad` apenas terminan el Ejercicio 3.
- Pedirles que agreguen una cuarta o quinta `TarjetaTarea` con datos distintos, o que prueben pasar un valor de `prioridad` inválido a propósito para confirmar que TypeScript los frena.

**Alumnos que se traban:**
- Si armar los cuatro componentes del Ejercicio 3 se siente abrumador, dividir el trabajo en pasos más chicos: primero solo `Encabezado` + `ListaDeTareas` vacía, después agregar las `TarjetaTarea` una por una, y recién al final el `Footer`.
- Dar, si hace falta, el esqueleto completo de las interfaces (`TarjetaTareaProps`, `ListaDeTareasProps`) para que se concentren en el JSX y no se traben en la sintaxis de TypeScript.
- Está bien que terminen con solo dos `TarjetaTarea` en vez de tres, o con un `Footer` sin prop de conteo, si el tiempo apremia — lo importante es que la estructura general (Encabezado + Lista + Footer compuestos) quede en pie.

## Materials Needed

- [ ] Proyecto de Vite con los componentes ya creados en las Lecciones 01 y 02 (`TarjetaPerfil.tsx`, `TarjetaProducto.tsx`, `Tarjeta.tsx`) disponibles como referencia de estilo y sintaxis.
- [ ] CSS mínimo preparado para `TarjetaTarea`, `ListaDeTareas`, `Encabezado` y `Footer`, de forma que el resultado final se vea prolijo sin gastar tiempo de clase en estilos.
- [ ] Starter code o esqueleto de interfaces (`TarjetaTareaProps`, `ListaDeTareasProps`) para repartir a quienes lo necesiten.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Acceso a GitHub configurado para que puedan subir el avance al cierre de la clase.

## Q&A Prep

- **"¿Por qué no usamos directamente un array de tareas si ya sabemos hacer objetos y arrays en JavaScript?"**
  Porque generar componentes a partir de un array requiere una técnica específica de React (usar `.map()` dentro del JSX) que todavía no vimos formalmente. Vamos a aprenderla la próxima clase, y se va a sentir mucho más natural habiendo practicado antes props y composición a mano.

- **"¿Esto que armamos hoy ya es 'el' proyecto final, o lo vamos a tirar y empezar de nuevo?"**
  Es la base real del proyecto final. La estructura de componentes que armaron hoy (`TarjetaTarea`, `ListaDeTareas`, `Encabezado`, `Footer`) se va a mantener durante el resto del curso — lo que va a cambiar es que, en vez de escribir las tareas a mano, van a venir de datos que puedan agregarse, completarse y eliminarse dinámicamente.

- **"¿Está mal que mi TODO List no se vea igual a la de mi compañero?"**
  No, para nada — hay muchas formas válidas de dividir la misma pantalla en componentes. Lo importante es que cada componente tenga una responsabilidad clara y que las props estén bien tipadas, no que todos lleguen exactamente al mismo resultado visual.

- **"¿Puedo agregar más estilos o más componentes de los que pide el ejercicio?"**
  Totalmente — si les sobra tiempo o quieren personalizar su TODO List (colores, más secciones, algún componente extra), es bienvenido, siempre que no reemplace el tiempo dedicado a completar la estructura básica pedida en el Ejercicio 3.
