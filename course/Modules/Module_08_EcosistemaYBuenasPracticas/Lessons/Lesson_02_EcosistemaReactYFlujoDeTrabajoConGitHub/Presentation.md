# Ecosistema React y Flujo de Trabajo con GitHub — Presentation

## Slide 01 — Title Slide: Ecosistema React y Flujo de Trabajo con GitHub
**Content:**
- Módulo 08 — Ecosistema y Buenas Prácticas
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Aclarar que las librerías del ecosistema se mencionan solo como referencia, no se van a usar en el proyecto final.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos la clase pasada
**Content:**
- Estructura de carpetas simple: `components/`, `hooks/`, `context/`
- Nombres claros para componentes, funciones, variables y props
- Cómo leer un error de React sin pánico

**Visual note:** Ninguno.
**Talking points:** Conectar: hoy el foco pasa de "cómo se ve el código adentro del proyecto" a "qué hay más allá de nuestro proyecto" y "cómo lo compartimos".
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder nombrar herramientas del ecosistema de React y trabajar tu TODO List con ramas, commits claros y Pull Requests."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Section Header Slide: Ecosistema de React
**Content:**
- Lo que no vamos a construir nosotros mismos

**Visual note:** Fondo primario, ícono de piezas conectadas.
**Talking points:** Transición hacia el primer bloque.
**Timing:** 1 min

---

## Slide 05 — Content Slide: React Router
**Content:**
- Sirve para tener varias "páginas" dentro de una misma app, sin recargar el navegador
- Ejemplo: vista de "Tareas" y vista de "Perfil"
- No lo usamos en este curso — nuestra TODO List tiene una sola vista

**Visual note:** Diagrama simple de dos "pantallas" conectadas por una flecha con el logo de React Router.
**Talking points:** Es la librería que más van a escuchar mencionar apenas terminen este curso.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Estado global y datos remotos
**Content:**
- Redux / Zustand: para estado compartido en apps muy grandes (nosotros ya resolvimos esto con `useContext`)
- React Query: para pedir y sincronizar datos de un servidor (nuestra app no tiene backend real)

**Visual note:** Dos columnas cortas, una por herramienta, con un ícono cada una.
**Talking points:** Remarcar que `useContext` alcanza perfectamente para el tamaño de nuestro proyecto — estas librerías resuelven problemas de escala mayor.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Librerías de componentes UI
**Content:**
- Material UI, Chakra UI, y similares: botones, modales y formularios ya armados con estilo
- Nosotros seguimos escribiendo nuestro propio CSS

**Visual note:** Captura de ejemplo de un botón/modal armado con una de estas librerías.
**Talking points:** Frase de cierre del bloque: "no hace falta usar nada de esto hoy — alcanza con reconocerlo cuando lo escuchen."
**Timing:** 3 min

---

## Slide 08 — Section Header Slide: Flujo de trabajo con GitHub
**Content:**
- Ramas, commits y Pull Requests

**Visual note:** Fondo primario, ícono de rama de git grande.
**Talking points:** Transición hacia el segundo bloque, el más práctico de la lección.
**Timing:** 1 min

---

## Slide 09 — Content Slide: Commits chicos y claros
**Content:**
- Un commit = un paso concreto, no "todos los cambios del día"
- El mensaje responde: "¿qué logré con este cambio?"
- Ejemplos: "agrega componente Tarea", "corrige bug de key en la lista"

**Visual note:** Ejemplo de un mal mensaje de commit vs. uno bueno, lado a lado.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 10 — Content Slide: Ramas simples
**Content:**
- Una rama = copia paralela del proyecto para probar sin romper `main`
- `git checkout -b nombre-de-la-rama`
- Trabajar, commitear, subir, y abrir un Pull Request hacia `main`

**Visual note:** Diagrama de `main` con una rama que se abre, avanza, y vuelve a unirse.
**Talking points:** Aclarar que este flujo sirve incluso trabajando solos, no solo en equipo.
**Timing:** 4 min

---

## Slide 11 — Content Slide: Pull Request y merge
**Content:**
- El PR muestra el diff (los cambios) antes de unirlos a `main`
- Revisarlo (uno mismo, un compañero o el docente) antes de hacer merge
- Ventaja: `main` siempre queda funcionando

**Visual note:** Captura de un Pull Request de GitHub con el diff visible.
**Talking points:** Este es exactamente el flujo que van a usar durante todo el Módulo 09.
**Timing:** 3 min

---

## Slide 12 — Demo Slide: Rama, commits y PR en vivo
**Content:**
1. Crear rama `agregar-contador-pendientes`
2. Agregar la funcionalidad con 2-3 commits chicos y descriptivos
3. Subir la rama, abrir el PR, revisar el diff y hacer merge

**Visual note:** Terminal y GitHub visibles en pantalla compartida.
**Talking points:** Señalar cómo el historial de commits cuenta la historia del cambio.
**Timing:** 10 min

---

## Slide 13 — Practice Slide: Ejercicio 1 — Nombrar el ecosistema
**Content:**
- 6 situaciones para emparejar con la librería correcta
- React Router, Redux/Zustand, React Query, librerías de UI

**Visual note:** Badge verde "Fijación".
**Talking points:** No hace falta usar ninguna librería — solo reconocerla.
**Timing:** 6 min

---

## Slide 14 — Practice Slide: Ejercicio 2 — Buenos mensajes de commit
**Content:**
- 5 diffs de código sin mensaje
- Escribir un mensaje claro para cada uno, que diga qué se logró

**Visual note:** Badge verde "Fijación".
**Talking points:** Al cierre, comparar algunas respuestas en grupo.
**Timing:** 8 min

---

## Slide 15 — Practice Slide: Ejercicio 3 — Rama, commits y PR en tu proyecto
**Content:**
- Crear una rama para una funcionalidad chica en tu TODO List
- Al menos 2 commits claros, subir la rama, abrir PR, hacer merge

**Visual note:** Badge púrpura "Integración".
**Talking points:** Pista: usar `git push -u origin nombre-de-la-rama` la primera vez que se sube una rama nueva.
**Timing:** 15 min

---

## Slide 16 — Practice Slide: Desafío opcional — Resolver un conflicto
**Content:**
- Repositorio de práctica con dos ramas que chocan en la misma línea
- Mergear, ver el conflicto, entenderlo y resolverlo

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que ver un conflicto no es un error propio — es parte normal de trabajar con ramas.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 17 — Summary Slide: Ideas clave
**Content:**
- React resuelve componentes y estado; el ecosistema resuelve el resto (routing, estado global, datos remotos, UI)
- React Router, Redux/Zustand, React Query y librerías de UI: reconocerlas, no usarlas hoy
- Un buen commit es chico y su mensaje dice qué se logró
- Ramas + Pull Requests permiten probar cosas sin miedo a romper `main`
- Este flujo se usa desde ahora en todo el proyecto final

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 18 — What's Next Slide: Próximo módulo
**Content:**
- Módulo 09 — Proyecto Final: TODO List
- Integración de todo lo aprendido, con ramas y PRs para cada avance

**Visual note:** Logo/marca de cierre.
**Talking points:** De acá en adelante, cada avance del proyecto se trabaja en su propia rama con su propio Pull Request.
**Timing:** 1 min
