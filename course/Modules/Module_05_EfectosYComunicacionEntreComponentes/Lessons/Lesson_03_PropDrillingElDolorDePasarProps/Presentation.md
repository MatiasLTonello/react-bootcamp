# Prop drilling: el dolor de pasar props — Presentation

## Slide 01 — Title Slide: Prop drilling: el dolor de pasar props
**Content:**
- Módulo 05 — Efectos y Comunicación entre Componentes
- Lección 03

**Visual note:** Fondo primario (#4B286D), logo TELUS Digital abajo a la derecha.
**Talking points:** Aclarar que hoy no se resuelve el problema todavía — es una lección para "sentirlo" antes de resolverlo la próxima semana.
**Timing:** 1 min

---

## Slide 02 — Recap Slide: Lo que ya sabés hacer
**Content:**
- Pasar props de un componente padre a un hijo directo
- useState para manejar estado en el componente que lo necesita
- useEffect para sincronizar con localStorage (últimas dos clases)

**Visual note:** Ninguno.
**Talking points:** Hoy combinamos props y jerarquías de componentes para encontrar un problema nuevo.
**Timing:** 2 min

---

## Slide 03 — Objective Slide: Objetivo de hoy
**Content:**
- "Al terminar esta lección vas a poder identificar prop drilling en una jerarquía de componentes y explicar por qué es un problema."

**Visual note:** Texto grande centrado, acento en color secundario (#66CC00).
**Talking points:** Ninguno adicional.
**Timing:** 1 min

---

## Slide 04 — Content Slide: Una jerarquía que crece
**Content:**
- App → PanelDeTareas → ListaDeTareas → TarjetaTarea
- `eliminarTarea` vive en App, pero solo TarjetaTarea la usa de verdad
- Tiene que "bajar" tres niveles para llegar a destino

**Visual note:** Diagrama de árbol con los 4 componentes y una flecha larga marcando el recorrido de `eliminarTarea`.
**Talking points:** Señalar que cada nivel intermedio es un "cartero" que entrega un sobre sin abrirlo.
**Timing:** 4 min

---

## Slide 05 — Content Slide: El código que "funciona pero duele"
**Content:**
- PanelDeTareas y ListaDeTareas declaran `eliminarTarea` en sus props
- Ninguno de los dos la usa para nada propio, solo la reenvían
- El código compila y funciona perfecto — el problema es otro

**Visual note:** Snippet mostrando los 4 componentes uno debajo del otro, resaltando la prop repetida en cada firma.
**Talking points:** Preguntar: "¿alguien nota algo raro en que `PanelDeTareas` reciba esta prop?"
**Timing:** 4 min

---

## Slide 06 — Content Slide: ¿Por qué es un problema si funciona?
**Content:**
- Componentes intermedios más difíciles de leer
- Agregar una prop nueva = tocar todos los niveles de la cadena
- Reordenar la jerarquía puede romper el reenvío

**Visual note:** Ninguno.
**Talking points:** Conectar con la Lección 01 del Módulo 01: "mismo patrón de muchos puntos donde algo se puede romper, ahora entre componentes en vez de en el DOM".
**Timing:** 4 min

---

## Slide 07 — Content Slide: El problema no es usar props
**Content:**
- Props siguen siendo correctas para padre → hijo directo
- El problema es la cadena larga de reenvío sin uso real en el medio
- Cuantos más niveles y más datos compartidos, peor el dolor

**Visual note:** Ninguno.
**Talking points:** Aclarar esto explícitamente para que no saquen la conclusión de "las props están mal".
**Timing:** 3 min

---

## Slide 08 — Demo Slide: Construyendo (y sintiendo) el prop drilling
**Content:**
1. Armar App → PanelDeTareas → ListaDeTareas → TarjetaTarea con `eliminarTarea`
2. Marcar en voz alta dónde se usa de verdad y dónde solo "pasa"
3. Agregar una prop nueva (`marcarComoFavorita`) y contar cuántos archivos hay que tocar
4. Cerrar sin resolver: "esto se llama prop drilling, y useContext lo resuelve"

**Visual note:** Código de los 4 componentes proyectado en simultáneo (uno al lado del otro si el espacio lo permite).
**Talking points:** Dejar que el grupo cuente en voz alta cuántos archivos tocaron para la prop nueva — el número (4) genera el impacto.
**Timing:** 10 min

---

## Slide 09 — Practice Slide: Ejercicio 1 — Detectar el prop drilling
**Content:**
- Código dado: App → Encabezado → MenuUsuario → BotonCerrarSesion
- Marcá dónde `cerrarSesion` se usa de verdad y dónde solo pasa de largo

**Visual note:** Badge verde "Fijación".
**Talking points:** Ejercicio de lectura, no de escritura — sirve para entrenar el "ojo" antes de programarlo.
**Timing:** 8 min

---

## Slide 10 — Practice Slide: Ejercicio 2 — Armar la cadena vos mismo
**Content:**
- Starter: App con estado `usuario`, y `TarjetaUsuario` vacío
- Creá `Layout` y `Sidebar` intermedios y pasá `usuario` por los 3 niveles

**Visual note:** Badge verde "Fijación".
**Talking points:** Recordar que hay que tipar las props en cada componente intermedio.
**Timing:** 10 min

---

## Slide 11 — Practice Slide: Ejercicio 3 — El dolor de agregar una prop nueva
**Content:**
- Agregá `cambiarTema` a la cadena del Ejercicio 2
- Contá cuántos archivos tuviste que tocar para que llegue a destino

**Visual note:** Badge púrpura "Integración".
**Talking points:** Pedir que anoten el número en voz alta al grupo — genera una comparación útil entre pares.
**Timing:** 10 min

---

## Slide 12 — Practice Slide: Desafío opcional — La jerarquía más dolorosa
**Content:**
- Diseñá en papel la jerarquía de una red social (Feed → Post → Comentarios → Comentario → BotonLike)
- Marcá qué props atravesarían toda la cadena

**Visual note:** Badge con borde punteado "Desafío opcional".
**Talking points:** No hay una única respuesta correcta — el objetivo es entrenar la mirada, no escribir código.
**Timing:** 10 min (solo para quienes lleguen)

---

## Slide 13 — Summary Slide: Ideas clave
**Content:**
- Prop drilling = una prop atraviesa componentes intermedios que no la usan
- El código funciona, pero se vuelve difícil de leer y de extender
- Las props siguen siendo correctas para padre → hijo directo
- El dolor crece con más niveles y más datos compartidos
- Este problema tiene solución: la vamos a ver en el próximo módulo

**Visual note:** Ícono de check por bullet.
**Talking points:** Ninguno adicional.
**Timing:** 3 min

---

## Slide 14 — What's Next Slide: Próximo módulo
**Content:**
- Módulo 06 — useContext en la Práctica
- Vamos a resolver el prop drilling que sentimos hoy, aplicado a la TODO List

**Visual note:** Logo/marca de cierre.
**Talking points:** Cerrar con expectativa: "la próxima semana van a poder borrar buena parte del reenvío de props que hicieron hoy".
**Timing:** 2 min
