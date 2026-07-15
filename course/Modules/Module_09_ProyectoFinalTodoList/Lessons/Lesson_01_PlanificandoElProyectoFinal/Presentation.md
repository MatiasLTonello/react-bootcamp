# Planificando el proyecto final — Presentation

## Slide 01 — Title Slide: Planificando el proyecto final
**Content:**
- Módulo 09 — Proyecto Final: TODO List
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Marcar el quiebre: arranca el TP final de verdad. Aclarar que hoy hay poco código — el foco es pensar antes de construir.
**Timing:** 2 min

---

## Slide 02 — Recap Slide: Todo lo que ya tienen en la mochila
**Content:**
- Componentes, props, estado, eventos, listas condicionales (Módulos 02-03)
- Formularios controlados, useEffect, prop drilling, useContext (Módulos 04-06)
- Custom hooks, useRef, useMemo, buenas prácticas y GitHub (Módulos 07-08)

**Visual note:** Ícono de "mochila" o de piezas acumulándose.
**Talking points:** Cada pieza se practicó por separado — hoy empieza el momento de unirlas todas en un solo proyecto real.
**Timing:** 3 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder definir los requisitos de tu TODO List, diseñar su árbol de componentes completo, y tener el repositorio listo para empezar a construir."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Los 7 requisitos de la TODO List final
**Content:**
- Agregar tarea, completar/descompletar, eliminar
- Contador de pendientes, mensaje de lista vacía
- Filtrar por todas / pendientes / completadas
- Persistencia en `localStorage`

**Visual note:** Lista numerada, cada ítem con un ícono de check.
**Talking points:** Señalar que cada requisito ya lo trabajaron por separado en algún módulo anterior — hoy no hay nada 100% nuevo en concepto.
**Timing:** 4 min

---

## Slide 05 — Section Header Slide: Diseñando el árbol de componentes
**Content:**
- De los requisitos a las piezas de la interfaz

**Visual note:** Fondo primario, ícono de árbol o diagrama de jerarquía.
**Talking points:** Recordar la pregunta guía: ¿qué partes se repiten, o tienen lógica propia?
**Timing:** 1 min

---

## Slide 06 — Content Slide: El árbol propuesto
**Content:**
```
App
└── TareasProvider
    └── PaginaTodoList
        ├── ContadorPendientes
        ├── FormularioNuevaTarea
        ├── Filtros
        └── ListaTareas
            └── Tarea
```

**Visual note:** Diagrama de árbol full-width, cada nodo como una caja.
**Talking points:** Aclarar que no es el único árbol válido — lo importante es la responsabilidad clara de cada pieza.
**Timing:** 5 min

---

## Slide 07 — Content Slide: ¿Dónde vive cada estado?
**Content:**
- Lista de tareas → contexto (`TareasProvider`), la necesitan varios componentes lejanos
- Texto del input mientras se escribe → estado local de `FormularioNuevaTarea`
- Filtro seleccionado → local o en contexto, según qué componente lo necesite

**Visual note:** Tabla de dos columnas: "Estado" / "Dónde vive y por qué".
**Talking points:** Es la misma pregunta del Módulo 06 sobre contexto — ahora la tienen que responder solos.
**Timing:** 4 min

---

## Slide 08 — Content Slide: Los tipos en TypeScript
**Content:**
```ts
interface Tarea {
  id: string;
  texto: string;
  completada: boolean;
}

type Filtro = "todas" | "pendientes" | "completadas";
```

**Visual note:** Snippet de código grande, sintaxis resaltada.
**Talking points:** Definir los tipos antes de programar componentes evita ambigüedad en las props más adelante.
**Timing:** 3 min

---

## Slide 09 — Demo Slide: Arrancando el proyecto real
**Content:**
1. Crear proyecto con Vite + React + TS
2. Armar carpetas `components/`, `context/`, `types/` con esqueletos vacíos
3. Anidar todo en `App.tsx` según el árbol
4. Crear repo en GitHub y hacer el primer commit

**Visual note:** Terminal + explorador de archivos proyectado, mostrando la estructura final de carpetas.
**Talking points:** Remarcar que el objetivo de hoy es tener "casillas vacías" bien organizadas, no lógica funcionando.
**Timing:** 12 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Requisito → componente
**Content:**
- Lista de 7 requisitos, desordenada
- Para cada uno, escribí qué componente es el principal responsable

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que puede haber más de un componente involucrado, pero pedir que elijan el "principal".
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — Tipos en TypeScript
**Content:**
- Completar la interfaz `Tarea` (falta el campo `completada`)
- Escribir el tipo `Filtro` con sus tres valores posibles

**Visual note:** Badge verde "Fijación". Starter code visible.
**Talking points:** Recordar la sintaxis de union types vista en TypeScript liviano.
**Timing:** 6 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Tu propio árbol y repo
**Content:**
- Crear estructura de carpetas y esqueletos de componentes
- Anidar todo en `App.tsx`
- Crear repo en GitHub y hacer el primer commit

**Visual note:** Badge púrpura "Integración".
**Talking points:** Circular ayudando con la creación del repo en GitHub — suele ser donde más se traban por permisos o nombres.
**Timing:** 20 min

---

## Slide 13 — Practice Slide: Desafío opcional — Auditar la prioridad de punta a punta
**Content:**
- La prioridad (alta/media/baja) ya existe desde los Módulos 03 y 04 — no es un requisito nuevo
- Sin programar: ¿el contexto la guarda? ¿el formulario la captura? ¿`Tarea` la muestra? ¿sobrevive a `localStorage`?

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Es un ejercicio de diseño, no de código — sirve para anticipar dónde un campo existente se podría "perder" al integrar todas las piezas.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- Planificar antes de programar ahorra tiempo y confusión después
- Un buen árbol de componentes separa responsabilidades con claridad
- La pregunta "¿local o contexto?" ahora la responden ustedes, sin ayuda
- Definir tipos de TypeScript antes de programar aclara las props desde el arranque
- El repo con estructura inicial y primer commit ya es parte del trabajo del TP

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 15 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Construyendo el núcleo de la TODO List
- Vamos a programar agregar, completar y eliminar tareas de punta a punta

**Visual note:** Logo/marca de cierre.
**Talking points:** El árbol y los tipos de hoy son el mapa que van a seguir el resto del proyecto.
**Timing:** 1 min
