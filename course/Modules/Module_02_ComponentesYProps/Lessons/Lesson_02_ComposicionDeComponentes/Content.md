# Composición de componentes

**Módulo:** Módulo 02 — Componentes y Props
**Lección:** 02
**Objetivo de aprendizaje:** Poder combinar componentes anidándolos unos dentro de otros y usar la prop especial `children` para crear componentes contenedores reutilizables.

---

## Repaso

La clase pasada aprendimos a pasarle datos a un componente mediante props, tipadas con una interface de TypeScript. Ya podés tomar un componente como `TarjetaPerfil` y reutilizarlo con datos distintos cada vez que lo usás. Hoy damos un paso más: en vez de solo pasar datos sueltos (strings, números, booleanos), vamos a aprender a pasarle a un componente **otro pedazo de interfaz entero**, y a combinar varios componentes entre sí para armar pantallas más complejas.

## Introducción

Fijate que ya venís haciendo composición sin llamarla así: cuando usás `<TarjetaPerfil />` adentro de `App.tsx`, estás combinando dos componentes. Hoy le ponemos nombre a esa idea y la llevamos más lejos.

Pensá en cualquier página que uses todos los días: tiene un encabezado, un contenido principal, tal vez una barra lateral, un pie de página. Cada una de esas partes podría ser un componente, y la página completa es, ni más ni menos, la combinación de todos ellos. A esa forma de construir interfaces —combinando piezas chicas para armar piezas más grandes— se la llama **composición**. Al terminar esta lección vas a poder armar una página compuesta por varios componentes, y vas a conocer una herramienta clave para hacer componentes contenedores flexibles: la prop `children`.

## Explicación guiada

### Componer es anidar componentes

Ya lo veníamos haciendo: un componente puede usar otros componentes adentro de su JSX, igual que una etiqueta HTML puede contener otras etiquetas.

```tsx
function App() {
  return (
    <div>
      <Encabezado />
      <TarjetaPerfil nombre="Valentina" descripcion="Le gusta el básquet" />
      <Footer />
    </div>
  );
}
```

Cuando hacemos esto, estamos armando un **árbol de componentes**: `App` es la raíz, y `Encabezado`, `TarjetaPerfil` y `Footer` son sus "hijos". Cada uno de esos hijos puede, a su vez, tener sus propios hijos adentro. Pensar la interfaz como un árbol de piezas chicas, en vez de como una pantalla gigante, es lo que nos permite mantener el código organizado a medida que la app crece.

### La prop especial `children`

Hay casos en los que un componente no sabe de antemano qué va a tener adentro — solo sabe que va a envolver "algo". Por ejemplo, pensá en una tarjeta genérica que le pone un borde y un título a cualquier contenido, sin importar cuál sea ese contenido.

Para esto, React tiene una prop especial llamada `children`, que contiene automáticamente todo lo que escribimos **entre** la etiqueta de apertura y la de cierre de un componente:

```tsx
interface TarjetaProps {
  children: React.ReactNode;
}

function Tarjeta({ children }: TarjetaProps) {
  return <div className="tarjeta">{children}</div>;
}
```

Y se usa así:

```tsx
<Tarjeta>
  <h2>Título</h2>
  <p>Cualquier contenido puede ir acá adentro.</p>
</Tarjeta>
```

Todo lo que pusimos entre `<Tarjeta>` y `</Tarjeta>` llega como la prop `children`, y `Tarjeta` lo muestra donde nosotros decidamos (en este caso, adentro de un `<div className="tarjeta">`). El tipo `React.ReactNode` significa, básicamente, "cualquier cosa que se pueda mostrar en JSX": texto, un elemento, varios elementos, u otros componentes.

### Combinando `children` con props normales

Un componente puede recibir `children` **y** props normales al mismo tiempo. Esto es muy útil para componentes contenedores que necesitan un dato fijo (como un título) además de contenido variable:

```tsx
interface TarjetaProps {
  titulo: string;
  children: React.ReactNode;
}

function Tarjeta({ titulo, children }: TarjetaProps) {
  return (
    <div className="tarjeta">
      <h3>{titulo}</h3>
      {children}
    </div>
  );
}
```

```tsx
<Tarjeta titulo="Sobre mí">
  <p>Soy alumna de secundario y estoy aprendiendo React.</p>
</Tarjeta>

<Tarjeta titulo="Mi producto favorito">
  <TarjetaProducto nombre="Zapatillas" precio={15000} stock={3} />
</Tarjeta>
```

