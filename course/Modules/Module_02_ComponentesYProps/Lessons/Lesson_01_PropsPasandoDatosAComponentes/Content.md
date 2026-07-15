# Props: pasando datos a un componente

**Módulo:** Módulo 02 — Componentes y Props
**Lección:** 01
**Objetivo de aprendizaje:** Poder crear componentes que reciban datos desde afuera mediante props, tipando esas props con una interface de TypeScript, y reutilizar el mismo componente con distintos valores.

---

## Repaso

En la última lección del Módulo 01 escribiste tu primer componente funcional en JSX, incluyendo una `TarjetaPerfil` con un nombre y una descripción "fijos", escritos directamente adentro del componente. Funcionó bien, pero si quisiéramos usar esa misma tarjeta para mostrar a dos personas distintas, tendríamos que copiar y pegar el componente entero y cambiarle el texto a mano. Hoy resolvemos exactamente ese problema.

## Introducción

Pensá en un componente de React como un molde para hacer alfajores: el molde siempre tiene la misma forma, pero el relleno puede cambiar cada vez. Hasta ahora, nuestros componentes eran moldes con el relleno pegado adentro — no podíamos reutilizarlos con datos distintos sin tocar el código de nuevo.

Las **props** (abreviación de "properties") son la forma que tiene React de pasarle datos a un componente desde afuera, igual que le pasamos argumentos a una función. Al terminar esta lección vas a poder tomar cualquier componente que armaste "a mano" y convertirlo en algo reutilizable: un mismo `TarjetaPerfil` que sirve para mostrar a cualquier persona, solo cambiando los datos que le pasás.

## Explicación guiada

### Un componente es una función, y las props son sus argumentos

Ya sabemos que un componente funcional es una función de JavaScript/TypeScript. Como cualquier función, puede recibir información de entrada. En React, esa información llega siempre en un único objeto llamado **props**:

```tsx
function Saludo(props) {
  return <h1>Hola, {props.nombre}!</h1>;
}
```

Para usar este componente pasándole datos, se escriben como si fueran atributos de una etiqueta HTML:

```tsx
<Saludo nombre="Valentina" />
<Saludo nombre="Tomás" />
```

Cada uso de `<Saludo />` puede tener un valor distinto de `nombre`, y React va a mostrar "Hola, Valentina!" y "Hola, Tomás!" respectivamente, sin que hayamos tocado el componente dos veces.

### Destructuring: la forma más prolija de leer props

Escribir `props.nombre`, `props.edad`, `props.descripcion` una y otra vez es incómodo. Como `props` es un objeto, podemos usar destructuring (algo que ya vieron en JavaScript) directamente en los parámetros de la función:

```tsx
function Saludo({ nombre }) {
  return <h1>Hola, {nombre}!</h1>;
}
```

Esta es la forma que vamos a usar de acá en adelante: es más corta y dice, de un vistazo, qué props espera recibir el componente.

### Tipando las props con TypeScript

Hasta acá, nada nos impide llamar a `<Saludo nombre={42} />` y pasar un número en vez de un texto. Para que TypeScript nos avise si nos equivocamos, definimos una **interface** que describe la forma exacta de las props:

```tsx
interface SaludoProps {
  nombre: string;
}

function Saludo({ nombre }: SaludoProps) {
  return <h1>Hola, {nombre}!</h1>;
}
```

Con esto, si en algún lugar del código escribimos `<Saludo nombre={42} />`, TypeScript nos va a marcar el error antes de que lleguemos a correr la app. Esta costumbre — definir una interface por cada componente que recibe props — la vamos a repetir durante todo el curso.

### Props opcionales y varios tipos de datos

Las props pueden ser de cualquier tipo: strings, números, booleanos, objetos, incluso funciones (eso lo vamos a usar más adelante, cuando veamos eventos). También podemos marcar una prop como opcional con `?`, si no siempre hace falta pasarla:

```tsx
interface TarjetaProductoProps {
  nombre: string;
  precio: number;
  enOferta?: boolean;
}

function TarjetaProducto({ nombre, precio, enOferta }: TarjetaProductoProps) {
  return (
    <div className="tarjeta-producto">
      <h3>{nombre}</h3>
      <p>${precio}</p>
      {enOferta && <span>¡Oferta!</span>}
    </div>
  );
}
```

No te preocupes todavía por entender ese `{enOferta && <span>...}` en detalle — es un adelanto de renderizado condicional que vamos a estudiar a fondo en el próximo módulo. Por ahora, alcanza con saber que las props opcionales existen y que TypeScript nos permite usarlas o no según el caso.

