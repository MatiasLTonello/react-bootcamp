# Ecosistema React y Flujo de Trabajo con GitHub

**Módulo:** Módulo 08 — Ecosistema y Buenas Prácticas
**Lección:** 02
**Objetivo de aprendizaje:** Poder nombrar y describir para qué sirven algunas librerías conocidas del ecosistema React (sin usarlas en profundidad), y aplicar un flujo de trabajo simple con GitHub —ramas, commits claros y pull requests— sobre el proyecto de la TODO List.

---

## Repaso

En la lección anterior trabajamos criterio: cómo organizar carpetas, cómo nombrar componentes y variables, y cómo leer errores de React sin pánico. Esas prácticas hacen que el código, adentro de nuestro proyecto, se entienda solo. Hoy damos un paso más: por un lado, vamos a asomarnos —sin profundizar— a algunas herramientas que la comunidad de React construyó para resolver problemas que nosotros no vamos a resolver a mano (como navegar entre pantallas). Por otro lado, vamos a consolidar cómo guardamos y compartimos ese código prolijo usando GitHub, algo que van a usar todos los días durante el desarrollo del proyecto final.

## Introducción

Hasta ahora, todo lo que construimos en este curso —componentes, estado, efectos, contexto— lo escribimos nosotros mismos, entendiendo cada pieza. Eso está buenísimo para aprender, pero en el mundo real, nadie arranca un proyecto de React resolviendo todo desde cero: la comunidad ya construyó librerías para problemas comunes (navegar entre pantallas, manejar formularios grandes, pedir datos a un servidor), y una parte importante de ser un buen desarrollador es saber qué existe, aunque no lo usemos hoy.

Al mismo tiempo, ningún proyecto real —ni siquiera uno chico como nuestra TODO List— se construye en una sola sesión sin guardar avances. Ya usaron GitHub para guardar cambios básicos; hoy vamos a llevar ese flujo un poco más allá, con ramas simples y mensajes de commit que cuenten una historia clara de cómo fue creciendo el proyecto. Al terminar esta lección vas a poder nombrar herramientas del ecosistema de React cuando las escuches (sin necesitar usarlas todavía) y vas a poder trabajar en tu TODO List usando ramas y commits prolijos, tal como lo vas a hacer durante todo el Módulo 09.

## Explicación guiada

### Un vistazo liviano al ecosistema de React

React, por sí solo, resuelve la parte de "construir interfaces con componentes y estado". Pero no resuelve todo: para otras necesidades comunes, la comunidad construyó librerías que se combinan con React. No vamos a usar ninguna de estas en profundidad en este curso —alcanza con reconocerlas—:

- **React Router**: la librería más usada para tener varias "páginas" o vistas dentro de una misma aplicación de React (por ejemplo, una vista de "Tareas" y otra de "Perfil"), sin recargar el navegador. Nuestra TODO List va a tener una sola vista, así que no la vamos a necesitar, pero es la primera librería que se suele aprender después de los fundamentos.
- **Librerías de manejo de estado global** (como Redux o Zustand): pensadas para aplicaciones grandes, donde `useContext` empieza a quedarse corto por la cantidad de datos compartidos entre muchísimos componentes. Nosotros ya resolvimos el problema de "compartir estado sin prop drilling" con `useContext` (Módulo 06), que alcanza perfectamente para el tamaño de nuestro proyecto.
- **Librerías de manejo de datos remotos** (como React Query): pensadas para pedir, cachear y sincronizar datos que vienen de un servidor (por ejemplo, tareas guardadas en una base de datos). Como nuestra TODO List guarda los datos en el propio navegador (o en memoria), no las vamos a necesitar, pero es bueno saber que existen para el día que trabajen con un backend real.
- **Librerías de componentes de interfaz** (como Material UI o Chakra UI): ofrecen componentes visuales ya armados (botones, modales, formularios con estilo) para no tener que diseñar todo desde cero. Nosotros seguimos escribiendo nuestros propios estilos con CSS, pero en un trabajo profesional es común apoyarse en alguna de estas.

La idea de esta sección no es que memoricen nombres, sino que la próxima vez que escuchen "che, ¿usaron React Router?" en algún video o tutorial, entiendan de qué están hablando y para qué serviría, sin sentir que se están perdiendo de algo que "deberían" saber usar ya.

### Flujo de trabajo con GitHub: consolidando lo que ya usan

Ya usaron GitHub para subir cambios básicos de proyectos anteriores. Para el proyecto final, vamos a afianzar un flujo un poco más ordenado, pensado para que cualquiera (incluido el docente, al revisar) pueda seguir la historia del proyecto con solo mirar los commits:

**1. Commits chicos y con mensajes claros.** En vez de un commit gigante que dice "cambios" al final del día, conviene hacer commits chicos que representen un paso concreto: "agrega componente Tarea", "corrige bug de key en la lista", "agrega estilos al formulario". Un buen mensaje de commit responde a la pregunta "¿qué logré con este cambio?", no "¿qué archivos toqué?".

