# Pulido y entrega del proyecto

**Módulo:** Módulo 09 — Proyecto Final: TODO List
**Lección:** 04
**Objetivo de aprendizaje:** Poder revisar el propio proyecto con criterio de buenas prácticas (nombres, estructura, código repetido), corregir lo encontrado, y completar la entrega final del TP a través de GitHub con un historial de commits claro.

---

## Repaso

En las últimas dos lecciones construyeron una TODO List que agrega, completa, elimina y filtra tareas, y que además las persiste en `localStorage` para que no se pierdan al recargar. Usaron contexto, custom hooks, formularios controlados, `useEffect`, `useRef` y `useMemo` — prácticamente todas las herramientas del curso, trabajando juntas en un solo proyecto. Hoy no vamos a sumar funcionalidad nueva. Vamos a hacer algo distinto, y en cierto modo más importante: revisar con ojo crítico lo que ya construyeron, dejarlo prolijo, y entregarlo.

## Introducción

Cualquiera que programó algo alguna vez sabe que "que funcione" y "que esté bien hecho" no son exactamente lo mismo. Un código puede andar perfecto y, aun así, tener nombres confusos, partes repetidas que deberían estar en un solo lugar, o una estructura de carpetas que a otra persona (o a ustedes mismos, dentro de un mes) le costaría entender.

Esta última lección del curso es sobre eso: revisar, pulir y entregar. Es la misma tarea que hace cualquier desarrollador antes de mostrar su trabajo a otra persona, y es una habilidad tan importante como escribir el código en primer lugar. Al terminar hoy, no solo van a tener una TODO List que funciona — van a tener un proyecto del que puedan estar orgullosos de mostrar, con un repositorio de GitHub que cuenta la historia clara de cómo lo construyeron.

## Explicación guiada

### Revisar nombres

Un buen nombre de variable, función o componente explica qué hace sin necesidad de leer su código por dentro. Repasemos algunos criterios del Módulo 08 aplicados a nuestro proyecto:

- ¿`agregarTarea`, `alternarCompletada` y `eliminarTarea` describen claramente lo que hacen? Sí — son verbos que dicen la acción.
- ¿Hay alguna variable con nombre genérico como `data`, `item` o `x` que debería tener un nombre más específico (`tarea`, `tareasFiltradas`)?
- ¿Los archivos y carpetas (`components/`, `context/`, `types/`) siguen representando bien lo que contienen, ahora que el proyecto está completo?

### Buscar código repetido

Un problema común en un proyecto que creció en varias lecciones es que aparezca lógica repetida en más de un lugar. Por ejemplo, si en dos componentes distintos escribieron la misma condición para calcular si una tarea está pendiente, ese es un buen candidato a extraer en una función compartida o directamente calcularlo una sola vez en el contexto y pasarlo ya resuelto.

```tsx
// Antes: la misma condición repetida en dos componentes
const pendientes = tareas.filter((t) => !t.completada).length; // en ContadorPendientes
const hayPendientes = tareas.some((t) => !t.completada);        // en otro componente

// Después: una sola fuente de verdad en el contexto
const pendientes = tareas.filter((t) => !t.completada).length;
const hayPendientes = pendientes > 0;
```

No hace falta perseguir cada línea parecida — el criterio es: si dos partes del código repiten la **misma lógica de negocio** (no solo una coincidencia visual), conviene unificarlas en un solo lugar.

### Revisar el manejo de errores y casos límite

Antes de dar por cerrado el proyecto, conviene probar deliberadamente los casos límite:
- ¿Qué pasa si agrego una tarea con el texto vacío o con solo espacios? (Ya lo resolvieron en la Lección 02, pero vale la pena volver a probarlo.)
- ¿Qué pasa si elimino todas las tareas? ¿Aparece el mensaje de lista vacía?
- ¿Qué pasa si recargo la página con el filtro en "completadas" y no hay ninguna tarea completada?
- ¿El proyecto muestra algún error en la consola del navegador que no debería estar ahí?

### Revisar el historial de commits

Un buen historial de commits en GitHub cuenta la historia de cómo se construyó el proyecto, con mensajes claros que describen qué cambió y por qué. Antes de la entrega final, revisen:

- ¿Los mensajes de commit describen la funcionalidad agregada (`"feat: agregar filtros de tareas"`) en vez de ser genéricos (`"cambios"`, `"arreglos"`)?
- ¿Hay algún archivo que no debería estar en el repositorio, como `node_modules/` (debería estar en `.gitignore`)?
- ¿El README del proyecto (si lo tienen) explica brevemente qué es el proyecto y cómo correrlo?

Si no tienen un `README.md`, este es el momento de escribir uno breve:

```md
# TODO List — Proyecto Final

TODO List construida con React, TypeScript y Vite como proyecto final del React Bootcamp.

## Funcionalidades
- Agregar, completar y eliminar tareas
- Filtrar por todas / pendientes / completadas
- Persistencia en localStorage

## Cómo correrlo
1. `npm install`
2. `npm run dev`
```

### Preparar la entrega

