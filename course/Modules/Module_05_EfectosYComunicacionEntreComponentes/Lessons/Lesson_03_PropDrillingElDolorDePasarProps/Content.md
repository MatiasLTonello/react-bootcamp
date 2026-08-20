# Prop drilling: el dolor de pasar props

**Módulo:** Módulo 05 — Efectos y Comunicación entre Componentes
**Lección:** 03
**Objetivo de aprendizaje:** Poder identificar una situación de prop drilling en una jerarquía de componentes, explicar por qué es un problema, y reconocer cuándo conviene alertar sobre él (aunque todavía no lo resolvamos).

---

## Repaso

En las últimas dos lecciones usamos `useEffect` para sincronizar la TODO List con `localStorage`, así que ahora las tareas persisten entre recargas. Antes de eso (Módulos 02 y 03) aprendieron a pasar **props** de un componente padre a un componente hijo, y a manejar **estado** con `useState`. Hoy vamos a combinar esas dos ideas para encontrarnos con un problema nuevo: qué pasa cuando un dato tiene que viajar no de un padre a un hijo directo, sino a través de varios niveles de componentes intermedios.

## Introducción

A medida que la TODO List crece, es normal que empecemos a dividirla en más y más componentes: `App`, que contiene un `PanelDeTareas`, que contiene una `ListaDeTareas`, que contiene varias `TarjetaTarea`. Cada componente tiene una responsabilidad clara y el árbol se ve prolijo. El problema aparece cuando un dato o una función —por ejemplo, `eliminarTarea`— vive en `App` (porque ahí está el estado de las tareas), pero el único componente que realmente la usa es `TarjetaTarea`, varios niveles más abajo.

Para que ese dato llegue, tenemos que pasarlo como prop de `App` a `PanelDeTareas`, de `PanelDeTareas` a `ListaDeTareas`, y de `ListaDeTareas` a `TarjetaTarea` — aunque ni `PanelDeTareas` ni `ListaDeTareas` usen ese dato para nada propio, solo lo "reciben" para volver a pasarlo hacia abajo. A este fenómeno se lo llama **prop drilling** ("perforar" con props a través de capas que no lo necesitan), y hoy vamos a sentirlo en carne propia, construyendo un árbol de componentes donde este problema aparece solo, de forma natural. No lo vamos a resolver todavía — eso es exactamente lo que nos va a traer `useContext` en el próximo módulo — pero vas a terminar la lección sabiendo reconocerlo apenas lo veas.

## Explicación guiada

### Repaso rápido: cómo viajan las props

Ya saben que las props viajan en una sola dirección: de un componente padre a un componente hijo directo, como argumento de una función.

```tsx
function Padre() {
  const nombre = "Valentina";
  return <Hijo nombre={nombre} />;
}

function Hijo({ nombre }: { nombre: string }) {
  return <p>Hola, {nombre}</p>;
}
```

Esto funciona perfecto cuando el dato solo tiene que bajar **un nivel**. El problema aparece cuando tiene que bajar **varios niveles**.

### El problema: props que atraviesan componentes que no las necesitan

Imaginemos esta jerarquía para la TODO List:

```
App (tiene el estado: tareas, y la función eliminarTarea)
 └── PanelDeTareas
      └── ListaDeTareas
           └── TarjetaTarea (acá es donde realmente hace falta eliminarTarea)
```

Para que `eliminarTarea` llegue desde `App` hasta `TarjetaTarea`, hay que declararla como prop en **cada nivel intermedio**, aunque `PanelDeTareas` y `ListaDeTareas` no la usen para nada propio:

```tsx
function App() {
  const [tareas, setTareas] = useState<Tarea[]>([]);

  function eliminarTarea(id: number) {
    setTareas(tareas.filter((t) => t.id !== id));
  }

  return <PanelDeTareas tareas={tareas} eliminarTarea={eliminarTarea} />;
}

function PanelDeTareas({ tareas, eliminarTarea }: PanelDeTareasProps) {
  // PanelDeTareas no usa "eliminarTarea" para nada propio,
  // solo lo recibe para pasarlo hacia abajo
  return <ListaDeTareas tareas={tareas} eliminarTarea={eliminarTarea} />;
}

function ListaDeTareas({ tareas, eliminarTarea }: ListaDeTareasProps) {
  // Tampoco lo usa acá, solo lo vuelve a pasar
  return (
    <ul>
      {tareas.map((t) => (
        <TarjetaTarea key={t.id} tarea={t} eliminarTarea={eliminarTarea} />
      ))}
    </ul>
  );
}

function TarjetaTarea({ tarea, eliminarTarea }: TarjetaTareaProps) {
  // Acá SÍ se usa de verdad
  return (
    <li>
      {tarea.texto}
      <button onClick={() => eliminarTarea(tarea.id)}>Eliminar</button>
    </li>
  );
}
```

