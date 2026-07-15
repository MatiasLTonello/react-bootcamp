# useMemo: evitando cálculos innecesarios

**Módulo:** Módulo 07 — Custom Hooks, useRef y useMemo
**Lección:** 03
**Objetivo de aprendizaje:** Poder identificar un cálculo costoso que se repite sin necesidad en cada render, y usar `useMemo` para evitarlo.

---

## Repaso

En la lección anterior vieron `useRef`, que sirve para guardar valores o acceder al DOM sin disparar un nuevo render. Hoy vamos a ver `useMemo`, otro hook chico que tiene un objetivo distinto pero relacionado: evitar que React repita un cálculo que ya hizo antes, cuando no hace falta volver a hacerlo. Con esto cerramos el trío de herramientas de este módulo: custom hooks para reutilizar lógica, `useRef` para recordar sin re-renderizar, y `useMemo` para no recalcular de más.

## Introducción

Pensá en la TODO List con un buscador: a medida que el usuario escribe en el campo de búsqueda, filtrás la lista completa de tareas para mostrar solo las que coinciden con el texto. Ese filtrado —recorrer el array completo y comparar cada tarea— se ejecuta **en cada render** del componente, aunque cambie cualquier otra cosa (por ejemplo, si el componente también tiene un estado para mostrar/ocultar un menú, cada vez que se abre o cierra ese menú, se vuelve a filtrar toda la lista de tareas, aunque el texto de búsqueda no haya cambiado).

Con listas chicas esto no se nota. Pero es un desperdicio: estamos repitiendo un trabajo que ya habíamos hecho, con exactamente los mismos datos de entrada, solo porque el componente se volvió a renderizar por otro motivo. `useMemo` nos permite decirle a React: "este cálculo solo necesita repetirse si cambian estas cosas puntuales — si no cambiaron, reusá el resultado que ya calculaste". Al terminar esta lección vas a poder aplicar `useMemo` para evitar este tipo de recálculo innecesario.

## Explicación guiada

### El problema en código

```tsx
function ListaDeTareas({ tareas, texto }: { tareas: Tarea[]; texto: string }) {
  const [menuAbierto, setMenuAbierto] = useState(false);

  const tareasFiltradas = tareas.filter((tarea) =>
    tarea.titulo.toLowerCase().includes(texto.toLowerCase())
  );

  return (
    <div>
      <button onClick={() => setMenuAbierto(!menuAbierto)}>Menú</button>
      {menuAbierto && <p>Acá va el contenido del menú.</p>}
      <ul>
        {tareasFiltradas.map((tarea) => (
          <li key={tarea.id}>{tarea.titulo}</li>
        ))}
      </ul>
    </div>
  );
}
```

Cada vez que se abre o cierra el menú, cambia `menuAbierto`, el componente se vuelve a renderizar, y la línea `tareas.filter(...)` se vuelve a ejecutar **de nuevo**, aunque `tareas` y `texto` sigan siendo exactamente los mismos. Con 10 tareas no se nota. Con 10.000, sí.

### La solución: `useMemo`

```tsx
import { useMemo, useState } from "react";

function ListaDeTareas({ tareas, texto }: { tareas: Tarea[]; texto: string }) {
  const [menuAbierto, setMenuAbierto] = useState(false);

  const tareasFiltradas = useMemo(() => {
    return tareas.filter((tarea) =>
      tarea.titulo.toLowerCase().includes(texto.toLowerCase())
    );
  }, [tareas, texto]);

  return (
    <div>
      <button onClick={() => setMenuAbierto(!menuAbierto)}>Menú</button>
      {menuAbierto && <p>Acá va el contenido del menú.</p>}
      <ul>
        {tareasFiltradas.map((tarea) => (
          <li key={tarea.id}>{tarea.titulo}</li>
        ))}
      </ul>
    </div>
  );
}
```

`useMemo` recibe dos cosas: una función que calcula el valor (acá, el filtrado), y un array de dependencias (acá, `[tareas, texto]`). React ejecuta esa función la primera vez, guarda el resultado, y en los renders siguientes **compara** las dependencias con las del render anterior. Si `tareas` y `texto` no cambiaron, React directamente devuelve el resultado guardado, sin volver a ejecutar el filtrado. Si alguna dependencia cambió, sí vuelve a calcularlo.

Fijate el parecido con `useEffect`, que ya conocen: los dos reciben una función y un array de dependencias. La diferencia es el propósito: `useEffect` ejecuta una acción (un efecto secundario) cuando cambian las dependencias; `useMemo` **calcula y devuelve un valor**, para usarlo directamente en el render.

### ¿Cuándo conviene usar `useMemo`?

`useMemo` no es gratis: React también tiene que hacer el trabajo de comparar las dependencias en cada render. Por eso, no conviene envolver **todos** los cálculos del componente en `useMemo` — solo tiene sentido cuando:

- El cálculo es realmente costoso (filtrar, ordenar o transformar listas grandes; operaciones matemáticas repetidas muchas veces).
- El componente se re-renderiza seguido por motivos que no tienen que ver con ese cálculo (como el ejemplo del menú).