Fijate en el segundo ejemplo: `Tarjeta` no tiene idea de que adentro hay un `TarjetaProducto` — simplemente muestra lo que le llega como `children`. Eso es lo que hace que un componente contenedor sea reutilizable: no le importa qué contenido específico va adentro, solo le da una estructura (en este caso, un título y un recuadro).

### ¿Por qué componer en vez de hacer un componente gigante?

Podríamos escribir una página entera adentro de una sola función `App` gigantesca, con todo el JSX mezclado. Funcionaría, pero sería difícil de leer y de mantener. Al dividir la interfaz en componentes chicos y combinarlos, ganamos:

- **Componentes más fáciles de entender**, porque cada uno tiene una responsabilidad clara.
- **Reutilización real**: un `Tarjeta` genérico sirve para envolver cualquier contenido, no solo uno específico.
- **Cambios más simples**: si hay que modificar cómo se ve el encabezado, tocamos solo `Encabezado.tsx`, sin tocar el resto.

## Demo en vivo

El docente va a:

1. Crear un componente `Tarjeta.tsx` genérico que reciba `titulo: string` y `children: React.ReactNode`, mostrando ambos con un borde simple de CSS.
2. Usarlo dos veces en `App.tsx`: una envolviendo un párrafo de texto simple, y otra envolviendo un `TarjetaProducto` (de la lección anterior) para mostrar cómo el mismo contenedor sirve para contenidos completamente distintos.
3. Dibujar en el pizarrón (o en una slide) el árbol de componentes resultante: `App` → `Tarjeta` → `TarjetaProducto`, señalando que `Tarjeta` no sabe nada de lo que hay adentro.
4. Provocar a propósito el error de olvidarse de tipar `children` en la interface, mostrando el mensaje de error de TypeScript, y corregirlo agregando `children: React.ReactNode`.
5. Armar una mini página combinando `Encabezado`, dos `Tarjeta` con contenido distinto adentro, y `Footer`, para que vean una composición más completa.

## Práctica guiada y ejercicios

**Ejercicio 1 — Tu primer contenedor con children (fijación)**
Creá un componente `Recuadro.tsx` que reciba solo `children: React.ReactNode` y lo muestre dentro de un `<div>` con una clase CSS que le agregue un borde. Usalo para envolver un párrafo de texto cualquiera.
*Pista: no hace falta ninguna otra prop además de `children` para este ejercicio.*

**Ejercicio 2 — Contenedor con título y children (fijación)**
Agregale a `Recuadro.tsx` (o creá una nueva versión llamada `Tarjeta.tsx`) una prop `titulo: string`, además de `children`. Usalo al menos dos veces, con títulos y contenidos distintos.

**Ejercicio 3 — Armando una mini página (integración)**
Combiná al menos cuatro componentes en `App.tsx`: un `Encabezado` (con una prop `nombreDeLaApp: string`), dos `Tarjeta` (con distinto `titulo` y contenido adentro — puede ser texto, o algún componente que hayas creado en la lección anterior como `TarjetaPerfil` o `TarjetaProducto`), y un `Footer` (con una prop `anio: number` mostrando el año actual). El objetivo es armar una páginita completa combinando piezas chicas.

**Desafío opcional — Composición anidada en varios niveles**
Creá un componente `Boton.tsx` que reciba `children` (para el texto del botón) y una prop `variante?: "primario" | "secundario"` que cambie la clase CSS aplicada. Usalo adentro de una de tus `Tarjeta`, junto a otro contenido (por ejemplo, un `TarjetaPerfil` con un `Boton` debajo). El objetivo es practicar componer en varios niveles: `Tarjeta` contiene a `TarjetaPerfil` y a `Boton` al mismo tiempo, y ninguno de los tres sabe del otro.

## Resumen

- **Componer** significa combinar componentes chicos para armar interfaces más grandes, formando un árbol de componentes.
- La prop especial **`children`** contiene todo lo que se escribe entre la etiqueta de apertura y cierre de un componente.
- Un componente puede combinar `children` con props normales (como un título) para ser un contenedor flexible.
- Un buen componente contenedor no necesita saber qué contenido específico recibe — solo le da estructura.
- Dividir la interfaz en piezas chicas y componerlas facilita la lectura, la reutilización y el mantenimiento del código.

## Qué sigue

En la próxima lección — **Lección 03: Practicando props y composición** — no vamos a ver conceptos nuevos. En cambio, vamos a usar todo lo aprendido en estas dos lecciones para construir la base visual completa de la TODO List: un componente `TarjetaTarea` con props, envuelto por un contenedor `ListaDeTareas` que use `children`, combinados dentro de una página con encabezado y pie. Esa base va a quedar lista para que, en el Módulo 03, le agreguemos estado e interactividad de verdad (agregar, completar y eliminar tareas).