**2. Ramas simples para trabajar sin miedo a romper lo que ya funciona.** Una rama (`branch`) es una "copia paralela" del proyecto donde podemos probar cosas nuevas sin tocar la versión que ya funciona (generalmente en la rama `main`). El flujo que vamos a usar es:
   - Crear una rama nueva para cada funcionalidad: `git checkout -b agregar-filtro-tareas`.
   - Trabajar y hacer commits en esa rama.
   - Cuando la funcionalidad está lista y probada, subirla a GitHub y abrir un **Pull Request** (PR) hacia `main`.
   - Revisar el PR (uno mismo, un compañero, o el docente) y hacer **merge** hacia `main` cuando está todo bien.

**3. Por qué conviene este flujo incluso trabajando solos.** Aunque estén trabajando individualmente en su TODO List, este flujo tiene ventajas concretas: si algo sale mal en una rama nueva, `main` sigue intacto y funcionando; el historial de commits queda como una bitácora clara de cómo fue creciendo el proyecto; y es exactamente el flujo que se usa en equipos de trabajo reales, así que practicarlo ahora ahorra un salto grande después.

## Demo en vivo

El docente trabaja sobre el repositorio de una TODO List de ejemplo (ya con algo de historial previo) y hace lo siguiente, compartiendo pantalla con la terminal y GitHub visibles:

1. Muestra el estado actual del repositorio en `main`, funcionando.
2. Crea una rama nueva: `git checkout -b agregar-contador-pendientes`.
3. Agrega una funcionalidad chica (un contador de tareas pendientes) y hace 2 o 3 commits chicos con mensajes descriptivos, mostrando cómo cada uno representa un paso concreto (por ejemplo: "agrega lógica de conteo de pendientes", "muestra el contador en el header").
4. Sube la rama a GitHub (`git push`) y abre un Pull Request desde la interfaz web, mostrando cómo se ve el diff (los cambios) del PR.
5. Simula una revisión rápida del PR (leyendo el diff en voz alta) y hace el merge hacia `main`.
6. Cierra mostrando cómo `main` ahora tiene la nueva funcionalidad, y el historial de commits cuenta una historia clara de lo que pasó.

## Práctica guiada y ejercicios

**Ejercicio 1 — Nombrar el ecosistema (fijación)**
Se entrega una lista de 6 situaciones (por ejemplo: "necesito que mi app tenga una página de Login y otra de Perfil sin recargar el navegador", "necesito pedir datos de tareas guardadas en un servidor y mantenerlos actualizados", "necesito botones y modales con estilo ya armado"). Los alumnos tienen que emparejar cada situación con el nombre de la librería del ecosistema que la resolvería (React Router, React Query, una librería de componentes UI, etc.), usando lo visto en la explicación guiada.

**Ejercicio 2 — Escribir buenos mensajes de commit (fijación)**
Se entrega una lista de 5 diffs de código (cambios chicos, ya hechos) sin mensaje de commit. Los alumnos tienen que escribir, para cada uno, un mensaje de commit claro que describa qué se logró con ese cambio (no qué archivos se tocaron). Se comparan en grupo algunas respuestas al final para discutir qué hace que un mensaje sea más claro que otro.

**Ejercicio 3 — Rama, commits y Pull Request en tu propio proyecto (integración)**
Sobre su propio repositorio de la TODO List (o un proyecto de práctica provisto), los alumnos tienen que:
- Crear una rama nueva con un nombre descriptivo para una funcionalidad chica (por ejemplo, agregar un mensaje de "no hay tareas" cuando la lista está vacía).
- Implementar la funcionalidad haciendo al menos 2 commits con mensajes claros.
- Subir la rama a GitHub y abrir un Pull Request hacia `main`.
- Hacer merge del PR una vez que confirman que funciona.

*Pista:* si `git push` da un error porque la rama no existe en GitHub todavía, usar `git push -u origin nombre-de-la-rama` la primera vez.

**Desafío opcional — Resolver un conflicto simple**
Se entrega un repositorio de práctica con dos ramas que modifican la misma línea de un mismo archivo de formas distintas. Los alumnos tienen que intentar mergear una rama sobre la otra, ver el conflicto que aparece marcado en el archivo, entender por qué ocurrió, y resolverlo eligiendo (o combinando) el contenido correcto antes de completar el merge.

## Resumen

- React resuelve componentes y estado; el resto de las necesidades comunes (routing, estado global muy grande, datos remotos, componentes de UI ya armados) las resuelven librerías del ecosistema, que hoy solo reconocemos por nombre.
- React Router, Redux/Zustand, React Query y las librerías de componentes UI no son parte del alcance práctico de este curso, pero vale la pena saber para qué sirve cada una.
- Un buen commit es chico y su mensaje describe qué se logró, no qué archivos se tocaron.
- El flujo de rama → commits → Pull Request → merge permite trabajar sin miedo a romper lo que ya funciona, incluso trabajando solos.
- Este es exactamente el flujo de trabajo que vamos a usar durante todo el desarrollo del proyecto final.

## Qué sigue

Con esto cerramos el Módulo 08. En el **Módulo 09 — Proyecto Final: TODO List** vamos a integrar absolutamente todo lo aprendido —componentes, estado, eventos, listas, formularios, useEffect, useContext, custom hooks, useRef, useMemo— más los criterios de orden, nombres y el flujo de GitHub que vimos en este módulo, para construir, pulir y entregar la TODO List completa. Cada avance del proyecto final se va a trabajar, de acá en adelante, en su propia rama con su propio Pull Request.
