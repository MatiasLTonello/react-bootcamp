# Persistiendo datos con localStorage — Teacher Guide

## Lesson Summary
Esta lección aplica `useEffect` directamente al TP final: hacer que la TODO List guarde su estado en `localStorage` y lo recupere al recargar la página. Es una lección de alto impacto emocional — el resultado es muy visible y satisfactorio (las tareas "sobreviven" a un F5) y conecta un concepto abstracto de la clase anterior con un beneficio concreto y notorio. También introduce la técnica de `useState` con función inicializadora, que es sutil pero importante para evitar parpadeos. La mayor parte del tiempo debería ir a que cada alumno lo implemente en su propio proyecto del TP (Ejercicio 2), no en ejercicios aislados.

## Common Mistakes

- **Olvidarse de convertir con JSON.stringify / JSON.parse.** Es común que intenten guardar el array de tareas directamente con `localStorage.setItem("tareas", tareas)`, lo cual guarda `"[object Object]"` en vez del contenido real. Mostrar el error en la pestaña de Local Storage ayuda a que lo detecten solos.
- **Ejecutar la función inicializadora en vez de pasarla.** Escribir `useState(leerTareasGuardadas())` (con paréntesis) en vez de `useState(leerTareasGuardadas)` hace que la función se ejecute en cada render, perdiendo el beneficio de la inicialización perezosa. El resultado visual es el mismo al principio, así que este error puede pasar desapercibido — vale la pena remarcarlo explícitamente.
- **No manejar el caso de `localStorage.getItem` devolviendo `null`.** Si no contemplan ese caso (por ejemplo, la primera vez que se abre la app, sin nada guardado todavía), `JSON.parse(null)` puede romper la aplicación. Recordar el patrón `guardado ? JSON.parse(guardado) : []`.
- **Guardar en el momento equivocado.** Algunos van a intentar llamar a `localStorage.setItem` dentro de cada función (`agregarTarea`, `eliminarTarea`, etc.) en vez de centralizarlo en un único `useEffect`. Funciona, pero vuelve a caer en el problema de "muchos lugares donde acordarse de algo" que motivó la Lección 01 del Módulo 01 — remarcar la ventaja de centralizarlo.

## Facilitation Tips

- Empezar la clase haciendo que todos prueben el bug del F5 en su propia TODO List — es más potente que contarlo, y genera la motivación real para el resto de la clase.
- La Slide 07 (función inicializadora) es la parte más sutil de la lección. Vale la pena mostrar en vivo, con un `console.log` dentro de `leerTareasGuardadas`, cuántas veces se ejecuta con paréntesis (en cada render) versus sin paréntesis (una sola vez) — verlo en la consola convence más que la explicación.
- Dedicar la mayor parte del tiempo autoguiado al Ejercicio 2 (aplicarlo al TP real): es el corazón de la lección y el que más valor le agrega al proyecto final de cada alumno.
- Circular activamente durante el Ejercicio 2 revisando la pestaña "Application → Local Storage" de cada alumno — es la forma más rápida de detectar si el JSON se está guardando bien o si hay un `"[object Object]"` silencioso.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecerles el Ejercicio 3 y el desafío opcional en cuanto terminen el Ejercicio 2.
- Pedirles que agreguen manejo de errores: ¿qué pasaría si el contenido guardado en `localStorage` estuviera corrupto (no fuera un JSON válido)? Sugerirles envolver el `JSON.parse` en un `try/catch` que devuelva un array vacío si falla, como primera aproximación al manejo de errores.

**Alumnos que se traban:**
- Si el patrón de guardar/leer con JSON les cuesta, practicarlo primero en la consola del navegador de forma aislada (sin React): `localStorage.setItem`, `getItem`, `JSON.stringify`, `JSON.parse` a mano, antes de integrarlo al componente.
- Para el Ejercicio 2, si el proyecto del TP ya tiene mucha lógica acumulada, permitir que trabajen sobre una copia simplificada con solo `tareas` y `setTareas`, y una vez que funcione ahí, trasladarlo a su proyecto real.
- Saltear el Ejercicio 3 (preferencia de filtro) si el tiempo no da — el Ejercicio 2 es el que realmente importa para el TP.

## Materials Needed

- [ ] Proyecto de la TODO List de cada alumno, con al menos `useState` de tareas y las funciones de agregar/eliminar/completar ya funcionando (de módulos anteriores).
- [ ] Starter code del `Contador.tsx` para el Ejercicio 1.
- [ ] Navegador con DevTools accesibles y la pestaña "Application → Local Storage" mostrada al menos una vez a todo el grupo.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Código de referencia completo de la TODO List con persistencia (el del bloque "Demo en vivo" de `Content.md`), disponible como archivo de consulta si algún alumno se traba.

## Q&A Prep

- **"¿Por qué no guardamos directamente el array de tareas sin convertirlo a texto?"**
  Porque `localStorage` solo puede guardar strings. Si le pasamos un array u objeto directamente, JavaScript lo convierte automáticamente a un string poco útil (`"[object Object]"`). Por eso usamos `JSON.stringify` para convertirlo a un texto que sí representa el contenido, y `JSON.parse` para reconstruirlo.

- **"¿Por qué no leemos localStorage con otro useEffect, si ya usamos uno para guardar?"**
  Se podría, pero generaría un parpadeo: el componente se mostraría primero con una lista vacía, y recién después (cuando el efecto se ejecuta) se actualizaría con los datos reales. Usar la función inicializadora de `useState` evita ese parpadeo, porque el dato correcto está disponible desde el primer render.

- **"¿localStorage tiene límite de espacio?"**
  Sí, generalmente varios megabytes por sitio (varía según el navegador), que es muchísimo más de lo que una TODO List va a necesitar. No es algo que tengamos que preocuparnos en este curso.

- **"¿localStorage se comparte entre distintos navegadores o computadoras?"**
  No. `localStorage` es local a ese navegador específico, en esa computadora específica. Si abrís la TODO List desde otro navegador o dispositivo, vas a ver una lista vacía, porque los datos no viajan por internet — quedan guardados solo ahí.

- **"¿Esto es lo mismo que guardar datos en una base de datos?"**
  No, es mucho más simple: no hay servidor ni red involucrada, todo pasa en el propio navegador. Es una buena solución para proyectos chicos como este TP, pero una aplicación real generalmente combina esto (o lo reemplaza) con una base de datos en un servidor — algo que queda fuera del alcance de este curso.
