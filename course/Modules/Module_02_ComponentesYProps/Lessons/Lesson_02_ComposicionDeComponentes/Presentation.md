# Composición de componentes — Presentation

## Slide 01 — Title Slide: Composición de componentes
**Content:**
- Módulo 02 — Componentes y Props
- Lección 02

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Anticipar que hoy le ponemos nombre a algo que ya vienen haciendo hace rato sin darse cuenta.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Crear componentes que reciben props
- Tipar props con una interface de TypeScript
- Reutilizar un componente con datos distintos

**Visual note:** Ninguno.
**Talking points:** Conectar: hoy vamos a pasar de "pasar datos" a "pasar interfaz entera".
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder combinar componentes anidándolos y usar `children` para crear contenedores reutilizables."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Ya venís componiendo sin saberlo
**Content:**
```tsx
function App() {
  return (
    <div>
      <Encabezado />
      <TarjetaPerfil nombre="Valentina" ... />
      <Footer />
    </div>
  );
}
```
- Un componente puede usar otros componentes adentro de su JSX
- Esto forma un **árbol de componentes**

**Visual note:** Diagrama de árbol simple: App en la raíz, tres hijos debajo.
**Talking points:** Preguntar: "¿cuál es la raíz de este árbol? ¿cuáles son los hijos?"
**Timing:** 4 min

---

## Slide 05 — Content Slide: La prop especial children
**Content:**
```tsx
interface TarjetaProps {
  children: React.ReactNode;
}

function Tarjeta({ children }: TarjetaProps) {
  return <div className="tarjeta">{children}</div>;
}
```
```tsx
<Tarjeta>
  <h2>Título</h2>
  <p>Contenido...</p>
</Tarjeta>
```

**Visual note:** Resaltar visualmente qué parte del segundo bloque de código "es" el children.
**Talking points:** Remarcar: `children` es todo lo que va entre la etiqueta de apertura y cierre del componente.
**Timing:** 6 min

---

## Slide 06 — Content Slide: children + props normales
**Content:**
```tsx
interface TarjetaProps {
  titulo: string;
  children: React.ReactNode;
}
```
```tsx
<Tarjeta titulo="Sobre mí">
  <p>Texto libre acá adentro.</p>
</Tarjeta>
```
- Un componente puede combinar título fijo + contenido variable

**Visual note:** Ninguno.
**Talking points:** Ejemplo clave: `Tarjeta` no sabe qué hay adentro, solo le da estructura.
**Timing:** 4 min

---

## Slide 07 — Content Slide: ¿Por qué componer?
**Content:**
- Componentes más fáciles de entender (una responsabilidad clara cada uno)
- Reutilización real: un mismo contenedor sirve para cualquier contenido
- Cambios más simples: tocar una pieza no rompe las demás

**Visual note:** Ninguno.
**Talking points:** Contrastar con la alternativa: un `App` gigante con todo el JSX mezclado.
**Timing:** 3 min

---

## Slide 08 — Demo Slide: Armando un contenedor genérico
**Content:**
1. Crear `Tarjeta.tsx` con `titulo` y `children`
2. Usarla envolviendo texto simple, y envolviendo un `TarjetaProducto`
3. Dibujar el árbol de componentes resultante
4. Mostrar el error de olvidarse de tipar `children`
5. Armar una mini página: Encabezado + 2 Tarjeta + Footer

**Visual note:** Código de `Tarjeta.tsx` y `App.tsx`, más el diagrama de árbol.
**Talking points:** El paso 3 (dibujar el árbol) es clave para instalar la idea visualmente.
**Timing:** 12 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Recuadro con children
**Content:**
- Creá `Recuadro.tsx` con solo `children: React.ReactNode`
- Envolvé un párrafo de texto cualquiera

**Visual note:** Badge verde "Fijación".
**Talking points:** Circular verificando que tipeen `children` con `React.ReactNode`.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Contenedor con título
**Content:**
- Agregá `titulo: string` a tu contenedor
- Usalo dos veces con títulos y contenidos distintos

**Visual note:** Badge verde "Fijación".
**Talking points:** Ninguno adicional.
**Timing:** 8 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — Mini página compuesta
**Content:**
- Combiná Encabezado + 2 Tarjeta (con contenido distinto) + Footer
- Usá componentes de la lección anterior como contenido de las tarjetas

**Visual note:** Badge púrpura "Integración".
**Talking points:** Es el ejercicio principal del día — dar tiempo generoso.
**Timing:** 15 min

---

## Slide 12 — Practice Slide: Desafío opcional — Composición en varios niveles
**Content:**
- Creá `Boton.tsx` con `children` y `variante?: "primario" | "secundario"`
- Combinalo dentro de una Tarjeta junto a otro componente

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** Aclarar que el objetivo es ver composición en varios niveles al mismo tiempo.
**Timing:** 15 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- Componer es combinar componentes chicos para armar interfaces más grandes
- `children` contiene todo lo que va entre apertura y cierre de un componente
- Se puede combinar `children` con props normales
- Un buen contenedor no necesita saber qué contenido recibe
- Dividir en piezas chicas facilita lectura, reutilización y mantenimiento

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 14 — What's Next Slide: Próxima lección
**Content:**
- Lección 03 — Practicando props y composición
- Vamos a construir la base visual completa de la TODO List

**Visual note:** Logo/marca de cierre.
**Talking points:** Sin conceptos nuevos la próxima clase — es toda práctica integradora.
**Timing:** 1 min
