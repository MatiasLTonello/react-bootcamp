# Define Scope — Draft

## In Scope
1. **Fundamentos de React**: qué problema resuelve, JSX, creación de proyecto con Vite, estructura básica de un proyecto React.
2. **Componentes y props**: componentes funcionales, composición, paso de datos entre componentes, comunicación y prop drilling.
3. **Estado e interactividad**: useState, manejo de eventos, renderizado condicional y de listas.
4. **Formularios**: inputs simples y manejo de formularios controlados.
5. **Hooks intermedios**: useEffect y useContext aplicados a casos concretos del TP, más una primera aproximación práctica a custom hooks, useRef y useMemo.
6. **TypeScript liviano**: tipado básico en componentes, props, eventos y estado.
7. **Flujo de trabajo**: uso básico de GitHub para versionar el proyecto, buenas prácticas iniciales (estructura de carpetas, nombres claros, lectura de errores comunes).
8. **Proyecto integrador**: desarrollo progresivo de una TODO List como TP final que integra todo lo anterior.

## Out of Scope
- React avanzado y arquitectura profesional: patrones avanzados, optimización profunda, arquitectura escalable, compound components, render props, higher-order components o patrones complejos de composición.
- TypeScript avanzado: generics avanzados, utility types, inferencia compleja, configuración avanzada, patrones de tipado sofisticados o diseño de tipos reutilizables.
- Testing automatizado: unit tests, integration tests, testing de componentes, React Testing Library, Jest, Vitest o estrategias de testing.
- Routing avanzado o aplicaciones multipágina complejas: React Router puede mencionarse solo como referencia, no será eje del curso.
- Manejo de estado global avanzado: Redux, MobX, React Query u otras librerías de estado o data fetching. **Excepción (2026-08-12, decisión del usuario):** Zustand se incorporó al Módulo 06 como alternativa liviana a `useContext` — se enseña `create()`, `set` y selectors a nivel introductorio, no el resto del ecosistema de Zustand (middlewares avanzados, slices complejos, etc.).
- Backend y bases de datos: creación de APIs, autenticación real, persistencia en base de datos, servidores, despliegue backend.
- Styling avanzado: frameworks como Tailwind, CSS-in-JS, design systems, animaciones complejas o librerías visuales avanzadas.
- Performance avanzada: memoización profunda, profiling, lazy loading, code splitting, optimización de renders o métricas de rendimiento.
- Deploy profesional: pipelines, CI/CD, hosting avanzado o configuración de infraestructura.
- Librerías complejas del ecosistema React: se podrán mostrar referencias o ejemplos livianos, pero no se enseñarán en profundidad.

## Prerequisites

**HTML:**
- Entender la estructura básica de un documento HTML.
- Usar etiquetas comunes: headings, párrafos, listas, links, imágenes, formularios e inputs.
- Comprender la idea de estructura semántica básica.

**CSS:**
- Aplicar estilos con selectores, clases e ids.
- Manejar propiedades básicas de color, tamaño, espaciado, bordes y tipografía.
- Entender box model, display, flexbox básico y responsive simple.
- Poder maquetar una interfaz sencilla.

**GitHub:**
- Crear o usar un repositorio.
- Subir cambios básicos.
- Entender el flujo mínimo de guardar avances del proyecto y compartir código.
- No hace falta dominio avanzado de Git ni branching complejo.

**JavaScript (base):**
- Variables, tipos de datos y operadores.
- Condicionales: if/else, switch.
- Bucles: for, while, for...of.
- Funciones y arrow functions.
- Arrays y métodos como map, filter, forEach.
- Objetos, destructuring y spread.
- Manipulación básica del DOM: seleccionar elementos, modificar contenido y clases.
- Eventos y addEventListener.
- Formularios simples y validación básica.
- JSON, localStorage y persistencia simple.
- Debugging básico con console.log y lectura de errores.

**JavaScript avanzado (dos semanas adicionales previas a este curso):**
- Asincronía, fetch API, promesas y async/await.
- Consumo de APIs y manejo de datos.
- Organización de código y resolución de ejercicios/proyectos simples.

**Nota:** No se espera dominio profesional ni memoria perfecta de todos los conceptos — solo familiaridad suficiente para conectar con React. El curso debe reforzar lo necesario cuando aparezca, especialmente arrays, objetos, funciones, eventos, estado mental de UI y asincronía básica.
