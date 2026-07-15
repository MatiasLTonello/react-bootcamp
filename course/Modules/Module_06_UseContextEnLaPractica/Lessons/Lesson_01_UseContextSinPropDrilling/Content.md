# useContext: compartir estado sin prop drilling

**Módulo:** Módulo 06 — useContext en la Práctica
**Lección:** 01
**Objetivo de aprendizaje:** Poder crear un contexto con `createContext`, envolver componentes con su `Provider` y leer sus valores con `useContext`, para compartir datos entre componentes sin pasarlos prop por prop.

---

## Repaso

En la lección anterior identificaron el problema del **prop drilling**: cuando un dato (o una función) vive en un componente de arriba, pero lo necesita un componente varios niveles más abajo, hay que pasarlo como prop a través de todos los componentes intermedios, aunque a esos componentes del medio ese dato no les importe en absoluto. Vieron cómo eso hace que el código sea más difícil de leer y de modificar: si mañana un componente intermedio nuevo se mete en el medio, hay que acordarse de seguir pasando la prop por ahí también.

Quedó planteado el problema, pero no la solución. Hoy la vemos: **useContext**.

## Introducción

Pensá en un dato como el usuario que inició sesión, o el tema visual (claro/oscuro) de una aplicación. Ese tipo de datos los necesitan componentes en muchas partes distintas de la app: el header, el sidebar, un botón perdido en el fondo de la pantalla. Pasarlo como prop por cada nivel intermedio sería un infierno de mantenimiento.

React resuelve esto con el **Context API**: una forma de declarar "este dato está disponible para cualquier componente que esté adentro de este árbol, sin necesidad de pasarlo por props". Es como tener una radio prendida en toda la casa: cualquier habitación que tenga una radio encendida escucha la misma música, sin que nadie tenga que llevar el cable de parlante de cuarto en cuarto.

Al terminar esta lección vas a poder crear tu propio contexto, compartir un valor a través de él, y usarlo en cualquier componente hijo — sin pasar una sola prop de por medio. Esto es exactamente lo que vamos a necesitar mañana para que **todos** los componentes de la TODO List (el formulario, la lista, el contador, los filtros) puedan leer y modificar las tareas sin heredar props de un componente a otro.

## Explicación guiada

### Las tres piezas de useContext

Trabajar con Context siempre involucra tres pasos:

**1. Crear el contexto con `createContext`**

```tsx
import { createContext } from "react";

type TemaContextType = {
  tema: "claro" | "oscuro";
  cambiarTema: () => void;
};

export const TemaContext = createContext<TemaContextType | undefined>(undefined);
```

`createContext` crea una especie de "canal" al que después nos vamos a suscribir. Le pasamos un valor inicial (acá `undefined`, porque el valor real lo va a dar el Provider) y, en TypeScript, el tipo de dato que va a viajar por ese canal.

**2. Proveer el valor con el `Provider`**

Todo contexto trae un componente `Provider` que envuelve una parte del árbol de componentes y les da acceso al valor:

```tsx
function App() {
  const [tema, setTema] = useState<"claro" | "oscuro">("claro");

  const cambiarTema = () => {
    setTema((temaActual) => (temaActual === "claro" ? "oscuro" : "claro"));
  };

  return (
    <TemaContext.Provider value={{ tema, cambiarTema }}>
      <Header />
      <Contenido />
    </TemaContext.Provider>
  );
}
```

Todo lo que esté **adentro** de `<TemaContext.Provider>` — sin importar cuántos niveles de componentes haya en el medio — va a poder acceder a `tema` y `cambiarTema`.

**3. Consumir el valor con `useContext`**

Cualquier componente hijo, sin importar cuán profundo esté, puede leer el valor así:

```tsx
import { useContext } from "react";
import { TemaContext } from "./TemaContext";

function BotonTema() {
  const contexto = useContext(TemaContext);

  if (!contexto) {
    throw new Error("BotonTema debe usarse dentro de un TemaContext.Provider");
  }

  const { tema, cambiarTema } = contexto;

  return (
    <button onClick={cambiarTema}>
      Tema actual: {tema}
    </button>
  );
}
```

Fijate que `BotonTema` no recibió `tema` ni `cambiarTema` como props — los "sacó del aire" con `useContext`. Podría estar anidado 5 componentes más abajo de `App` y funcionaría exactamente igual, sin tocar ni una sola prop de los componentes intermedios.

### ¿Por qué el chequeo de `undefined`?