Para cálculos simples y rápidos (sumar dos números, formatear un string corto), el costo de comparar dependencias puede ser mayor que el costo de simplemente recalcular — en esos casos, no hace falta `useMemo`. En este curso, la idea es que sepan **reconocer el patrón** y aplicarlo en casos claros, no que memoricen reglas estrictas de optimización.

## Demo en vivo

El docente va a partir del componente `ListaDeTareas` sin `useMemo` (con el filtrado directo) y va a:

1. Agregar un `console.log("Filtrando tareas...")` dentro del `.filter()`, y un botón que solo cambie un estado sin relación (`menuAbierto`).
2. Mostrar en la consola cómo, cada vez que se abre o cierra el menú, aparece el log de "Filtrando tareas..." — aunque la lista y el texto de búsqueda no cambiaron.
3. Envolver el filtrado en `useMemo`, con `[tareas, texto]` como dependencias.
4. Repetir la acción de abrir/cerrar el menú y mostrar que el log **ya no aparece** — el filtrado no se vuelve a ejecutar porque las dependencias no cambiaron.
5. Cambiar el texto de búsqueda y mostrar que ahí sí vuelve a aparecer el log, porque `texto` cambió — cerrando la idea de que `useMemo` no evita el cálculo para siempre, solo cuando no hace falta repetirlo.

## Práctica guiada y ejercicios

**Ejercicio 1 — Memoizar un cálculo simple (fijación)**

Starter code:

```tsx
function ResumenTareas({ tareas }: { tareas: Tarea[] }) {
  const [tema, setTema] = useState<"claro" | "oscuro">("claro");

  const pendientes = tareas.filter((t) => !t.completada).length;

  return (
    <div>
      <button onClick={() => setTema(tema === "claro" ? "oscuro" : "claro")}>
        Cambiar tema
      </button>
      <p>Tareas pendientes: {pendientes}</p>
    </div>
  );
}
```

Consigna: agregá un `console.log("Calculando pendientes...")` dentro del cálculo de `pendientes`, comprobá que se ejecuta cada vez que se cambia de tema (aunque `tareas` no cambió), y después envolvé el cálculo en `useMemo` con la dependencia correcta para que eso deje de pasar.

**Ejercicio 2 — Filtrando una lista de productos (fijación)**

Consigna: dado un array de productos (`{ id, nombre, categoria, precio }[]`) y un estado `categoriaSeleccionada`, escribí un `useMemo` que devuelva solo los productos de esa categoría. Agregá también un estado no relacionado (por ejemplo, un contador de "favoritos vistos") para comprobar, con un `console.log`, que el filtrado no se repite cuando cambia ese estado no relacionado.

**Ejercicio 3 — Búsqueda y orden combinados en la TODO List (integración)**

Consigna: en tu TODO List, combiná un campo de búsqueda por texto con un `useMemo` que devuelva la lista de tareas filtrada por ese texto **y** ordenada (por ejemplo, primero las pendientes y después las completadas). Asegurate de incluir todas las dependencias necesarias (`tareas`, `texto de búsqueda`, y cualquier otro estado que afecte el resultado, como un criterio de orden si lo agregás).
*Pista:* si el resultado no se actualiza cuando debería, revisá primero si te faltó agregar alguna dependencia al array de `useMemo`.

**Desafío opcional — Comparando con y sin useMemo**

Consigna: escribí una función deliberadamente costosa (por ejemplo, calcular si un número es primo probando todos los divisores, para un número grande, o calcular el término N de Fibonacci de forma recursiva sin memoización interna) y usala dentro de un componente con y sin `useMemo`, midiendo con `console.time` / `console.timeEnd` cuánto tarda cada render. Compará los tiempos y anotá en qué momento la diferencia se hace notoria.

## Resumen

- `useMemo(funcion, dependencias)` guarda el resultado de un cálculo y solo lo vuelve a ejecutar si cambian las dependencias.
- Es útil para cálculos costosos que, sin esto, se repetirían en cada render aunque los datos de entrada no hayan cambiado.
- Se parece a `useEffect` en la forma (función + array de dependencias), pero su propósito es distinto: `useMemo` calcula y devuelve un valor para usar en el render, no ejecuta un efecto secundario.
- No hace falta usarlo en todos los cálculos — solo tiene sentido cuando el cálculo es pesado y el componente se re-renderiza seguido por otros motivos.
- El objetivo de esta primera aproximación es reconocer el patrón y saber cuándo puede ayudar, no dominar optimización de performance en profundidad.

## Qué sigue

Con esto cerramos el Módulo 07 y las herramientas nuevas del curso: custom hooks, useRef y useMemo, sumadas a todo lo que ya sabían hacer con useState, useEffect y useContext. En el próximo módulo — **Ecosistema y Buenas Prácticas** — vamos a dar un paso atrás para mirar el panorama general: qué otras librerías existen en el ecosistema de React, y qué buenas prácticas conviene aplicar de acá en adelante para mantener el código de la TODO List prolijo, camino a la entrega final.
