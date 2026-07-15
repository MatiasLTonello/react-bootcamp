# useMemo: evitando cálculos innecesarios — Teacher Guide

## Lesson Summary
Esta lección cierra el Módulo 07 con `useMemo`, presentado como una herramienta puntual —no como una práctica a aplicar siempre— para evitar recalcular cosas costosas cuando el componente se re-renderiza por motivos que no tienen que ver con esos datos. El eje pedagógico es el mismo de toda la lección: mostrar el problema con evidencia concreta (un `console.log` que se dispara de más) antes de introducir la solución. Es intencionalmente liviana en profundidad: no se espera que los alumnos midan performance real ni entiendan a fondo el algoritmo de comparación de dependencias de React — alcanza con que reconozcan el patrón "función + array de dependencias que evita recalcular" y sepan aplicarlo en casos claros como el de la TODO List.

## Common Mistakes

- **Usar useMemo para todo, "porque parece buena práctica".** Es un error común después de ver la herramienta por primera vez. Reforzar la Slide 07: solo tiene sentido para cálculos costosos con re-renders frecuentes por otros motivos; para cálculos triviales, no aporta nada y agrega complejidad de más.
- **Olvidar alguna dependencia en el array.** Si falta una dependencia que sí afecta el resultado, el valor memoizado queda "desactualizado" y no refleja los datos reales — un bug silencioso y difícil de detectar a simple vista. Insistir en revisar el array de dependencias como primer paso de debugging.
- **Confundir useMemo con useEffect por la similitud de forma.** Remarcar la diferencia de propósito: useEffect ejecuta una acción (efecto secundario), useMemo calcula y devuelve un valor que se usa directamente en el render.
- **Esperar ver una diferencia de performance notoria en el Ejercicio 1 o 2.** Con listas chicas, la diferencia real de tiempo es imperceptible — el aprendizaje pasa por el `console.log` mostrando cuántas veces se ejecuta el cálculo, no por sentir la app "más rápida".
- **En el desafío opcional, medir mal los tiempos** (por ejemplo, comparando el primer render, que siempre calcula, contra un render posterior sin cambios). Aclarar que la comparación interesante es "recalcula de más" vs. "reutiliza el resultado guardado", no "primera vez" vs. "segunda vez".

## Facilitation Tips

- Arrancar siempre por la evidencia del recálculo innecesario (consola con el log) antes de mostrar la solución — es el mismo patrón pedagógico usado en toda la lección y en el resto del curso.
- Bajar explícitamente la ansiedad de optimización: decir en voz alta que esto NO es "todo componente necesita useMemo", sino una herramienta para casos puntuales y detectables.
- Usar el paralelismo con useEffect como andamiaje: "misma forma que ya conocen (función + dependencias), pero un propósito distinto: acá no hacemos algo, calculamos algo".
- En el Ejercicio 3, si el grupo ya tiene bastante avanzada su TODO List, dejar que trabajen sobre su propio código en vez de una versión simplificada — reduce la sensación de "ejercicio de juguete" y conecta directamente con el TP.
- Evitar la tentación de explicar en profundidad el algoritmo de comparación de dependencias de React (comparación superficial, por referencia) — no es necesario para el nivel de esta lección y puede generar más confusión que claridad.

## Differentiation

**Alumnos que van más rápido:**
- Ofrecer el desafío opcional (medición con console.time) apenas terminan el Ejercicio 3.
- Proponerles aplicar useMemo a un segundo cálculo dentro de la misma TODO List (por ejemplo, contar cuántas tareas hay por categoría, si tienen esa función) para practicar identificar más de un candidato a memoizar.

**Alumnos que se traban:**
- Si cuesta ver el problema, hacer que agreguen el `console.log` ellos mismos antes de tocar nada más, y contar en voz alta cuántas veces aparece al interactuar con el componente — la evidencia numérica suele destrabar la comprensión.
- Para el Ejercicio 2, si se traban con las dependencias, sugerir hacer una lista en papel de "qué variables usa esta función de cálculo" antes de escribir el array.
- Si el desafío opcional resulta demasiado (recursión de Fibonacci, medición de tiempos), dejarlo directamente para después de la clase como práctica extra, sin presión de completarlo en el momento.

## Materials Needed

- [ ] Código starter de `ListaDeTareas` sin useMemo para la demo.
- [ ] Código starter de `ResumenTareas` para el Ejercicio 1.
- [ ] Array de productos de ejemplo (`{ id, nombre, categoria, precio }[]`) para el Ejercicio 2.
- [ ] Acceso al código propio de la TODO List de cada alumno para el Ejercicio 3.
- [ ] Slides de la lección (`Presentation.md`) proyectadas.
- [ ] Navegador con la consola de desarrollador abierta y visible durante la demo.

## Q&A Prep

- **"¿useMemo hace que mi app sea más rápida en general?"**
  No de forma automática. Solo evita repetir un cálculo puntual cuando las dependencias no cambiaron. Si se usa en cálculos que ya son rápidos, el efecto en la velocidad general es prácticamente nulo — o incluso puede agregar un costo mínimo extra por la comparación de dependencias.

- **"¿Tengo que usar useMemo para todos los .filter() o .map() que uso?"**
  No. Solo tiene sentido cuando el cálculo es costoso (listas grandes, operaciones repetidas) y el componente se re-renderiza seguido por otros motivos. Para la mayoría de los `.map()` que renderizan listas cortas, no hace falta.

- **"¿Qué pasa si me olvido de poner una dependencia en el array?"**
  El valor memoizado puede quedar desactualizado: React va a seguir devolviendo el resultado viejo aunque uno de los datos que usa el cálculo haya cambiado. Es un bug silencioso — por eso conviene, ante cualquier comportamiento raro, revisar primero si el array de dependencias está completo.

- **"¿useMemo y useCallback son lo mismo?"**
  Son parecidos en forma, pero no vamos a ver `useCallback` en este curso — no es necesario para el nivel del bootcamp. Si más adelante siguen estudiando React por su cuenta, lo van a encontrar como una herramienta hermana de `useMemo`, pensada específicamente para memoizar funciones en vez de valores.