Como inicializamos el contexto con `undefined`, TypeScript nos obliga a comprobar que exista antes de usarlo (por eso el `if (!contexto)`). En la práctica, mientras el componente esté siempre dentro de su Provider, ese valor nunca va a ser `undefined` — el chequeo es una red de seguridad para detectar errores de uso (por ejemplo, olvidarse de envolver la app con el Provider).

### Un patrón común: encapsular el contexto en un hook

Para no repetir el chequeo de `undefined` en cada componente, es habitual crear un hook propio que envuelva `useContext`:

```tsx
export function useTema() {
  const contexto = useContext(TemaContext);
  if (!contexto) {
    throw new Error("useTema debe usarse dentro de un TemaContext.Provider");
  }
  return contexto;
}
```

Así, cada componente que necesite el tema simplemente hace `const { tema, cambiarTema } = useTema();`. Esto no es un tema nuevo — es apenas un adelanto de lo que van a formalizar como "custom hooks" en el próximo módulo, pero ya es un patrón tan común con Context que vale la pena conocerlo ahora.

## Demo en vivo

El docente construye en vivo una mini-app de "Perfil de usuario" que ilustra el problema y la solución:

1. Mostrar primero la versión **con prop drilling**: un componente `App` tiene el estado `usuario` (`{ nombre, avatar }`) y lo pasa como prop a `Pagina`, que se lo pasa a `Sidebar`, que se lo pasa a `TarjetaPerfil`, el único que realmente lo usa. Señalar que `Pagina` y `Sidebar` reciben la prop solo para "pasarla de largo".
2. Refactorizar creando `UsuarioContext` con `createContext`.
3. Envolver `App` con `<UsuarioContext.Provider value={{ usuario }}>`.
4. Eliminar la prop `usuario` de `Pagina` y `Sidebar` por completo — ya no la necesitan.
5. En `TarjetaPerfil`, reemplazar la prop por `const { usuario } = useContext(UsuarioContext)`.
6. Correr la app y mostrar que funciona exactamente igual, pero ahora `Pagina` y `Sidebar` no saben ni les importa que existe un usuario.
7. Cerrar agregando un botón de "Cerrar sesión" que modifica el estado a través del contexto, mostrando que Context también sirve para compartir funciones que actualizan el estado, no solo datos de lectura.

Código final de referencia:

```tsx
// UsuarioContext.tsx
import { createContext, useContext } from "react";

type Usuario = { nombre: string; avatar: string } | null;

type UsuarioContextType = {
  usuario: Usuario;
  cerrarSesion: () => void;
};

export const UsuarioContext = createContext<UsuarioContextType | undefined>(undefined);

export function useUsuario() {
  const contexto = useContext(UsuarioContext);
  if (!contexto) throw new Error("useUsuario debe usarse dentro de UsuarioContext.Provider");
  return contexto;
}
```

```tsx
// App.tsx
function App() {
  const [usuario, setUsuario] = useState<Usuario>({ nombre: "Mora", avatar: "🦊" });

  const cerrarSesion = () => setUsuario(null);

  return (
    <UsuarioContext.Provider value={{ usuario, cerrarSesion }}>
      <Pagina />
    </UsuarioContext.Provider>
  );
}
```

```tsx
// TarjetaPerfil.tsx (varios niveles debajo de App, sin recibir props de usuario)
function TarjetaPerfil() {
  const { usuario, cerrarSesion } = useUsuario();

  if (!usuario) return <p>No hay sesión iniciada.</p>;

  return (
    <div>
      <p>{usuario.avatar} {usuario.nombre}</p>
      <button onClick={cerrarSesion}>Cerrar sesión</button>
    </div>
  );
}
```

## Práctica guiada y ejercicios

**Ejercicio 1 — Crear tu primer contexto (fijación)**

Starter code: un proyecto con un `ContadorContext` a medio hacer.

```tsx
// ContadorContext.tsx
import { createContext } from "react";

// TODO: definir el tipo ContadorContextType con `contador` (number) e `incrementar` (() => void)
// TODO: crear el contexto con createContext
```

```tsx
// App.tsx
function App() {
  const [contador, setContador] = useState(0);
  const incrementar = () => setContador((c) => c + 1);

  // TODO: envolver <PanelA /> con el Provider del contexto, pasando { contador, incrementar }
  return (
    <div>
      <PanelA />
    </div>
  );
}
```

