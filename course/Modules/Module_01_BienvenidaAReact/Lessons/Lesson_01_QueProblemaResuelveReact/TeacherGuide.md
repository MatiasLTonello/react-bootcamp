# ¿Qué problema resuelve React? — Teacher Guide

## Lesson Summary
Esta es la primera lección de todo el bootcamp y es puramente conceptual: no se escribe código React todavía, y no hay ejercicios de práctica para los alumnos — es una clase 100% expositiva, con el docente mostrando todo en vivo. La clase arranca al revés de lo intuitivo: primero se dice qué es React y se cuenta su historia real (Facebook, Jordan Walke, 2011-2013, y el bug real del contador de mensajes sin leer que motivó su creación), y recién después se conecta con lo que los alumnos ya saben hacer con JavaScript puro para explicar la diferencia entre programación imperativa y declarativa, y la idea de "componente". Antes del resumen, un ejemplo chico y concreto — un botón de "Iniciar sesión" resuelto primero en JS puro y después en React — hace tangible esa diferencia con código real. Es una lección de mentalidad, no de sintaxis, y su éxito se mide en si los alumnos empiezan a "ver" componentes en las interfaces que usan a diario — y si pueden contar, con sus propias palabras, la historia real de por qué React existe.

## Common Mistakes

- **Confundir "declarativo" con "más fácil" o "mágico".** Algunos alumnos van a asumir que React "hace todo solo" sin entender que siguen siendo ellos los que describen cómo se ve la interfaz. Aclarar que React no adivina nada: nosotros seguimos escribiendo la lógica, solo que describimos el resultado en vez del paso a paso.
- **Pensar que un componente es simplemente "un pedazo de HTML".** Es común que lo reduzcan a la parte visual y no vean que un componente también tiene lógica y datos propios. Reforzar con el ejemplo del mensaje de chat: no es solo el texto en pantalla, es también "sabe quién lo mandó y a qué hora".
- **Creer que Mark Zuckerberg programó React personalmente.** Es un malentendido fácil de llevarse si se pasa rápido por la Slide 03. Ser explícito: Zuckerberg es el fundador y CEO de la empresa (Facebook, hoy Meta) donde nació React; el creador real, como ingeniero, fue Jordan Walke junto a su equipo.
- **En la demo del botón (Slides 09-10), quedarse mirando la sintaxis de React en vez de la comparación.** Algunos van a querer entender `useState` a fondo ahí mismo. Redirigir: "todavía no importa cómo se escribe exactamente — importa cuántos lugares hay para olvidarse de algo en cada versión."

## Facilitation Tips

- La lección ahora arranca con la definición y la historia de React (Slides 02-04) antes del recap y la teoría — es un cambio de orden a propósito: primero situamos "qué es y de dónde viene", después conectamos con lo que ya saben (Slide 05) y recién ahí bajamos a imperativo vs. declarativo.
- La Slide 07 (imperativo vs. declarativo) es la más densa conceptualmente — vale la pena pausar ahí y pedir que alguien lo explique con sus propias palabras antes de seguir.
- Usar la frase ancla "los datos mandan, la interfaz se dibuja sola en base a ellos" más de una vez a lo largo de la clase — repetirla ayuda a que quede instalada antes de ver código real en la Lección 02.
- En la Slide 02 (¿Qué es React?), resistir la tentación de entrar en detalle de sintaxis todavía — el objetivo es que entiendan el "para qué" antes de ver el "cómo", que llega recién en la Lección 03.
- En las Slides 09-10 (demo del botón), ir línea por línea señalando con el dedo (o el mouse) cada punto manual de la versión JS puro antes de pasar a la versión React — el contraste se siente más si se cuentan los puntos en voz alta ("uno... dos... tres... cuatro") en vez de solo leer el código por arriba.

## Materials Needed

- [ ] Slides de la lección (`Presentation.md` / `Slides.html`) proyectadas o impresas según el formato del aula.
- [ ] Nada de entorno de código en vivo — la demo del botón (Slides 09-10) se muestra leyendo las slides, no escribiendo ni corriendo nada; Vite y JSX se ven recién en las Lecciones 02 y 03.

## Q&A Prep

- **"¿Entonces ya no vamos a usar `querySelector` ni `addEventListener` nunca más?"**
  No es que esas herramientas desaparezcan — React las sigue usando "por debajo". Lo que cambia es que nosotros ya no las llamamos a mano constantemente: se lo delegamos a React, que decide cuándo y cómo tocar el DOM real.

- **"¿React reemplaza a JavaScript?"**
  No, React está escrito en JavaScript y se usa junto con JavaScript. Es una librería que nos da herramientas y una forma de organizar el código, no un lenguaje nuevo.

- **"¿Por qué no arreglamos el bug del contador directamente en JavaScript puro, en vez de aprender algo nuevo?"**
  Se puede arreglar ese bug puntual, sí — pero el problema reaparece cada vez que agregamos una funcionalidad nueva. React no resuelve "ese" bug particular, resuelve la clase entera de bugs de sincronización, de forma sistemática.

- **"¿Todo tiene que ser un componente?"**
  No necesariamente todo, pero sí conviene pensar en componentes para cualquier parte de la interfaz que se repite, o que tiene su propia lógica clara. Con la práctica van a desarrollar el criterio de cuándo conviene dividir algo en un componente nuevo.

- **"¿Entonces Mark Zuckerberg inventó React?"**
  No en el sentido de haberlo escrito él mismo. Zuckerberg es el fundador y CEO de Facebook (hoy Meta), la empresa donde React nació, pero quien lo diseñó y programó fue el ingeniero Jordan Walke, en 2011, junto con su equipo. Es un matiz importante: la empresa fundada por Zuckerberg tenía el problema y los recursos para resolverlo, pero la solución técnica fue obra de sus ingenieros.

- **"¿Por qué Facebook decidió compartir React gratis con todo el mundo, en vez de guardárselo?"**
  Es una pregunta legítima y no hay una sola respuesta "correcta" para dar en clase, pero se puede mencionar que a Facebook le convenía que más desarrolladores usaran y mejoraran la herramienta (más contribuciones, más gente formada en React que después Facebook podía contratar, mejor reputación técnica de la empresa). El software de código abierto es una práctica muy común entre las grandes empresas de tecnología, no una excepción.
