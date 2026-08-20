# ¿Qué problema resuelve React?

**Módulo:** Módulo 01 — Bienvenida a React
**Lección:** 01
**Objetivo de aprendizaje:** Poder explicar con sus propias palabras qué problema resuelve React frente a manipular el DOM directamente con JavaScript, contar de dónde viene React y por qué se creó, e identificar cuándo conviene pensar en componentes en vez de páginas sueltas.

---

## Repaso

Vienen de dos semanas trabajando con JavaScript: variables, funciones, arrays, objetos, eventos del DOM, y también asincronía y fetch. Ya construyeron páginas donde, con `addEventListener`, `querySelector` y algo de lógica, lograron que algo pase en la pantalla cuando el usuario hace clic, escribe o carga la página. Esa es exactamente la base que vamos a necesitar hoy — no para escribir código nuevo, sino para entender un problema que seguramente ya sufrieron sin darse cuenta, y que resulta que una de las empresas más grandes de internet también sufrió — a una escala mucho más grande.

## Introducción

Antes de escribir una sola línea de React, vamos a hacer algo distinto a lo que suelen hacer la mayoría de los cursos: en vez de arrancar mostrando código, vamos a contar qué es React y de dónde salió. **React es una librería de JavaScript para construir interfaces de usuario**, y nació en 2011 dentro de Facebook — la empresa fundada por Mark Zuckerberg — de la mano de un ingeniero llamado Jordan Walke, para resolver un problema muy concreto y muy real que la red social tenía en ese momento.

Ese problema tiene nombre: sincronizar manualmente lo que se ve en pantalla con los datos reales, a medida que una aplicación crece. Facebook lo sufría con su chat y sus notificaciones; en un rato lo vamos a ver funcionando (y rompiéndose) con nuestras propias manos, comparando el mismo botón resuelto con JavaScript puro y con React. Al final de esta lección vas a entender no solo *qué* problema resuelve React, sino también *quién* lo creó, *por qué*, y vas a mirar cualquier interfaz preguntándote "¿esto podría ser un componente?".

## Explicación guiada

### ¿Qué es React?

**React es una librería de JavaScript para construir interfaces de usuario.** Antes de entrar en el problema que resuelve, conviene dejar clara esta idea:

- **React no es un lenguaje nuevo.** Se escribe con JavaScript (con algo de sintaxis extra que vamos a conocer en la Lección 03). Si sabés JS, ya tenés la base que necesitás.
- **React no reemplaza al navegador ni al DOM.** Por debajo, sigue usando las mismas herramientas que ya conocen (`createElement`, `addEventListener`, etc.) — lo que cambia es que nosotros ya no las llamamos a mano todo el tiempo.
- Se usa en producción en Instagram, Netflix y miles de productos más — incluidos los que ustedes van a construir en este bootcamp.

Todavía no dijimos *por qué* existe. Para eso, hace falta la historia.

### ¿Quién creó React y por qué?

Facebook (la empresa fundada por **Mark Zuckerberg**) tenía, alrededor de 2011, una interfaz enorme y en constante movimiento: el News Feed, el chat, las notificaciones. Todo eso se actualizaba con JavaScript puro y algunas librerías de la época: cuando llegaba un mensaje nuevo, había que actualizar el ícono del chat, el contador de mensajes sin leer, la lista de conversaciones, y el título de la pestaña del navegador, todo "a mano", desde distintos lugares del código.

Con una aplicación tan grande, ese enfoque generaba bugs difíciles de rastrear. Uno de los más famosos, contado por los propios ingenieros de Facebook: el contador de notificaciones del chat a veces mostraba un número que no coincidía con la cantidad real de mensajes sin leer — la pantalla mostraba una cosa, pero los datos reales decían otra.

Para resolver ese problema de raíz, un ingeniero de Facebook llamado **Jordan Walke** creó, en 2011, un primer prototipo de lo que hoy conocemos como React (en ese momento un experimento interno llamado `FaxJS`).

