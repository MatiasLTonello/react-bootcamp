# useContext: compartir estado sin prop drilling — Teacher Guide

## Lesson Summary
Esta lección introduce el Context API como respuesta directa al problema de prop drilling que quedó planteado (pero sin resolver) en el módulo anterior. Se trabaja con ejemplos simples y ajenos al TP (tema visual, usuario, contador, carrito) para que los alumnos internalicen el patrón de tres pasos — `createContext`, `Provider`, `useContext` — antes de aplicarlo al código real de la TODO List en la Lección 02. La lección es intencionalmente "de práctica de patrón": no hay conceptos nuevos de React de fondo (siguen usando `useState` como ya sabían), sino una nueva forma de **distribuir** ese estado por el árbol de componentes.

## Common Mistakes

- **Pensar que Context reemplaza a useState.** Es un error frecuente asumir que "ahora todo el estado va en Context". Aclarar que el estado sigue viviendo en un componente con `useState`; Context solo resuelve cómo hacer que ese estado llegue a componentes lejanos sin pasar por props intermedias.
- **Olvidarse de envolver la parte del árbol correcta con el Provider.** Si el `Provider` envuelve solo un pedazo de la app y un componente por fuera de ese pedazo intenta usar `useContext`, va a recibir `undefined` (o el error que definimos). Repasar visualmente qué queda "adentro" y qué queda "afuera" del Provider.
- **Sacar todas las props de golpe sin verificar en el camino.** Al refactorizar el Ejercicio 3, algunos van a borrar todas las props de los componentes intermedios de una sola vez y después no saber dónde se rompió algo. Sugerir hacerlo de a un componente por vez, probando que la app siga funcionando en cada paso.
- **Crear un contexto por cada prop en vez de agrupar datos relacionados.** Si `cantidadEnCarrito` y `agregarAlCarrito` van juntos conceptualmente, deben viajar en el mismo contexto (un mismo objeto `value`), no en dos contextos separados. Esto se vuelve más importante todavía en la Lección 02.
- **No entender por qué hace falta el chequeo de `undefined`.** Algunos van a copiar el patrón sin entender qué protege. Explicar que es una red de seguridad para el caso de usar el hook fuera del Provider — un error de programación, no un caso normal de uso.

## Facilitation Tips

- Antes de mostrar código, hacer que alguien explique con sus propias palabras qué era el prop drilling del módulo anterior — si esa base no está firme, la motivación de Context no aterriza.
- La demo (Slide 10) es el momento más importante de la clase: correr la app **antes** del refactor (con prop drilling) y **después** (con Context) para que el grupo vea con sus propios ojos que el comportamiento visual no cambió — solo cambió la organización del código.
- Insistir en la analogía de la radio ("todos escuchan el mismo canal sin que nadie lleve el cable de cuarto en cuarto") durante toda la clase — ayuda a fijar la idea de "disponible para cualquiera adentro del árbol".
- En el Ejercicio 3, recorrer activamente y chequear que `Tienda` y `BarraSuperior` queden realmente limpios de props relacionadas al carrito — es fácil que quede alguna "olvidada" sin que se note porque la app sigue funcionando.
- Reservar tiempo al final para nombrar explícitamente que mañana van a tocar el código real del TP — genera expectativa y ayuda a que hoy se sienta como preparación, no como un ejercicio aislado.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío de los dos contextos en simultáneo apenas terminan el Ejercicio 3.
- Pedirles que agreguen un tercer nivel de anidamiento al ejercicio del carrito (un componente más entre `BarraSuperior` e `IconoCarrito`) y verifiquen que no haga falta tocar nada del contexto para que siga funcionando.

**Alumnos que se traban:**
- Si la sintaxis de `createContext<Tipo | undefined>(undefined)` genera confusión, empezar sin tipar (JavaScript puro) para fijar el patrón de los tres pasos, y recién después sumar el tipo de TypeScript.
- Para el Ejercicio 3, si el refactor de 4 niveles resulta abrumador, dar el contexto y el Provider ya armados, y que el alumno se concentre solo en sacar las props de los componentes intermedios y usar `useContext` en `IconoCarrito`.
- Usar el ejercicio del contador (más chico) como paso intermedio antes de intentar el del carrito, si el Ejercicio 1 ya costó.

## Materials Needed

- [ ] Starter code del `ContadorContext` a medio hacer (Ejercicio 1).
- [ ] Starter code de la app de tema claro/oscuro con `Header`, `Cuerpo` y `Footer` (Ejercicio 2).
- [ ] Starter code de la mini-app de carrito con prop drilling de 4 niveles (Ejercicio 3).
- [ ] Código completo de la demo de `UsuarioContext` (antes y después del refactor), listo para correr en vivo.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Acceso al repositorio del módulo anterior donde quedó identificado el prop drilling, por si hace falta repasarlo.

## Q&A Prep

- **"¿Puedo tener más de un contexto en la misma app?"**
  Sí, y es lo normal — cada contexto agrupa datos relacionados entre sí (por ejemplo, uno para el usuario, otro para el tema, otro para el carrito). Vamos a practicar justamente eso en el desafío opcional.

- **"¿Un componente puede estar envuelto por Providers de contextos distintos al mismo tiempo?"**
  Sí, se pueden anidar Providers uno adentro del otro, y un mismo componente puede consumir todos los contextos que necesite con varios `useContext` distintos.

- **"¿Por qué no ponemos directamente todo el estado de la app en Context desde el principio, para no tener este problema nunca?"**
  Se podría, pero no siempre conviene: Context agrega una capa extra y hace que sea menos obvio de dónde viene un dato. Se usa cuando el prop drilling se vuelve un problema real (varios niveles, muchos componentes intermedios que no usan el dato), no como reemplazo automático de props en todos los casos.

- **"¿useContext hace que el componente se vuelva a renderizar cuando cambia el valor del contexto?"**
  Sí — cualquier componente que consuma ese contexto con `useContext` se vuelve a renderizar cuando el `value` del Provider cambia. Es información útil para más adelante (cuando vean `useMemo`), pero no necesitan resolver nada al respecto todavía.
