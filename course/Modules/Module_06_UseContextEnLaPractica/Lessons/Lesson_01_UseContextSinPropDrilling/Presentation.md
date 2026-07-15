# useContext: compartir estado sin prop drilling — Presentation

## Slide 01 — Title Slide: useContext: compartir estado sin prop drilling
**Content:**
- Módulo 06 — useContext en la Práctica
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anunciar que hoy resuelven el problema de prop drilling que quedó planteado (y sin resolver) en el módulo anterior.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que vimos con prop drilling
**Content:**
- Pasar props a través de componentes intermedios que no las usan
- El código se vuelve difícil de leer y de modificar
- Quedó el problema planteado, sin solución todavía

**Visual note:** Ícono de flecha/conexión atravesando varios cuadros ("componentes intermedios").
**Talking points:** Preguntar quién recuerda un ejemplo de prop drilling del módulo anterior antes de seguir.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder compartir estado entre componentes usando useContext, sin pasar una sola prop de más."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: La radio prendida en toda la casa
**Content:**
- Datos como "usuario" o "tema" los necesitan componentes en muchas partes de la app
- Pasarlos por props por cada nivel sería un infierno de mantenimiento
- Context = un "canal" al que cualquier componente adentro del árbol se puede suscribir

**Visual note:** Ilustración de una casa con radios en varias habitaciones, todas sintonizadas al mismo canal.
**Talking points:** Usar la analogía como ancla para toda la clase.
**Timing:** 3 min

---

## Slide 05 — Section Header Slide: Las tres piezas de useContext
**Content:**
- createContext → Provider → useContext

**Visual note:** Fondo primario, tres íconos en fila conectados por flechas.
**Talking points:** Anticipar que van a ver cada pieza con código, una por una.
**Timing:** 1 min

---

## Slide 06 — Content Slide: 1. createContext
**Content:**
- Crea el "canal" por donde va a viajar el dato
- Se le puede dar un tipo en TypeScript
- El valor inicial suele ser `undefined` (el real lo da el Provider)

**Visual note:** Snippet de `createContext<TemaContextType | undefined>(undefined)`.
**Talking points:** Aclarar que esto solo declara el contexto, todavía no lo usa nadie.
**Timing:** 3 min

---

## Slide 07 — Content Slide: 2. El Provider
**Content:**
- `<Contexto.Provider value={...}>` envuelve una parte del árbol
- Todo lo que está adentro puede acceder al valor
- Sin importar cuántos niveles de componentes haya en el medio

**Visual note:** Snippet de `<TemaContext.Provider value={{ tema, cambiarTema }}>`, con diagrama de árbol resaltando el subárbol cubierto.
**Talking points:** Remarcar: "todo lo que está adentro del Provider, sin excepción, tiene acceso."
**Timing:** 4 min

---

## Slide 08 — Content Slide: 3. useContext
**Content:**
- Cualquier componente hijo puede leer el valor directamente
- No recibe el dato como prop — lo "saca del aire"
- Chequeo de `undefined` como red de seguridad

**Visual note:** Snippet de `BotonTema` usando `useContext(TemaContext)`.
**Talking points:** Señalar que `BotonTema` podría estar 10 niveles más abajo y funcionaría igual.
**Timing:** 4 min

---

## Slide 09 — Content Slide: Encapsular en un hook propio
**Content:**
- Patrón común: `useTema()` que envuelve `useContext` + el chequeo
- Evita repetir el `if (!contexto)` en cada componente
- Adelanto de lo que van a formalizar como custom hooks en el próximo módulo

**Visual note:** Snippet de `useTema()`.
**Talking points:** No profundizar en "qué es un custom hook" — solo señalar el patrón como algo útil ya.
**Timing:** 3 min

---

## Slide 10 — Demo Slide: De prop drilling a Context
**Content:**
1. Mostrar `UsuarioContext` con prop drilling en `Pagina` → `Sidebar` → `TarjetaPerfil`
2. Refactorizar con `createContext` + `Provider`
3. Sacar las props de `Pagina` y `Sidebar`
4. Agregar botón "Cerrar sesión" que actualiza el estado vía contexto

**Visual note:** Snippet completo de `UsuarioContext.tsx`, `App.tsx` y `TarjetaPerfil.tsx`.
**Talking points:** Correr la app antes y después del refactor para que se vea que el comportamiento no cambia, solo la organización del código.
**Timing:** 10 min

---

## Slide 11 — Practice Slide: Ejercicio 1 — Tu primer contexto
**Content:**
- Completar un `ContadorContext` a medio hacer
- `BotonIncrementar`, 3 niveles debajo de `App`, debe leer y actualizar el contador sin props

**Visual note:** Badge verde "Fijación". Referencia al starter code.
**Talking points:** Recorrer y verificar que nadie deje props "de paso" en los componentes intermedios.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 2 — Tema claro/oscuro
**Content:**
- Crear `TemaContext` con `tema` y `cambiarTema`
- `Header` cambia el tema, `Cuerpo` lo aplica como clase CSS

**Visual note:** Badge verde "Fijación".
**Talking points:** Sugerir crear el hook `useTema()` desde el principio, no como paso final.
**Timing:** 10 min

---

## Slide 13 — Practice Slide: Ejercicio 3 — Refactor del carrito
**Content:**
- Mini-app de carrito con prop drilling real de 4 niveles
- Crear `CarritoContext` y eliminar las props de paso
- Agregar botón que también escribe en el contexto

**Visual note:** Badge púrpura "Integración". Starter code de la mini-app de carrito.
**Talking points:** Insistir en el orden: primero el contexto y el Provider, después sacar props de a un componente por vez.
**Timing:** 15 min

---

## Slide 14 — Practice Slide: Desafío opcional — Dos contextos
**Content:**
- Sumar un `UsuarioContext` al ejercicio del carrito
- `IconoCarrito` combina datos de ambos contextos en un mismo mensaje

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que es para quienes ya terminaron el Ejercicio 3.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 15 — Summary Slide: Ideas clave
**Content:**
- Prop drilling = props que pasan por componentes que no las usan
- Context resuelve esto: createContext → Provider → useContext
- Un contexto puede compartir datos y también funciones que actualizan estado
- Conviene encapsular useContext en un hook propio
- Context no reemplaza useState — resuelve cómo distribuirlo, no dónde vive

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 16 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — useContext aplicado a la TODO List
- Vamos a resolver el prop drilling real de nuestro propio TP

**Visual note:** Logo/marca de cierre.
**Talking points:** Anticipar que van a tocar directamente el código del TP final, no solo ejemplos sueltos.
**Timing:** 1 min
