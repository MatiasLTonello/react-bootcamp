# Props: pasando datos a un componente — Presentation

## Slide 01 — Title Slide: Props: pasando datos a un componente
**Content:**
- Módulo 02 — Componentes y Props
- Lección 01

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Retomar la `TarjetaPerfil` de la clase pasada y adelantar que hoy la vamos a hacer reutilizable de verdad.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Crear un componente funcional que devuelve JSX
- Combinar JavaScript y marcado con `{ }`
- Usar `className`, fragmentos y reglas básicas de JSX

**Visual note:** Ninguno.
**Talking points:** Recordar el problema con el que cerramos la clase pasada: `TarjetaPerfil` funciona, pero solo sirve para una persona.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder crear componentes que reciben datos desde afuera mediante props, tipadas con TypeScript."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: El molde y el relleno
**Content:**
- Un componente es como un molde: la forma es siempre igual, el relleno puede cambiar
- Hasta ahora, el relleno estaba "pegado" adentro del componente
- Las props son la forma de pasar el relleno desde afuera

**Visual note:** Ilustración de un molde de alfajores con distintos rellenos entrando desde afuera.
**Talking points:** Usar esta analogía durante toda la clase — va a ser el ancla mental del día.
**Timing:** 3 min

---

## Slide 05 — Content Slide: Un componente es una función, las props son sus argumentos
**Content:**
```tsx
function Saludo(props) {
  return <h1>Hola, {props.nombre}!</h1>;
}

<Saludo nombre="Valentina" />
<Saludo nombre="Tomás" />
```
- Cada uso de `<Saludo />` puede tener un valor distinto

**Visual note:** Código a la derecha, texto explicativo a la izquierda.
**Talking points:** Remarcar que `props` es simplemente un objeto, como cualquier objeto que ya vieron en JS.
**Timing:** 4 min

---

## Slide 06 — Content Slide: Destructuring de props
**Content:**
```tsx
function Saludo({ nombre }) {
  return <h1>Hola, {nombre}!</h1>;
}
```
- Misma idea, forma más corta y más clara
- Es la forma que vamos a usar de acá en adelante

**Visual note:** Ninguno.
**Talking points:** Preguntar si recuerdan destructuring de objetos en JS puro — conectar con eso directamente.
**Timing:** 3 min

---

## Slide 07 — Content Slide: Tipando props con TypeScript
**Content:**
```tsx
interface SaludoProps {
  nombre: string;
}

function Saludo({ nombre }: SaludoProps) {
  return <h1>Hola, {nombre}!</h1>;
}
```
- Si pasamos `nombre={42}`, TypeScript avisa antes de correr la app

**Visual note:** Resaltar en el código la interface y la anotación `: SaludoProps`.
**Talking points:** Esta es la primera vez que TypeScript "hace algo" útil de verdad para ellos — remarcarlo.
**Timing:** 5 min

---

## Slide 08 — Content Slide: Props opcionales y otros tipos
**Content:**
```tsx
interface TarjetaProductoProps {
  nombre: string;
  precio: number;
  enOferta?: boolean;
}
```
- Las props pueden ser string, number, boolean, objetos o funciones
- `?` marca una prop como opcional

**Visual note:** Ninguno.
**Talking points:** Aclarar que el uso de `enOferta` con `&&` se retoma recién en el próximo módulo — no frenar ahí.
**Timing:** 3 min

---

## Slide 09 — Content Slide: Las props no se modifican
**Content:**
- Las props viajan en un solo sentido: de afuera hacia adentro
- Un componente no debería "editar" sus propias props
- Este flujo de una sola dirección es central en React

**Visual note:** Diagrama de flecha de un solo sentido, de un componente padre hacia un componente hijo.
**Talking points:** Adelantar (sin resolver) que esta idea se vuelve más importante cuando aparezca el estado, en el próximo módulo.
**Timing:** 3 min

---

## Slide 10 — Demo Slide: Haciendo reutilizable a TarjetaPerfil
**Content:**
1. Ver la versión actual de `TarjetaPerfil` con datos fijos
2. Refactorizarla para recibir `nombre`, `descripcion`, `imagenUrl` como props
3. Usarla dos veces en `App.tsx` con datos distintos
4. Provocar un error de tipos a propósito y ver cómo lo marca TypeScript
5. Agregar una prop opcional `esFavorito?: boolean`

**Visual note:** Código de `TarjetaPerfil.tsx` y `App.tsx` lado a lado.
**Talking points:** Detenerse especialmente en el paso 4 — es el momento clave de la clase.
**Timing:** 10 min

---

## Slide 11 — Practice Slide: Ejercicio 1 — Saludo con props
**Content:**
- Creá `Saludo.tsx` con prop `nombre: string`
- Usalo tres veces con tres nombres distintos

**Visual note:** Badge verde "Fijación".
**Talking points:** Circular verificando que todos definan la interface antes de la función.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Ejercicio 2 — TarjetaProducto
**Content:**
- Creá `TarjetaProducto.tsx` con `nombre: string`, `precio: number`, `stock: number`
- Usalo con al menos dos productos distintos

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que `precio` y `stock` se tipan como `number`, no `string`.
**Timing:** 10 min

---

## Slide 13 — Practice Slide: Ejercicio 3 — Refactorizando TarjetaPerfil
**Content:**
- Convertí tu `TarjetaPerfil` del Módulo 01 para que reciba props
- Usala al menos tres veces con datos distintos

**Visual note:** Badge púrpura "Integración".
**Talking points:** Es el ejercicio más importante del día — dar tiempo suficiente antes de pasar al desafío.
**Timing:** 15 min

---

## Slide 14 — Practice Slide: Desafío opcional — Prop opcional y prop objeto
**Content:**
- Agregá `enOferta?: boolean` a `TarjetaProducto`
- Creá una versión que reciba un objeto `producto` en vez de props sueltas

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que comparar `producto.nombre` vs `nombre` suelto es el objetivo de aprendizaje del desafío.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 15 — Summary Slide: Ideas clave
**Content:**
- Las props pasan datos a un componente desde afuera
- Se leen con destructuring: `{ prop1, prop2 }`
- Se tipan con una `interface` de TypeScript
- Pueden ser opcionales (`?`) y de cualquier tipo
- Las props no se modifican — viajan en un solo sentido

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 16 — What's Next Slide: Próxima lección
**Content:**
- Lección 02 — Composición de componentes
- Vamos a aprender a anidar componentes y a usar `children`

**Visual note:** Logo/marca de cierre.
**Talking points:** Adelantar que props + composición van a ser la base de la TODO List visual en la Lección 03.
**Timing:** 1 min