Notá que `PanelDeTareas` y `ListaDeTareas` tuvieron que declarar `eliminarTarea` en su tipo de props y recibirla como parámetro, solo para reenviarla — como si fueran un cartero que entrega un sobre sin abrirlo, pero que igual tiene que cargarlo todo el camino.

### ¿Por qué esto es un problema, si "total funciona"?

El código de arriba funciona perfectamente. El problema no es que esté roto — es que **no escala bien**:

- **Cada componente intermedio se vuelve más difícil de leer.** Al mirar `PanelDeTareas`, alguien que no conoce todo el árbol podría preguntarse "¿por qué este componente recibe `eliminarTarea` si no la usa?".
- **Agregar una prop nueva se vuelve tedioso y propenso a errores.** Si mañana necesitamos que `Tarea` también reciba una función `marcarComoFavorita`, hay que agregarla en `App`, en `PanelDeTareas`, en `ListaDeTareas` y en `Tarea` — cuatro lugares para un dato que en realidad solo le importa a dos.
- **Cambiar la jerarquía de componentes rompe cosas que no deberían romperse.** Si en el futuro decidimos insertar un componente nuevo en el medio del árbol (por ejemplo, un `FiltroDeTareas` entre `PanelDeTareas` y `ListaDeTareas`), también hay que acordarse de que ese nuevo componente reenvíe la prop, aunque tampoco la use.

Este dolor crece a medida que la aplicación crece: cuantos más niveles de componentes y más datos compartidos, más "perforación" de props intermedias aparece. Es exactamente el mismo tipo de problema que vimos en la primera lección del curso (sincronizar la UI a mano, con muchos puntos donde algo se puede romper) pero aplicado a la comunicación entre componentes en vez de a la actualización del DOM.

### El problema no es "usar props" — es usarlas para atravesar niveles que no las necesitan

Es importante no sacar la conclusión equivocada: las props siguen siendo la herramienta correcta para pasar datos de un padre a un hijo directo, y las vamos a seguir usando todo el curso. El prop drilling es un problema específico de **cadenas largas de componentes intermedios** que no necesitan el dato para nada propio, solo lo transportan. Cuanto más profunda la cadena, peor el problema.

## Demo en vivo

El docente va a construir, en un proyecto de práctica, una jerarquía de 4 niveles para visualizar el problema:

1. Armar los componentes `App → PanelDeTareas → ListaDeTareas → TarjetaTarea`, cada uno en su propio archivo, con la función `eliminarTarea` viviendo en `App` (junto al estado de `tareas`).
2. Pasar `eliminarTarea` como prop nivel por nivel, mostrando en cada archivo el tipo de las props y remarcando en voz alta: "`PanelDeTareas` no usa esto para nada propio, solo lo recibe y lo vuelve a pasar".
3. Una vez funcionando, agregar en vivo una prop nueva: `marcarComoFavorita`, y mostrar cuántos archivos hay que tocar (los 4) para que llegue de `App` a `TarjetaTarea`.
4. Preguntar al grupo: "¿qué pasaría si en vez de una función más agregamos tres funciones más, cada una con esta misma cadena?". Dejar que el grupo intuya que el problema crece rápido.
5. Cerrar sin resolver el problema, aclarando explícitamente: "esto que acabamos de sentir tiene nombre — se llama *prop drilling* — y en el próximo módulo vamos a conocer una herramienta, `useContext`, diseñada específicamente para evitarlo".

Código de referencia de la demo (versión simplificada, con tipos de TypeScript):

