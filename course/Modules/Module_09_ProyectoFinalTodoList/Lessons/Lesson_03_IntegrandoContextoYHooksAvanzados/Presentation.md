# Integrando contexto y hooks avanzados — Presentation

## Slide 01 — Title Slide: Integrando contexto y hooks avanzados
**Content:**
- Módulo 09 — Proyecto Final: TODO List
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Hoy la TODO List se acerca a sentirse una app real: filtros y persistencia.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya funciona
**Content:**
- Agregar, completar y eliminar tareas, todo integrado
- Estado central en el contexto, expuesto con `useTareas`
- Contador que se recalcula solo

**Visual note:** Captura de pantalla de la TODO List funcionando de la lección anterior.
**Talking points:** Sobre esta base sólida vamos a sumar funcionalidad, no a rehacer nada.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder filtrar tareas, persistirlas en localStorage, y usar useRef/useMemo donde realmente resuelven algo."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Section Header Slide: Filtrando tareas
**Content:**
- Todas / Pendientes / Completadas

**Visual note:** Fondo primario, ícono de embudo/filtro.
**Talking points:** El filtro es estado — y hay que decidir dónde vive, igual que en la Lección 01.
**Timing:** 1 min

---

## Slide 05 — Content Slide: Filtro en el contexto
**Content:**
```tsx
const [filtro, cambiarFiltro] = useState<Filtro>("todas");

const tareasFiltradas = tareas.filter(t => {
  if (filtro === "pendientes") return !t.completada;
  if (filtro === "completadas") return t.completada;
  return true;
});
```

**Visual note:** Snippet de código grande.
**Talking points:** `ListaDeTareas` usa `tareasFiltradas`; `Contador` sigue usando `tareas` completo.
**Timing:** 5 min

---

## Slide 06 — Section Header Slide: Persistiendo con localStorage
**Content:**
- Que las tareas no se pierdan al recargar

**Visual note:** Fondo primario, ícono de disco/guardado.
**Talking points:** Conectar con useEffect del Módulo 05 — el "mundo exterior" ahora es localStorage.
**Timing:** 1 min

---

## Slide 07 — Content Slide: Leer y guardar
**Content:**
```tsx
const [tareas, setTareas] = useState<Tarea[]>(() => {
  const guardadas = localStorage.getItem("tareas");
  return guardadas ? JSON.parse(guardadas) : [];
});

useEffect(() => {
  localStorage.setItem("tareas", JSON.stringify(tareas));
}, [tareas]);
```

**Visual note:** Snippet de código grande, resaltando la función de inicialización de useState y el array de dependencias.
**Talking points:** La función de inicialización evita leer localStorage en cada render.
**Timing:** 6 min

---

## Slide 08 — Content Slide: useRef en un caso real
**Content:**
```tsx
const inputRef = useRef<HTMLInputElement>(null);
// ...
inputRef.current?.focus();
```
- Sirve para interactuar con el DOM directamente
- No es para guardar datos que afectan lo que se ve en pantalla

**Visual note:** Diagrama simple mostrando el foco volviendo al input después de agregar.
**Talking points:** Diferenciar claramente useRef de useState — cuándo corresponde cada uno.
**Timing:** 4 min

---

## Slide 09 — Content Slide: useMemo con honestidad
**Content:**
```tsx
const tareasFiltradas = useMemo(() => {
  return tareas.filter(/* ... */);
}, [tareas, filtro]);
```
- Evita recalcular en renders que no dependen de `tareas` ni `filtro`
- En una lista chica, el impacto real es mínimo — se usa para practicar el patrón con criterio

**Visual note:** Ninguno.
**Talking points:** Ser honestos: no todo uso de useMemo es indispensable, pero hay que saber cuándo aplicarlo bien.
**Timing:** 4 min

---

## Slide 10 — Demo Slide: Sumando las tres piezas en vivo
**Content:**
1. Filtro en el contexto + componente `FiltrosTareas`
2. `<select>` de prioridad en `FormularioTarea`
3. Persistencia con localStorage, probar con F5 y ver DevTools
4. useRef para volver el foco al input
5. useMemo en el filtrado, con explicación honesta del impacto
6. Commit: "feat: agregar filtros, selección de prioridad, persistencia y mejoras con useRef/useMemo"

**Visual note:** Editor + navegador + DevTools abiertas mostrando localStorage.
**Talking points:** El momento de recargar la página (F5) y ver que las tareas persisten suele generar buena reacción — dejarlo respirar.
**Timing:** 18 min

---

## Slide 11 — Practice Slide: Ejercicio 1 — Filtro de completadas
**Content:**
- Completá la rama de "completadas" en la función de filtrado

**Visual note:** Badge verde "Fijación".
**Timing:** 6 min

---

## Slide 12 — Practice Slide: Ejercicio 2 — Persistencia
**Content:**
- Agregá el useEffect que guarda las tareas en localStorage
- La lectura inicial ya está armada en el starter code

**Visual note:** Badge verde "Fijación".
**Timing:** 8 min

---

## Slide 13 — Practice Slide: Ejercicio 3 — Integración completa
**Content:**
- Sumá filtro, persistencia y useRef a tu propio proyecto
- Verificá que conviven sin romper nada existente
- Commit cuando funcione

**Visual note:** Badge púrpura "Integración".
**Timing:** 25 min

---

## Slide 14 — Practice Slide: Desafío opcional — Contador por filtro
**Content:**
- Mostrar cuántas tareas hay en cada categoría junto al botón de filtro
- Calcular con useMemo

**Visual note:** Badge con borde punteado "Desafío opcional".
**Timing:** 12 min (solo para quienes lleguen)

---

## Slide 15 — Summary Slide: Ideas clave
**Content:**
- El filtro vive en el contexto cuando varios componentes lo necesitan
- useEffect con [tareas] sincroniza automáticamente con localStorage
- Inicializar useState con una función evita lecturas innecesarias
- useRef es para el DOM; useMemo es para evitar recálculos costosos, con criterio
- No toda optimización es indispensable — aplicar cada hook donde realmente resuelve algo

**Visual note:** Ícono de check por bullet.
**Timing:** 3 min

---

## Slide 16 — What's Next Slide: Próxima lección
**Content:**
- Lección 04 — Pulido y entrega del proyecto
- Última lección de todo el curso

**Visual note:** Logo/marca de cierre.
**Talking points:** La app ya funciona completa — ahora toca dejarla prolija y entregarla.
**Timing:** 1 min
