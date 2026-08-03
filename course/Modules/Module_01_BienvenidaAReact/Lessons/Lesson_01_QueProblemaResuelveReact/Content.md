# ¿Qué problema resuelve React?

**Módulo:** Módulo 01 — Bienvenida a React
**Lección:** 01
**Objetivo de aprendizaje:** Poder explicar con sus propias palabras qué problema resuelve React frente a manipular el DOM directamente con JavaScript, e identificar cuándo conviene pensar en componentes en vez de páginas sueltas.

---

## Repaso

Vienen de dos semanas trabajando con JavaScript: variables, funciones, arrays, objetos, eventos del DOM, y también asincronía y fetch. Ya construyeron páginas donde, con `addEventListener`, `querySelector` y algo de lógica, lograron que algo pase en la pantalla cuando el usuario hace clic, escribe o carga la página. Esa es exactamente la base que vamos a necesitar hoy — no para escribir código nuevo, sino para entender un problema que seguramente ya sufrieron sin darse cuenta.

## Introducción

Imaginate que programaste una TODO List con HTML, CSS y JavaScript puro. Al principio anda perfecto: el usuario escribe una tarea, aprieta "Agregar", y vos hacés un `document.createElement`, la insertás en la lista, le agregás un botón de "Completada" y otro de "Eliminar". Todo bien.

Ahora agreguemos un poco más: un contador de tareas pendientes arriba, un mensaje que diga "¡No tenés tareas!" cuando la lista está vacía, y la posibilidad de marcar una tarea como completada (que se tache y cambie de color). De repente, cada vez que agregás o sacás una tarea, tenés que acordarte de actualizar el contador a mano, revisar si hay que mostrar el mensaje de lista vacía, y aplicar el estilo correcto a cada tarea según su estado.

¿Qué pasa si te olvidás de actualizar el contador en un solo lugar del código? La interfaz queda "desincronizada": muestra una cosa, pero el estado real de los datos es otra. Ese problema — mantener lo que se ve en pantalla sincronizado con los datos reales — es exactamente el que React fue diseñado para resolver. Al final de esta lección vas a entender por qué existe y vas a mirar cualquier interfaz preguntándote "¿esto podría ser un componente?".

## Explicación guiada

### El problema: sincronizar manualmente la UI con los datos

Cuando construimos una interfaz con JavaScript puro, nosotros somos responsables de decirle al navegador, paso a paso, qué cambiar cada vez que algo pasa: "agregá este elemento", "sacá esta clase", "cambiá este texto". A esto se lo llama programación **imperativa**: le decimos a la computadora *cómo* hacer cada cambio, uno por uno.

El problema es que a medida que la interfaz crece, la cantidad de lugares donde tenemos que acordarnos de actualizar algo también crece. Un contador, un mensaje condicional, un estilo que depende de un valor... cada uno es un lugar más donde nos podemos olvidar de algo, y ahí aparecen los bugs de "la pantalla no muestra lo que debería".

### La idea de React: describir el resultado, no los pasos

React propone otra forma de pensar, llamada **declarativa**: en vez de decirle al navegador paso a paso qué cambiar, nosotros describimos **cómo se debería ver la interfaz para cada estado posible de los datos**. Por ejemplo: "si hay 0 tareas, mostrá el mensaje de lista vacía; si hay 3 tareas, mostrá las 3 tareas y un contador que diga 3". React se encarga de comparar el estado anterior con el nuevo y actualizar solo lo que cambió en el navegador, de forma automática.

Esto significa que nosotros dejamos de preocuparnos por el "paso a paso de actualizar el DOM a mano", y nos concentramos en una sola pregunta: **¿cómo se ve la interfaz según los datos que tengo en este momento?** Esa idea de "los datos mandan, y la interfaz se dibuja sola en base a ellos" es el corazón de React.

### La idea de componentes

La otra pieza clave de React son los **componentes**: pedazos de interfaz reutilizables, con su propia lógica y su propio pedazo de HTML, que se pueden combinar como piezas de Lego. En nuestra TODO List, una sola tarea (con su texto, su checkbox y su botón de eliminar) es un buen candidato a ser un componente: se repite muchas veces, siempre con la misma forma, y solo cambian los datos (el texto de la tarea, si está completada o no).

Pensar en componentes nos permite:
- Escribir la lógica de "cómo se ve una tarea" **una sola vez**, y reutilizarla para cada tarea de la lista.
- Si necesitamos cambiar cómo se ve una tarea, lo cambiamos en un solo lugar y se actualiza en todos lados.
- Dividir una interfaz grande y compleja en piezas chicas y manejables, cada una con una responsabilidad clara.

## ¿Qué es React?