```tsx
// PanelA.tsx → PanelB.tsx → BotonIncrementar.tsx (cadena de 3 componentes)
// BotonIncrementar.tsx
function BotonIncrementar() {
  // TODO: usar useContext para leer `contador` e `incrementar`, sin recibir props
  return <button>Sumar (contador: ??)</button>;
}
```

Consigna: completar los `TODO` para que `BotonIncrementar`, ubicado 3 niveles debajo de `App`, muestre el contador y lo incremente al hacer clic, sin que `PanelA` ni `PanelB` reciban ni pasen ninguna prop.

*Pista:* Si `PanelA` o `PanelB` terminan recibiendo props relacionadas con el contador, algo está mal — el objetivo es que esos componentes queden completamente ajenos al contador.

**Ejercicio 2 — Contexto de tema claro/oscuro (fijación)**

Starter code: una app con `Header`, `Cuerpo` y `Footer`, todos anidados dentro de `App`, que actualmente no comparten nada.

Consigna:
- Crear un `TemaContext` con `tema: "claro" | "oscuro"` y `cambiarTema: () => void`.
- En `App`, manejar el estado del tema con `useState` y proveerlo con el `Provider`.
- En `Header`, agregar un botón que use `useContext` para leer `cambiarTema` y alternar el tema al hacer clic.
- En `Cuerpo`, usar `useContext` para leer `tema` y aplicar una clase CSS distinta (`"claro"` u `"oscuro"`) según el valor.

*Pista:* Recordá crear también un hook `useTema()` que envuelva el `useContext` y el chequeo de `undefined`, para no repetirlo en cada componente.

**Ejercicio 3 — Refactor de prop drilling real (integración)**

Starter code: se entrega una mini-app de "Carrito de compras" con prop drilling real de 4 niveles: `App` → `Tienda` → `BarraSuperior` → `IconoCarrito`, donde `cantidadEnCarrito` (number) y `agregarAlCarrito` (función) se pasan como props por los 4 niveles, aunque `Tienda` y `BarraSuperior` no los usan directamente (solo los reciben para pasarlos).

Consigna:
- Crear un `CarritoContext` que exponga `cantidadEnCarrito` y `agregarAlCarrito`.
- Refactorizar la app para que `Tienda` y `BarraSuperior` dejen de recibir esas props por completo.
- `IconoCarrito` debe seguir mostrando la cantidad correctamente usando `useContext`.
- Agregar un botón "Agregar producto" en algún componente (por ejemplo, `Tienda`) que también use el contexto para incrementar `cantidadEnCarrito`, demostrando que un componente puede tanto leer como escribir a través del mismo contexto.

*Pista:* Empezá por crear el contexto y el Provider antes de tocar los componentes hijos. Recién después, uno por uno, andá sacando las props que ya no hacen falta.

**Desafío opcional — Dos contextos en simultáneo**

Extendé el ejercicio del carrito agregando también un `UsuarioContext` (con `nombre` de usuario), y hacé que `IconoCarrito` muestre "3 productos en el carrito de Mora" combinando datos de **ambos** contextos a la vez, cada uno leído con su propio `useContext`. El objetivo es practicar que un componente puede consumir varios contextos distintos sin que se pisen entre sí.

## Resumen

- El **prop drilling** ocurre cuando pasamos props a través de componentes intermedios que no las usan, solo para que lleguen a un componente más profundo.
- **Context API** resuelve esto en tres pasos: `createContext` para crear el canal, `<Contexto.Provider value={...}>` para proveer el valor a un subárbol de componentes, y `useContext(Contexto)` para leerlo desde cualquier componente hijo.
- Un contexto puede compartir tanto **datos** (como `tema` o `usuario`) como **funciones** que actualizan el estado (como `cambiarTema` o `agregarAlCarrito`).
- Es un buen hábito envolver `useContext` en un hook propio (por ejemplo `useTema()`) para no repetir el chequeo de `undefined` en cada componente.
- Context no reemplaza a `useState` — el estado sigue viviendo en un componente (normalmente uno "alto" en el árbol) con `useState`; Context solo resuelve **cómo distribuirlo** sin pasarlo prop por prop.

## Qué sigue

En la próxima lección — **Lección 02: useContext aplicado a la TODO List** — vamos a tomar el prop drilling que identificamos en el módulo anterior dentro de nuestra propia TODO List (el estado de las tareas viajando entre el formulario, la lista y el contador) y lo vamos a resolver con un `TareasContext`, dejando la base lista para seguir construyendo el TP final sin arrastrar props de un lado a otro.