La entrega final consiste en tener el repositorio de GitHub actualizado, con:
- El código completo y funcionando (probado una última vez desde cero: clonar el repo en una carpeta nueva, correr `npm install` y `npm run dev`, para asegurarse de que no falta nada).
- Un historial de commits claro.
- Un `README.md` breve.
- Opcionalmente, el link al repositorio compartido con el docente o publicado según indique la organización del curso.

## Demo en vivo

El docente hace, en vivo, una revisión completa de un proyecto de referencia (puede ser el que se fue armando en las demos anteriores):

1. Repasar los nombres de variables y componentes, señalando en voz alta el razonamiento detrás de cada nombre ("¿por qué `tareasFiltradas` y no simplemente `filtradas`?").
2. Buscar y mostrar un ejemplo de código repetido a propósito (preparado de antemano) y refactorizarlo en vivo hacia una sola fuente de verdad.
3. Probar los casos límite uno por uno frente al grupo: texto vacío, lista vacía, filtro sin resultados, recarga de página.
4. Escribir el `README.md` del proyecto en vivo.
5. Clonar el propio repositorio en una carpeta nueva y correrlo desde cero, para demostrar que "funciona en cualquier máquina", no solo en la del docente.
6. Cerrar con el commit final: `"docs: agregar README y pulido final del proyecto"`.

## Práctica guiada y ejercicios

**Ejercicio 1 — Encontrar tres nombres mejorables (fijación)**
Se les da un fragmento de código con nombres de variables deliberadamente confusos (`d`, `flag`, `datos2`). Tienen que proponer un nombre mejor para cada uno y justificar por qué.

**Ejercicio 2 — Escribir el README del propio proyecto (fijación)**
Usando la plantilla de la Explicación guiada como base, cada alumno escribe el `README.md` de su propia TODO List, adaptándolo a las funcionalidades reales que implementaron (incluyendo, si corresponde, el desafío opcional de editar tareas o el contador por filtro).

**Ejercicio 3 — Auditoría y pulido completo del proyecto propio (integración)**
Cada alumno revisa su propio proyecto siguiendo una checklist:
- [ ] Todos los nombres de variables, funciones y componentes son claros.
- [ ] No hay código repetido evidente (misma lógica en más de un lugar).
- [ ] Se probaron los casos límite (texto vacío, lista vacía, filtro sin resultados, recarga de página).
- [ ] No hay errores en la consola del navegador.
- [ ] El historial de commits tiene mensajes claros.
- [ ] Existe un `README.md` que explica el proyecto.

Por cada ítem que encuentren para corregir, deben hacer el cambio y un commit describiéndolo. Al final, deben clonar su propio repositorio en una carpeta nueva y verificar que corre sin pasos adicionales no documentados.

*Pista:* si algo no corre después de clonar en limpio, generalmente es porque falta algo en el `.gitignore` mal configurado o una dependencia que no quedó registrada en `package.json`.

**Desafío opcional — Mejora final a elección**
Elijan una mejora que quieran sumarle a su proyecto antes de la entrega final: puede ser visual (estilos con CSS), funcional (por ejemplo, ordenar las tareas por estado, o un botón de "eliminar todas las completadas"), o de accesibilidad (por ejemplo, que el formulario se pueda usar completo con el teclado). No hay una única respuesta correcta — es la oportunidad de dejar una marca personal en el TP final.

## Resumen

- Que un proyecto "funcione" y que esté "bien hecho" son cosas relacionadas pero distintas — revisar nombres, código repetido y casos límite es parte del trabajo, no un extra.
- Un buen historial de commits en GitHub cuenta la historia de cómo se construyó el proyecto, con mensajes claros y específicos.
- Un `README.md` breve permite que cualquier persona entienda qué es el proyecto y cómo correrlo, sin tener que preguntarle al autor.
- Probar los casos límite (vacío, sin resultados, recarga de página) antes de dar algo por terminado evita sorpresas al momento de mostrarlo.
- Clonar el propio repositorio en una carpeta nueva y correrlo desde cero es la forma más confiable de verificar que la entrega está realmente completa.

## Qué sigue

Acá termina el recorrido del React Bootcamp. Empezaron preguntándose qué problema resolvía React frente a manipular el DOM a mano, y hoy terminan con una aplicación propia, completa, construida con componentes, estado, contexto, hooks y buenas prácticas, versionada en su propio repositorio de GitHub. Ese salto — de no saber qué era un componente a poder planificar, construir y entregar un proyecto real de punta a punta — es el verdadero objetivo de este curso, mucho más que memorizar sintaxis.

Lo que sigue después de hoy ya no depende de una lección más: depende de seguir practicando, de animarse a romper cosas y arreglarlas, de leer código de otras personas y de seguir construyendo. Ya tienen la base y, más importante todavía, ya demostraron que pueden aprender una herramienta nueva desde cero y llegar a construir algo real con ella. Eso no se olvida, y es exactamente lo que van a necesitar para lo que decidan aprender después de React. Felicitaciones por haber llegado hasta acá.