```tsx
interface Tarea {
  id: number;
  texto: string;
  prioridad: "alta" | "media" | "baja";
  completada: boolean;
}

type PanelDeTareasProps = {
  tareas: Tarea[];
  eliminarTarea: (id: number) => void;
};

type ListaDeTareasProps = {
  tareas: Tarea[];
  eliminarTarea: (id: number) => void;
};

type TarjetaTareaProps = {
  tarea: Tarea;
  eliminarTarea: (id: number) => void;
};

function App() {
  const [tareas, setTareas] = useState<Tarea[]>([
    { id: 1, texto: "Aprender useContext", prioridad: "media", completada: false },
  ]);

  function eliminarTarea(id: number) {
    setTareas(tareas.filter((t) => t.id !== id));
  }

  return <PanelDeTareas tareas={tareas} eliminarTarea={eliminarTarea} />;
}

function PanelDeTareas({ tareas, eliminarTarea }: PanelDeTareasProps) {
  return (
    <section>
      <h2>Mis tareas</h2>
      <ListaDeTareas tareas={tareas} eliminarTarea={eliminarTarea} />
    </section>
  );
}

function ListaDeTareas({ tareas, eliminarTarea }: ListaDeTareasProps) {
  return (
    <ul>
      {tareas.map((t) => (
        <TarjetaTarea key={t.id} tarea={t} eliminarTarea={eliminarTarea} />
      ))}
    </ul>
  );
}

function TarjetaTarea({ tarea, eliminarTarea }: TarjetaTareaProps) {
  return (
    <li>
      {tarea.texto}
      <button onClick={() => eliminarTarea(tarea.id)}>Eliminar</button>
    </li>
  );
}
```

## Práctica guiada y ejercicios

**Ejercicio 1 — Detectar el prop drilling (fijación)**
Se les entrega el código completo de una jerarquía `App → Encabezado → MenuUsuario → BotonCerrarSesion`, donde una función `cerrarSesion` viaja desde `App` hasta `BotonCerrarSesion`. Consigna: marcar (subrayando o comentando en el código) en qué componentes la prop `cerrarSesion` se usa de verdad, y en cuáles solo "pasa de largo".

**Ejercicio 2 — Armar la cadena vos mismo (fijación)**
Starter code: un componente `App` con un estado `usuario` (`{ nombre: string }`) y un componente vacío `TarjetaUsuario` que debería mostrar `Hola, {nombre}`. Consigna: crear dos componentes intermedios, `Layout` y `Sidebar`, de forma que la jerarquía quede `App → Layout → Sidebar → TarjetaUsuario`, y pasar `usuario` como prop a través de los tres niveles hasta que llegue a destino.

**Ejercicio 3 — Sentir el dolor de agregar una prop nueva (integración)**
Sobre el mismo código del Ejercicio 2 (o el de la demo), agregá una prop nueva que tenga que viajar por toda la cadena — por ejemplo, una función `cambiarTema` (que reciba `"claro"` o `"oscuro"`) que viva en `App` y se use únicamente en el componente más profundo. Contá y anotá cuántos archivos tuviste que tocar para que la prop nueva llegue a destino.

**Desafío opcional — Diseñar la jerarquía más "dolorosa" posible (desafío)**
En papel o en un documento, diseñá la jerarquía de componentes más profunda que se te ocurra para una app de red social (por ejemplo: `App → Feed → Post → Comentarios → Comentario → BotonLike`), y marcá qué props tendrían que atravesar toda la cadena para llegar al componente que realmente las necesita. No hace falta escribir el código — el objetivo es entrenar la mirada de "acá va a haber prop drilling" antes de programar una sola línea.

## Resumen

- El **prop drilling** ocurre cuando una prop tiene que pasar a través de varios componentes intermedios que no la usan para nada propio, solo la reenvían hacia sus hijos.
- El código con prop drilling funciona, pero se vuelve difícil de leer, tedioso de extender, y frágil ante cambios en la jerarquía de componentes.
- El problema no está en usar props en sí (siguen siendo la herramienta correcta para padre → hijo directo), sino en cadenas largas de reenvío sin uso real en el medio.
- Cuantos más niveles y más props compartidas, más rápido crece el dolor — es el mismo patrón de "muchos puntos donde algo se puede romper" que vimos con la sincronización manual de la UI al principio del curso.
- Este problema tiene solución, y la vamos a conocer en la próxima lección.

## Qué sigue

Con esto cerramos el Módulo 05. En el **Módulo 06 — useContext en la Práctica** vamos a conocer `useContext`, el hook diseñado específicamente para que un dato esté disponible para cualquier componente del árbol que lo necesite, sin tener que pasarlo prop por prop a través de los niveles intermedios. Vamos a resolver exactamente el mismo problema que sentimos hoy, aplicado a la TODO List del TP final.
