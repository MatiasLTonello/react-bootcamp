# useRef: referencias y valores sin re-render — Teacher Guide

## Lesson Summary
Esta lección introduce `useRef` a través de sus dos usos más comunes y más simples de explicar: acceder a un elemento del DOM (foco automático) y guardar un valor que no debe disparar un re-render (el id de un intervalo). El eje pedagógico es el contraste directo con `useState`, que ya conocen bien: mismo "se mantiene entre renders", pero comportamiento opuesto frente al render. La lección es introductoria y no entra en usos más avanzados de refs (como `forwardRef` o refs de callback) — alcanza con que el alumno entienda cuándo usar uno u otro hook.

## Common Mistakes

- **Usar `.current` esperando que la pantalla se actualice sola.** Es el error conceptual más importante de la lección. Si un alumno cambia `contadorRef.current` y espera ver el número actualizarse en pantalla automáticamente, hay que volver a la tabla comparativa y remarcar que **cambiar `.current` no re-renderiza**.
- **Olvidar el chequeo con `?.` antes de usar `.current` de una ref de DOM.** Puede fallar (o directamente no compilar en TypeScript) si intentan llamar `.focus()` sobre algo que todavía puede ser `null`.
- **Confundir cuándo usar useState y cuándo useRef.** Algunos van a intentar resolver el Ejercicio 2 (contador de clics) con `useState` porque "es lo que ya saben". Aprovechar el error para reforzar la regla de decisión.
- **Llamar `inputRef.current.focus()` fuera de un `useEffect` cuando se necesita foco al montar.** Si se llama directamente en el cuerpo del componente, el DOM todavía puede no estar listo. Remarcar que "acceder al DOM recién montado" necesita `useEffect`.
- **En el desafío del cronómetro, perder la referencia al intervalo anterior al volver a apretar "Iniciar" sin haber detenido el anterior.** Sugerir chequear si ya hay un intervalo corriendo antes de crear uno nuevo (como en el ejemplo de la demo).

## Facilitation Tips

- Usar el contraste useState/useRef como columna vertebral de toda la clase — repetirlo en la demo, en la tabla y en el cierre para que quede instalado.
- En la demo, hacer explícito el experimento del `console.log("render")`: contar en voz alta cuántas veces se loguea al hacer clic en cada botón, para que el grupo vea la diferencia con sus propios ojos, no solo de oídas.
- El Ejercicio 2 (contador silencioso) es el que más ayuda a instalar el concepto porque genera un pequeño "aha" cuando ven que el número no cambia solo en pantalla. No apurar ese ejercicio.
- Para el Ejercicio 3, si ya tienen su propia TODO List avanzada de módulos anteriores, dejarlos trabajar directamente sobre ese código en vez de una versión simplificada — refuerza la sensación de progreso real en el TP.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío del cronómetro con pausa apenas terminan el Ejercicio 3.
- Proponerles agregar un `useRef` para contar cuántas veces se renderizó el componente (usando una variable que se incrementa en el cuerpo del componente, sin `useState`), como forma extra de "ver" el render en acción.

**Alumnos que se traban:**
- Si la diferencia useState/useRef no cierra, usar una analogía: `useState` es como escribir en un pizarrón que todos ven (cambia, todos se enteran); `useRef` es como una anotación en tu propio cuaderno (cambia, pero nadie más se entera hasta que se lo mostrás).
- Para el Ejercicio 1, si se traban con el `useEffect` de dependencias vacías, recordarles que ya lo usaron en el Módulo 05 para "hacer algo una sola vez al montar" — es exactamente el mismo patrón.
- Si el desafío del cronómetro es demasiado, dejar como suficiente una versión sin "Pausar" (solo Iniciar/Reiniciar).

## Materials Needed

- [ ] Código starter de `FormularioTarea` para la demo (sin `useRef` todavía).
- [ ] Código starter de `CampoBusqueda` para el Ejercicio 1.
- [ ] Enunciado del Ejercicio 2 con estructura básica del botón de clics.
- [ ] Acceso al código propio de la TODO List de cada alumno para el Ejercicio 3.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Navegador con la consola de desarrollador abierta y visible durante la demo.

## Q&A Prep

- **"¿Puedo usar useRef para cualquier variable que no quiera declarar con useState?"**
  Técnicamente sí funciona como "caja" para cualquier valor, pero conviene reservarlo para casos donde de verdad no querés que el cambio dispare un render. Si dudás si algo debería verse reflejado en pantalla, probablemente sea un caso para `useState`.

- **"¿Por qué el input necesita `useEffect` para enfocarse solo, y no alcanza con poner el `.focus()` directamente en el componente?"**
  Porque cuando el cuerpo del componente se ejecuta, el elemento del DOM todavía puede no estar montado. `useEffect` se ejecuta después de que React terminó de dibujar esa parte de la pantalla, momento en el que `inputRef.current` ya apunta al elemento real.

- **"¿`useRef` sirve para guardar el estado de toda la aplicación, como hacíamos con useContext?"**
  No — `useRef` guarda un valor por componente, no algo compartido entre componentes. Para compartir datos entre varios componentes seguimos usando `useContext` (o pasando props).

- **"¿Qué pasa si cambio `.current` muchas veces seguidas? ¿Se pierde algún valor?"**
  No, `.current` funciona como cualquier propiedad de un objeto: el último valor asignado queda guardado. La única particularidad es que ese cambio no dispara un render — la próxima vez que el componente se vuelva a renderizar por otro motivo, ese valor va a estar actualizado.