Una cronología breve:
- **2011:** primer prototipo interno, usado en el News Feed de Facebook.
- **2012:** se empieza a usar también en Instagram.com (poco después de que Facebook comprara Instagram).
- **Mayo de 2013:** Facebook libera React como **código abierto** (open source) en la conferencia JSConf US — a partir de ahí, cualquier desarrollador del mundo pudo usarlo y contribuir a mejorarlo.
- **Hoy:** lo sigue manteniendo Meta (el nombre actual de la empresa, antes llamada Facebook) junto con una comunidad enorme de código abierto, y lo usan miles de empresas.

Una aclaración importante: **Mark Zuckerberg no programó React con sus propias manos** — es el fundador y CEO de la empresa donde React nació. El mérito de diseñarlo y construirlo es del equipo de ingeniería de Facebook, con Jordan Walke como su creador original. Pero React existe, en última instancia, porque una empresa fundada por Zuckerberg necesitaba resolver — a gran escala — el problema que vamos a explicar a continuación.

### El problema, explicado paso a paso: sincronizar manualmente la UI con los datos

Volvamos al bug del contador de mensajes sin leer, porque vale la pena entender exactamente por qué pasaba. Cuando construimos una interfaz con JavaScript puro, nosotros somos responsables de decirle al navegador, paso a paso, qué cambiar cada vez que algo pasa: "actualizá el ícono", "cambiá este número", "agregá esta conversación a la lista". A esto se lo llama programación **imperativa**: le decimos a la computadora *cómo* hacer cada cambio, uno por uno.

El problema es que a medida que la interfaz crece, la cantidad de lugares donde tenemos que acordarnos de actualizar algo también crece. El ícono del chat, el contador, la lista de conversaciones, el título de la pestaña... cada uno es un lugar más donde nos podemos olvidar de algo, y ahí aparecen los bugs de "la pantalla no muestra lo que debería" — exactamente el bug que sufrió Facebook, pero corriendo para cientos de millones de usuarios.

### La idea de React: describir el resultado, no los pasos

React propone otra forma de pensar, llamada **declarativa**: en vez de decirle al navegador paso a paso qué cambiar, nosotros describimos **cómo se debería ver la interfaz para cada estado posible de los datos**. Por ejemplo: "si hay 3 mensajes sin leer, mostrá el número 3 en el ícono del chat; si hay 0, no mostrés nada". React se encarga de comparar el estado anterior con el nuevo y actualizar solo lo que cambió en el navegador, de forma automática.

Esto significa que nosotros dejamos de preocuparnos por el "paso a paso de actualizar el DOM a mano", y nos concentramos en una sola pregunta: **¿cómo se ve la interfaz según los datos que tengo en este momento?** Esa idea de "los datos mandan, y la interfaz se dibuja sola en base a ellos" es el corazón de React — y es, ni más ni menos, lo que resolvió el bug del contador de Facebook.

### La idea de componentes

La otra pieza clave de React son los **componentes**: pedazos de interfaz reutilizables, con su propia lógica y su propio pedazo de HTML, que se pueden combinar como piezas de Lego. En el chat de Facebook, por ejemplo, un solo mensaje (con su texto, su hora y su remitente) es un buen candidato a ser un componente: se repite muchas veces, siempre con la misma forma, y solo cambian los datos.

Pensar en componentes nos permite:
- Escribir la lógica de "cómo se ve un mensaje" **una sola vez**, y reutilizarla para cada mensaje del chat.
- Si necesitamos cambiar cómo se ve un mensaje, lo cambiamos en un solo lugar y se actualiza en todos lados.
- Dividir una interfaz grande y compleja en piezas chicas y manejables, cada una con una responsabilidad clara.

