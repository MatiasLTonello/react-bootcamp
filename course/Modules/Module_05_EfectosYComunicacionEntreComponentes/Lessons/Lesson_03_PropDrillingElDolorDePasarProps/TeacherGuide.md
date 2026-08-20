# Prop drilling: el dolor de pasar props — Teacher Guide

## Lesson Summary
Última lección del Módulo 05 y, junto con la Lección 01 del Módulo 01, una de las lecciones más "conceptuales" del curso: no se escribe una solución nueva, se construye deliberadamente un problema para que los alumnos lo sientan antes de resolverlo. La jerarquía `App → PanelDeTareas → ListaDeTareas → TarjetaTarea` (o variantes equivalentes) se usa para mostrar cómo una prop que solo importa en el nivel más profundo termina obligando a todos los niveles intermedios a conocerla. El cierre es deliberadamente abierto: se nombra el problema (prop drilling) y se anticipa la solución (`useContext`) sin resolverla, para generar expectativa hacia el Módulo 06. El éxito de esta lección se mide en si los alumnos, al ver una jerarquía de componentes nueva, pueden señalar por dónde va a "doler" antes de programarla.

## Common Mistakes

- **Concluir que "las props están mal" o que "no hay que usarlas".** Es un error de interpretación común después de ver el dolor del prop drilling. Repetir explícitamente la Slide 07 / la sección "El problema no es usar props" de `Content.md`: las props siguen siendo la herramienta correcta para padre → hijo directo.
- **No tipar las props intermedias en TypeScript** al armar la cadena del Ejercicio 2, dejando `any` implícito o directamente sin tipar. Recordar que cada componente intermedio necesita su propio tipo de props (como `PanelDeTareasProps`), aunque solo reenvíe el dato — es parte del "dolor" real de mantenerlo.
- **Subestimar el problema porque la cadena de la demo es corta (solo 3-4 niveles).** Con pocos niveles el dolor no se siente tanto. Vale la pena, en la Slide 08 o en la conversación de cierre, extrapolar en voz alta: "¿y si esto fueran 8 niveles, y 5 props distintas viajando?".
- **Confundir prop drilling con pasar props en general.** Algunos van a marcar como "prop drilling" cualquier prop, incluida una que un componente intermedio sí usa para su propia lógica. Repreguntar: "¿este componente hace algo con este dato, o solo lo pasa de largo?".

## Facilitation Tips

- Esta lección funciona mejor si se vive como una "actuación": construir la jerarquía en vivo, dejar que el grupo la lea, y recién ahí nombrar el problema — no al revés.
- En la Slide 08, el momento de mayor impacto es agregar la prop nueva (`marcarComoFavorita`) y contar en voz alta cuántos archivos hubo que tocar. No apurar ese momento — dejar que el conteo lo haga el grupo, no el docente.
- Cerrar la clase (y el módulo) generando expectativa concreta hacia useContext, sin explicarlo todavía. Frases como "la semana que viene van a borrar la mitad de las props que escribieron hoy" funcionan bien para sostener la motivación durante el fin de semana o el corte entre módulos.
- Si el grupo pregunta "¿por qué no nos enseñan la solución ya?", validar la pregunta y explicar que sentir el problema primero ayuda a entender mejor por qué existe la solución — es la misma lógica que se usó en la primera lección del curso con imperativo/declarativo.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el desafío opcional (diseño de jerarquía de red social) en cuanto terminen el Ejercicio 3.
- Pedirles que, además, propongan sobre el papel (sin código) una idea intuitiva de cómo resolverían el problema — sin decirles que existe `useContext` todavía. Es común que alguien proponga algo parecido a un "objeto global" o "variable compartida", lo cual es una excelente antesala conceptual para la próxima lección.

**Alumnos que se traban:**
- Si la jerarquía de 4 niveles resulta abstracta, reducirla a 3 para el Ejercicio 2 (`App → Sidebar → TarjetaUsuario`, sin `Layout`) y solo mencionar que en la TODO List real suele haber más niveles todavía.
- Para el Ejercicio 1 (detectar el prop drilling en código dado), si cuesta identificarlo, sugerir que subrayen con un color cada vez que la prop aparece en una firma de función, y con otro color cada vez que se usa de verdad dentro del cuerpo — la diferencia visual ayuda a verlo.
- Saltear el desafío opcional sin problema — es el ejercicio menos crítico de la lección.

## Materials Needed

- [ ] Proyecto de práctica con la jerarquía `App → PanelDeTareas → ListaDeTareas → TarjetaTarea` ya armada (o para armar en vivo) para la demo.
- [ ] Código dado del Ejercicio 1 (`App → Encabezado → MenuUsuario → BotonCerrarSesion`) impreso o en archivo para cada alumno.
- [ ] Starter code del Ejercicio 2 (`App` con estado `usuario`, y `TarjetaUsuario` vacío).
- [ ] Mockup o descripción de la app de red social para el desafío opcional.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Espacio en el pizarrón o documento compartido para dibujar árboles de componentes entre todos.

## Q&A Prep

- **"¿Esto significa que las props están mal diseñadas?"**
  No. Las props son la forma correcta y explícita en que React comunica datos entre un padre y su hijo directo — esa explicitud es justamente una fortaleza del modelo. El problema aparece solo cuando esa comunicación tiene que atravesar muchos niveles intermedios que no necesitan el dato para nada propio.

- **"¿Por qué no evitamos el problema simplemente no dividiendo tanto en componentes?"**
  Se podría, pero perderíamos los beneficios de dividir en componentes que vimos en el Módulo 01 y 02: reutilización, responsabilidades claras, código más fácil de mantener. La solución no es "tener menos componentes", sino tener una forma distinta de compartir ciertos datos entre ellos — que es justamente lo que vamos a ver con `useContext`.

- **"¿Todos los datos compartidos tienen este problema?"**
  Solo los que necesitan viajar a través de varios niveles que no los usan. Un dato que un padre le pasa directamente a su hijo (un solo nivel) no tiene este problema — ahí las props siguen siendo la mejor herramienta, incluso después de conocer `useContext`.

- **"¿Puedo usar useContext para todo, en vez de props?"**
  Todavía no lo vimos en profundidad (eso es el próximo módulo), pero adelanto: no conviene usarlo para todo. Sigue siendo mejor usar props simples cuando el dato solo baja un nivel o dos — `useContext` brilla específicamente cuando el prop drilling se vuelve un problema real, no como reemplazo general de las props.

- **"¿Cómo sé cuántos niveles son 'demasiados' antes de que sea un problema?"**
  No hay un número mágico — depende de cuántos componentes intermedios no usan el dato y de cuántos datos distintos están viajando por la misma cadena. La habilidad que estamos entrenando hoy es justamente esa: aprender a "ver" cuándo una cadena de props empieza a doler, más que memorizar un límite exacto.