### Las props no se modifican

Una regla importante: **un componente nunca debería modificar las props que recibe**. Las props viajan en una sola dirección, de "afuera hacia adentro" — del componente que las pasa, al componente que las recibe. Si `TarjetaPerfil` necesita mostrar un dato distinto, ese cambio tiene que venir de quien lo está usando, no de que `TarjetaPerfil` "edite" su propia prop por dentro. Esta idea de flujo de datos en un solo sentido es central en React, y la vamos a retomar más adelante cuando aparezca el estado.

## Demo en vivo

El docente va a retomar el `TarjetaPerfil.tsx` de la lección anterior (Módulo 01, Lección 03) y hacer lo siguiente:

1. Mostrar la versión actual, con el nombre y la descripción escritos directamente adentro del componente.
2. Refactorizarlo para que reciba `nombre`, `descripcion` e `imagenUrl` como props, definiendo primero la interface `TarjetaPerfilProps`.
3. Usar `<TarjetaPerfil />` dos veces dentro de `App.tsx`, con datos distintos cada vez, y mostrar cómo aparecen dos tarjetas diferentes en pantalla usando el mismo componente.
4. Provocar a propósito un error de tipos (pasar `nombre={21}` en vez de un string) y mostrar cómo TypeScript lo detecta antes de correr la app.
5. Agregar una prop opcional, por ejemplo `esFavorito?: boolean`, y mostrarla usada en una sola de las dos tarjetas, dejándola sin pasar en la otra.

## Práctica guiada y ejercicios

**Ejercicio 1 — Tu primer componente con props (fijación)**
Creá un componente `Saludo.tsx` que reciba una prop `nombre: string` y muestre `<h2>Hola, {nombre}!</h2>`. Usalo tres veces en `App.tsx` con tres nombres distintos (el tuyo y el de dos compañeros).
*Pista: no te olvides de definir la interface `SaludoProps` antes de la función.*

**Ejercicio 2 — Varias props y distintos tipos (fijación)**
Creá un componente `TarjetaProducto.tsx` que reciba `nombre: string`, `precio: number` y `stock: number`. Mostrá los tres datos dentro de un `<div>`. Usalo al menos dos veces con productos distintos.
*Pista: acordate de que `precio` y `stock` son números, no strings — así se tienen que tipar en la interface.*

**Ejercicio 3 — Refactorizando tu TarjetaPerfil (integración)**
Tomá el componente `TarjetaPerfil.tsx` que armaste en el Módulo 01 y convertilo para que reciba `nombre`, `descripcion` e `imagenUrl` como props (con su interface correspondiente). Usalo al menos tres veces en `App.tsx`, con datos de tres personas distintas (pueden ser compañeros, personajes inventados, o quien quieras).

**Desafío opcional — Prop opcional y prop de tipo objeto**
Al `TarjetaProducto` del Ejercicio 2, agregale una prop opcional `enOferta?: boolean` que, si está en `true`, muestre un texto extra "¡Oferta!" (podés usar la sintaxis `{enOferta && <span>¡Oferta!</span>}` que vimos en la Explicación guiada, sin necesidad de entenderla en profundidad todavía). Además, creá una segunda versión del componente que reciba un solo objeto como prop, por ejemplo `producto: { nombre: string; precio: number }`, en vez de props sueltas, y compará cómo cambia la forma de leer los datos adentro del componente (`producto.nombre` en vez de `nombre`).

## Resumen

- Las **props** son la forma de pasarle datos a un componente desde afuera, igual que los argumentos de una función.
- Se leen con **destructuring** en los parámetros del componente: `function Componente({ prop1, prop2 })`.
- Se **tipan** con una `interface` de TypeScript, lo que nos avisa si pasamos un dato del tipo equivocado.
- Las props pueden ser **opcionales** (con `?`) y de cualquier tipo: string, number, boolean, objeto, función.
- Las props **no se modifican** dentro del componente que las recibe — viajan en un solo sentido, de afuera hacia adentro.

## Qué sigue

En la próxima lección — **Lección 02: Composición de componentes** — vamos a aprender a combinar componentes anidándolos unos dentro de otros, y a usar una prop especial llamada `children` para crear componentes "contenedores" flexibles, como una tarjeta genérica que puede envolver cualquier contenido. Esto, sumado a las props que aprendiste hoy, es lo que nos va a permitir armar la base visual completa de la TODO List en la Lección 03.