En síntesis: React existe para que el tipo de bug de sincronización que acabamos de ver — el mismo que sufrió Facebook con su contador de mensajes — deje de depender de que un humano se acuerde de todo. Pasa a ser una garantía del propio enfoque declarativo.

## Demo en vivo: el mismo botón, dos formas de construirlo

Con la teoría ya puesta, el docente muestra un ejemplo chico y concreto: un botón de "Iniciar sesión" que, al tocarlo, pasa a decir "Cerrar sesión" (y le agrega una clase `active`). Primero resuelto con JavaScript puro, después con React — sin escribir nada en vivo todavía, solo leyendo y comparando el código.

**Versión JavaScript puro (imperativa):**

```js
// Tenés que buscar el elemento manualmente
const button = document.getElementById('my-btn');

button.addEventListener('click', () => {
  // Tenés que verificar el estado actual y manipular el DOM directamente
  if (button.textContent === 'Iniciar sesión') {
    button.textContent = 'Cerrar sesión';
    button.classList.add('active');
  } else {
    button.textContent = 'Iniciar sesión';
    button.classList.remove('active');
  }
});
```

**Versión React (declarativa):**

```tsx
function AuthButton() {
  // 1. Un único origen de la verdad (estado)
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  // 2. Solo describís QUÉ querés ver según el estado
  return (
    <button
      className={isLoggedIn ? 'active' : ''}
      onClick={() => setIsLoggedIn(!isLoggedIn)}
    >
      {isLoggedIn ? 'Cerrar sesión' : 'Iniciar sesión'}
    </button>
  );
}
```

Vale la pena señalar, código en mano:

- En la versión JS puro, **nosotros** vamos a buscar el botón (`getElementById`), **nosotros** revisamos su estado actual leyendo el texto que tiene puesto en este momento (`button.textContent === ...`), y **nosotros** tenemos que acordarnos de tocar dos cosas a la vez (el texto y la clase) en cada una de las dos ramas del `if`. Son cuatro lugares distintos donde algo se puede olvidar.
- En la versión React, hay **un solo dato** (`isLoggedIn`) y **una sola descripción** de cómo se ve el botón según ese dato. No hay ningún `if` que decida "qué tocar" — el texto y la clase salen los dos de la misma variable, siempre coordinados entre sí.
- Nadie fue a buscar el botón en el DOM a mano: React se encarga de eso por nosotros.

No hace falta entender todavía la sintaxis exacta de React (`useState`, el `return` con ese HTML raro) — eso lo vamos a ver recién en las próximas lecciones. Por ahora alcanza con la idea: **un estado, una descripción, cero pasos manuales**.

## Resumen

- React nació en **Facebook** (la empresa fundada por Mark Zuckerberg) alrededor de 2011, creado por el ingeniero **Jordan Walke**, para resolver bugs de sincronización a gran escala — como el del contador de mensajes sin leer del chat. Se liberó como código abierto en 2013 y hoy lo mantiene Meta junto a toda la comunidad.
- Programar la UI con JavaScript puro es **imperativo**: nosotros decimos paso a paso qué cambiar, y eso genera muchos puntos donde nos podemos olvidar de algo.
- React es **declarativo**: describimos cómo se ve la interfaz según los datos, y React se encarga de actualizarla de forma automática y consistente.
- Un **componente** es un pedazo de interfaz reutilizable, con su propia lógica, que podemos combinar con otros componentes como piezas de Lego.
- El botón de login lo demostró con código real: un estado + una descripción reemplaza a un `if` con cuatro puntos manuales.

## Qué sigue

En la próxima lección — **Lección 02: Creando tu primer proyecto con Vite** — vamos a dejar la teoría de lado y armar nuestro primer proyecto de React desde cero, usando Vite. Vamos a ver la estructura de carpetas de un proyecto React y vamos a correr nuestra primera pantalla en el navegador. La mentalidad de "componentes" que trabajamos hoy va a ser la base para entender por qué el proyecto está organizado como está.
