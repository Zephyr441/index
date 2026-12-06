# Dónde está cada concepto en `index.html`

Los números de línea corresponden a la versión entregada. Si editas el archivo se moverán, pero cada bloque tiene un comentario con una etiqueta que puedes buscar con Ctrl+F (por ejemplo `[ROOT]`, `[GRID 1]`, `[.reduce()]`).

## Resumen rápido

| Concepto | Etiqueta para buscar | Líneas |
|---|---|---|
| `:root` | `[ROOT]` | 11–28 |
| Flexbox | `[FLEXBOX 1]` a `[FLEXBOX 4]` | 47–55, 85–91, 176–191, 208–228, 230–239 |
| CSS Grid | `[GRID 1]`, `[GRID 2]` | 96–102, 120–129 |
| `.map()` | `[.map()]` | 568–582 |
| `.filter()` | `[.filter()]` | 482–487 y 555–558 |
| `.reduce()` | `[.reduce()]` | 489–498 (usado en 514) |
| Validación sin `alert()` | `[VALIDACIÓN SIN ALERT]` | 390–412, 415–432 y HTML 307, 314 |
| `localStorage` con JSON | `[LOCALSTORAGE + JSON]` | 364–388 |

---

## 1. `:root` (variables CSS)

**Dónde:** líneas 11–28, al inicio del `<style>`.

**Qué hace:** declara las variables globales del diseño en el elemento raíz del documento. Ahí viven los colores (`--tinta`, `--ingreso`, `--gasto`, `--acento`…), el radio de borde (`--radio`) y las dos tipografías (`--fuente-titulo`, `--fuente-texto`).

**Dónde se usan:** en todo el CSS con `var(--nombre)`. Por ejemplo, `.dato--ingreso .dato__valor` usa `var(--ingreso)` (línea 117) y `.panel` usa `var(--radio)` (línea 131). Cambiar un valor en `:root` cambia toda la página de forma consistente.

---

## 2. Flexbox

Se usa en cuatro lugares, siempre para acomodar elementos en **una sola dimensión** (fila o columna).

| Etiqueta | Líneas | Selector | Qué hace |
|---|---|---|---|
| `[FLEXBOX 1]` | 47–55 | `.encabezado` | Pone el título y la frase de apoyo en la misma fila, separados (`space-between`), y los baja a otra línea en pantallas angostas (`flex-wrap`). |
| (barra de saldo) | 85–91 | `.barra` | Coloca los segmentos de gasto y saldo restante uno junto al otro dentro de la barra de progreso. |
| `[FLEXBOX 2]` | 176–191 | `.tipos` | Reparte por igual los botones "Ingreso" y "Gasto" del selector (`flex: 1` en cada etiqueta). |
| `[FLEXBOX 3]` | 208–228 | `.herramientas`, `.filtros`, `.confirmar` | Alinea los botones de filtro a la izquierda y "Borrar historial" a la derecha; también alinea el mensaje de confirmación con sus dos botones. |
| `[FLEXBOX 4]` | 230–239 | `.mov`, `.mov__info` | Cada fila del historial: la descripción ocupa el espacio libre (`flex: 1`), el monto y el botón "Eliminar" quedan a la derecha. `.mov__info` usa `flex-direction: column` para apilar descripción y fecha. |

---

## 3. CSS Grid

Se usa en dos lugares para acomodar en **dos dimensiones** (columnas y filas).

| Etiqueta | Líneas | Selector | Qué hace |
|---|---|---|---|
| `[GRID 1]` | 96–102 | `.resumen` | Las tres tarjetas (Ingresos, Gastos, Movimientos) se reparten con `repeat(auto-fit, minmax(190px, 1fr))`: caben tantas columnas como el ancho permita y se reacomodan solas en pantallas pequeñas. |
| `[GRID 2]` | 120–129 | `.principal` | Layout de la página: columna izquierda con el formulario (`minmax(280px, 340px)`) y columna derecha con el historial (`1fr`). En pantallas de 760px o menos, un `@media` lo convierte en una sola columna. |

---

## 4. `.map()`

**Dónde:** líneas 568–582, dentro de `renderHistorial()`.

**Qué hace:** transforma cada movimiento del arreglo `visibles` en un bloque de HTML (`<li>` con descripción, fecha, monto y botón "Eliminar"). El resultado es un arreglo de textos que `.join("")` une en un solo string, y ese string se asigna a `innerHTML` de la lista.

