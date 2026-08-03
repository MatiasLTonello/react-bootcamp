# Pulido y entrega del proyecto — Presentation

## Slide 01 — Title Slide: Pulido y entrega del proyecto
**Content:**
- Módulo 09 — Proyecto Final: TODO List
- Lección 04 — Última lección del curso

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Marcar que es la última clase del bootcamp — hoy no se agrega funcionalidad, se pule y se entrega.
**Timing:** 2 min

---

## Slide 02 — Recap Slide: Lo que ya construyeron
**Content:**
- Agregar, completar, eliminar y filtrar tareas
- Persistencia en localStorage
- useRef y useMemo aplicados con criterio

**Visual note:** Captura de pantalla de la TODO List completa funcionando.
**Talking points:** Prácticamente todas las herramientas del curso trabajando juntas en un solo proyecto.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder revisar tu proyecto con criterio de buenas prácticas y completar la entrega final del proyecto."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Funciona vs. está bien hecho
**Content:**
- Nombres claros
- Sin código repetido
- Casos límite probados
- Historial de commits legible

**Visual note:** Dos columnas comparando "funciona" vs. "está bien hecho".
**Talking points:** Esta distinción es el eje de toda la lección.
**Timing:** 3 min

---

## Slide 05 — Content Slide: Revisar nombres
**Content:**
- ¿El nombre explica qué hace sin leer el código de adentro?
- Evitar `data`, `item`, `x` cuando hay un nombre más específico disponible

**Visual note:** Ejemplo de "antes / después" de un nombre de variable.
**Talking points:** Conectar con las buenas prácticas del Módulo 08.
**Timing:** 3 min

---

## Slide 06 — Content Slide: Código repetido
**Content:**
```tsx
// Antes: la misma lógica en dos lugares
const pendientes = tareas.filter(t => !t.completada).length;
const hayPendientes = tareas.some(t => !t.completada);

// Después: una sola fuente de verdad
const pendientes = tareas.filter(t => !t.completada).length;
const hayPendientes = pendientes > 0;
```

**Visual note:** Snippet de código con "antes/después".
**Talking points:** El criterio es lógica de negocio repetida, no coincidencia visual.
**Timing:** 4 min

---

## Slide 07 — Content Slide: Casos límite a probar
**Content:**
- Texto vacío o solo espacios
- Lista completamente vacía
- Filtro sin resultados
- Recarga de página

**Visual note:** Checklist visual.
**Talking points:** Probar esto antes de dar el proyecto por cerrado ahorra sorpresas después.
**Timing:** 3 min

---

## Slide 08 — Content Slide: Historial de commits y README
**Content:**
- Mensajes claros: `"feat: agregar filtros de tareas"` en vez de `"cambios"`
- `.gitignore` correcto (sin `node_modules/`)
- README breve: qué es, funcionalidades, cómo correrlo

**Visual note:** Ejemplo de README corto proyectado.
**Talking points:** El README es la carta de presentación del proyecto para cualquiera que lo abra por primera vez.
**Timing:** 4 min

---

## Slide 09 — Demo Slide: Revisión completa en vivo
**Content:**
1. Repasar nombres y justificar cada uno
2. Refactorizar un código repetido preparado de antemano
3. Probar los casos límite uno por uno
4. Escribir el README en vivo
5. Clonar el propio repo en carpeta nueva y correrlo desde cero
6. Commit final: "docs: agregar README y pulido final del proyecto"

**Visual note:** Editor + terminal + navegador, mostrando el clonado en limpio como prueba final.
**Talking points:** El momento de clonar en limpio es la prueba real de que la entrega está completa.
**Timing:** 15 min

---

## Slide 10 — Practice Slide: Ejercicio 1 — Mejorar nombres
**Content:**
- Fragmento de código con nombres confusos (`d`, `flag`, `datos2`)
- Proponé un nombre mejor para cada uno y justificá por qué

**Visual note:** Badge verde "Fijación".
**Timing:** 6 min

---

## Slide 11 — Practice Slide: Ejercicio 2 — README propio
**Content:**
- Escribí el README.md de tu propia TODO List
- Adaptalo a tus funcionalidades reales (incluidos desafíos opcionales resueltos)

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 12 — Practice Slide: Ejercicio 3 — Auditoría y pulido completo
**Content:**
- Checklist: nombres, repetición, casos límite, consola sin errores, commits, README
- Commit por cada corrección
- Clonar en carpeta nueva y verificar que corre

**Visual note:** Badge púrpura "Integración". Checklist completa visible en la slide.
**Talking points:** Circular ayudando con la verificación del clonado en limpio — suele revelar dependencias faltantes.
**Timing:** 30 min

---

## Slide 13 — Practice Slide: Desafío opcional — Mejora final a elección
**Content:**
- Visual, funcional o de accesibilidad — a elección
- Ejemplos: ordenar tareas, botón "eliminar completadas", navegación completa por teclado

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Es la oportunidad de dejar una marca personal en el TP antes de entregarlo.
**Timing:** 20 min (solo para quienes lleguen)

---

## Slide 14 — Summary Slide: Ideas clave
**Content:**
- "Funciona" y "está bien hecho" son cosas relacionadas pero distintas
- Nombres claros y sin repetición hacen el código más fácil de mantener
- Probar casos límite antes de entregar evita sorpresas
- Un buen historial de commits y un README cuentan la historia del proyecto
- Clonar en limpio es la prueba final de que la entrega está completa

**Visual note:** Ícono de check por bullet.
**Timing:** 2 min

---

## Slide 15 — What's Next Slide: Cierre del curso
**Content:**
- No hay próxima lección — este es el cierre del React Bootcamp
- De no saber qué era un componente, a entregar un proyecto propio completo

**Visual note:** Fondo primario, logo TELUS Digital grande, mensaje de cierre cálido.
**Talking points:** Felicitar al grupo explícitamente. Remarcar que lo que sigue depende de seguir practicando y construyendo, no de una lección más.
**Timing:** 3 min