Con el problema ya claro, pongámosle nombre a la solución. **React es una librería de JavaScript para construir interfaces de usuario**, creada por Meta (Facebook) en 2013 y usada hoy en producción por una enormidad de sitios y aplicaciones — desde Instagram y Netflix hasta miles de productos más chicos.

Algunas aclaraciones importantes antes de seguir:

- **React no es un lenguaje nuevo.** Se escribe con JavaScript (con algo de sintaxis extra que vamos a conocer en la Lección 03). Si sabés JS, ya tenés la base que necesitás.
- **React no reemplaza al navegador ni al DOM.** Por debajo, sigue usando las mismas herramientas que ya conocen (`createElement`, `addEventListener`, etc.) — lo que cambia es que nosotros ya no las llamamos a mano todo el tiempo.
- **React resuelve exactamente el problema que vimos recién:** en vez de que nosotros tengamos que acordarnos de actualizar el contador, el mensaje de lista vacía y el estilo de cada tarea en cada lugar del código, describimos **cómo se ve la interfaz según los datos**, y React se encarga de mantenerla sincronizada, siempre, en todos los lugares donde haga falta.
- La pieza que usamos para describir esa interfaz es, justamente, el **componente** que acabamos de ver.

En síntesis: React existe para que el tipo de bug de sincronización que vimos antes deje de depender de que un humano se acuerde de todo — pasa a ser una garantía del propio enfoque declarativo.

## Práctica guiada y ejercicios

**Ejercicio 1 — Identificar componentes (fijación)**
El docente muestra 3 interfaces conocidas: una TODO List, una card de producto de un e-commerce, y una card de perfil de usuario (foto, nombre, botón de seguir). En parejas, los alumnos tienen que:
- Señalar qué partes de cada interfaz se repiten varias veces con la misma forma (por ejemplo, cada tarea, cada producto, cada comentario).
- Escribir en una lista qué nombre le pondrían a ese "componente" (ej: `Tarea`, `TarjetaProducto`, `TarjetaPerfil`).

**Ejercicio 2 — Encontrar los "puntos de sincronización" (integración)**
Se les da el siguiente fragmento de una TODO List en JavaScript puro:

```js
function agregarTarea(texto) {
  tareas.push({ texto, completada: false });

  const li = document.createElement("li");
  li.textContent = texto;
  lista.appendChild(li);

  actualizarContador();
  actualizarMensajeVacio();
}

function eliminarTarea(index) {
  tareas.splice(index, 1);
  lista.removeChild(lista.children[index]);

  actualizarContador();
  actualizarMensajeVacio();
}

function alternarCompletada(index) {
  tareas[index].completada = !tareas[index].completada;
  lista.children[index].classList.toggle("completada");

  actualizarContador();
}
```

Los alumnos tienen que listar **todos los lugares** donde el código tiene que "acordarse" de actualizar algo a mano (el array `tareas`, el DOM de la lista, el contador, el mensaje de lista vacía, la clase de completada) y responder: ¿qué pasaría si alguien agrega una función nueva, como `editarTarea`, y se olvida de llamar a `actualizarContador()`? El objetivo es que vean con sus propios ojos cuántos puntos de fallo hay, sin necesidad de romper nada en vivo.

**Desafío opcional — Diseñar componentes para una interfaz más compleja**
Mostrar el mockup de una interfaz más grande (por ejemplo, una app de red social simple: posts, comentarios, botón de like). Los alumnos tienen que proponer, en papel o en un documento, qué componentes usarían y cómo se relacionarían entre sí (por ejemplo: "un `Post` contiene varios `Comentario`, y cada uno tiene un botón de `Like`"). No hay una única respuesta correcta — el objetivo es practicar la mirada de "pensar en piezas".

## Resumen

- Programar la UI con JavaScript puro es **imperativo**: nosotros decimos paso a paso qué cambiar, y eso genera muchos puntos donde nos podemos olvidar de algo.
- React es **declarativo**: describimos cómo se ve la interfaz según los datos, y React se encarga de actualizarla de forma automática y consistente.
- Un **componente** es un pedazo de interfaz reutilizable, con su propia lógica, que podemos combinar con otros componentes como piezas de Lego.
- Pensar en componentes ayuda a mantener el código organizado, evitar la duplicación, y reducir los bugs de sincronización.
- Antes de escribir una sola línea de código React, ya podemos empezar a "ver" componentes en cualquier interfaz que usamos todos los días.

## Qué sigue

En la próxima lección — **Lección 02: Creando tu primer proyecto con Vite** — vamos a dejar la teoría de lado y armar nuestro primer proyecto de React desde cero, usando Vite. Vamos a ver la estructura de carpetas de un proyecto React y vamos a correr nuestra primera pantalla en el navegador. La mentalidad de "componentes" que trabajamos hoy va a ser la base para entender por qué el proyecto está organizado como está.