**Detalle:** la descripción pasa por `escaparHtml()` (líneas 501–505) antes de insertarse, para que lo que escriba el usuario no se interprete como HTML.

---

## 5. `.filter()`

Se usa en tres sitios distintos:

1. **Líneas 555–558, `renderHistorial()`:** `movimientos.filter(...)` se queda solo con los movimientos que coinciden con el filtro activo (Todos / Ingresos / Gastos).
2. **Líneas 482–487, `eliminarMovimiento(id)`:** `movimientos.filter((m) => m.id !== id)` devuelve todos los movimientos *excepto* el que se quiere borrar. Después se guarda y se redibuja.
3. **Línea 376, `cargarMovimientos()`:** al leer de `localStorage`, `datos.filter(esMovimientoValido)` descarta cualquier elemento corrupto o con formato inesperado.

---

## 6. `.reduce()`

**Dónde:** líneas 489–498, función `calcularTotales(lista)`. Se llama desde `renderResumen()` en la línea 514.

**Qué hace:** recorre todos los movimientos una sola vez y va sumando en un objeto acumulador `{ ingreso: 0, gasto: 0 }`. La línea `acumulado[m.tipo] += m.monto` suma al total que corresponda según el tipo del movimiento.

**Para qué sirve el resultado:** de él salen los totales de Ingresos y Gastos, el **saldo** (`ingreso - gasto`) y el porcentaje de la barra de proporción.

---

## 7. Validación sin `alert()`

El archivo no contiene ningún `alert()`. Los errores se muestran dentro de la página.

| Parte | Líneas | Qué hace |
|---|---|---|
| HTML de los mensajes | 307 y 314 | Dos `<p class="error" aria-live="polite">` debajo de cada campo, vacíos por defecto. `aria-live` hace que los lectores de pantalla anuncien el error. |
| `validarFormulario()` | 396–408 | Revisa las reglas: descripción de al menos 2 caracteres y monto numérico mayor que 0. Devuelve una lista de errores (vacía si todo está bien). |
| `mostrarError()` | 391–394 | Escribe el mensaje en el `<p class="error">` del campo y marca el campo con `aria-invalid="true"`. El CSS (línea 164) lo pinta de rojo. |
| Uso en el `submit` | 415–432 | Limpia errores anteriores, valida, muestra los mensajes nuevos y pone el cursor en el primer campo con error (`.focus()`, línea 430). Si hay errores, hace `return` y no guarda nada. |

El formulario tiene `novalidate` (línea 292) para que el navegador no muestre sus propios globos de validación y todo se controle desde este código.

**Extra sin `confirm()`:** "Borrar historial" (líneas 462–480) tampoco usa ventanas del navegador: muestra una confirmación en la propia página ("¿Borrar todo? Sí, borrar / Cancelar").

---

## 8. `localStorage` con JSON

**Dónde:** líneas 364–388, más la constante `CLAVE_STORAGE` (línea 350) y la carga inicial en la línea 355.

**Qué hace:** `localStorage` solo guarda texto, así que se convierte el arreglo de movimientos a texto y viceversa.

| Función | Líneas | Qué hace |
|---|---|---|
| `cargarMovimientos()` | 371–380 | Lee el texto con `localStorage.getItem(...)`, lo convierte a arreglo con **`JSON.parse`** y filtra los elementos inválidos. Si no hay nada, o el JSON está dañado, devuelve `[]` gracias al `try/catch`. Se ejecuta una sola vez al abrir la página (línea 355). |
| `guardarMovimientos()` | 382–388 | Convierte el arreglo con **`JSON.stringify`** y lo guarda con `localStorage.setItem(...)`. Si el navegador bloquea el almacenamiento, muestra un aviso en la página. |

**Cuándo se guarda:** cada vez que cambia el historial: al agregar un movimiento (línea 442), al eliminar uno (línea 485) y al borrar todo (línea 470).

**Estructura guardada** (un arreglo de objetos como este):

```json
[
  { "id": "m3k9x2ab", "tipo": "ingreso", "descripcion": "Sueldo",
    "monto": 12000, "fecha": "2026-12-05T18:20:11.000Z" }
]
```
