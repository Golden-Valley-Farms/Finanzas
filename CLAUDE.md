# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

App de gestión agroindustrial de Golden Valley Farms: gastos, ventas/envíos, cosecha de frambuesa, cosecha de maíz, almacén frío, cuentas por cobrar/pagar y reportes financieros. Todo en español (UI, datos, comentarios y nombres de funciones).

Es **un solo archivo**: `index.html` (~11,800 líneas). CSS en `<style>` (líneas ~14-554), markup del cuerpo (~555-1955), y toda la lógica en un `<script>` monolítico (~1956-11812).

## Desplegar y probar

No hay build, ni npm, ni tests. El repo se publica por **GitHub Pages** en <https://golden-valley-farms.github.io/Finanzas/>, servido desde `main`.

**Cada push a `main` sale en vivo.** No hay staging ni preview. Antes de pushear, abrir `index.html` local en el navegador y revisar la consola: debe aparecer `Supabase conectado ✅`. Los errores de la app se reportan por `console.error` y por `showToast()`.

Ojo: local y producción **comparten la misma base de Supabase**. Probar local no aísla los datos — cualquier cosa que se guarde en la prueba se escribiría en la base real, y con ella las deudas y los gastos `autoGen` que cuelgan de ese registro.

### Candado de previsualización

Por eso, desde sep-2026 la app **se bloquea a sí misma cuando corre en `localhost`**: `SB_PREVIEW` detecta el hostname y `sbInstalarCandado()` envuelve `sb.from()` para que `insert`/`upsert`/`update`/`delete` no salgan a la red. Las lecturas pasan intactas, así que el preview se ve con datos reales.

- **Es un solo punto de intercepción**, no un candado por función: las ~50 escrituras de la app pasan todas por `sb.from(tabla).upsert(...)` o `.delete()`, así que cualquier `sbSaveX` nuevo queda cubierto sin tocarlo.
- `sbNoopQuery()` sustituye la consulta bloqueada: es encadenable (`.eq`, `.in`, …) y `await`-eable, y resuelve `{data:null,error:null}` **a propósito** — quien la llame no debe creer que el guardado falló.
- **En producción el envoltorio ni se instala** (`if(!SB_PREVIEW) return;`), para que la ruta de guardado en vivo quede idéntica a como estaba.
- Distintivo fijo arriba a la izquierda (`#sb-preview-badge`), con `position:fixed` y `pointer-events:none` para no mover el layout ni tapar clics. Verde = bloqueado, rojo = guardados activos.
- **Escotilla deliberada:** `sbPermitirGuardados()` / `sbBloquearGuardados()` desde la consola, para los casos en que sí haga falta probar el viaje redondo de un campo nuevo. Nunca se desbloquea solo.

`localStorage` **sí** sigue guardando en el preview: es local y se pisa en la siguiente recarga con lo que venga de Supabase (ver `cargarDesdeSB()`), así que un registro de prueba no sobrevive al refresh.

Hay un `.claude/launch.json` con la configuración `gvf-local`, que sirve `index.html` por `python -m http.server 8777`. Es solo andamio de pruebas — no forma parte de la app y GitHub Pages lo ignora. Existe porque el navegador integrado no abre rutas `file://`, así que sin servidor no hay forma de revisar la consola ni el render.

Las tres dependencias llegan por CDN: `@supabase/supabase-js@2`, `Chart.js@4.4.1`, `html-to-image@1.11.13`.

**`html-to-image` está rota en este proyecto — no usarla sin resolver esto primero.** Se probó en ago-2026 para exportar el estado de cuenta de Deudas como imagen y **se cuelga**: la promesa de `toPng()`/`toSvg()` nunca resuelve ni rechaza, sin lanzar error. La causa es el `<link>` de Google Fonts en el `<head>` (línea ~13): la librería necesita leer `.cssRules` de **todas** las hojas de estilo de la página para clonarlas al SVG intermedio, y `fonts.googleapis.com` no manda cabecera CORS, así que el navegador bloquea esa lectura con `SecurityError`. Probado también agregando `crossorigin="anonymous"` al link — mismo resultado, porque el servidor de Google nunca manda `Access-Control-Allow-Origin` para ese endpoint. Es un bug conocido de la librería con hojas de estilo cross-origin sin CORS. El estado de cuenta se resolvió dibujando en `<canvas>` en su lugar (ver `dctaShareCanvas()` en el módulo de Deudas) — **usar ese patrón para cualquier exportación futura a imagen**, no reintentar `html-to-image` mientras la fuente siga viniendo de Google Fonts sin CORS.

## Supabase es la fuente de verdad — localStorage no es respaldo

**Regla dura: nada puede vivir solo en `localStorage`.** Todo campo de toda entidad tiene que estar respaldado en Supabase. Si el usuario después borra o edita registros en Supabase, es su decisión — lo que no se vale es que un dato quede flotando donde nadie lo respalda.

`localStorage` es **caché de arranque**, no almacenamiento. Se pierde al cambiar de equipo, de navegador o al limpiar datos del sitio. Y algo más traicionero: **`cargarDesdeSB()` sobrescribe las claves `cc_*` con lo que viene de Supabase**, así que cualquier campo que no viaje a Supabase se borra solo en la siguiente recarga — no hace falta ni cambiar de equipo.

Antes de dar por terminado un cambio que agrega o modifica un campo, verificar el **viaje redondo**: guardar → recargar desde Supabase → el campo sigue ahí. Si no sobrevive, falta la columna o falta el mapeo.

Este problema ya mordió una vez (ago-2026): la tabla `envios` no guardaba `gastoCosechaIds` ni `gastosCosechaTotales`. Al recargar, el envío perdía el vínculo con sus gastos de cosecha, así que reeditarlo **creaba gastos duplicados** en vez de actualizarlos, y los montos de cosecha desaparecían del formulario. Se corrigió agregando `total_venta`, `gastos_cosecha_totales`, `gasto_cosecha_ids`, `es_despacho_alm` y `lote_ids`. Auditadas todas las demás entidades: lotes, frambuesa (registros y finanzas), deudas, pagos y contrapartes ya persistían todo.

## Persistencia dual — la regla más importante

Cada entidad se guarda **en dos lugares**: un arreglo global en memoria espejado a `localStorage`, y una tabla de Supabase. Toda mutación tiene que escribir a ambos:

```js
gastos.unshift(gasto);
save();              // -> localStorage 'cc_gastos3'
sbSaveGasto(gasto);  // -> tabla 'gastos' (no-op si sbOnline es false)
```

Si agregas un campo nuevo a una entidad, hay que tocar **cuatro** lugares o el dato se pierde en el siguiente refresh (ver la regla de arriba: no basta con guardarlo en el arreglo en memoria):
1. el objeto que se construye al guardar
2. el `sbSaveX()` correspondiente (mapeo a snake_case)
3. el `.map()` de esa tabla dentro de `cargarDesdeSB()` (mapeo de vuelta a camelCase)
4. la columna en la tabla de Supabase

Los `sbSaveX`/`sbDeleteX` salen temprano si `!sbOnline || !sb`, así que la app funciona offline contra localStorage y simplemente no propaga.

### Convención de nombres entre capas

JS usa camelCase, Supabase usa snake_case: `fechaVal`↔`fecha`, `tipoCamote`↔`actividad`, `kgTotal`↔`kg_total`, `nominaCosechadores`↔`nomina_cosechadores`, `desc`↔`descripcion`. El mapeo se hace a mano en cada par `sbSaveX` / `cargarDesdeSB`.

`cargarDesdeSB()` lee de forma **tolerante**: acepta tanto el esquema nuevo (`negocio`/`actividad`/`fecha`/`categoria`) como el viejo (`loc`/`cultivo`/`fecha_val`/`cat`/`tipo_camote`). No romper ese fallback — hay datos históricos con el esquema viejo.

`fetchAllRows()` pagina de 1000 en 1000; usarla siempre en vez de un `.select()` pelón para tablas que crecen.

### Claves de localStorage

`cc_gastos3`, `cc_ingresos`, `cc_envios`, `cc_alm_lotes`, `cc_fram`, `cc_fram_fin`, `cc_fram_cosechas`, `cc_maiz`, `cc_intermediarios`, `cc_receptores_factura`, `cc_choferes`, `cc_deudas`, `cc_pagosdeuda`, `cc_contrapartes`, `cc_clientes`, `cc_proveedores`, `cc_proveedores_comer`, `cc_clientes_comer`, `cc_deudores`, `cc_acreedores`, `cc_bancos`, `cc_bancos_saldos`, `cc_programados`, `cc_trabajadores`, `cc_cats`, `cc_cats_ing`, `cc_presentaciones`.

## Modelo de negocios (`NEGOCIOS`)

Seis unidades de negocio, cada una definida por un par `(loc, cultivo)`. Esta indirección es la fuente de casi toda la confusión en el código:

| key | loc | cultivo | etiqueta en Supabase |
|---|---|---|---|
| `cam_jal` | jal | camote | Camote Jalisco |
| `cam_nay` | nay | camote | Camote Nayarit |
| `fram` | jal | fram | Frambuesa |
| `ofic` | ofic | ofic | Oficina |
| `com` | com | com | Comercializadora |
| `maiz` | maiz | maiz | Maíz |

- Un gasto **no guarda** su `negocio`; se deriva con `negKeyFromGasto(g)` a partir de `loc`+`cultivo`.
- Supabase **sí** guarda la etiqueta legible; el viaje redondo es `NEG_LABEL` (escribir) / `NEG_FROM_LABEL` + `NEG_LOCCULT` (leer).
- Solo camote tiene el eje extra `tipoCamote` (`'general'` | `'cosecha'`), que en Supabase se llama `actividad` (`'General'` | `'Cosecha'`).
- Ojo: `RSM_NEGOCIOS` (reportes) usa **otras** llaves (`camjal`, `camnay`) que no coinciden con `NEGOCIOS`.

## Ciclos agrícolas

El ciclo va del **1 de julio al 30 de junio** y se nombra por el año en que arranca: del 1-jul-2025 al 30-jun-2026 es el ciclo `2025-2026`. `CICLOS = ['2024-2025','2025-2026','2026-2027']`; si el negocio llega al 2027-2028 hay que agregarlo a mano a ese arreglo.

**El ciclo lo elige el usuario a mano, no lo calcula el código.** `registrar()` guarda tal cual lo que esté en el select `#f-ciclo`. Esto es intencional y se mantiene así por ahora.

Reglas que se derivan de eso:

- **Nunca recalcular ni sobrescribir `g.ciclo` a partir de la fecha.** Los registros conservan el ciclo con el que se guardaron, aunque no cuadre con lo que la fecha sugeriría. Un gasto de julio puede pertenecer legítimamente al ciclo anterior si así se capturó.
- `cicloFromFecha()` es solo un **fallback de lectura** para registros sin ciclo guardado, y el default que se propone en los formularios. No es la autoridad.
- No agregar migraciones ni "correcciones" masivas de ciclo. Si un registro se ve mal clasificado, se corrige a mano desde la UI.

Conceptualmente, **Oficina** es el único negocio cuyo ciclo corresponde limpio al calendario jul-jun (sus gastos no dependen de siembra ni cosecha), así que ahí la fecha sí lo determinaría bien. Pero en la práctica también se captura a mano, y **no existe ninguna rama de código que trate a `ofic` distinto al registrar**. Si algún día se automatiza, sería solo para ese negocio.

### Inconsistencia a tener presente

No todos los filtros tratan igual a un registro con ciclo vacío:

- **Estricto**, sin fallback (`g.ciclo===filtro`): Historial (`renderHis`), envíos, registros y finanzas de frambuesa. Un registro sin ciclo **no aparece** en ningún filtro que no sea `'todos'`.
- **Con fallback** (`g.ciclo || cicloFromFecha(g.fechaVal)`): reportes, EDR, resumen por negocio. Ahí el mismo registro **sí** aparece, clasificado por su fecha.

O sea: un registro sin ciclo puede estar invisible en Historial y a la vez sumando en el EDR. Al tocar filtros, revisar cuál de los dos estilos usa esa pantalla y no cambiarlo sin avisar.

### `finUsaCiclo()` está desactivado

`finUsaCiclo(neg)` (línea ~8532) es un stub que **siempre devuelve `false`**, así que el dashboard financiero agrupa por año calendario para todos los negocios, nunca por ciclo. Es el interruptor para volver a activar el agrupamiento por ciclo cuando se decida. No es un bug.

## Ingresos manuales

Agregado en ago-2026 (spec en `docs/superpowers/specs/2026-08-21-ingresos-manuales-design.md`). La pantalla Registrar abre con una sección **1. Tipo** (Gasto / Ingreso); el resto del formulario es idéntico para los dos.

**Un ingreso tiene la misma forma que un gasto pero vive en su propio arreglo y su propia tabla** (`ingresos` / `cc_ingresos` / tabla `ingresos`), **no** dentro de `gastos` con una marca de tipo. Es la decisión más importante del módulo y es por riesgo: **47 lugares del código suman el arreglo `gastos`**; meterlos ahí obligaría a filtrar en los 47, y el que se escapara contaría un ingreso como gasto y descuadraría un reporte en silencio. Con arreglo aparte, ninguno de esos 47 se toca.

La tabla `ingresos` espeja a `gastos` salvo `auto_gen` (un ingreso nunca se autogenera). Aplica la regla de los cuatro lugares igual que cualquier entidad.

**Categorías propias.** `CATS_ING` usa **las mismas siete llaves de lista** que `CATS` (`camote_general`, `camote_cosecha`, `fram`, `campo_general`, `ofic`, `com`, `maiz`), para poder reusar `catListaActual()` sin tocarlo; espejo en `cc_cats_ing` y tabla `categorias_ingresos` con llave `(lista, nombre)`. **Arrancan vacías y `cargarDesdeSB()` NO las siembra** si la tabla viene vacía — al revés que las de gasto, que sí se siembran con `CATS_DEFAULT`. Consecuencia buscada: en un negocio sin categorías, el formulario exige crear la primera con "+ Agregar nueva...".

`regTipo` (`'gasto'`|`'ingreso'`) es el estado del formulario y `catsActuales()` resuelve qué lista aplica. `selRegTipo()` cambia lista de categorías, texto del botón y numeración, y **reaplica `selNegocio(negocioSel)`** para mostrar u ocultar la sección Actividad sin duplicar esa lógica.

**Un ingreso no tiene Actividad ni Sector** (ago-2026). Aunque el negocio sea camote, el paso "Actividad" no aparece (y con él se va Sector, que cuelga de Cosecha): `selNegocio()` solo muestra `#tipo-sec` si `n.esCamote && !esRegIngreso()`, y `updateStepNumbers()` usa el mismo `&&` para recorrer la numeración. El registro guarda **siempre** `tipoCamote:null` y `sectores:[]` — al crear, al editar, en `sbSaveIngreso()` (manda `actividad:null` y `sector:''`) y al leer en `cargarDesdeSB()`, que **ignora** lo que traiga la columna por si algún registro viejo alcanzó a guardarse con "General". En el detalle del historial las dos filas se pintan con guión. `editarGasto()` no llama `selTipo()` cuando edita un ingreso.

Consecuencia: en camote los ingresos usan siempre la lista `camote_general`; la lista `camote_cosecha` de `CATS_ING` queda inalcanzable (se dejó por simetría con `CATS`, y estaba vacía cuando se hizo el cambio).

**El registro lleva `tipo`** (`'gasto'`|`'ingreso'`) en memoria, en localStorage y en Supabase (columna `tipo` en `gastos` e `ingresos`, con las etiquetas legibles `Gasto`/`Ingreso`). Es **redundante a propósito** — la tabla y el arreglo ya dicen cuál es — y por eso `sbSaveGasto()`/`sbSaveIngreso()` lo escriben **constante**, nunca desde el objeto: así ningún gasto puede acabar marcado como ingreso. El detalle del historial abre con la fila **Tipo** antes de Negocio, con fallback a `hisEsIngreso()` para los registros guardados antes de que el campo existiera.

**Dónde suman y dónde no:**

- **Sí:** Resumen (vía `ingManualesNeg(negKey, ciclo)`, que espeja los filtros de `rsmSumaGastos`) y los cinco caminos del EDR. **Oficina estrenó tarjetas de Ingresos y Utilidad**; antes solo tenía Gastos.
- **No:** la pestaña **Gastos** de Finanzas (es un reporte de gastos y así se queda), el total del encabezado, y `renderRcmComerOps()` — su "ganancia por kg vendido" se distorsionaría con ingresos que no son venta de camote.

**Historial:** `hisTabSel` alterna las pestañas Gastos / Ingresos y `hisFuente()` decide de qué arreglo lee `renderHis()`. Borrar y editar despachan por `hisEsIngreso()`, lo cual es correcto porque el modal siempre se abre desde la pestaña que se está viendo. `editarGasto()` llama `selRegTipo()` **antes** que `selNegocio()`: el tipo define de qué lista salen las categorías.

## Categorías

`CATS_DEFAULT` son solo semillas de fábrica. **La tabla `categorias` de Supabase manda**: si trae filas, sobreescribe `CATS`; si viene vacía, se siembra con los defaults. `catListaActual()` elige qué lista aplica según el negocio y `tipoCamote` seleccionados en el formulario.

Los colores de categoría (`catColor()`) buscan en `CAT_COLORS` por nombre normalizado (`normCat()` quita acentos y baja a minúsculas); si no existe, deriva un color estable hasheando el nombre contra `CAT_PALETTE`.

## Módulo de deudas

Rediseñado en ago-2026 (spec en `docs/superpowers/specs/2026-08-07-modulo-deudas-design.md`).

**Catálogo único de clientes** (ago-2026). Cada cliente vive en `contrapartes` con `{nombre, tipo, clave, modo, moneda, tipoCambio, diasCredito, categoria}` y se busca **solo por nombre**: `getContraparte(nombre)`, `cpModo(nombre)`, `cpMoneda(nombre)`, `cpDiasCredito(nombre)`, `cpCategoria(nombre)`. **El mismo cliente sirve para cuentas por cobrar y por pagar**, con un solo ID, modo, moneda y tipo de cambio. La `clave` es un ID corto que asigna el usuario a mano (ej. `Clem`, `AgrLB`), único, con mayúsculas/minúsculas respetadas. Registrar deudas exige elegir un cliente del catálogo.

El `cobrar`/`pagar` **sigue existiendo, pero como dirección de cada movimiento** (`deuda.tipo`, `pago.tipo`), nunca como clasificación del cliente. Las pantallas Por cobrar / Por pagar no cambiaron.

**`contrapartes.tipo` ya no clasifica.** La tabla de Supabase está llaveada por `(nombre, tipo)`, así que la columna sigue ahí y se escribe siempre con la constante `CP_TIPO = 'cliente'`. Migración de ago-2026: se borró la ficha vacía de Clemente Duarte (era el único nombre en los dos lados, sin ID y sin movimientos) y se puso `tipo='cliente'` en las 10 restantes. Nada se huerfanó — ninguna tabla tiene FK a `contrapartes`, y las deudas/pagos enlazan por *nombre*.

Dos candados que **no hay que quitar**, porque un caché viejo de `localStorage` todavía trae fichas con `tipo:'cobrar'`/`'pagar'`:

- `sbSaveContraparte()` escribe **siempre** `CP_TIPO`, nunca `c.tipo`: con el tipo viejo crearía una segunda fila en Supabase junto a la unificada.
- `dedupContrapartes()` colapsa por nombre al leer (de localStorage y de `cargarDesdeSB`) y normaliza el tipo. Gana la ficha con ID, y entre esas la de modo `corriente` — la que alguien configuró a mano.

**`renderDeudas()` ya no siembra las pestañas desde el catálogo.** Antes agregaba las contrapartes de ese tipo aunque no tuvieran movimientos; con el catálogo unificado eso pondría los 10 clientes en **las dos** pestañas con saldo cero. Ahora una cuenta aparece cuando tiene su primer movimiento de esa dirección. Un cliente recién dado de alta se ve de inmediato en Clientes → Historial, no en las pestañas.

**El formulario de cargo manual** (`deuda-registrar-sec`) usa un `<select>` de solo elección para el cliente (`dr-contraparte`, poblado por `renderDrContraparteSelect()`/`drContraparteLista()` con el catálogo completo) — no se puede escribir un nombre libre ni dar de alta desde ahí, y cambiar el tipo de deuda no vacía la selección. **Solo registra cargos**: la caja "Movimiento" (Cargo / Abono-Pago) se quitó en ago-2026 porque su opción de abono llamaba exactamente a la misma `registrarPagoDeuda()` que el botón "Registrar pago" de la cuenta, pero a ciegas —sin ver el saldo— y además tiraba el campo Factura, que los pagos no guardan.

**`abrirEditarContraparte(nombre, contexto, tipoRetorno)`** es el modal único de edición —ID, modo, moneda, tipo de cambio, plazo de crédito y categoría comercial/financiera—, reutilizado en dos contextos: `'cuenta'` (default, desde el ⚙️ de una cuenta en Cobrar/Pagar — al cerrar vuelve a esa cuenta, y `tipoRetorno` es lo único que dice a cuál) y `'clientes'` (desde el catálogo — al cerrar vuelve ahí). `_ecTipo` guarda ese retorno y se satura a `cobrar`/`pagar`, porque `deudaTabSel` puede venir en `'registrar'` y `abrirDeudaContraparte('registrar')` no pinta nada. No editar el `nombre` de un cliente: es lo que enlaza con sus `deudas`/`pagos_deuda` existentes; cambiarlo huerfanaría esos movimientos.

**Dos modos por cuenta**, guardados en `contraparte.modo`:

- `fifo` (facturas con abonos): cada cargo es una factura; `calcContraparte()` aplica los abonos de la más antigua a la más reciente. En estas cuentas `monto` ya es el neto (cargo + interés − nota de crédito); `interes`/`nc` quedan informativos y desglosados en `items`.

  **Un abono puede dirigirse a un cargo concreto** (ago-2026). El pago guarda en `dirigidoA` el **id de la deuda** destino; vacío = FIFO de siempre, que sigue siendo el default. El campo ya existía en el modelo y ya persistía (columna `dirigido_a` de `pagos_deuda`, mapeada en los dos sentidos) pero nunca se llenaba ni se leía — este cambio solo lo conectó, sin tocar el esquema.

  Hacía falta porque los proveedores de comercializadora (Pollo, Agroproductos los Blancas) acumulan **una deuda por envío**, y sin esto todo abono caía forzosamente en la compra más vieja.

  `calcContraparte()` aplica primero el monto dirigido a su cargo y **lo que sobre sigue por FIFO** — no se queda como saldo a favor. Es deliberado: un abono mayor al saldo de ese envío debe seguir sirviendo para pagar, no desaparecer del saldo. Si la deuda destino ya no existe (se borró), el pago entero cae a FIFO por la misma razón.

  **Reparto guardado de pagos históricos** (13-nov-2026). `pago.aplicaciones` = `[{deudaId, monto}]` (columna `pagos_deuda.aplicaciones` jsonb, cuatro capas cableadas). `calcContraparte()` lo aplica **antes que nada**, tal cual; lo que sobre sigue por dirigido/FIFO. **La app no lo genera ni tiene UI para él**, a propósito: el usuario ya paga al más antiguo y no quiere botones de más. Existe solo para que los 45 pagos de B&M (`2025/001`-`2026/029`) coincidan con sus complementos de pago, que en 2025-26 repartían a mano y saltándose envíos. Se cargó desde *Control B&M* del Excel y se verificó folio por folio: cero diferencias, saldo sin cambio. Como lleva `deudaId`, si se borra y recrea una deuda con otro id ese tramo cae a FIFO; las derivadas de envío reusan su id (`e.id*10+2`), así que reguardar el envío no lo rompe. **`simularAplicacionPago()` no necesita saberlo**: trabaja sobre los pendientes que ya devuelve `calcContraparte()`.

  El selector `#dp-dirigido` lo pinta `dpAplicarASelect()`, y **solo aparece en cuentas `fifo` con dos o más cargos pendientes**: en `corriente` el saldo es corrido y no hay a qué dirigirlo, y con un solo pendiente el destino es obvio. Cada opción lleva `folioExterno · folio de negocio`, porque un despacho que cruza negocios crea dos cargos con el **mismo** Folio Cliente y sin el folio de negocio serían indistinguibles en la lista (ver "Folio Negocio junto al Folio Cliente"). En el detalle de la cuenta, un abono dirigido se marca con la etiqueta `dirigido`.
- `corriente` (cargos y abonos): `calcCorriente()` lleva saldo corrido = Σ(monto + interes − nc) − Σ(abonos). Puede ser negativo (a favor de la contraparte, ej. Clemente Duarte). El detalle se pinta como estado de cuenta en `renderModalCorriente()`.

`calcSaldoCuenta()` despacha por modo y es lo que usan las tarjetas (`renderDeudas`), que muestran clave, insignia USD, mini-barra de antigüedad, el vencido bajo el saldo y una sección "Historial (saldadas)" al fondo. `abrirDeudaContraparte()` es el dispatcher del modal; `abrirEditarContraparte()` (⚙️ en el título) edita clave/modo/moneda/tipo de cambio.

**Centavos en movimientos reales** (nov-2026, a pedido): cartera (tarjetas, tabla y KPIs), catálogo de Clientes y toda la pantalla de la cuenta (`dcta*`, "Aplicar a", vista previa del pago) pintan con `fmt2()` / `fmtMon2()` —siempre 2 decimales—, no con `fmt()`/`fmtMon()`. El **Flujo** (paneles, semanas, cajas de captura) se quedó con `fmt()` sin centavos: son proyecciones, no movimientos. Los documentos compartibles ya usaban `docMon()` con 2 decimales.

**Moneda.** Cuentas USD (Bioterra): movimientos y saldo en dólares (`fmtMon`/`fmtUSD`); el equivalente MXN es informativo con `contraparte.tipoCambio` editable. Los KPIs convierten USD→MXN con ese tipo de cambio.

**Regla de negocio (fletes):** el flete de **compra** NO se carga a la cuenta por pagar del proveedor (se paga aparte); `sincronizarDeudasEnvio()` no lo incluye. El flete de **venta** SÍ se le carga siempre al cliente, en los tres negocios de camote — jal, nay y com por igual.

Ojo (ago-2026): hasta este cambio, la rama `com` de `sincronizarDeudasEnvio()` excluía el flete de venta, así que el envío sumaba el flete a su total pero la cuenta por cobrar salía sin él — **toda** operación de comercializadora cobraba de menos, no solo los despachos de almacén. No hubo migración: el único caso histórico con flete de venta ya estaba capturado bien.

**Folio Negocio junto al Folio Cliente en la cuenta.** `deudaFolioNegocio(d)` busca el envío por `d.refId` y devuelve su `e.num` (vacío si no hay envío, o si ya es igual al `folioExterno`). Se pinta en las dos vistas de cuenta — `abrirDeudaContraparte()` (fifo) y `renderModalCorriente()` (corriente) — porque el modo depende de la contraparte, no del origen del movimiento. Hace falta porque un despacho que cruza negocios crea **dos** cargos con el **mismo** Folio Cliente, y sin distinguirlos se leen como una captura duplicada. Es derivado: sin campos ni columnas nuevas.

**Mismo Folio Cliente = un bloque** (nov-2026, a pedido). Una venta puede capturarse como dos operaciones (B&M/2026/028 = Comer/2026/009 + 010, compradas al Pollo a precios distintos): el proveedor ve cada compra por su folio de compra, el cliente ve una sola venta. `agruparPorFolioCliente(filas,tipo)` (solo `cobrar`) junta los renglones de `calcContraparte()` con el mismo `folioExterno` en uno con `grupo:true`, `miembros`, `lineas` (de `docLineasVenta()` de cada uno), pagos sumados por pago y **saldo corrido recalculado sobre el total**; el que vence primero manda en plazo y días de atraso. Lo usan la tabla de la cuenta (chips incluidos), `docEstadoFifo()` y la nota de pago (`docAplicacionPago()`). **Solo presentación**: la aplicación de pagos sigue cargo por cargo, y "Aplicar a" del pago sigue listando cada cargo con su folio de negocio. En la franja del grupo van Nota y Plazo de cada operación.

**Cargo importado con varias entregas** (nov-2026). Un folio del Excel podía llegar en varios días (B&M/2025/008: 21, 24 y 27 oct). Cada item de `deuda.items` puede traer `fecha` y `kg` (dentro del jsonb, sin columna nueva); `docLineasVenta()`/`docLineasCompra()` los pasan y la tabla de la cuenta y el estado de cuenta pintan la fecha del renglón (`x.fecha||d.fecha`) y el precio derivado monto/kg. **La fecha del cargo es la de la última entrega**: con ella sale en el historial y desde ahí corre el plazo. Cargados el 13-nov-2026 desde la pestaña *Control B&M* en B&M/2025/008, 009, 010 y 2026/006.

**Kg de los demás importados de B&M** (18-nov-2026): los 34 cargos importados de B&M (2025/001 a 2026/022) ya traen `kg` en cada item, sacados de su envío; los fletes no llevan kg. Los cargos **no se ligaron** al envío (siguen sin `refId`, con `ref_kind:'importada'`) a propósito: ligarlos haría que reguardar el envío los cambiara por uno con otro id, y los repartos de `pago.aplicaciones` caerían a FIFO. En 2026/019 y 020 el Excel traía todo como Blanco y se separaron en Blanco y Amarillo, los dos a $10, como dice el envío. A los envíos `Comer/2025/001`-`007` y `Comer/2026/001` se les puso su Folio Cliente (`B&M/2025/001`-`007`, `B&M/2026/001`), que estaba vacío. **Nota de envío en importados:** `docTieneNota(d)` muestra el botón en cargos por cobrar con envío **o** con items que traigan kg; `docNotaEnvio()` ya los dibujaba por el fallback de `docLineasVenta()`.

**Histórico importado.** Los movimientos migrados del Excel original tienen `ref_kind:'importado'` (o `'importada'`) e ids `9000000000000xx` y `17000000000xx`. La migración fue única (ago-2026); no hay código de importación de Excel en la app.

**El envío adopta a su cargo importado** (sep-2026). Un cargo importado y el envío que lo originó son **el mismo movimiento**, pero el importado no tiene `refId`, así que `borrarDeudasDeEnvio()` no lo veía: reguardar un envío histórico generaba el suyo y **la venta quedaba contada dos veces** en la cartera. Pasó con `ProdNay/2026/013` / `B&M/2026/023`.

`adoptarImportadasDeEnvio(nuevas)` retira el importado cuando el envío genera el suyo. Manda el del envío: trae ciclo, folio de negocio y se resincroniza solo. El match es **(tipo, contraparte, folio externo)** — un Folio Cliente identifica una venta — y **sin folio no adopta nada**, para no borrar por coincidencia. Un importado de otro cliente con el mismo folio no se toca.

**No hubo migración masiva**: había 27 envíos vivos con cargo importado del mismo folio y solo uno estaba duplicado. Cada uno se limpia solo la próxima vez que se guarde ese envío.

### Reembolso de saldo a favor (22-dic-2026)

Cuando un cliente paga de más y se le regresa dinero (o un proveedor nos lo regresa). **Se guarda como deuda de la misma dirección con `refKind:'reembolso'`** (columna `ref_kind`, sin esquema nuevo), folio `REEMBOLSO/<ID>/<año>/<n>` (`generarFolioReembolso()`), `origen:'manual'`. `esReembolso(d)` lo identifica.

- **No es un cargo**: `calcContraparte()` lo saca de los cargos (los pagos nunca se le aplican por FIFO) y lo procesa en orden de fecha+id junto a los pagos, tomando del saldo a favor de ese momento (`favorDespues`). Devuelve aparte `reembolsos` (misma forma que un renglón + `reembolso:true`). Lo que no alcanzó saldo a favor se cubre con el sobrante final y, si aún falta, queda como saldo pendiente (entra a `saldoTotal` y a `cuentaPendientes()`). Las cuentas `corriente` no cambian: ahí suma como cargo al saldo corrido, que da lo mismo.
- **Botón "Devolver saldo a favor"** en `dctaHeadHtml()`, solo si `cuentaAFavor()` > 0.5 → `abrirReembolso()` / `confirmarReembolso()`, que no deja pasar del saldo a favor.
- **Dónde se ve:** un renglón propio (`tr.reemb`) en la tabla de la cuenta ("Todos los cargos"), con monto negativo, "a favor $X" y estatus *Reembolso*; mezclado por fecha con los pagos en la pestaña Pagos (`dctaMovsHtml(pagos, palabra, reembs)`); en el estado de cuenta completo un renglón; en el historial en la columna de pagos, en negativo y rojo. `docResumenCuenta()` lo resta de lo pagado, no lo suma a lo facturado. Nunca sale en Pendientes, vencidos, "Aplicar a" ni en la nota de pago.
- Los 4 de Clemente Duarte se marcaron así el 22-dic-2026.
- **Prueba en Clemente (22-dic-2026, a pedido): todo dentro de un envío.** Un pago con `aplicaciones:[{deudaId, monto, todo:true}]` deja el monto **entero** en ese cargo aunque lo pase (el saldo del bloque baja a negativo = "a favor"), y un reembolso con `refId` = id del cargo se pinta **dentro de ese bloque** (renglón con `sube:true`, el saldo regresa hacia cero) y ya no sale suelto (`anclado:true`). Al final, lo que sobró en el bloque pasa a los cargos pendientes por antigüedad con un renglón en cada lado ("Saldo a favor aplicado a…" / "Saldo a favor de…"); lo que aún sobre es saldo a favor de la cuenta. Ese paso (`traspasar()`, dentro de `calcContraparte()`) corre **antes de aplicar cada pago nuevo** y otra vez al final: cuando solo corría al final, un pago nuevo liquidaba un cargo que ese sobrante ya había pagado y la nota de pago salía mal (26-dic-2026, `PAGO/Clemente/2026/005`). Los renglones de reembolso y traspaso llevan un `pago` de mentira (`id` 'r…'/'t…') para que la tabla y el estado de cuenta los pinten igual que un pago. En Clemente: 60,000, 80,300 y 115,000 y los 4 reembolsos van en `Clemente/2026/002`; el sobrante de 23,951 paga el 003. Sus notas "Transferencia Clemente - GVF" se dejaron vacías, para que digan "Pago" como en B&M.

### Folio de compra (sep-2026)

**Las cuentas por pagar de compras llevan su propio folio, `Compra/<ID del proveedor>/<año>/<consecutivo>`** (ej. `Compra/Pollo/2026/001`), no el Folio Cliente de la venta. Dos compras vendidas juntas comparten folio de venta, pero cada una tiene su folio de compra y su Folio Negocio. De paso, el proveedor ya no ve el folio del cliente en sus documentos.

- **Vive en el origen, no en la deuda**: `envio.folioCompra` (columna `envios.folio_compra`) para operaciones de comercializadora y `lote.folioCompra` (`alm_lotes.folio_compra`, el mismo en todos los lotes de la compra) para compras de almacén. `sincronizarDeudasEnvio()` y `sincronizarCompra()` lo copian a `folioExterno` del cargo. Como las deudas se borran y recrean en cada guardado, guardarlo solo en la deuda lo perdería al cancelar y reactivar.
- **Se asigna al guardar** (`guardarOperacionComer()` / `guardarCompraAlm()`) con `folioCompraVigente()`: al reeditar conserva el folio mientras no cambie el proveedor ni el año; si cambia alguno, toma el siguiente de la nueva serie. `sincronizarDeudasEnvio()` **no** asigna: los demás caminos (reactivar, mandar a almacén) guardan el envío antes de sincronizar y una segunda escritura competiría con la primera.
- **El consecutivo** (`siguienteFolioCompra()`) es por proveedor y año, y sale de todo lo que ya trae folio de compra: cargos, envíos y lotes. Un envío cancelado conserva el suyo, igual que su Folio Negocio.
- El ID es la `clave` de la ficha; **sin clave se usa el nombre** para no dejar la compra sin folio.
- Los cargos manuales y los importados no se numeran solos.

### Folio Cliente automático (nov-2026)

El **Folio Cliente** de los tres formularios de venta (`vf-folio` jal/nay, `cf-folio` comercializadora, `dg-folio` despacho de almacén) **se propone solo** al elegir el cliente: `<ID del cliente>/<año>/<consecutivo>`, ej. `B&M/2026/039`. **Sin la palabra "Venta"**, a propósito: lo ve el cliente y debe seguir la numeración que ya existe (decisión del usuario, permanente, no solo 2026).

- `folioClientePrefijo()` / `siguienteFolioCliente()` / `folioClienteProponer()` y los atajos `folioClienteVf/Cf/Dg()`, junto a las del folio de compra. Conteo **por cliente y año**; el máximo sale de `envios.folio` (cancelados incluidos) y de los cargos `cobrar` (`deudas.folioExterno`, importados incluidos). ID = `clave` de la ficha, sin clave el nombre.
- **Solo pisa una caja vacía o una que puso la propia app** (`data-auto` guarda el último valor propuesto). Un folio escrito a mano o el de un envío que se reedita no se toca. Al guardar se refresca solo el automático (`folioCliente*(true)`), por si cambió la fecha o el año.
- Sin migración: los envíos viejos sin folio no se renumeran.
- El conteo no distingue mayúsculas. Las listas de cliente de Registro y del despacho muestran la `clave` delante del nombre (`cliConIdHtml()`).
- **Clemente Duarte (22-dic-2026):** se llamaba "Clemente" en `clientes` y en 3 envíos de Jalisco: se unificó a "Clemente Duarte". Su ID pasó de `Clem` a `Clemente`. Sus folios `CLEM/2026/001`-`003` se renombraron a `Clemente/2026/001`-`003`, y ese folio se les puso a los cargos importados del mismo envío (ids `…014`, `…015`, `…020`) para que reguardar el envío los adopte y no duplique la venta. El importado del 003 se corrigió a $23,951, como el envío. Su cuenta pasó de `corriente` a `fifo` (como B&M); los tres cargos de venta llevan `kg` en sus items. Los 4 "Reembolso por Excedente de Pago" (dinero que se le devolvió por pagar de más) siguen como cargos por cobrar, con folio `REEMBOLSO/Clemente/2026/001`-`004`, y sus pagos pasaron a `PAGO/Clemente/2026/…`. El reembolso 004 se bajó de $37,105 a $37,104 (a pedido) para compensar el peso del 003: la cuenta queda en cero.

**Migración de sep-2026:** se numeraron a mano las compras de Pollo (001 = compra de almacén del 10 ago, 002-005 = `Comer/2026/009`-`012`) y de AgrLB. Las de AgrLB del 13 mar, 26 mar y 4 may existían dos veces: como envíos (`Comer/2026/002`-`004`, con proveedor escrito «Los Blancas») y como cargos importados del Excel, **uno por variedad**. Los envíos se renombraron a «Agroproductos los Blancas» y ahora generan su cargo `com_pagar` (001-003); los cinco importados se borraron. Los montos cuadraron al centavo. Las etiquetas de variedad del Excel del 4 may venían cruzadas; mandan las del envío. `Comer/2026/005` y `007` quedaron como 004 y 005. Los envíos viejos de comercializadora sin cuenta por pagar («Los Blancas» 2025, Clemente Duarte, Claudia Guillen) se dejaron **sin folio**: lo reciben la próxima vez que se guarden.

### El alta espera al borrado (carrera de ids)

**Las deudas derivadas reusan el id de lo que reemplazan**: las de un envío son `e.id*10+1` (pagar) y `e.id*10+2` (cobrar), y la de una compra de almacén `compraId*10+1`. `sincronizarDeudasEnvio()` y `sincronizarCompra()` **borran y recrean**, así que el `DELETE` y el `UPSERT` van contra la **misma fila**.

Los helpers `sbDeleteDeuda`/`sbSaveDeuda` son `async` y se llamaban sin esperar, así que el orden de llegada al servidor no estaba garantizado: **cuando el DELETE llegaba después del UPSERT, borraba la fila recién escrita** y el envío quedaba sin cuenta por cobrar *ni* por pagar. Sin un solo error en consola, porque las dos peticiones respondían bien por separado.

Mordió en sep-2026 al estrenar «Mandar a almacén»: ese camino llega a `sincronizarDeudasEnvio()` con menos trabajo async intermedio que los formularios, y destapó la carrera. Se perdieron las dos deudas de `Comer/2026/005`; se recuperaron reguardando el envío.

Por eso `borrarDeudasDeEnvio()` **devuelve la promesa** de sus `DELETE` y el alta va encadenada (`borrado.then(...)`); `sincronizarCompra()` hace lo mismo con `borradoCompra`. **No volver a llamar `sbSaveDeuda()` dentro del mismo `forEach` que dispara los borrados.** Quien solo borra (`delEnvio`, cancelar) puede ignorar la promesa.

Los gastos `autoGen` no tienen este problema: se recrean con ids nuevos (`Date.now()+n`), no con el del que se borró.

### Plazo de crédito y antigüedad de saldos

Fase 1 del rediseño de cobranza (ago-2026, spec en `docs/superpowers/specs/2026-08-28-rediseno-cobranza-design.md`).

**El plazo va en cascada**, resuelto por `deudaPlazo(d)`: manda `d.plazoDias` (columna `deudas.plazo_dias`), si no `cpDiasCredito(d.contraparte)` (columna `contrapartes.dias_credito`), si no `PLAZO_DEFAULT` = 30. Con nada capturado todo se comporta como antes, así que **no hubo migración**. Los dos campos guardan **vacío como vacío, nunca 30**: el default vive en un solo lugar y cambiarlo mañana no obliga a tocar ficha por ficha.

Se edita en dos lados: el del cliente en `abrirEditarContraparte()` (⚙️ de la cuenta o ✏️ del Historial de Clientes), y el de un cargo suelto en `abrirEditarPlazoDeuda(id)`, que se abre desde el "editar" de ese cargo en el modal de la cuenta y regresa a ella al cerrar.

**Todo lo demás es derivado, sin columnas nuevas:** `deudaVence(d)` (fecha + plazo), `deudaDiasVencido(d)` (**positivo = días vencido, negativo = días que faltan** — es fácil equivocarse de signo), `agingBucket(dias)` con los cinco tramos de `AGING_TRAMOS` (corriente · 1-30 · 31-60 · 61-90 · +90), `agingCuenta(tipo,nombre)` y `agingCartera(tipo)`.

**Las cuentas `corriente` también entran a la antigüedad**, y ahí está la sutileza: `agingCuenta()` no puede apoyarse en `calcContraparte()` porque esas cuentas no llevan saldo por cargo. Deriva el pendiente aplicando los abonos del cargo más viejo al más nuevo, que es lo mismo que hace el saldo corrido, así que **Σ(pendiente por cargo) = `max(0, saldoTotal)`** por construcción — la antigüedad nunca puede contradecir el saldo que muestra la tarjeta. Verificado con Nacho: $123,769 por los dos caminos. Un cargo con neto negativo (nota de crédito mayor que el cargo) se trata como abono, no como cargo.

`agingCartera()` convierte USD a MXN con el tipo de cambio de la ficha, igual que el total que ya mostraba la pantalla; una cuenta USD sin tipo de cambio capturado aporta cero, que es el comportamiento que ya existía.

**`diasDeudaBadge(d)` ahora recibe la deuda, no la fecha**, usa la cascada y **se muestra en las dos direcciones y en todos los orígenes**. Antes traía el 30 en duro y solo salía en cargos `cobrar` de camote/comercializadora: un pagaré vencido a proveedor importa igual que uno por cobrar.

Colores: `--rojo` / `--rojo-bg` / `--rojo2` en los dos temas, para que la escala de antigüedad no dependa de hex crudos. `AGING_TRAMOS[].col` es la fuente única de esos colores — la barra de la cartera, la mini-barra de cada tarjeta y la insignia leen de ahí.

### Cartera: tabla en escritorio, buscador, orden y filtro

Fase 2 del rediseño de cobranza (ago-2026, mismo spec que la fase anterior).

**Misma data, dos vistas.** `renderDeudas()` sigue armando `lista` (todas las cuentas de esa dirección) y ahora también `vista` (la filtrada/ordenada por lo que haya en `#deuda-search` / `#deuda-orden` / `#deuda-filtro`). `pintaCard()` y `pintaFila()` reciben el mismo objeto `x` y pintan tarjeta y renglón de tabla respectivamente — **hay que tocar las dos** si cambia un dato que se muestra. El toggle entre una y otra es puro CSS (`#deuda-list` / `#deuda-table-wrap`, `@media (min-width:700px)`), no JS: las dos siempre están pobladas, solo una es visible según el ancho.

**El filtro por default es "con saldo"** (oculta lo saldado) — cambio de comportamiento a propósito respecto de antes, donde el historial saldado siempre se pintaba debajo. Con "todas" se recupera ese comportamiento viejo completo, header incluido. "Solo con vencido" es el tercer filtro, para la sesión de cobranza del día.

**El buscador filtra por nombre, ID o folio** (`x.folios`, precomputado por cuenta uniendo `folioExterno`+`factura` de todos sus cargos de esa dirección) — se aplica **después** del filtro de saldo, así que buscar un cliente saldado con el filtro en "con saldo" da "sin resultados": es intencional, no un bug.

**`eqSaldo()`/`eqVencido()`** convierten USD a MXN con el tipo de cambio de la ficha antes de ordenar o sumar — sin esto, ordenar "por saldo" mezclaría escalas de las dos monedas.

La tabla reusa la clase `.fintab` / `.fintab-wrap.auto` que ya usa Finanzas (Reportes → Frambuesa), no un componente nuevo.

**Sep-2026: la cartera se limpió.** La tabla quedó en cuatro columnas —**ID · Cliente · Saldo · Vencido**— y arriba tres KPIs (Total · Vencido · Vence esta semana). Se quitaron, a pedido del usuario, la barra de antigüedad de la cartera (`#deuda-aging` ya no existe), la tarjeta "Cargo más viejo", las columnas Antigüedad / Cargo más viejo / Plazo / Últ. abono, y la mini-barra de cada tarjeta en móvil: le robaban atención al saldo y al vencido, que son los dos números con los que decide a quién marcarle.

**Los cálculos de antigüedad siguen vivos** (`agingCuenta`, `agingCartera`, `agingBucket`, `AGING_TRAMOS`, `deudaVence`, `deudaDiasVencido`): alimentan el vencido de la cartera y el Flujo de efectivo. Lo único que se dejó de pintar es la barra. `agingBarHtml()` y `agingMiniHtml()` quedaron sin uso; se conservan por si vuelve a pedirse.

La barra de controles lleva además un botón **+ Cargo** que abre el formulario de cargo manual ya con la dirección de la pestaña puesta (`nuevoCargoManual()`).

### Estado de cuenta: pantalla propia, no modal

Fase 3 del rediseño de cobranza (ago-2026, mismo spec).

**La cuenta dejó de ser un modal y es la pantalla `#sc-deudacta`.** `renderModalFifo()` y `renderModalCorriente()` **ya no existen**; los reemplazan `renderCuentaDeuda()` (dispatcher), `dctaHeadHtml()` (encabezado común a los dos modos) y `dctaBodyFifo()` / `dctaBodyCorriente()`. `tituloModalCuenta()` también se borró. El motivo es tamaño: con 40 cargos el modal de 480px era inmanejable, mientras la pantalla de atrás ya usaba 1400px.

`goSc()` conoce `'deudacta'`, pero es **hija de Deudas**: no tiene botón en la barra inferior, deja `nav-deudas` marcado y, si se entra sin `deudaModalNombre` puesto, cae de vuelta a `'deudas'` — sin ese guard, un `goSc('deudacta')` suelto pintaría una pantalla vacía.

**Dos puntos de entrada, y la diferencia importa:**

- `abrirDeudaContraparte(tipo,nombre)` — sigue siendo el único punto de entrada desde fuera. **Resetea** `dctaFiltro='pend'` y `dctaAbierto={}`.
- `refrescarCuentaDeuda()` — repinta **conservando** filtro y filas desplegadas. Es lo que llaman los retornos de los sub-modales (⚙️ contraparte, editar plazo, registrar pago, deshacer pago, borrar cargo). Si esos usaran `abrirDeudaContraparte`, cada acción te regresaría a "Pendientes" con todo colapsado.

Los dos hacen `closeModal()` al entrar: los sub-modales siguen viviendo en el `#overlay` de siempre, ahora **encima** de la pantalla.

**Nov-2026: la tabla de las cuentas fifo es tipo Excel** (`dctaExcelHtml()`), a pedido del usuario, que llevaba así el registro de AgrLB en Excel. Un bloque por cargo: franja con el folio (más folio de negocio y factura, y las acciones Nota de envío · Plazo · Eliminar), un renglón por variedad con **Peso bruto · Desc. · Peso neto · Precio/kg · Monto**, el subtotal del cargo en rojo, los pagos que se le aplicaron con el **saldo bajando renglón por renglón**, y el **Estatus** a la derecha abarcando todo el bloque (Liquidado verde / Pendiente con días vencido). Al final, Total vencido y Total a pagar/cobrar. Las variedades salen de **`docLineasCompra()` / `docLineasVenta()`** —las mismas de los documentos compartibles, así que tabla y documento no pueden contradecirse— y los pagos y saldos de `calcContraparte()` (`s.pagos[].saldoDespues`). Los cargos importados no traen pesos: muestran solo el monto. El descuento se redondea a entero, como el Excel. La tabla vieja (una fila por cargo con detalle desplegable) quedó en `dctaTablaFifoVieja()` sin uso, y `dctaDetalleHtml()` también quedó sin llamador. Las cuentas `corriente` no cambiaron.

**Cambiar de lado dentro de la cuenta** (22-dic-2026, a pedido, por Clemente: le compramos y le vendemos). Si el otro lado tiene cargos o pagos (`dctaTieneLado()`), el encabezado lleva dos botones juntos **Nos debe $X · Le debemos $Y** (`dctaLadosHtml()`, clase `.dcta-lados`) en lugar del chip Por cobrar/Por pagar; `dctaCambiarLado()` abre el otro lado con `abrirDeudaContraparte()`. Los dos lados siguen siendo cuentas separadas (tabla, pagos y documentos propios): **no se mezclan en un solo saldo**, a propósito, para que el cliente no vea precios de compra en sus documentos.

**La cuenta abre en Pendientes** (`dctaFiltro='pend'`); un rato abrió con todos los cargos y el usuario pidió volver a Pendientes.

**Sin tarjeta de saldo** (nov-2026, a pedido: "esa información me la muestra abajo"). `dctaHeadHtml()` ya no pinta la tarjeta con Saldo pendiente / Vencido / Pendientes: es **un solo renglón** (`.dcta-top`) con el cliente a la izquierda —ID, nombre, *Por cobrar/Por pagar*, USD y ⚙️— y los botones **Documentos** y **Registrar pago/abono** a la derecha (en celular bajan a ocupar el ancho). El saldo se lee en las cajas de totales de abajo, que ahora también tiene la cuenta corriente (`dctaBodyCorriente()`: Total vencido y Nos debe / Le debemos / A su favor), porque sin la tarjeta se quedaba sin saldo a la vista. La tarjeta vieja quedó en `dctaHeadTarjetaHtml()` sin uso.

**Ventana fija con scroll** (nov-2026, a pedido). Las tres tablas de la cuenta —la tipo Excel (fifo), la de cuenta corriente y la lista de Pagos— llevan la clase `.dcta-scroll`: alto fijo `max(320px, 100vh − 355px)` (calculado para que la página entera quepa en pantalla con los totales a la vista; si cambia lo que va arriba o abajo de la tabla, hay que recalcularlo), scroll propio y encabezados `sticky`. **Van en orden cronológico** —lo viejo arriba, lo nuevo abajo, para que el saldo corrido se lea igual— y **`renderCuentaDeuda()` las baja al fondo al pintar**, así abren mostrando lo más reciente y se sube para ver lo viejo. Por eso la lista de Pagos dejó de pintarse al revés (`dctaMovsHtml()` ya no hace `reverse()`). El selector lleva `.fintab-wrap.auto.dcta-scroll` porque `.fintab-wrap.auto` (alto automático) tiene más especificidad. Los chips son `Pendientes` / `Todos los cargos` / `Solo vencidos` / `Pagos`(o `Abonos`), estado en `dctaFiltro`. **Solo se pintan en cuentas fifo**: en corriente el saldo es corrido y no hay cargos que filtrar, así que ahí va directo el estado de cuenta renglón a renglón.

**El detalle va bajo demanda.** Antes se pintaban las 40 tarjetas con partidas y pagos desplegados; ahora cada cargo es una fila y el clic abre `dctaDetalleHtml()` (partidas, abonos aplicados, cambiar plazo, eliminar si es manual). El estado vive en `dctaAbierto[id]`. Los botones dentro del detalle llevan `event.stopPropagation()` — sin eso, el clic burbujea a la fila y la vuelve a colapsar.

### Vista previa al registrar un pago

`simularAplicacionPago(tipo,nombre,monto,dirigidoA)` calcula a qué cargos caería el pago **antes** de guardarlo, y `dpPreview()` lo pinta en vivo mientras se escribe el monto o se cambia el "Aplicar a".

**Duplica a propósito el orden de `calcContraparte()`** —primero lo dirigido, el sobrante por antigüedad— sobre los pendientes actuales. Es la única copia de esa regla en el código: **si cambia el orden de aplicación hay que cambiarlo en los dos lados**, o la vista previa mentirá sin fallar. No se pudo reusar `calcContraparte()` directamente porque lee `pagosDeuda` global y el pago todavía no existe.

Verificado contra B&M: $150,000 liquida los cuatro cargos más viejos y deja $5,150 parcial en el quinto (suma exacta); dirigido a `B&M/2026/022` lo aplica primero y el resto sigue por antigüedad; $1,000,000 deja $232,200 a favor.

### Clientes: catálogo con las dos direcciones a la vista

Fase 4 del rediseño de cobranza (ago-2026). `setDeudaTab()` despacha todas las vistas de `#sc-deudas` ocultando y mostrando secciones mutuamente excluyentes con un solo recorrido de un mapa `{id: visible}`.

**Sep-2026: "Clientes" dejó de ser pestaña.** Se llega por un botón dentro de Flujo y regresa ahí con un `‹ Flujo`. Ver "Estructura de pestañas".

`renderClientesCatalogo()` reemplaza a `renderClientesHistorial()` (borrada). Cada fila pinta **las dos direcciones a la vez** —"Nos debe" / "Le debemos", vía `calcSaldoCuenta('cobrar',…)` y `calcSaldoCuenta('pagar',…)`— con botones que, si hay saldo, llevan directo a `abrirDeudaContraparte()` de esa dirección; sin saldo el botón queda deshabilitado. Es lo que evita el "cambiar de pestaña para ver los dos lados" que tenía el diseño viejo.

Alta de cliente: `abrirNuevoClienteCatalogo()` / `confirmarNuevoClienteCatalogo()`, en modal sobre la pantalla (ya no en un formulario fijo dentro de la pestaña). Nombrados así **a propósito** para no chocar con el `confirmarNuevoCliente()` preexistente de Ventas — ver "Trampas conocidas".

`initDeudaRegistrarForm()` se simplificó: como Clientes ya no vive dentro de Registrar, ya no hay sub-pestañas ahí (`setDrSubTab`/`setDrClientesTab`/`drSubTabSel`/`drClientesTabSel` **se borraron**) — el formulario de Deuda se muestra directo.

### Estructura de pestañas (sep-2026; Resumen eliminada el 23-sep-2026; Cobrar y Pagar fusionadas el 10-nov-2026)

**Flujo · Cuentas** (nov-2026). Cobrar y Pagar se fusionaron, a pedido, en una sola pestaña **Cuentas** (`deudaTabSel='cuentas'`). `renderDeudas()` pinta **la lista de la maqueta "propuesta A"** (`propuestas-rediseno/deudas-a`, elegida por el usuario): un renglón por cliente (`.ca-row`) con sus iniciales o ID, el nombre y dos columnas —**Nos debe / Le debemos**— con el vencido en rojo debajo de cada monto. El clic en el monto de un lado (`.dlado`) abre el estado de cuenta de ese lado; el clic en el renglón abre el lado con saldo (cobrar primero). **La misma lista sirve en celular y escritorio**: `#deuda-table-wrap` queda oculto con `!important` y su `<thead>` de seis columnas ya no se llena. Las tres tarjetas de arriba pasaron a **Nos deben · Debemos · Diferencia** (cada una con su vencido debajo) y van **unidas en una sola tarjeta con divisiones**, como la A. Buscador, orden y filtro siguen igual, ahora sobre las dos direcciones. `setDeudaTab('cobrar'|'pagar')` se convierte solo a `'cuentas'`, por si algo viejo lo llama. La cartera por dirección quedó en `renderDeudasPorDireccion()` sin uso. `#sc-deudas` y `#sc-deudacta` llevan 28px de margen a los lados en escritorio (sin eso la tabla quedaba pegada al menú lateral).

Antes era **Flujo · Cobrar · Pagar.** El módulo abre en **Flujo** — primera pestaña y default de `deudaTabSel`—, mostrando información, no un formulario.

**La pestaña Resumen se eliminó.** No fue una migración de datos: era una pantalla derivada (`renderResumenDeudas()`, `rdCard()`, `rdLista()`, todas borradas), así que no había nada que perder. Su contenido —Nos deben / Debemos / Balance, el desglose por cuenta— quedó cubierto por el panel **Total** de Flujo (ver "Flujo como nuevo resumen"), que es más completo: además suma bancos y cobros esperados del lado a favor. Lo único que no migró fue la tarjeta "Cuánto del cobro es realmente nuestro" (cobrar − proveedores comerciales) y el "al cierre de este mes" proyectado — si se vuelven a pedir, `rdTotales()`/`rdCuentasDe()`/`cpCategoria()` (que siguen vivas) alcanzan para rearmarlos.

"Registrar" y "Clientes" siguen existiendo como vistas (`deuda-registrar-sec`, `deuda-clientes-sec`) pero no ocupan pestaña — se llega por el botón **+ Cargo** de la cartera y por el de **Clientes** en Flujo, y cada una lleva un `‹ Flujo` para volver. `deudaTabSel` arranca en `'flujo'` y `goSc('deudas')` llama `setDeudaTab(deudaTabSel)`, no `renderDeudas()` directo.

Ojo: `deudaTabSel` puede valer `'flujo'`, `'registrar'` o `'clientes'`, que **no son direcciones de cuenta**. `renderDeudas()` sale temprano si no es cobrar/pagar, y `abrirEditarContraparte()` satura su valor de retorno — no romper esos guards.

### Documentos compartibles (sep-2026)

Reemplazan al viejo "Compartir estado" (`dctaShareCanvas()` y `compartirEstadoCuenta()` **ya no existen**). Botón **Documentos** en `dctaHeadHtml()` → `abrirDocsCuenta()`, más "Nota de envío" en el detalle de cada cargo.

Cuatro documentos, cada uno con su público:

| función | para | lleva |
|---|---|---|
| `docNotaEnvio(deudaId)` | cliente | folio, fecha, variedades, peso neto, precio, total |
| `docEstadoFifo('cobrar',n)` | cliente | cargos pendientes con sus pagos aplicados, vencido, total, resumen |
| `docEstadoFifo('pagar',n)` | proveedor | lo mismo + peso bruto, descuento, neto y precio de compra |
| `docHistorial(tipo,n,año)` | cualquiera | envíos y pagos del año en dos columnas + resumen global |

**La segregación es por construcción, no por ocultar campos al pintar.** `docLineasVenta()` solo lee precio de venta; `docLineasCompra()` solo lee precio de compra, `kgPagar` y `descPct`. Ninguna de las dos puede filtrar lo del otro lado porque nunca lo recibe. `docConcepto()` neutraliza "Venta X"/"Compra X" a "Camote X" para que el documento no delate desde qué lado se generó — y no antepone "Camote" si el texto ya lo trae, o los cargos importados saldrían como "Camote de Camote Blanco".

**El motor de dibujo cambió.** `docPintar(bloques, W)` recibe un arreglo de `{h, draw}`: el alto del canvas es la suma de los `h` y el dibujado avanza `y` con **el mismo** `h`, así que altura y posición no se pueden desincronizar. Eso sustituye a las constantes sueltas `DCTA_SHARE_*`, que obligaban a acordarse de sumar en dos lugares. Para agregar un bloque basta con insertarlo en el arreglo.

Siguen valiendo las dos reglas de antes: **`<canvas>`, nunca `html-to-image`** (ver la nota de esa librería en "Desplegar y probar"), y **colores en hex fijo, no `var(--...)`** — la imagen la recibe alguien sin el tema de la app.

**El plazo va con el signo del Excel del usuario**: `-33` es "33 días vencido", `12` es "faltan 12". `deudaDiasVencido()` devuelve **positivo** cuando está vencido, así que `docPlazo()` pinta el negado. Es fácil equivocarse de signo.

**La nota de envío se manda con mensaje** (oct-2026): `docTextoNota(deudaId)` arma *"Adjunto la nota de envío del día <fecha del cargo con nombre del día, vía `docFechaDia()`> correspondiente al Folio: <Folio Cliente>"* y `docCompartir()` lo pasa como `text` del menú de compartir (su cuarto parámetro, opcional). **Si el documento trae mensaje, antes de compartir se pregunta** (nov-2026, a pedido): `docCompartir()` abre un modal con el texto y dos botones —con el mensaje / solo la imagen— y el envío real lo hace `docCompartirYa()` desde ese clic (el menú de compartir del teléfono necesita el gesto). `docHoy()` (encabezado del estado de cuenta e historial, y el "Generado el" del pie) también lleva el nombre del día. **Los demás documentos se comparten solo con la imagen** (nov-2026, a pedido): antes `docCompartir()` mandaba el título como texto cuando no había mensaje (`text: texto||titulo`) y WhatsApp lo enviaba como un mensaje aparte ("Estado de cuenta — …"). Ahora `title` y `text` solo van si el documento trae su propio mensaje. Sin Folio Cliente se omite esa parte. Fecha y folio van entre asteriscos para que WhatsApp los ponga en negritas (en otras apps se ven los asteriscos tal cual). En computadora, donde no hay menú de compartir, el mensaje se copia al portapapeles.

**El estado de cuenta fifo (`docEstadoFifo`) lleva el diseño de la tabla de la app** (nov-2026, a pedido): **columna Estatus** al final, una caja por cargo que abarca todo su bloque (*Pendiente* amarillo con los días de atraso, *Liquidado* verde; el alto se calcula como `hGrupo` y la caja se pinta desde la franja del folio), **sin renglón "Cargo"** (se quitó a pedido: confundía; el saldo inicial del cargo va en rojo en el último renglón de sus variedades, como el Excel, y un cargo sin partidas pinta un solo renglón con su monto), y **el saldo en rojo mientras se deba, $0.00 en verde al liquidarse** — antes iba en el color de la cuenta, y en cobrar salía verde y se leía como saldo a favor. Total a pagar/por cobrar va en negro y Total vencido en rojo, **los dos del mismo tamaño** (16px el monto, 13px el rótulo; nov-2026, a pedido, también en la nota de pago); **ya no lleva el resumen Facturado · Pagado · Saldo pendiente** del pie (se quitó a pedido; `docResumenCuenta()` lo sigue usando el historial). Recibe un tercer parámetro `completo`: el menú de Documentos tiene **"Estado de cuenta completo"** (`docCompartirEstado(true)`), que también pinta los cargos liquidados; el de siempre sigue solo con pendientes. Mide 900px el de cliente y 1130px el de proveedor (antes 640/800), con **columna propia de Plazo** (`xPlazo`; antes el plazo iba en la franja del folio, sobre Saldo), columnas más separadas (entre Bruto y Desc. había solo 48px), renglones de 26px y 14px entre un cargo y el siguiente. El descuento se pinta **redondeado a entero**: con decimales ("42.77628%") pisaba el peso bruto.

**Nota de pago** (nov-2026, a pedido; sustituye la imagen + mensaje que el usuario armaba a mano). `docNotaPago(pagoId)` dibuja el folio del pago, cliente y monto y, en cuentas fifo (`docNotaPagoEstado()`, nov-2026, a pedido: "que el cliente vea cómo estaba el envío antes y después"), **un pedazo del estado de cuenta por cada envío que tocó el pago**: sus partidas, los pagos anteriores con su saldo, **este pago resaltado** en `DOC_RESALTE` y el estatus después de él; **llega solo hasta este pago** (`fila.hasta` = `s.pagos` hasta su índice), así que reenviarla después no cambia. Columnas calcadas de `docEstadoFifo()`, **con Plazo** (nov-2026, a pedido). **Lleva además el resto del estado de cuenta** (nov-2026, a pedido): los demás cargos que seguían pendientes a la fecha del pago (fecha ≤ la del pago, pagos hasta este por fecha+id, sin resaltar) en orden `docOrdenFolio()`, y al final **Total vencido** (desde el 17-nov-2026, a pedido, **contado al día en que se genera la nota**, igual que el Plazo: los saldos son los de después del pago, pero un cargo que venció entre el pago y hoy ya cuenta como vencido) y **Total a pagar/por cobrar**, como el estado de cuenta. En cuentas `corriente` queda la tabla vieja **Folio · Saldo anterior · Abonado · Saldo actual · Estatus**. Las dos llevan "Saldo a favor" si sobró. **Ya no lleva el saldo total de la cuenta** (se quitó a pedido: "eso lo ve en el estado de cuenta"). `docAplicacionPago()` lo sigue calculando en `ap.saldoCuenta` (cargos hasta la fecha del pago − pagos hasta ese) por si vuelve a pedirse; hoy nadie lo pinta (cargos hasta esa fecha − pagos hasta ese, mismo orden fecha+id; así una nota reenviada después no cambia). Los renglones salen de `docAplicacionPago()` → `calcContraparte()` (`s.pagos[]` con `saldoDespues`), la misma aplicación de la tabla de la cuenta. En cuentas `corriente` es un solo renglón con el saldo corrido. **Va con mensaje** (`docTextoNotaPago()`, nov-2026, a pedido; antes solo imagen): *"El día \*Viernes 30 de Octubre de 2026\* se recibió un depósito por la cantidad de \*$100,000\* correspondiente al folio de pago \*PAGO/B&M/2026/029\* y se abonó a los envíos:"* (por pagar: "se realizó"; fecha con día y mes en mayúscula, armada a mano porque `toLocaleDateString` los da en minúscula) y por envío `* *folio*` con Saldo Anterior · Cantidad Abonada · Saldo Actual · Estatus en negritas de WhatsApp, más Saldo a favor si sobró. Montos sin centavos salvo que los traigan. En corriente dice "a la cuenta:" con el nombre del cliente. Se ofrece al guardar el pago (`confirmarPagoDeuda()` abre un modal con "Compartir nota") y con el botón **Nota** de cada pago en la lista de Pagos y en el estado de cuenta corriente → `docCompartirNotaPago()`.

**Folio del pago** (nov-2026): `generarFolioPago()` arma `PAGO/<ID del cliente>/<año>/<consecutivo>` (`ABONO/…` en por pagar) y toma el **número más alto** de los pagos de esa cuenta y año, sea cual sea su formato (`PAGO 2026/020`, `PAGO/B&M/2026/029`, `IMP/…/006`), más uno. Antes usaba el nombre y **contaba** los pagos, así que borrar uno repetía folio (pasó: dos `ABONO/Agroproductos los Blancas/2026/009`). **Migración del 13-nov-2026:** los 116 pagos quedaron en ese formato. Los `PAGO AAAA/NNN` de B&M conservaron su número (ya se los conoce el cliente); los `IMP/<nombre>/NNN` del Excel y los `ABONO/Agroproductos los Blancas/…` se renumeraron por fecha dentro de cada año. Cero folios repetidos. **PAGO = dinero que entra (por cobrar), ABONO = dinero que sale (por pagar)**: el prefijo es lo que evita que un cliente con movimientos en las dos direcciones repita folio, porque el consecutivo va por dirección.

**Nombre del cliente/proveedor al doble** (nov-2026, a pedido): en el estado de cuenta (fifo y corriente) va en el encabezado a 30px con `docHead(…, true)` (encabezado de 82px en vez de 64); en la nota de pago (las dos versiones) va a 32px en el bloque Cliente/Proveedor (74px de alto). Los demás documentos siguen con el encabezado normal.

**Fechas con día en las imágenes** (nov-2026, a pedido): estado de cuenta, historial y nota de pago pintan `docFechaDia()` → *"viernes 13 de noviembre de 2026"* (sin coma, minúscula). Estado de cuenta y nota de pago llevan **columnas separadas FOLIO · FECHA · CONCEPTO** (nov-2026, a pedido: la fecha del pago caía bajo el concepto de las variedades): la fecha arranca en `DOC_X_FECHA` (PAD+180) y todo lo demás se corre `DOC_DX_FECHA` = 240px (el documento crece igual: 1140px cliente, 1370px proveedor; se pasó de 140/200 a 180/240 porque el folio de pago "ABONO/Pollo/2026/005" se cortaba); los pagos ponen su nota o "Pago"/"Abono" en Concepto y el renglón de Cancelación su motivo. El historial pasó de 700 a 1000px con el folio al 30% de su columna. En el estado de cuenta **los rótulos Total vencido / Total por cobrar se alinean a la izquierda del monto más ancho** (`xLblTot`, 32px de aire); antes iban fijos en `xMonto-34` y un total de siete cifras quedaba pegado. **El Saldo pendiente del historial va en rojo** (verde si es cero o a favor). La tabla de la app sigue con `fmtFechaCorta()`.

**Orden en los documentos: `docOrdenFolio()`** — por fecha y, el mismo día, por número de folio (`localeCompare` numérico) con el id como último desempate. Lo usan el historial y el estado de cuenta. Antes comparaban solo la fecha con un comparador que nunca devolvía 0, y dos cargos del mismo día salían en cualquier orden (B&M/2026/038 antes que 037, los dos del 6-nov). En pantalla no pasaba: `calcContraparte()` ordena con `_ordenar()` (fecha y luego id).

**El historial de 2026 también lleva 2025** (nov-2026, a pedido: "terminando 2026 hacemos corte"). `docAniosHistorial(anio)` decide qué años abarca —`'2026'` → `['2025','2026']`, cualquier otro año va solo— y `docEtqHistorial()` arma la etiqueta ("2025 y 2026") del título, los totales y el menú; mientras exista 2026, el menú de Documentos no ofrece 2025 por separado. **Es el único lugar de esa regla**: desde 2027 cada año sale solo, sin tocar nada.

El historial filtra por **año calendario** (los folios son `B&M/2026/028`), no por ciclo agrícola; su resumen del pie es **global**, para que siempre cuadre con el saldo que muestra la cuenta.

### Posición del negocio: `rdTotales`/`rdCuentasDe`/`cpCategoria`

Nacieron para la pantalla Resumen (fusionaba las dos hojas de control interno que el usuario llevaba a mano: balance de compra-venta y balance de deudas) y **siguen vivas alimentando el panel Total de Flujo** aunque Resumen ya no exista (ver "Flujo como nuevo resumen"). Todo derivado; lo único capturado son bancos y la agenda.

`rdTotales(tipo, categoria)` da saldo y vencido de una dirección, opcionalmente filtrando por categoría; `rdCuentasDe()` la lista por cuenta. Los dos convierten USD con el tipo de cambio de la ficha.

**El dato que Resumen destacaba era "cuánto del cobro es realmente nuestro"** = lo que nos deben − lo que le debemos a proveedores **comerciales**. Eso es lo que el usuario armaba a mano cada vez. Ese cálculo puntual no se llevó a Flujo (el panel Total ya separa Proveedores de Préstamos y gastos, pero no resta uno del otro); si se vuelve a pedir, los tres helpers de abajo alcanzan para rearmarlo.

**`cpCategoria(nombre)` clasifica la cuenta en `comercial` o `financiera`.** Lo que el usuario marque en la ficha (columna `contrapartes.categoria`) manda siempre. **Sin marcar NO se asume comercial: se deriva del origen de sus cargos** — `refKind` de `com_pagar`/`alm_compra_pagar`/`com_cobrar`/`camote_cobrar` es mercancía, todo lo demás (manual o importado) es préstamo o gasto. Por eso no hubo que migrar las 11 fichas existentes y el balance sale bien desde el primer día: si se asumiera comercial, Asciende, Arca y Nacho se restarían de la cobranza y el resultado sería falso (se probó, y daba −$405,290 en vez de $370,557).

### Flujo de efectivo (sep-2026)

**La pantalla va por semana ISO** (sep-2026; antes por mes): `flujoCalc(soloCamote)` reparte en **cinco** buckets — `per[0]` es lo **vencido** y `per[1..4]` la **semana en curso y las tres siguientes**, rotuladas con su número real (`Semana 37`, `Semana 38`…) por `flujoLblSemanas()`. Lo que cae más adelante **queda fuera**: `flujoPeriodoSemana()` devuelve `-1` y quien la llama descarta el movimiento.

**El reparto se hace restando lunes, no números de semana** (`flujoLunesDe()`, en UTC): restar semanas ISO se rompe en el cambio de año, donde la 52 es anterior a la 1. Ese helper es la razón de que no haga falta tratar el fin de año como caso especial.

`flujoCalc()` tenía un segundo parámetro `porMes` (con `flujoPeriodoMes()`, tres buckets Vencido · Este mes · Próximo mes) que solo usaba la pantalla Resumen para su "al cierre de este mes". **Los dos se borraron en sep-2026 al quitar Resumen** — si algún día hace falta un reparto mensual, hay que rehacerlos; no quedó ningún llamador de referencia.

### Flujo como nuevo resumen: paneles Total y Semana (sep-2026)

El Flujo es el **nuevo resumen del módulo** y reemplazó a la pestaña Resumen, que **se eliminó** (ver "Estructura de pestañas"). La pantalla abre con **las tres tarjetas de las próximas semanas arriba** (`fxProximasHtml`, `#flujo-cards`) y **dos paneles debajo** (`#flujo-resumen`), cada uno con **A favor / En contra** lado a lado y el **Balance** (a favor − en contra) en una barra abajo. Las definiciones son las del usuario:

| panel | a favor | en contra |
|---|---|---|
| **Total** (`fxPanelTotal`) | bancos + lo que nos deben (por cliente) + cobros esperados | lo que debemos, por cuenta |
| **Semana en curso** (`fxPanelSemana`) | bancos + cobros de clientes de la semana | gastos planeados + pagos a proveedores de la semana |

- **Total va sin filtro de categoría** (`rdCuentasDe()` de las dos direcciones): los préstamos también se deben. Lo que debemos se parte en **Proveedores** (comercial) y **Préstamos y gastos**. **Los gastos planeados NO entran al total en contra**: así lo definió el usuario. El Excel viejo sí los sumaba; si lo pide, se agregan en `fxPanelTotal()`.
- **Un cobro esperado atado a una cuenta no suma al Total**: ya va dentro del saldo de esa cuenta. Solo los sueltos son dinero de más.
- **Semana es exactamente lo que movía la tarjeta de la semana en curso**: `flujoCalc(true)`, `per[0]` (vencido) + `per[1]` (la semana), **solo compra-venta de camote**. Se arma renglón por renglón del `det`, agrupando los cargos por cuenta, así que no puede contradecir al flujo.
- **Bancos entra a los dos paneles con los dólares convertidos** (`fxBancos()`): MXN + USD × el tipo de cambio del renglón USD. `rdBancosTotal()` sigue leyendo solo pesos.
- Los renglones de cuentas abren su estado de cuenta (`abrirDeudaContraparte`).
- **Los botones Clientes y + Cargo manual** viven al fondo de la pantalla, después de las cajas de captura — se mudaron aquí al desaparecer Resumen.

**No hay letreros de "vencido" en rojo** (sep-2026, a pedido del usuario: "distraían sin aportar nada") — ni bajo cada renglón de cuenta ni bajo el total de cada columna. El cálculo sigue vivo (`venc`/`x.vencido` se sigue acumulando en `fxPanelTotal()`/`fxPanelSemana()`) pero `fxLinea()` y `fxColHtml()` ya no lo pintan; **el Balance sí sigue en verde/rojo**, porque ese número sí decide algo. Las clases CSS `.fx-venc`/`.fx-tot-venc` se borraron por quedar sin uso.

**Se quitaron** (al introducir los paneles) las tres tarjetas KPI del encabezado (Nos deben · Debemos · Balance), porque el panel Total las contiene, y la tarjeta grande de la semana en curso con columnas Vencido · Por vencer · Total, porque la sustituye el panel Semana. Los buckets `per[0]`/`per[1]` **siguen separados** en `flujoCalc`.

**CSS `.fx-*`**: en escritorio (≥1100px) los dos paneles van lado a lado **estirados a la misma altura**, así las barras de balance quedan alineadas; abajo de eso se apilan, y abajo de 560px también se apilan sus dos columnas. `.fx-panels` lleva `margin-top` porque ya no es lo primero de la pantalla (las tarjetas de semana van antes). Las cajas de captura (`.fx-caps`) siguen el mismo corte: **a la izquierda lo que suma a favor** (saldo en bancos y cobros esperados) y **a la derecha lo que sale** (gastos planeados).

**El detalle renglón por renglón bajo las tarjetas se quitó** (sep-2026, a pedido del usuario, "de mientras"). `flujoCalc` sigue llenando `per[i].det`; los paneles lo usan.

### Saldo en bancos

**El saldo en bancos es una caja de captura de dos renglones —MXN y USD—** (`renderSaldoBancos()` / `setSaldoBanco()`), encima de Cobros esperados. No hay entidad nueva: son filas de `bancosSaldos` llamadas `'MXN'` y `'USD'`, aprovechando que la tabla está llaveada por `nombre`. `fechaCorte` guarda **la fecha en que se capturó la cifra** y se pinta como leyenda ("actualizado 08 sep 2026"); el usuario no la captura.

**Las cajas son `<input type="text">`, no `number`** (sep-2026): un input numérico no admite el separador de miles y aquí la cifra se lee más de lo que se escribe. `sbNumIn()` limpia lo que se teclee (comas, `$`, espacios) y `sbFmtNum(n,min,max)` lo devuelve formateado; `sbValInp()` pinta **vacío como vacío**, porque un cero de fábrica se leería como "no hay dinero". Cada handler reformatea su propio input y toca solo la leyenda — repintar la caja le quitaría el foco al campo recién capturado, la misma trampa de `dgSetKg()`.

**El renglón de dólares son tres cajas: USD × tipo de cambio = MXN**, la tercera de solo lectura (`sbEquivUsd()` / `sbPintaEquivUsd()`). Los signos `×` y `=` entre ellas son lo que dice qué hace cada caja, sin rótulos. El tipo de cambio se guarda en la **misma fila** `'USD'` de `bancosSaldos` (`tipoCambio` ↔ columna `bancos_saldos.tipo_cambio`, agregada en sep-2026), con las cuatro capas cableadas.

**Ese equivalente en pesos solo entra a los paneles del Flujo** (`fxBancos()`, sep-2026): el usuario definió el total a favor como "lo actual en bancos", y el tipo de cambio ya se captura en el mismo renglón USD. **`rdBancosTotal()` sigue devolviendo solo el renglón `MXN`** — es una cifra en pesos, y sumarle los dólares ahí cambiaría en silencio un número que otros lugares ya leen sin conversión. Mientras ese renglón no exista, cae a los saldos por banco del modal viejo.

Cada handler de la caja, además de su input y su leyenda, repinta **solo los paneles** (`renderFlujoTarjetas()` desde `sbGuardaBanco()`), nunca la caja.

`abrirEditarBancos()` y `guardarBancosSaldos()` **quedaron sin punto de entrada** al desaparecer el botón "Actualizar saldos"; se conservan porque el fallback de arriba todavía lee los datos que crearon.

### Cajas de gastos planeados y cobros esperados

Dos **cajas de captura fijas** con la misma rejilla —del mismo corte que "Cubetas por trabajador" en Frambuesa—: **Concepto · Cantidad · Fecha** (en gastos, "Fecha límite"), un `+` para agregar y una `×` por renglón. Gastos planeados sustituyó al botón "+ Pago programado" y su modal; **Cobros esperados** (sep-2026) sustituyó al botón "+ Cobro esperado" y su modal, cuyos renglones no se veían ni se borraban en ningún lado.

**Un solo juego de funciones para las dos**, parametrizado por dirección (`'pago'` | `'cobro'`) con la configuración en `PG_CAJAS` (prefijo de ids `gp-`/`ce-`, título, color, placeholder): `programadosDe(dir)` · `pgCajaHtml(dir)` · `renderProgramadosCaja(dir)` · `agregarProgramado(dir)` · `editProgramado(id,campo,valor,dir)` · `removeProgramado(id,dir)`. Las viejas `gastosPlaneados()`/`renderGastosPlaneados()`/`agregarGastoPlaneado()`/`editGastoPlaneado()`/`removeGastoPlaneado()` **ya no existen**.

**A diferencia de la caja de Frambuesa, estas no son estado temporal de un formulario**: la pantalla no tiene botón de "Guardar", así que cada renglón se persiste en cuanto se captura o se edita. No hay entidad nueva — son `programados` de dirección `pago`/`cobro` y `contraparte` vacía, con las mismas cuatro capas de siempre.

**La pantalla se pinta en piezas con contenedor propio** —`#flujo-resumen` (paneles), `#flujo-cards` (próximas semanas), `#flujo-bancos`, `#gp-list` y `#ce-list`— para que editar un renglón repinte **solo los paneles** (`renderFlujoTarjetas()`) y su propia lista. Repintar la sección entera le quitaría el foco al input que se está escribiendo, la misma trampa de `dgSetKg()` y `recalcFramFin()`. Por lo mismo los renglones guardan en `onchange`, no en `oninput`, y **nunca se repinta la otra caja**: podría borrar el campo al que el usuario se acaba de mover.

**Un programado sin contraparte siempre suma en el flujo, aunque esté filtrado a camote**: es dinero que el usuario mismo dijo que va a entrar o salir. Con contraparte se respeta el filtro. Esto invirtió la regla anterior, donde los compromisos sueltos (IMSS, contabilidad) quedaban fuera — ahora son justo lo que estas cajas capturan.

**La rejilla `.gp-grid` se parte en dos renglones debajo de 560px** (concepto y la `×` arriba, cantidad y fecha abajo) y ahí se oculta la cabecera: el input de fecha no cabe junto a los otros tres, y los rótulos dejarían de caer sobre su columna.

**Huecos conocidos:** un programado ya no se puede atar a una cuenta desde la UI (eso vivía en los modales que se quitaron), así que la regla anti-duplicado de `conAbono` solo aplica a renglones viejos. `abrirProgramado()`, `guardarProgramado()`, `cumplirProgramado()` y `borrarProgramado()` quedaron sin uso desde la UI.

Los helpers de dibujo de las próximas semanas (`flCel`, `flEncabezado`, `flRotulo`, `flNeto`) son locales a `fxProximasHtml()` a propósito: no se invocan desde HTML, solo arman cadenas.

**La pantalla mira solo compra-venta de camote** (sep-2026): `renderFlujoEfectivo()` llama `flujoCalc(true)` y ese flag **filtra por cuenta, no por cargo**, reusando `cpCategoria(nombre)==='comercial'`. Una cuenta comercial entra con **todo** su saldo pendiente, cargos manuales incluidos; una financiera (Nacho, Asciende, Arca) no entra en absoluto. Un `programado` con contraparte cuenta solo si esa cuenta es comercial; los sueltos siempre cuentan. **El panel Total no usa este filtro**: ahí entran todas las cuentas.

Filtrar por cargo fue el primer intento y **estaba mal**: el ajuste manual de $20,660 a Agroproductos los Blancas —cuenta de camote— se quedaba fuera, y el Flujo mostraba $172,378 de vencido contra los $193,038 de la cuenta. Por cuenta los dos números cuadran siempre. De paso, el usuario puede forzar la clasificación desde el ⚙️ de la ficha, que es lo que `cpCategoria()` respeta antes que nada.

**Los vencimientos de cuentas no se capturan: salen de `cuentaPendientes()`**, que se extrajo de `agingCuenta()` para que la antigüedad y el flujo lean de la misma derivación y no puedan contradecirse.

**Regla anti-duplicado, la más importante:** si una cuenta tiene un abono programado sin cumplir, el flujo cuenta **el abono programado** y **omite por completo** los vencimientos de esa cuenta. Nunca los dos. Es lo que descuadraba la hoja de Excel, donde Los Blancas aparecía con $193,037 en deudas y otra vez con $20,000 en pagos próximos.

**La agenda (`programados`) no es una cuenta**: no lleva saldo, no acepta abonos y no deja historial contable — el gasto real se captura en el módulo de Gastos y aquí solo se marca cumplido (`cumplirProgramado`). Dos formas de renglón: `contraparte` vacío = compromiso suelto (IMSS, contabilidad); con valor = abono planeado a esa cuenta, que **no la modifica**.

`bancosSaldos` se captura a mano por banco con su fecha de corte (`abrirEditarBancos`). Es **tabla aparte y no columnas en `bancos`**: el arreglo JS `bancos` es de strings y alimenta los dropdowns del módulo de Gastos; volverlo objetos rompería ese módulo.

## Módulo de maíz

Agregado en ago-2026 (spec en `docs/superpowers/specs/2026-08-18-cosecha-maiz-registro-historial-design.md`). Toda su lógica vive junta en el bloque `// ==== MÓDULO MAÍZ ====` al **final del `<script>`**, no repartida por el archivo. Funciona por hoisting y es lo único que lo mantiene legible.

**Captura, consulta y reporte de cosecha.** El módulo **no genera deudas, ni gastos, ni movimientos `autoGen`.** No hay cuenta por cobrar del intermediario, ni filtros o totales en el Historial, ni pestañas de Finanzas o Nómina.

**Sí suma en el financiero desde ago-2026** (spec en `docs/superpowers/specs/2026-08-21-ingresos-maiz-en-financiero-design.md`), pero solo como cifra derivada: `maizIngresoReg(r)` devuelve el total bruto del registro (`r.total`, o Σ `pesoNeto`×`precio` si falta) y `maizIngresoCiclo(ciclo)` lo agrega filtrando **con fallback de fecha** (`r.ciclo || cicloFromFecha(r.fechaVal)`), el mismo estilo del Resumen y el EDR. Con eso:

- `rsmFilas()` alimenta el renglón de Maíz del **Resumen** — y por lo tanto las tarjetas de Ingresos/Utilidad Total y la gráfica "Utilidad x Negocio", que leen todas de ahí.
- La rama `maiz` de `renderRsltEDR()` pinta **Ingresos / Gastos / Utilidad** más la gráfica de Gastos x Categoría.
- `rsltCiclo()` también toma los ciclos de `maizRegistros`, para que un ciclo con cosecha capturada pero sin gastos aparezca en el selector.

No hay columnas ni claves nuevas: todo se deriva de `maiz_registros`. Si algún día se le resta algo al bruto (comisiones, descuentos), el único lugar a tocar es `maizIngresoReg()`.

### Reporte de cosecha (Reportes → Maíz)

`renderRepMaiz()` (línea ~4291) es el **espejo de `renderRcmCosecha()`** (camote jal/nay) con el eje de agrupación cambiado de **sector a parcela**, que es como se captura el maíz. Mismas tres tarjetas KPI y mismas seis visualizaciones: Promedio Ton/Ha, Toneladas x Parcela, Hectáreas x Parcela, Eficiencia x Parcela (dispersión), Cosecha por Variedad (pastel) e Ingreso x Parcela.

**No lleva la tabla "Ganancias x Sector"** que sí tiene camote: esa tabla resta el costo prorrateado por sector (`rcmCostoPorSector`), y el maíz no tiene gastos prorrateables por parcela. Por eso "Ingreso x Parcela" va a ancho completo (`fin-chart-full`) en vez de compartir fila.

- **Reusa `mkRcmChart()`**, no un cuarto registro de gráficas: `rcmCharts` está llaveado por id y los de aquí van con prefijo `rmz-`, así que no colisionan con los `rcm-` de camote. Al alternar entre las pestañas Camote y Maíz cada una destruye y recrea las suyas.
- **El ingreso se calcula `pesoNeto × precio`**, no se lee de un campo: las partidas de maíz no guardan `total` (a diferencia de las de envíos de camote, que sí traen `p.total`).
- **El orden y el color de las parcelas salen de `MZ_PARCELAS`**, no del orden de aparición, para que el color de cada parcela no cambie entre ciclos. Lo mismo para las variedades con `MZ_VARIEDADES`. Una parcela fuera de esa lista cae al final.
- El selector de ciclo se puebla con los ciclos presentes en **gastos de maíz y en `maizRegistros`**: un ciclo con cosecha capturada pero sin gastos también tiene que poder verse.
- Las reglas CSS del breakout a ancho completo y de `.rcm-nay-charts-grid` están compartidas entre `#rep-cam-sec` y `#rep-maiz-sec`; al tocarlas hay que respetar los dos selectores.

**Pantalla.** `#sc-maiz` replica el patrón de `#sc-fram`: `maizMainTab('cosecha')` marca la única pestaña principal (existe por simetría, para que agregar una segunda sea trivial) y `maizTab(t, forceNew)` alterna Registro / Historial, con el estado en `maizTabSel`. `goSc('maiz')` llama `maizTab(maizTabSel)`.

`maizTab('nuevo')` solo reinicia el formulario si `!mzEditId || forceNew`. Por eso `editarMaizReg()` la llama **sin** `forceNew` y pone `initMaizForm(reg)` **después**: `mzEditId` todavía es `null` en ese momento, así que `maizTab` limpia y es `initMaizForm(reg)` quien deja el estado bueno.

**Listas fijas en código**, decisión del usuario — si cambian, se edita la línea:

```js
var MZ_VARIEDADES = ['Blanco','Antylope','Waxy','Sorgo'];
var MZ_PARCELAS   = ['Cuata Grande','Cuata Chica','Mesita','Camino'];
```

**Tres catálogos por nombre, un solo camino de código.** Intermediario, Receptor Factura y Chofer son catálogos propios del módulo — no reusan `clientes`, `proveedores` ni `contrapartes`. En vez de clonar el dropdown tres veces, los tres comparten `mzRenderCatDropdown(k)` / `mzShowCatDropdown(k)` / `mzHideCatDropdown(k)` / `mzOnCatInput(k)` / `mzAbrirModalNuevoCat(k)` / `mzConfirmarNuevoCat(k)` / `mzAgregarCatSiNuevo(k, nombre)`, donde `k` es `'intermediario'` | `'receptor'` | `'chofer'`.

`MZ_CATS` guarda por clave el `inputId` y los textos (título del modal, etiqueta, toasts). El **arreglo** no se guarda ahí: las mutaciones lo reasignan (`lista.filter(...)`), así que se accede por función — `mzCatGet(k)` / `mzCatSet(k,v)` / `mzCatSave(k)` / `mzCatSbSave(k,n)` / `mzCatSbDelete(k,n)`. Agregar un cuarto catálogo es agregar una línea a `MZ_CATS`, una rama a esas cinco funciones y el par input+dropdown en el markup.

| clave | arreglo | localStorage | tabla |
|---|---|---|---|
| `intermediario` | `intermediarios` | `cc_intermediarios` | `intermediarios` |
| `receptor` | `receptoresFactura` | `cc_receptores_factura` | `receptores_factura` |
| `chofer` | `choferes` | `cc_choferes` | `choferes` |

El markup usa el id del dropdown por convención: `<inputId>-dropdown`. Los handlers van en `onmousedown` con `preventDefault()` a propósito — con `onclick`, el `onblur` del input cierra el dropdown antes de que el clic llegue a la fila.

`guardarMaiz()` da de alta los tres al guardar, así que el catálogo se llena solo con lo que el usuario captura. El intermediario es obligatorio; receptor y chofer pueden ir vacíos y entonces no se agrega nada (`mzAgregarCatSiNuevo` sale temprano con cadena vacía).

`agregarIntermediarioSiNuevo()` se conserva como alias delgado de `mzAgregarCatSiNuevo('intermediario', …)`.

**Partidas.** Estado en `mzPartidasTemp`; se puede repetir una variedad, porque la misma puede venir de dos parcelas. Los `onchange` mutan el arreglo y solo tocan los tres nodos calculados (`mzAutoCalc`) — **no** repintan la lista, la misma trampa de foco que `dgSetKg()` y `recalcFramFin()`. `toneladas` es derivado (`pesoNeto/1000`) y va `readonly`.

**Modelo de datos y mapeo.** Los tres totales (`totalKg`/`totalTon`/`total`) se guardan aunque sean derivados, igual que `envios.total_venta`, para que los reportes futuros no tengan que recorrer el `jsonb`. Se recalculan íntegros en cada guardado. Las llaves *dentro* de `partidas` quedan en camelCase (`pesoNeto`), como `facturacion` de frambuesa: es un blob que solo lee y escribe el JS.

| JS | `maiz_registros` |
|---|---|
| `fechaVal` | `fecha` |
| `receptorFactura` | `receptor_factura` |
| `totalKg` / `totalTon` | `total_kg` / `total_ton` |
| `partidas` | `partidas` (jsonb) |
| resto | mismo nombre en minúsculas |

El precio por kg se pinta con `fmtDec()` (2 decimales solo si hay centavos), no con `fmt()`: en maíz el precio por kg trae centavos y `fmt()` redondearía $6.50 a $7. Los totales grandes sí usan `fmt()`, como en toda la app.

## Navegación

`goSc(nombre)` es el router: alterna la clase `.active` entre los divs `sc-resultados`, `sc-reg`, `sc-his`, `sc-rep`, `sc-ven`, `sc-fram`, `sc-maiz`, `sc-deudas`, `sc-deudacta`, ajusta la barra inferior y dispara el render de esa pantalla. `sc-deudacta` (el estado de cuenta) es la única sin botón propio en la barra: es hija de Deudas. Las variables `lastFinSc` y `lastCosSc` recuerdan en qué sub-pestaña se quedó cada grupo.

### Ventas: una sola pestaña "Registro"

`venTab(t)` maneja **tres** pestañas — `nuevo` ("Registro", primera), `lista` ("Envios", la que abre por defecto) y `alm` ("🧊 Almacén"). La pestaña `comer` **ya no existe** (ago-2026): captura de envío y de operación de comercializadora se fusionaron en "Registro", y ahí las decide el selector de negocio.

Ese selector (`#vf-tipo-envio`, etiqueta "Negocio") vive en su **propia tarjeta `#ven-tipo-card`, fuera de los dos formularios** — antes estaba dentro del encabezado del envío. Tenía que salir: al elegir Comercializadora se oculta `#ven-form-sec` completo y, si el selector siguiera adentro, no habría cómo regresar a Jalisco/Nayarit.

- `aplicarTipoRegistro(init)` alterna `#ven-form-sec` (jal/nay) contra `#comer-form-sec` (com). El `init` distingue **entrar a la pestaña** de **solo mover el selector**: `initNuevoEnvioForm()` resetea fecha y folio, así que llamarlo al pasar de jal a nay borraría lo ya capturado. Con `init=false` solo corre `onTipoEnvioChange()`, que recalcula el folio y respeta el resto.
- `onCambioTipoRegistro()` es el `onchange` del selector. Cruzar entre envío y operación comer **suelta la edición en curso** (son formularios distintos sobre entidades distintas); alternar jal↔nay la conserva.
- `venTab` suelta **las dos** ediciones con la misma condición (`t!=='nuevo'`), porque ambas viven en esa pestaña.
- `editarOperacionComer()` pone el selector en `com` **antes** de `venTab('nuevo')`, y `editarEnvio()` ya ponía `#vf-tipo-envio` desde antes. Sin ese paso previo el formulario correcto no se muestra.
- `#comer-form-sec` perdió su `padding:0 16px` propio (quedó `0 0 100px`): `.app` ya pone ese margen, y con el suyo encima quedaba 16px más adentro que la tarjeta del selector, ahora que se ven juntos.

**Orden del encabezado, pedido a mano (ago-2026):**

- Jalisco/Nayarit (`#ven-form-sec`): Ciclo + Fecha · Folio Negocio (sola, ancho completo) · Cliente + Folio Cliente · Flete de compra + Flete de venta · Factura (sola).
- Comercializadora (`#comer-form-sec`): Ciclo + Fecha · Folio Negocio + Folio Cliente · Proveedor + Cliente · Factura (sola).

`#cf-num` (el viejo "N° de envío" de comercializadora) lleva ahora la misma etiqueta **"Folio Negocio"** que `#vf-num`, para que los dos formularios usen el mismo nombre para el mismo concepto — el id no cambió, solo el texto visible.

**Operación externa** (22-dic-2026, a pedido). Campo **Operación · Golden / Externa** al final del encabezado de comercializadora (`setCfExterna()`, estado en `cfExterna`). Es para compras en que el dinero pasa por Golden pero no es suyo (p. ej. una compra a Clemente). `envio.externa` ↔ columna `envios.externa` (boolean, default false), cuatro capas cableadas. Efectos: `sincronizarDeudasEnvio()` **sí** genera la por pagar y la por cobrar de siempre (y con ellas entran al Flujo); `guardarOperacionComer()` **no** crea los gastos `autoGen` de compra y flete (al editar sí borra los viejos); `envioTotal()` devuelve 0 igual que con un cancelado, así que no suma a ventas en ningún reporte, Resumen ni EDR; `renderRcmComerOps()` tampoco cuenta sus kg. En la lista de envíos lleva la etiqueta *Externa* y en el detalle un renglón Operación.

**Comercializadora ganó su propio campo Factura** (`#cf-factura`), que no existía antes de la fusión. No hizo falta tocar el esquema: `factura` ya era columna de `envios` y ya viajaba en `sbSaveEnvio()`/`cargarDesdeSB()` porque la usa el formulario de envío normal — solo hubo que sumar el input y cablearlo en `initComerForm()` (limpia), `editarOperacionComer()` (puebla desde `e.factura`) y `guardarOperacionComer()` (lo mete en `envioObj.factura`).

### Partidas de camote: peso bruto y cajas (oct-2026)

La tarjeta de cada variedad del envío jal/nay (`renderPartidas()`) va en cuatro filas: **Sector · Hectáreas** / **Cajas de ida · Cajas de regreso · Peso por caja · Peso cajas** / **Peso bruto · Peso neto** / **Toneladas · Precio x kg · Total**. Peso cajas y Peso neto **no se capturan**: los calcula `autoCalc()` —`pesoCajasPartida(p)` = (regreso − ida) × peso por caja, y neto = bruto **+** eso— y van `readonly` igual que Toneladas. El formulario es el mismo para Jalisco y Nayarit; sin cajas basta dejarlas vacías.

**Cajas de ida y de regreso** (nov-2026): reemplazaron al campo único `cajas`. **El signo va al revés de una tara** (nov-2026, a pedido): lo normal es **negativo** (se fueron más cajas de las que regresaron y se descuenta); **positivo** = regresaron más de las que se fueron y va "a favor del camote" (neto > bruto). Se invirtió para que la diferencia se lea `+38` cuando sobra. Los netos ya guardados no cambian: fórmula y suma se invirtieron juntas. Los envíos guardados antes traen solo `cajas`, que eran las de ida: `cajasIdaPartida(p)` cae a `p.cajas` si no hay `cajasIda`, y `editarEnvio()` lo convierte, así que al reguardarlos se guardan ya con `cajasIda`/`cajasRegreso` (y sin `cajas`). Leer siempre por `cajasIdaPartida()`/`cajasRegresoPartida()`, no `p.cajas` directo.

**El peso por caja es editable por partida** (`pesoCaja`) y arranca en `KG_POR_CAJA_CAMOTE` = 1.5; si se deja vacío, `pesoCajaPartida(p)` usa ese default. **No confundir `KG_POR_CAJA_CAMOTE` (1.5) con `KG_POR_CAJA` (2.4)**, que es la caja de frambuesa.

`pesoBruto`, `cajas` y `pesoCaja` viven **dentro del jsonb `partidas`** de `envios`, que viaja entero en `sbSaveEnvio()`/`cargarDesdeSB()`: no hubo columna nueva. Todo lo demás (reportes, deudas, almacén) sigue leyendo `pesoNeto`, que conserva su significado. Los envíos de antes no traen bruto: `editarEnvio()` y `guardarEnvio()` caen a `pesoBruto = pesoNeto`, así que reeditarlos no les cambia el neto.

**La nota de envío** (`docNotaEnvio()`), **solo si alguna partida trae cajas**, se ensancha de 520 a 800px y lleva **dos tablas**: primero **Detalle de cajas** — un solo renglón con el total del envío, **sin variedad** (a pedido): Cajas de ida · Cajas de regreso · Diferencia · Peso por caja (guion si las partidas usan pesos distintos) · Peso cajas — y debajo **Peso** (Peso bruto · Peso cajas · Peso neto · Precio · Total). Sin cajas sale idéntica a antes.

**El peso de cajas y la diferencia en la nota van con signo** (`pintaAjuste()`, local a `docNotaEnvio()`), tal cual salen de `pesoCajasPartida()`: "−120.00" se descuenta y va en rojo (`DOC_ROJO`), "+57.00" va en verde; la diferencia (regreso − ida) igual, "+38" en verde y "−80" en rojo. Así el cliente lee bruto ± ajuste = neto sin confundirse con un "−57" que en realidad suma. Llevó las palabras "a favor"/"en contra" junto al número y el usuario pidió quitarlas: no volver a ponerlas. En el formulario el campo sigue mostrando el dato crudo.

## Convenciones del código

- **ES5 puro**: `var`, `function`, callbacks. Nada de `let`/`const`/arrow/clases/módulos. Mantener el estilo.
- **Sin framework**: el render es concatenación de strings a `innerHTML`, con `onclick="funcion(...)"` inline en el markup generado. Por eso **toda función invocada desde HTML debe ser global de nivel superior** — si la metes dentro de un IIFE o de otra función, el onclick truena en runtime sin error de sintaxis.
- **Estilos inline** por todos lados, apoyados en variables CSS (`var(--green)`, `var(--fram)`, `var(--surface2)`, `var(--mono)`, `var(--radius)`). Usar las variables, no hex crudo.
- **Confirmación de borrado en dos toques**: el botón se marca `dataset.confirm='1'`, cambia de texto, y se revierte solo a los ~2.5 s. Ver `confirmDelLote()` como modelo.
- **Modal único**: un solo `#overlay` + `#mo-title` + `#mo-body` reutilizado por toda la app; se llena con `innerHTML` y se abre con `.classList.add('open')`.
- **Sin leyendas ni textos explicativos por iniciativa propia.** No agregar notas, subtítulos o etiquetas aclaratorias a la UI a menos que el usuario las pida explícitamente. Pasó en ago-2026: una leyenda con los rangos de fecha derivados en "Por cosecha" (Frambuesa) se agregó sin que se pidiera y hubo que quitarla.
- **Cambios visuales: aplicar la skill Impeccable en modo refinamiento** (oct-2026, decisión del usuario). Está instalada a nivel usuario (`~/.claude/skills/impeccable`); el usuario no la invoca a mano, así que en todo cambio de interfaz —layout, tarjetas, tipografía, color, espaciado, gráficas, reportes— hay que cargarla por iniciativa propia. **Refinamiento, no rediseño**: conservar la identidad actual de la app (variables CSS, colores de negocio, estilo de tarjetas KPI), y no reemplazar el estilo de una pantalla salvo que se pida. Las reglas de este archivo mandan sobre las de la skill: sin leyendas por iniciativa propia, metas del semáforo intocables, ES5, colores por variables. No correr `/impeccable init` ni crear `PRODUCT.md`/`DESIGN.md` sin preguntar. **Sin los hooks de Impeccable**, a propósito: el `index.html` mezcla interfaz con lógica, y el detector correría tras cada edición, incluidas las que no son de diseño, frenando cada cambio y gastando cuota.
- **Movimiento y sensación en el celular: skills de Emil Kowalski, con las mismas condiciones** (oct-2026). Instaladas a nivel usuario, 4 de las 16 de `emilkowalski/skills`: `emil-design-eng` (criterio de pulido y animación), `animate`, `animation-performance` y `mobile-native` (que la app se sienta nativa en el teléfono). Reparto con Impeccable: **Impeccable para la composición visual** (layout, tipografía, color, jerarquía) y **Emil para el movimiento, la interacción y el uso en móvil**. También se cargan por iniciativa propia, en modo refinamiento, y las reglas de este archivo mandan sobre las suyas. Emil escribe pensando en React y Framer Motion: aquí se traduce a **transiciones CSS y JS en ES5**, sin agregar librerías. Las otras 12 skills del repo se dejaron fuera a propósito (iOS/React Native, librerías de React, o solo invocables a mano).
- **Taste skill, con las mismas condiciones que Impeccable** (oct-2026). Instalada a nivel usuario desde `leonxlnx/taste-skill` (hoy trae una sola skill, `design-taste-frontend`). Se carga **por iniciativa propia en todo cambio de interfaz**, igual que Impeccable, **en modo refinamiento**, y las reglas de este archivo mandan sobre las suyas. Dos cuidados propios: está escrita sobre todo para páginas públicas, así que aquí aplica **su parte de pantallas de app** (dashboards, formularios, ajustes), no la de landing pages; y trae un **estilo de casa muy marcado** que **no** reemplaza la identidad de la app (variables CSS, colores de negocio, tarjetas KPI). Su inspector y su ciclo de revisar-y-corregir con capturas abren un navegador: correrlos solo contra el preview local (`gvf-local`, con el candado de guardado), nunca contra la página en vivo.

### Sistema visual unificado (nov-2026)

A pedido del usuario ("que todos los módulos se vean iguales, limpio y profesional"), **solo estilo**. Vive en un bloque al **final del `<style>`** (`SISTEMA VISUAL UNIFICADO`) que empareja lo de arriba sin tocar ids, clases del JS ni comportamiento. Al agregar una pantalla, usar estas piezas en vez de estilos inline nuevos:

- **Pestañas: un solo control segmentado.** `.seg` / `.ven-subnav` / `.fram-subnav` / `.rep-subnav` son la pista (fondo `--surface2`, borde, radio 12) y `.ven-tab` / `.fram-tab` / `.rep-tab` la pestaña (activa en `--surface` con borde y `--shadow-tab`). Las barras que antes ponían la pista con estilo inline ahora llevan la clase `seg`. Nivel 2 = `.fram-subnav-sub` (sin pista). Ya no hay pestañas de 16-17px sueltas.
- **Rótulos de control** (Ciclo, Año, Semana): clase `.ctl-lbl`. **Selector de ciclo**: clase `.ciclo-sel`; como `sselEnhance()` lo sustituye por una caja con buscador, el estilo se le pasa con `.ssel-wrap:has(>.ciclo-sel)`. Ya no hereda tamaño por estilo inline.
- **Tarjetas: radio `--radius-lg` (14px), borde de 1px, sin sombra en reposo.** `--shadow` ahora es `none`; la sombra es solo para lo que flota (`--shadow-pop`: ventanas, listas desplegables, avisos).
- **`.kpi-accent` es una raya de 3px arriba**, no una franja de 4px a la izquierda (igual que el reporte impreso). El color sigue saliendo del mismo estilo inline, así que el semáforo no cambió.
- **`--mono` ahora vale DM Sans**: las cifras van en la misma letra que el texto, con `tabular-nums` en `body` para que alineen. Los documentos compartibles (`docFM()`) siguen usando DM Mono a propósito. Chart.js toma DM Sans por `Chart.defaults.font.family` (script del `<head>`). DM Sans se carga como fuente variable 400-700.
- **Ventanas:** hoja desde abajo en celular; **centrada en escritorio** (≥700px), sin la manija.
- **Celular:** campos a 16px (menos de eso el teléfono acerca la pantalla al tocar), estados `:hover` solo en dispositivos con puntero, presión con `scale(.97)` en botones. Todo respeta `prefers-reduced-motion`.
- En oscuro, `.btn-main` lleva texto casi negro: el verde del tema oscuro (`#3CB87A`) es claro y el blanco no se leía.

**Marco único (segunda vuelta, nov-2026).** Antes Finanzas, Deudas y Reportes "rompían" a `100vw` (las reglas `width:100vw;left:50%;margin-left:-50vw`) mientras Gastos y Cosechas se quedaban en la columna de 480px, y eso era lo que hacía ver la app dispareja. Ahora:

- **Desde 700px `.app` se abre a 1360px** y esos breakouts se neutralizan al final de la hoja (`width:auto;left:auto;margin-left:0`). Las reglas viejas siguen arriba; si se agrega una sección nueva **no** hay que darle breakout, ya vive en el marco ancho.
- **Desde 1024px la barra inferior es un riel a la izquierda** (`--rail` = 88px, `body` con `padding-left`). Es el mismo `.bottom-nav`, solo restilado: `goSc()` no cambió. La pestaña activa lleva una píldora de fondo detrás del ícono, en celular y en escritorio.
- **Formularios en dos columnas en escritorio**: Registrar gasto, envío jal/nay, operación comer, registro/finanzas/nómina de Frambuesa y registro de Maíz están envueltos en `.form-cols > .form-col ×2`. En celular los envoltorios son bloques normales. El formulario de lote de almacén y el de cargo manual de Deudas se dejaron en una columna.
- **Listas en rejilla** (`auto-fill, minmax(380px,1fr)`): envíos, lotes, historiales de Frambuesa y Maíz, y los días del Historial de gastos (`.week-block`).

**Estilo Bolsillo (tercera vuelta, 10-nov-2026) — manda sobre las dos de arriba.** El usuario vio 10 propuestas (maquetas A-G y la app real H-J, en `propuestas-rediseno/`, carpeta excluida de git con `.git/info/exclude`) y eligió la **J**: la app con el estilo de la maqueta C, "Bolsillo", tipo app nativa de iPhone. Vive en un bloque **`ESTILO BOLSILLO`** al final del `<style>`, después de los dos anteriores, y redefine sus variables y piezas. Lo que cambió respecto de lo escrito arriba:

- **Letra Figtree** (`--font`, y `--mono` también vale Figtree). Chart.js la toma por `Chart.defaults.font.family`. DM Sans y DM Mono **se siguen cargando** porque los documentos compartibles las usan en el canvas (`docFS()`/`docFM()`).
- **Paleta:** fondo `#F2F3F0`, tarjetas blancas, verde `#0B6E4F`, pista de pestañas `--track`. Los colores de negocio no cambiaron. Modo oscuro propio dentro del mismo bloque.
- **Tarjetas sin borde, radio 18**, y las de listas radio 16. **`.kpi-accent` va oculta** (el semáforo sigue en la cifra, que se tiñe por estilo inline); **dentro de `#rpt-wrap` se vuelve a mostrar**, para que el reporte impreso conserve su raya.
- **Rótulos en tipo oración**, ya no en mayúsculas.
- **Pestañas tipo iPhone:** pista gris sin borde y la activa en blanco con sombra suave, en los dos niveles.
- **Negocio como píldoras** (`.loc-row`/`.neg-row` pasan a `flex`; **el emoji de cada negocio se queda**: se probó un punto de color y el usuario prefirió el ícono) y **la opción elegida en verde suave (`--green-bg`) con contorno verde** en negocio, tipo, actividad, ciclo y sector. Primero iba rellena del color del texto y el usuario la quitó: casi blanca en oscuro y casi negra en claro, "cansa la vista". El fondo de `.loc-btn.sel` lleva `!important` porque las reglas viejas `.loc-btn.jal.sel` tienen más especificidad.
- **Tarjetas de envíos y lotes con letra más grande** (folio 17px, total 20px, tabla 15px), porque a una por fila ocupan todo el ancho y la letra de 12-13px se perdía. **La tabla de cada envío lleva `table-layout:fixed` con anchos por columna** (`nth-child` de los `th`), para que Sec. / Ha / P.Neto queden a la misma altura en todas las tarjetas; sin eso cada tabla se acomoda a su contenido. En celular hay otro reparto, con la variedad pudiendo bajar de renglón. Si se agrega o quita una columna en `renderEnvios()`, ajustar esos anchos.
- **Filtros de Envíos y Almacén en listas desplegables** (`.ven-filtros`), a pedido: "no me gusta que estén sueltos". Envíos tiene dos (`#ven-fil-ciclo`, `#ven-fil-neg`) y **ahora se combinan** — ciclo Y negocio —, con el estado en `venFiltroCiclo`/`venFiltroNeg`; antes era un solo `venFiltro` y elegir uno soltaba el otro. La lista de ciclos se rearma en cada `renderEnvios()` con solo los ciclos que tienen envíos, conservando la elección (mismo patrón que `fr-fil-ciclo` de Frambuesa). Almacén usa `#alm-fil-estado`, que llama a `almFiltro()` como antes. Las dos listas llevan fondo de tarjeta porque van sobre el fondo de la página.
- **Campos rellenos de gris, sin borde**, verdes al enfocar. Botón principal verde de 52px y radio 14.
- **Ventanas**: hoja gris con renglones agrupados en blanco; centradas en escritorio.
- **Navegación:** en celular, barra translúcida con la activa en verde (sin píldora). **Desde 1024px el riel pasa a menú lateral de 240px con ícono en casilla y nombre** (`--rail:240px`; el `padding-left` del `body` lo sigue leyendo de ahí).
- **Desde 1024px el encabezado vive en el menú lateral** (nov-2026, a pedido, para que las pantallas empiecen hasta arriba): `.header` (logo, nombre y fecha) va `position:fixed` arriba de la columna del menú, y **`#btn-salir` al fondo de esa misma columna**. Solo CSS: son los mismos nodos, `pintaBotonSalir()` lo sigue metiendo dentro de `.header`. `.bottom-nav` lleva `padding-top:104px` para dejarle sitio al encabezado. En celular el encabezado sigue arriba de la pantalla, como siempre. Por este cambio la ventana del estado de cuenta usa otro alto en escritorio: `100vh − 272px`.
- **Deshace dos piezas del "Marco único", a pedido** ("una sola tarjeta por fila", como en la J): las **listas vuelven a una columna** (envíos, lotes, historiales, `.week-block`) y los **formularios `.form-cols` vuelven a una columna**, centrados a 720px. El marco baja a 1240px. **Cosechas (`#sc-ven`, `#sc-fram`, `#sc-maiz`) va al mismo ancho que Gastos: 720px centrado**, a pedido. Las pestañas de Frambuesa (620px) y Maíz (448px) recuperan su ancho de antes. Los envoltorios `.form-cols`/`.form-col` siguen en el markup, solo que en bloque.

## Chart.js

Tres registros separados de instancias — `finCharts`, `rfrCharts`, `rcmCharts` — con sus helpers `mkFinChart()`, `mkRfrChart()`, `mkRcmChart()`. **Siempre crear gráficas por esos helpers**: destruyen la instancia previa del mismo id antes de crear la nueva. Instanciar `new Chart()` directo deja canvas huérfanos que fugan memoria y provocan tooltips fantasma.

`mkRfrChart()` además fuerza un `resize()` en el siguiente frame porque el contenedor a veces todavía no tiene altura definitiva cuando Chart.js mide.

Para gráficas anchas con scroll horizontal existe el patrón de "eje congelado" (`mkFinFrozenAxisLineChart`, `mkFrozenAxisLineChart`): se dibuja un segundo canvas fijo con solo el eje Y mientras el principal hace scroll.

Los colores de las gráficas se resuelven por tema en runtime: `isDark()`, `dashGridColor()`, `dashTextColor()`, `rfrGridCol()`, `rfrLabelInk()`.

### Dona de control de calidad (Frambuesa → Cosecha)

Las tres vistas —Por día, Por semana y Por ciclo— comparten `rfrDonaCalidad(kgBuenos, kgProceso, defMap)` y `rfrDonaCalidadCfg(d)`. **Un solo anillo**: primero el tramo del proceso desglosado por defecto y al final los kg buenos. El anillo completo suma el total cosechado.

**El proceso va primero a propósito.** Chart.js arranca el primer segmento a las 12 en punto, así que los defectos —lo accionable— quedan arriba y los kg buenos cierran el anillo. El anillo va **parejo, sin offset**: la separación de "kg bueno" se hace en la leyenda.

**Leyenda propia (`rfrDonaLeyendaHtml`).** La nativa de Chart.js va desactivada (`legend.display:false`) porque sigue el orden de los datos —donde el proceso va primero— y no deja apartar un item del resto. La propia va **centrada** y pone **"kg bueno" al inicio, separado del resto por un borde**, aunque en el anillo ese tramo vaya al final; `d.idxBuenos` es lo que permite sacarlo de su posición sin tocar el orden de la dona.

En Por día la dona **no lleva título ni subtítulo propios**: la tarjeta ya abre con "Control de calidad" y repetir encabezado ahí sobraba. Se inserta como hermano del contenedor del canvas en las tres vistas — en Por semana y Por ciclo el canvas va envuelto en un flex column para que la leyenda quede debajo y no al lado de las filas de defectos.

Desactivar la leyenda nativa además le devolvió espacio a la dona (el radio pasó de 83 a 115 px en Por ciclo).

- **kg buenos = `totalKg`** (cajas × `KG_POR_CAJA`, o sea 2.4) · **kg de proceso = `merma`**. Es la misma pareja de campos en los registros importados y en los nuevos, así que no hace falta ramificar por origen: los importados no traen cubetas de proceso pero sí `merma` capturada directo, y los nuevos la autocalculan como `cubetas de proceso × 1.2` en `recalcMermaProceso()`.
- **Los defectos se escalan.** Se capturan sobre una muestra chica (`r.muestra`, ej. 3.6 kg), no sobre todo el proceso, así que su proporción dentro de la muestra se aplica a los kg de proceso reales. Sin ese escalado el anillo no sumaría el total y los dos tramos no serían comparables.
- Si hay proceso pero **ningún defecto capturado**, el tramo va entero como "Proceso" en `RFR_COL_PROCESO_SD`. Si no hay merma, solo se pinta "Buenos".
- Colores (`DEF_COLS_RFR`, definidos por el usuario): sobremadura morado `#7E57C2`, deforme rosa apagado `#C97B93`, irregular amarillo pollo `#E8D06A`, desgrane frambuesa `#ea3155`, hongos gris `#888780`; y `RFR_COL_BUENOS` es verde `#1baf7a`, con etiqueta `RFR_LBL_BUENOS` = "kg bueno". Esa constante alimenta tanto la dona como los puntitos de las filas de defectos, así que cambiarla actualiza los dos a la vez.
- El tramo de "kg bueno" va **sin borde** (`borderWidth:0` y `borderColor:'transparent'` solo en `d.idxBuenos`); los defectos llevan borde blanco de 2px (`RFR_COL_BORDE_DEF`), que es lo que los separa entre sí cuando son rebanadas delgadas y contiguas.
- La tarjeta **no lleva subtítulo** bajo "Control de calidad" en ninguna de las tres vistas.
- El porcentaje de proceso de la dona **coincide por construcción con la tarjeta de Merma** de esa misma vista (ambos son `merma / (totalKg + merma)`). Si algún día dejan de cuadrar, uno de los dos cambió de fórmula.

Las filas de texto al lado (`defRows`) muestran **el mismo porcentaje que la dona**: el de cada concepto sobre el total cosechado, vía `rfrPctPorDefecto(dona)` y `dona.pctBuenos`. No muestran los kg de la muestra. Por eso en las tres vistas la dona **se calcula antes que `defRows`** — si se mueve después, los porcentajes salen en cero.

La lista abre con **"kg bueno"** —separado de los defectos por un `margin-bottom`— y sigue con los defectos. Cada cifra va teñida del color de lo que representa (`RFR_COL_BUENOS` / `DEF_COLS_RFR[k]`), sin `text-shadow`. Las tres vistas comparten `rfrFilaCalidadComp()` y el mismo layout: un flex row con los porcentajes a la izquierda y la dona (canvas de 240px) + su leyenda a la derecha.

**Estos porcentajes van sin decimales**, a diferencia de la tarjeta de Merma y del resto de gráficas, que sí llevan uno. Son cinco cifras juntas y los decimales estorban. Al redondear a entero la suma puede quedar en 99% o 101%; es esperado.

**Por día** tiene más alto de tarjeta que contenido. Su fila va en `align-items:stretch` para repartir el sobrante: la columna de porcentajes lleva `justify-content:center` y la de la dona un `padding-top` fijo de 28px. Ese padding fijo —en vez de centrar— es lo que permite bajar la leyenda (con su propio `padding-top`) **sin mover el dibujo**: con `justify-content:center` cualquier margen extra en la leyenda empuja la dona hacia arriba. El canvas mantiene los 240px de las otras dos vistas. Dos cosas que rompen esa igualdad si se reintroducen: `flex:1` en el canvas (la dona crece a radio 145) y `margin-top:auto` en la leyenda (se despega a 47px).

Dos sumas cruzadas útiles para detectar regresiones: **el total de las filas debe dar 100%**, y los defectos solos deben sumar el porcentaje de la tarjeta de Merma de esa vista (en el ciclo 2025-2026, 3.9+2.1+1.5+0.9 = 8.4%).

**Insignia de variación en las filas (solo Por día y Por semana).** Cada fila lleva flechas contra el periodo anterior. El sentido se invierte según el concepto: en **"kg bueno" subir es verde** (`altoBueno=true`) y en los **defectos subir es rojo**. Por ciclo no las lleva: no hay "ciclo anterior" en el selector.

**Aquí la magnitud se mide por DIFERENCIA de puntos, no relativa** (ago-2026) — al revés que las tarjetas. De 50% a 30% son **20 puntos**, no un 40% de caída. Cortes: **≤5 una flecha, >5 y <20 dos, ≥20 tres**. Se pidió así porque en calidad se lee mejor "bajó 20 puntos" que un cambio proporcional: con el criterio relativo, un defecto que pasaba de 1% a 3% marcaba tres flechas por ser un triple, cuando son dos puntos.

Esa es la única diferencia de criterio entre las dos insignias, y vive en funciones separadas: `rfrWowCalcDif()` para estas filas y `rfrWowCalc()` (relativo, 1 flecha ≤25%, 2 ≤50%, 3 arriba) para las tarjetas KPI. **No unificarlas** — cada vista pidió su criterio. `rfrWowCalcDif()` además acepta `prev===0`, que `rfrWowCalc()` descarta: un defecto que aparece de cero es un cambio real de tantos puntos, mientras que como divisor el cero no sirve.

Los porcentajes que entran ya vienen **redondeados a entero** desde `rfrPctCalidad()`, así que la diferencia es exactamente la que se puede restar a ojo en pantalla.

**Aquí van solo las flechas, sin el % de variación** —a diferencia de las tarjetas, que sí lo muestran— porque junto al porcentaje de calidad dos cifras seguidas se confunden. Por lo mismo, una variación de 0% no pinta nada en vez de un "0%" gris.

El porcentaje lleva `width:44px;text-align:right`: con la fuente mono eso alinea las unidades entre filas (el 4 de "4%" cae bajo el 2 de "92%") y, de paso, arranca todas las flechas en la misma x. Si se le quita el ancho fijo, las dos alineaciones se pierden juntas.

Hay dos renderizadores, cada uno con su función de cálculo: `rfrWowBadge()` + `rfrWowCalc()` para las tarjetas (usa `.kpi-wow`, que es `position:absolute` y solo funciona dentro de una `.kpi-card`) y `rfrWowInline()` + `rfrWowCalcDif()` para estas filas, en flujo normal. `rfrWowFlechas()` sí lo comparten. Los porcentajes del periodo anterior salen de `pctCalidad`, que devuelven `rfrComputeDiaMetrics()` y `rfrComputeSemMetrics()` vía `rfrPctCalidad()`.

Ojo al leerlas: comparan **porcentajes, no kilos** — puntos de participación sobre el total cosechado, no cantidad de fruta. Un defecto puede subir de 5 a 25 puntos con menos kilos que la semana pasada si el volumen total cayó más.

### Semáforo de las gráficas de línea en Frambuesa → Cosecha → Por ciclo

Las 7 gráficas de línea de `renderRfrResumen()` usan **línea neutra + punto de color**: la línea va en `RFR_LINEA_NEUTRA` y el color de cada punto lo da `rfrPuntoCols(datos, cortes, altoBueno)` según el estado de esa semana (`RFR_SEM_COLS`: bien / vigilar / preocupa / problema / sin dato).

La etiqueta de valor toma el color de su propio punto: los plugins leen `ds.pointBackgroundColor[i]` y lo pasan por `rfrTintaPunto()`, que en tema oscuro devuelve el color tal cual y en tema claro lo cambia por el paso oscuro del mismo tono (`RFR_SEM_COLS_TXT`) — los tonos saturados del semáforo no alcanzan contraste como texto sobre fondo blanco, el amarillo queda casi invisible. `rfrLabelInk()` queda solo como respaldo para etiquetas sin punto asociado.

**Cada serie se compara contra su propia métrica**, nunca contra la de otra serie — si no, una semana con más kg puede acabar peor pintada que una con menos (ese bug existió: la línea de Kg cosechados se pintaba con el semáforo de merma).

Hay dos orígenes de cortes:

- **Metas reales del negocio** (fijas, definidas por el usuario): tres constantes al inicio del bloque del semáforo — `RFR_CORTES_MERMA=[3,7,10]`, `RFR_CORTES_COSTO_COSECH=[15,18,20]` y `RFR_CORTES_PRECIO_CAJA=[220,200,180]`. **Son parámetros de negocio: no tocarlos salvo que el usuario dé nuevos números.** Cada una la comparten tarjeta y gráfica, así que están declaradas una sola vez y nunca en duro en la llamada del dataset.

| métrica | verde | amarillo | naranja | rojo | helper |
|---|---|---|---|---|---|
| % de merma | `<=3` | `(3,7)` | `[7,10)` | `>=10` | `rfrColMerma()` / `rfrColsMerma()` |
| Costo/cubeta cosechadores | `<=15` | `(15,18)` | `[18,20)` | `>=20` | `rfrColCostoCosech()` / `rfrColsCostoCosech()` |
| Precio por caja | `>=220` | `[200,220)` | `[180,200)` | `<180` | `rfrPuntoCol(v, RFR_CORTES_PRECIO_CAJA, true)` |

La merma aplica en las **tres** vistas (Por día, Por semana y Por ciclo); las otras dos en Por semana y Por ciclo.

La tarjeta de Merma lleva el mismo trato en las tres vistas: valor a un decimal (`pctKgMerma` se redondea con `*1000)/10` y se pinta con `.toFixed(1)`) y color por `rfrColMerma()`. Se pasó a un decimal porque con entero un 6.6% se mostraba como "7%" y salía rojo cuando le tocaba naranja. Ojo: las tres vistas tienen su **propia** variable `pctKgMerma` en funciones distintas — al tocar una hay que tocar las tres.

**Merma y costo/cubeta cosechadores no usan `rfrPuntoCol()`**, tienen helper propio. `rfrPuntoCol` corta con `<=` en las tres bandas, y estas dos se pidieron con el primer límite **inclusivo** y los otros dos **exclusivos** (verde `<=3`, pero el 7 y el 10 caen en la banda de arriba). No cambiar el operador de `rfrPuntoCol` para arreglar esto: lo comparten todas las demás series y movería también los límites de precio por caja.

Precio por caja sí pasa por `rfrPuntoCol` con `altoBueno=true`, que corta con `>=` y da exactamente los límites pedidos.
- **Mediana histórica** (`rfrRefsHistoricas()` + `rfrCortesDesde(ref, altoBueno)`) para las demás, porque no hay meta definida. `rfrRefsHistoricas()` agrega por semana **todo** `framRegistros` (todos los ciclos, no solo el filtrado) y saca la mediana. Se usa mediana y no promedio porque la temporada alta lo jala mucho hacia arriba (677 kg contra 470 de mediana) y dejaría casi todo en rojo. `rfrCortesDesde` abre las bandas en proporción: `[ref, ref×0.6, ref×0.35]` cuando más alto es mejor, `[ref, ref×1.5, ref×2.5]` cuando más alto es peor.

| Gráfica | referencia | sentido |
|---|---|---|
| % de merma | **meta `RFR_CORTES_MERMA` vía `rfrColMerma()`** | más alto es peor |
| Kg cosechados | mediana `refs.kg` | más alto es mejor |
| Kg de proceso | mediana `refs.proceso` | más alto es peor |
| Cajas por semana | mediana `refs.cajas` | más alto es mejor |
| Costo/cubeta general | mediana `refs.costoGen` | más alto es peor |
| Costo/cubeta cosechadores | **meta `RFR_CORTES_COSTO_COSECH`** | más alto es peor |
| Precio por caja | **meta `RFR_CORTES_PRECIO_CAJA`** | más alto es mejor |
| Total facturado | mediana `refs.facturado` | más alto es mejor |

La gráfica de Kg conserva el color propio de sus dos líneas (es lo que las distingue en su leyenda del markup) y cada una lleva su propio semáforo. "Por día" y "Por semana" no llevan semáforo: siguen con color sólido por serie.

**Las 7 gráficas de línea pasan por `mkFrozenAxisLineChart()`, que fija `layout.padding.right` en 40px.** Ese margen no es estético: la etiqueta de valor se dibuja centrada sobre su punto, y con el área de trazo pegada al borde derecho la del último punto salía cortada a la mitad. Si algún día se alargan las etiquetas (más decimales, un prefijo), hay que subir ese número.

### Cero significa "sin capturar" en cuatro tarjetas de Por semana

`costoCubetaGeneral`, `costoCubetaCosechadores`, `precioCajaSem` y `totalFacturadoSem` se pasan a **`null` cuando dan 0**, para que la tarjeta pinte `—` en vez de `$0.00`. No existe una semana con cosecha y nómina de $0, ni una caja facturada a $0: un cero ahí siempre es que el dato no se ha capturado todavía.

La causa está en el origen — `nominaFramSemana()` suma gastos y devuelve `0` (no `null`) cuando no hay ninguno, y `framFinanzas` puede tener el registro de la semana creado pero sin facturación. No se cambió esa función porque la usan otros cálculos que sí esperan un número; el `>0` se aplica en el consumidor.

Hay que mantenerlo en **los dos lugares**: `rfrComputeSemMetrics()` (alimenta las insignias de variación) y `renderRfrSemDetalle()` (pinta). Si solo se corrige el segundo, la tarjeta muestra `—` pero la insignia sigue calculando un "▼100%" contra un cero falso.

### Semáforo de las tarjetas KPI del mismo resumen

Las tarjetas de `renderRfrResumen()` usan **el mismo `rfrPuntoCol()` y los mismos cortes que su gráfica equivalente**, para que tarjeta y gráfica de una métrica nunca se contradigan. El color tiñe la cifra y la franja de acento de la tarjeta.

Por eso `var refs=rfrRefsHistoricas()` se calcula **antes** de armar `cont.innerHTML` (antes estaba después, junto a las gráficas). Los colores se calculan justo antes del markup, ya que dependen de los ponderados (`costoGeneralPonderado`, `precioCajaPonderado`, etc.) que se arman más arriba en la función.

`rfrRefsHistoricas()` devuelve además `cajasDia` (mediana de cajas por día, agregando por `fecha`) y `costoCosech` (mediana semanal de nómina de cosechadores / cubetas), que no existían cuando solo la usaban las gráficas.

**Meta de cajas: 9,000 por conjunto de sectores**, o sea 18,000 el total del ciclo. La tarjeta de Total cajas lleva tres barras de avance — total contra 18,000, y una por cada conjunto (sectores 1-2 y 3-4) contra 9,000 — cada una con su propio color. Los cortes de meta van al 100/75/50% (`cortesMeta()`), no por `rfrCortesDesde`. La meta por conjunto es `META_CAJAS_GRUPO` = `opts.metaCajasGrupo||9000`, y el total se deriva como el doble; Por cosecha pasa `metaCajasGrupo:4500` (ver "Pestaña «Por cosecha»").

Esa tarjeta se **reparte en dos columnas solo en escritorio**: `.rfr-cajas-row` es `display:block` por defecto (móvil apila total arriba y sectores abajo, que es como se quiere ver ahí) y pasa a `flex` dentro del `@media (min-width:700px)`, con el total a la izquierda (`.rfr-cajas-total`, 34%) y el `.kpi-split` de los dos conjuntos a la derecha separado por un borde. Al tocar el markup hay que respetar que `.rfr-cajas-total` y `.kpi-split` sean **hermanos directos** de `.rfr-cajas-row`.

| Tarjeta | cortes | sentido |
|---|---|---|
| Total cajas | meta **18,000** al 100/75/50% (Por cosecha: 9,000) | más alto es mejor |
| Sectores 1 y 2 / 3 y 4 | meta **9,000** cada uno (Por cosecha: 4,500) | más alto es mejor |
| Prom. cajas/día | mediana `refs.cajasDia` | más alto es mejor |
| Prom. cajas/semana | mediana `refs.cajas` | más alto es mejor |
| Merma | **meta `RFR_CORTES_MERMA` vía `rfrColMerma()`** | más alto es peor |
| Promedio costo/cubeta general | derivado de la meta de cosechadores (ver abajo) | más alto es peor |
| Promedio costo/cubeta cosechadores | **meta `RFR_CORTES_COSTO_COSECH`** | más alto es peor |
| Promedio precio/caja | **meta `RFR_CORTES_PRECIO_CAJA`** | más alto es mejor |
| Promedio facturado | mediana `refs.facturado` | más alto es mejor |

**Costo/cubeta general no tiene meta propia**, y es la misma métrica que la de cosechadores más el resto de la nómina. Su meta se **convierte** desde los $15 de cosechadores: `razon = refs.costoGen / refs.costoCosech` (≈1.84 hoy) y `metaCostoGen = 15 × razon` (≈$27.64), con bandas `[meta, meta×20/15, meta×2]`. Ojo: esas proporciones vienen de los cortes viejos `[15,20,30]` de cosechadores y **ya no coinciden** con los `[15,18,20]` actuales; se dejaron así a propósito porque el general no tiene meta pedida y reapretar sus bandas lo pintaría casi siempre en rojo. Si algún día se define una meta real para el general, sustituir toda esa conversión por el número duro.

Ojo: la tarjeta antes llamada "Promedio costo/caja" ahora se llama **"Promedio precio/caja"** — es un precio de venta, no un costo, y por eso más alto es mejor.

**No es bug que la tarjeta de Merma y su gráfica muestren números muy distintos.** La tarjeta es el ponderado de todo el ciclo (`totalMerma / (totalKgCosechados + totalMerma)`), mientras la gráfica es semana por semana. En el ciclo 2025-2026 la tarjeta da 7.2% y las últimas semanas de la gráfica dan 24-28%: esas semanas traen mucha merma sobre un volumen chico, y el grueso de los 21,238 kg del ciclo viene de semanas anteriores con merma baja. La fórmula es la misma en ambos lados, cambia el alcance.

`refs.mermaPct` quedó sin uso al pasar la merma a meta fija; se conserva en `rfrRefsHistoricas()` por si vuelve a ocuparse.

### Mismo semáforo en Por día y Por semana, más variación contra el periodo anterior

**Por día** (`renderRfrDiaDetalle`) y **Por semana** (`renderRfrSemDetalle`) llevan el mismo semáforo que Por ciclo, contra la mediana histórica del **mismo nivel** (día compara con día, semana con semana) — nunca contra la mediana semanal usada por Por ciclo, que es una escala distinta. `rfrRefsHistoricas()` por eso trae, además de lo semanal: `cubetas` (mediana semanal de cubetas, para "Cubetas cosechadas" en Por semana), y a nivel día `cubetasDia`, `kgDia`, `mermaKgDia` (para las 4 tarjetas de Por día que no tienen equivalente semanal que usar). Costo/cubeta general usa el mismo truco de conversión que Por ciclo, factorizado en `rfrMetaCostoGen(refs)` / `rfrColCostoGen(valor, refs)` para que las tres vistas no se desincronicen si cambia la meta de cosechadores.

**La tarjeta "Total cajas" lleva una leyenda de presentación** a la derecha del número grande (`.rfr-cajas-val-row` = flex con el `.kpi-val` y la leyenda), en dos renglones: `6 oz - N cajas` / `12 oz - N cajas`, más `otras - N cajas` solo si hay cajas con otra etiqueta (`s.cajas − s.c6oz − s.c12oz` en Por semana; acumulado inline desde `r.cajas` en Por día). La arma `rfrCajasLegHtml(c6, c12, cOtras)`, compartida por las dos vistas: cada renglón son **4 celdas de un `inline-grid`** (`.rfr-cajas-leg`) — etiqueta · guion · número · "cajas" — con etiqueta y número alineados a la derecha (`text-align:right`), para que guiones, números y "cajas" queden en columna entre renglones. Es a pedido del usuario — la excepción a la regla "sin leyendas por iniciativa propia". `rfrSemanaAcum()` ya acumulaba `c6oz`/`c12oz`; antes no se mostraban en ningún lado. Solo en Por día y Por semana.

**Por semana y Por día llevan una insignia de variación contra el periodo anterior**, estilo precio de acción: flechas + % en la esquina superior derecha de la tarjeta (`.kpi-wow`, generado por `rfrWowBadge(actual, anterior, altoBueno)`) — las 8 tarjetas de Por semana (contra la semana anterior) y las 5 de Por día (contra el registro anterior). Verde/rojo nada más, sin banda intermedia — sube+altoBueno o baja+¬altoBueno es verde, lo contrario es rojo.

El **número de flechas marca la magnitud**: 1 hasta 25%, 2 hasta 50%, 3 arriba de 50%. El conteo va contra el porcentaje **ya redondeado**, el mismo que se imprime; si se usa el crudo, un 25.4% se muestra como "25%" pero sale con dos flechas y se lee como error.

Las flechas se apilan en **vertical y encimadas, con forma de pino** (así se pidieron): cada una es un `<i>` dentro de `.kpi-wow-fls`, que es un `inline-flex` en columna con `line-height:.4`. El traslape lo produce ese `line-height` menor que 1 — la caja de línea queda más baja que el glifo, así que cada triángulo se monta sobre el anterior. Es relativo al `font-size`, por eso **una sola regla sirve para móvil y escritorio**; no hace falta override en el `@media`. Valores probados: arriba de ~.5 los triángulos se separan y dejan de leerse como un solo símbolo; abajo de ~.35 se funden y ya no se pueden contar.

Cada vista tiene su par de helpers, con la misma forma: `rfrSemAnteriorKey(sk)`/`rfrComputeSemMetrics(sk)` y `rfrDiaAnteriorKey(fecha)`/`rfrComputeDiaMetrics(fecha)`. Los dos `…AnteriorKey` sacan el periodo previo de las opciones **ya pobladas** del `<select>` (mismo ciclo/negocio que se está viendo, y es el mismo al que llevaría el botón "◀") — no de `framRegistros` crudo, que ignoraría el filtro. Si no hay periodo anterior (o a esa métrica le falta dato, ej. `precioCaja` sin captura en Finanzas), `rfrWowBadge` regresa `''` y no se pinta nada — no inventa una variación con dato faltante.

Ojo con el orden en el markup: la insignia tiene que ir **antes** del `.kpi-lbl` porque la regla `.kpi-wow~.kpi-lbl{padding-right:…}` (la que evita que un título largo se meta debajo de la insignia) usa el combinador de hermano posterior.

**Trampa en la que ya se cayó una vez:** los colores/insignias de Por semana se calculan usando `precioCajaSem`/`totalFacturadoSem`/`costoCubetaGeneral`/etc., variables `var` que la función declara **más abajo**, junto al `finRegSem`. Por hoisting no truena, pero si el bloque de colores se pone *antes* de esa declaración quedan todas `undefined` y el semáforo sale "sin dato" aunque sí haya cifra en pantalla (pasó con "Precio por caja": mostraba $77.16 pero en gris). El bloque de colores/insignias de Por semana tiene que ir **después** de que `finRegSem`/`precioCajaSem`/`totalFacturadoSem` ya estén asignados.

### Reporte final de ciclo (oct-2026)

Botón **📄 Reporte final** junto al selector de Ciclo de Reportes → Frambuesa. `abrirReporteCiclo()` monta una vista de impresión a pantalla completa (`#rpt-wrap`, creado y borrado por JS, no vive en el markup) con tres reportes que se alternan en su barra (`rptTab()`): **General** y **Cosecha 1 / Cosecha 2**. Se guarda como PDF con el diálogo de impresión del navegador (`imprimirReporteCiclo()`, que además pone `document.title` para que el archivo salga nombrado).

**Se lee como un solo documento, no como pantallas pegadas** (lo pidió así el usuario en la segunda vuelta). Secciones numeradas (`rptSeccion(num, titulo, salto)`):

- General: **1 Resultados del ciclo** (franja Ingresos · Gastos · Utilidad · Margen, y abajo la gráfica de gastos por categoría junto a la facturación como estado: facturado − cada descuento = pagado, más la deuda restante del préstamo) · **2 Producción y calidad** · **3 Tendencia semanal**.
- Cosecha 1/2: **1 Producción y calidad** · **2 Tendencia semanal** (las de línea sí van, también a pedido).
- **Sin el detalle semanal de facturación**: el usuario dijo que el resumen basta.

En `#rpt` todas las cifras comparten un estilo: franjas conectadas (una caja con divisiones), el color del semáforo como raya arriba de cada dato, y los títulos de tarjeta en versalitas.

**No calcula nada propio.** `renderRfrEDR()` ahora **devuelve** `{ingresos, gastos, utilidad}` (el reporte oculta sus tarjetas con `#rpt-edr .kpi-grid` y arma la franja con `rptFranjaResultados()`), y `renderRfrFinanzas(ciclo, {soloTotales:true})` devuelve los totales sin pintar nada (`rptFacturacionHtml()` los acomoda). `renderRfrResumen` recibe las opciones `impresion`, `sinLineas` y `antesLineas`. Sin esos parámetros las tres funciones se comportan igual que antes.

`impresion` en `renderRfrResumen`: quita el `min-width` de scroll (`anchoMin()`), pasa el % de merma al bloque de líneas, pinta las tarjetas de línea a ancho completo (`clsLinea`), quita el título repetido del eje y alterna las etiquetas de valor arriba/abajo del punto (`lblY()`), con formatos cortos (kg enteros, `$25.3`, `136k`). Con 39 semanas en 988px los puntos quedan a ~23px y sin eso se enciman.

**Kg cosechados vs. Kg de proceso** (Por ciclo, Por cosecha y reporte) va en azul `RFR_COL_LINEA_KG` y violeta `RFR_COL_LINEA_PROCESO`: los puntos llevan el semáforo (verde/amarillo/naranja/rojo/gris) y las líneas no pueden confundirse con él. La gráfica equivalente de Por semana conserva sus colores.

- **Ancho fijo de 988px** en pantalla y en papel (carta horizontal, márgenes de 0.35in; ver `@page`). Así Chart.js no redimensiona al imprimir. El pie con número de página sale de los `@bottom-*` de `@page`.
- **Mismos ids de canvas que Reportes y Finanzas**: al abrir se vacían `rfr-res-detalle`, `rfr-coh-detalle` y `rslt-edr-content`, y al cerrar se destruyen las gráficas del reporte y se repinta `renderRepFram()`. Misma trampa que la de Por ciclo / Por cosecha.
- Mientras está abierto: `rptActivo=true` fuerza tema claro (`rfrTemaOscuro()`, que usan `rfrGridCol`/`rfrLabelInk`/`rfrTintaPunto`, más las variables CSS redefinidas en `#rpt-wrap`), `Chart.defaults.devicePixelRatio=3` (el canvas es imagen en el PDF) y `Chart.defaults.animation=false` (imprimir a media animación saca las gráficas aplastadas). Los tres se restauran al cerrar.
- Los altos están medidos para una hoja de 739px útiles: la gráfica de gastos ajusta su alto por categoría (`floor(400/n)`) para entrar en la primera hoja, la de trabajadores mide 262px (así cabe con las tarjetas en la primera hoja de cada cosecha) y las de línea 315px (dos por hoja). Si se agrega contenido, revisar la paginación imprimiendo.
- Con datos de prueba el General sale en 6 hojas y cada cosecha en 5.

### Promedio de cubetas por trabajador en Por ciclo y Por cosecha (oct-2026)

La gráfica de trabajadores de `renderRfrResumen()` (canvas `rfr-res-trab-chart`) muestra **cubetas totales (incluido proceso) ÷ días trabajados**, ordenada de mejor a peor, con el mismo semáforo de Por semana (verde ≥25, amarillo ≥20, rojo abajo, líneas de meta y mínimo). Un día trabajado = un registro donde aparece (hay un registro por fecha).

**Se probó y se descartó** un índice contra la cuadrilla del mismo día con ajuste bayesiano por pocos días: el usuario prefirió el promedio simple. No volver a proponerlo por iniciativa propia. Si se vuelve a pedir, está en el commit `751cf30`.

### Pestaña "Por cosecha" (cuarta pestaña de Frambuesa → Cosecha)

Agregada en ago-2026 (spec en `docs/superpowers/specs/2026-08-28-reportes-frambuesa-por-cosecha-design.md`). Un ciclo puede traer **dos cosechas separadas por una pausa** (en 2025-2026: del 18-feb al 8-jun no hubo corte), y verlas juntas en Por ciclo contamina promedios y medianas.

`renderRfrCosecha(data, ciclo)` parte los registros del ciclo por una **sola fecha de corte**: Cosecha 1 = `fecha < corte`, Cosecha 2 = `fecha >= corte`. Las sub-pestañas (`rfrCohSel`, `rfrCohTab()`) solo cambian cuál de los dos subconjuntos se pinta.

**No hay render propio: reusa `renderRfrResumen()`.** La función pasó de `(data)` a `(data, opts)` y **sin `opts` se comporta exactamente igual que antes**, así que Por ciclo no cambió. Las opciones son `contId` (default `'rfr-res-detalle'`), `metaCajasGrupo` y `vacioMsg`. Consecuencia buscada: cualquier arreglo o tarjeta nueva en Por ciclo aparece sola en Por cosecha.

**`metaCajasGrupo` fija la meta de cajas por par de sectores** — default 9,000 (Por ciclo), y Por cosecha pasa **4,500** (total por cosecha 9,000). La tarjeta de Total cajas se pinta igual que en Por ciclo: barras de avance y semáforo al 100/75/50%. Las demás tarjetas ya llevaban su semáforo por meta por unidad (merma, costo/cubeta, precio/caja) y no cambian. Las medianas de `rfrRefsHistoricas()` no se recortan — son la referencia histórica completa. (Ago-2026 hubo una fase previa con `sinMetaCajas` que ocultaba las barras en Por cosecha; se reemplazó por las metas de media cosecha en sep-2026.)

**Trampa: las dos vistas generan los mismos ids de canvas.** Si Por ciclo y Por cosecha quedan pintadas a la vez, `getElementById` devuelve la primera y las gráficas se dibujan en la pestaña equivocada. Por eso `rfrTab()` **vacía el contenedor de la pestaña que se abandona**. No quitar esas dos líneas. Por lo mismo, la regla CSS de centrado (`#rfr-res-detalle .kpi-lbl,…`) lleva ahora también los selectores de `#rfr-coh-detalle`: al tocarla hay que respetar los dos contenedores.

**La fecha de corte se captura a mano, una por ciclo**, en la barra que va **arriba** de las sub-pestañas (es un solo dato para las dos; duplicarlo adentro de cada una lo desincronizaría), con el mismo patrón visual centrado y compacto del selector de Ciclo. **No hay auto-detección** de la pausa: sin fecha capturada, las sub-pestañas se ocultan y solo se ve el aviso.

Persistencia completa (los cuatro lugares): `framCosechas` `[{ciclo, corte}]` · `cc_fram_cosechas` · tabla `fram_cosechas` (`ciclo` text PK, `corte` date) · `sbSaveFramCosecha()` y el bloque `fcData` de `cargarDesdeSB()`. Lectura por `framCorteDe(ciclo)`, escritura por `guardarCorteCosecha()`. Los nombres son iguales en las dos capas, así que no hay mapeo camelCase↔snake_case.

## Acoplamientos entre módulos

- **Envío → gastos.** `generarGastosCosechaDesdeEnvio()` crea gastos con `autoGen:true` a partir de un envío de camote, prorrateando flete/cosecha/arado/desvarada por hectáreas de cada sector. Los ids resultantes se guardan en el envío para poder actualizarlos o borrarlos al reeditar. **No editar a mano un gasto con `autoGen:true`**: se sobreescribe al guardar el envío de origen.
- **Envío → deudas.** `sincronizarDeudasEnvio()` crea/actualiza las deudas del envío (cobrar en camote jal/nay; cobrar + pagar en comercializadora, esta última sin flete de compra); `borrarDeudasDeEnvio()` las limpia. Si el cliente/proveedor no existe en el catálogo de contrapartes, se crea solo con modo `fifo` y clave vacía. La cuenta por cobrar lleva el flete de venta en los tres negocios (ver "Regla de negocio (fletes)").
- **Almacén → envíos.** Un despacho de lotes puede generar **varios** envíos de golpe, uno por negocio de origen, con el flete prorrateado entre ellos.

  El campo del lote se sigue llamando `loc` en los datos, pero en la UI la etiqueta es **Negocio** y acepta tres valores: `jal`, `nay` y `com` (Comercializadora, agregada en ago-2026). **`ALM_LOC_LBL` es la fuente única**: de ahí salen la etiqueta con emoji (`almLocLbl()`), la clase CSS del chip y del color de kg (`almLocCls()`) y los chips del reparto del despacho (`dgRepartoHtml()`). Agregar un negocio al almacén es agregar una línea a ese objeto — antes la etiqueta se resolvía con un ternario `loc==='nay'?Nayarit:Jalisco` repetido en tres lugares, que rotulaba como Jalisco cualquier valor nuevo.

  Comercializadora no tiene sectores propios: `SECTORES` no trae `com_camote`, así que `buildAlmSectorSelect()` deja solo "— Sin sector —". La numeración de sus envíos ya funcionaba (`PREFIJOS.com='Comer'`).

  **El formulario del lote tiene dos formas distintas según el negocio** (ago-2026), y `onAlmLocChange()` es el interruptor. El modelo mental del usuario: *el almacén es una compra/venta de comercializadora partida en dos* — la compra entra al almacén ahora, la venta ocurre después al despachar. Por eso la captura de com clona la pantalla de operación comer (`comer-form-sec`) **menos todo lo de la venta**: no hay cliente, ni precio de venta, ni flete de venta (eso se captura hasta el despacho).

  - **com** → `#af-com-fields`: encabezado (negocio, fecha, ciclo, **proveedor**) + "Compra — por variedad" + flete de compra + resumen. El proveedor vive en `#af-proveedor-field`, que ocupa en el encabezado el hueco donde jal/nay ponen `#af-variedad-field`.
  - **jal/nay** → `#af-simple-fields`: la captura de siempre, un lote de una variedad con kg, precio estimado, hectáreas y sector.

  Los campos de cosecha propia se limpian al cambiar a com, y `guardarCompraAlm()` fuerza `hectareas:0`/`sector:''`. Hacen falta las dos cosas: `editarLote()` asigna valores *después* de `onAlmLocChange()`, así que sin el candado un lote viejo los reguardaría solo.

  El resumen (`#af-resumen`) **reusa los colores exactos** de la operación comer: TOTAL COMPRA en `--fram-bg`, VALOR ESTIMADO en `--green-bg`, MARGEN ESTIMADO en `--surface2`. Las dos primeras solo aparecen en com; en jal/nay queda únicamente VALOR ESTIMADO a ancho completo (`grid-column:span 2`).

  **Una compra = varios lotes.** Cada variedad de `almPartidasTemp` se guarda como su **propio lote** (para poder despacharla por separado), pero todas comparten `compraId`. Ese campo es lo que amarra la compra: los gastos y la cuenta por pagar son **de la compra, no del lote**. Columnas nuevas en `alm_lotes`: `compra_id`, `kg_pagar`, `desc_pct`.

  - `kgTotal` = kg recibidos (lo que físicamente entra al almacén); `kgPagar` = kg recibidos − % de descuento (lo que se le paga al proveedor). **El costo se calcula con `kgPagar`, no con `kgTotal`.**
  - El flete de compra se **prorratea por kg** entre los lotes de la compra, así sumarlos de vuelta da el total y ninguno lo cuenta entero.
  - `loteCompraId(l)` devuelve `l.compraId || l.id`: los lotes creados antes de este cambio no tienen `compraId` y su deuda quedó con `refId = lote.id`, así que el fallback los mantiene funcionando.
  - `almNuevoId(ocupados)` evita que dos lotes creados en el mismo milisegundo compartan `Date.now()` como id.

  **Editar un lote com abre la compra completa**, no ese lote suelto (`editarLote()` carga todos sus hermanos por `compraId` y el título dice "Editar compra"). Es obligatorio: recalcular el gasto y la cuenta por pagar viendo una sola variedad los dejaría incompletos. Quitar una variedad que ya tiene despachos está bloqueado — la mercancía ya salió del almacén.

  **El despacho se captura por variedad, no por lote** (ago-2026, spec en `docs/superpowers/specs/2026-08-14-despacho-almacen-por-variedad-design.md`). El usuario escribe lo que *vendió* — variedad, kg, precio — y la app resuelve de qué lotes sale. Estado en `dgVentas` (`[{variedad, kg, precio, reparto:[{loteId,kg}], manual}]`).

  El reparto es **FIFO puro**: `dgLotesDeVariedad()` ordena por `fecha` ascendente **sin importar el negocio** (empates por `id`, o sea por orden de captura) y `dgRepartoFifo()` va llenando hasta completar los kg. Es lo correcto con producto en frío: sale primero lo que lleva más tiempo guardado. El reparto se pinta siempre y es editable; tocarlo pone `manual:true` y aparece un botón "↺ automático" para volver al FIFO.

  `dgVariedadesDisp()` **unifica negocios**: una variedad que está en un lote de com y en otro de jal aparece una sola vez, con la suma de sus kg. Esa unificación es el punto del cambio — el usuario piensa "vendí 1,500 kg de blanco", no "500 de este lote y 1,000 del otro".

  **Dos renglones de la misma variedad están bloqueados**: cada uno repartiría sobre los mismos lotes y se descontarían kg de más.

  El precio se sugiere con el `precioEst` del lote más viejo (`dgPrecioSugerido()`), que es el primero que va a salir, y queda editable. El precio es **por variedad**, uno solo para toda la venta aunque salga de varios lotes.

  **`dgSetKg()` repinta solo el bloque del reparto** (`renderDgReparto`), no la línea completa, y `dgSetRepartoKg()` solo el aviso: repintar todo en cada tecla le quitaría el foco al input que se está escribiendo. Mismo motivo por el que el precio se muta inline con `dgVentas[i].precio=this.value;recalcDespachoGeneral()`, como ya hacía el formulario comer.

  **El despacho captura Folio Cliente** (`dg-folio`) y lo escribe **igual en todos** los envíos que genere. Es lo único que amarra como una sola venta a los dos envíos que salen cuando el reparto cruza negocios.

- **Almacén: lote com = compra de comercializadora** (ago-2026, spec en `docs/superpowers/specs/2026-08-11-compra-almacen-comercializadora-design.md`). El lote lleva campos extra — `proveedor`, `precioCompra`, `fleteCompra`, `gastoIds`, más `compraId`/`kgPagar`/`descPct` — visibles solo cuando el Negocio es `com` (`onAlmLocChange()` muestra/oculta `#af-com-fields`; en jal/nay se ignoran al guardar). Persistencia dual cableada en los cuatro lugares (columnas `proveedor`/`precio_compra`/`flete_compra`/`gasto_ids`/`compra_id`/`kg_pagar`/`desc_pct` en `alm_lotes`).

  `sincronizarCompra(compraId, soloLimpiar, idsHuerfanos)` — espejo de `sincronizarDeudasEnvio` — trabaja **por compra, no por lote**: genera UN gasto "Compra Mercancia" (Σ `kgPagar` × `precioCompra` de todas sus variedades), UN gasto "Fletes" (Σ del flete prorrateado) y UNA **cuenta por pagar** al proveedor (`refKind:'alm_compra_pagar'`, `refId: compraId`, con un item por variedad) que lleva SOLO la mercancía — el flete de compra nunca va a la cuenta del proveedor. Limpia y recrea en cada guardado. Va **antes** de `sbSaveAlmLote()` porque muta `gastoIds`, y escribe el **mismo arreglo de ids en todos los lotes** de la compra, para que cualquiera de ellos alcance a limpiarla completa. No editar a mano esos gastos `autoGen`: se regeneran al guardar la compra.

  **`idsHuerfanos` no es opcional cuando se borra un lote.** La función junta los `gastoIds` recorriendo los lotes vivos de la compra; si se borra el **último**, no queda de dónde sacarlos y sus gastos sobrevivirían para siempre (la deuda sí se limpia, va por `refId`). Por eso `confirmDelLote()` captura `loteDel.gastoIds` *antes* de quitarlo y los pasa. Ese bug existió y se corrigió al detectarlo probando.

  **Todo despacho de almacén genera la cuenta por cobrar del cliente** vía `sincronizarDeudasEnvio(envioObj)`, **con el flete de venta en los tres negocios**. Los envíos de lotes com llevan `esComer:true` (se clasifican como operación comer en Ventas/reportes) y **sin** `proveedor` — la por pagar nació con el lote. Borrar el envío limpia su cobrar (`delEnvio` → `borrarDeudasDeEnvio`, ya existía).

  **Un despacho no se edita** (sep-2026): `editarEnvio()` lo rechaza y `verEnvio()` no pinta ✏️ Editar. Los dos formularios lo reescribían como captura propia —sin `loteIds` ni `esDespachoAlm`— y el de comercializadora exige proveedor, así que al guardar volvía a cargar la compra que ya vivía en el lote: segunda cuenta por pagar y segundo gasto de mercancía y flete. Pasó con `Comer/2026/008` (Pollo).

  **No agregarle `proveedor` al envío de un despacho**, por dos razones: con reparto FIFO un envío puede traer camote de varias compras a proveedores distintos, así que un campo de un solo valor mentiría; y `sincronizarDeudasEnvio()` dispara la cuenta por pagar con solo ver que el envío traiga `proveedor`, así que crearía una **segunda** por pagar por el mismo monto. El origen se **deriva** de `loteIds` en `envioOrigenHtml()`, que lo pinta en el detalle del envío (negocio, fecha de entrada, kg y proveedor si es com). `partidas[k]` corresponde a `loteIds[k]` — `confirmarDespachoGeneral()` los arma juntos.

  **La venta por almacén queda idéntica a una operación comer directa.** Verificado con 1,000 kg a $80 de compra y $110 de venta: mismos gastos (Compra Mercancía $80,000 + Fletes $5,000), misma por pagar ($80,000 sin flete de compra), misma por cobrar ($122,000 con flete de venta), mismo folio `Comer/…` y mismo margen. La única diferencia es que el gasto y la por pagar llevan la **fecha de entrada al almacén**, no la de la venta — es lo correcto (se debe desde que se recibió), pero si la entrada y la venta caen en ciclos distintos, gasto e ingreso se reportan en periodos distintos.
- **Envío → almacén (mandar parte de la carga).** Botón **📦 Mandar a almacén** en el detalle del envío (`verEnvio`), disponible en los tres negocios y ausente en cancelados y en despachos. `abrirMandarAlmacen(envioId)` abre el modal: se marcan las variedades y cada una elige **Toda / Solo una parte** con su campo de kg.

  **El principio es que mandar kg a almacén mueve la VENTA, nunca el COSTO.** El costo ya ocurrió cuando se compró o se cosechó, así que se queda entero en el envío: **un solo gasto de flete, un solo gasto de compra y un solo cargo al proveedor**. Eso es lo que pidió el usuario y es la razón de ser del módulo — partir la operación en dos registros dejaba dos renglones de flete contra una sola factura del fletero.

  **Los kg mandados no se guardan en el envío: se derivan de los lotes** que lo apuntan (`origenEnvioId` ↔ columna `alm_lotes.origen_envio_id`, sep-2026). Una sola fuente, así que reeditar el envío por el formulario no los pierde y no hay que conservarlos en `partidasTemp`/`comerPartidasTemp`.

  `envioNetoPartidas(e)` es el corazón: devuelve cada partida con `kgAlm`/`kgNeto`/`totalNeto`. **La usan `envioTotal()`, `sincronizarDeudasEnvio()`, `verEnvio()` y `docLineasVenta()`** (tabla de la cuenta y nota de envío; desde el 18-nov-2026 — antes pintaban la partida completa y la nota de B&M/2026/024 salía por $190,750 contra un cargo de $45,000), para que no puedan contradecirse. Una partida con parte en almacén se pinta solo con su neto, sin peso bruto ni cajas. Como `envioTotal()` es el único punto por donde pasan los 8 lugares que suman ventas, no hay que filtrar pantalla por pantalla.

  La rama `pagar` de `sincronizarDeudasEnvio()` **no se tocó**: sigue usando `kgPagar` completo. Es justo lo que mantiene el cargo único al proveedor.

  El lote nace **sin costo propio** (`precioCompra:0`, `fleteCompra:0`, sin `proveedor`, sin `compraId`) y con `precioEst` = precio de venta de la partida. **Va con `hectareas:0`** aunque conserve el `sector`: las hectáreas ya se contaron en el envío de origen, y con ellas `almHectareasDespacho()` las volvería a sumar al sector y duplicaría el Ton/Ha.

  Tres candados que no hay que quitar:
  - `editarLote()` rechaza los lotes con `origenEnvioId` — guardarlos por ahí llamaría a `sincronizarCompra()` y crearía un gasto y una cuenta por pagar duplicados.
  - `confirmarMandarAlmacen()` **rehace desde cero**: borra los lotes sin despachos de ese envío y recrea con lo elegido, así quitar una variedad devuelve sus kg a la venta. Una variedad con despachos queda intocable (la mercancía ya salió y ya se le cobró a alguien).
  - `delEnvio()` borra los lotes que el envío mandó, y **bloquea el borrado** si alguno ya se despachó.

  `maSetKg()` solo repinta el resumen (`maPintaResumen`), no la lista: repintar por tecla le quitaría el foco al input, la misma trampa de `dgSetKg()`. `envioAlmacenHtml(e)` es el espejo de `envioOrigenHtml(e)` y pinta el desglose en el detalle.

  **Merma de almacén** (nov-2026). Botón **Registrar merma** en el detalle del lote (`verLote`): kg, fecha y motivo, guardados en `lote.mermas` `[{id,kg,fecha,motivo}]` (columna `alm_lotes.mermas` jsonb, cuatro capas cableadas). Es una salida **sin venta**: no crea envío, folio, deuda ni gasto, porque el costo ya está entero en la compra o en el envío de origen y la pérdida se refleja sola en su margen. `almKgMerma()` la suma y `almKgDisponibles()` la resta; si el lote queda en cero se cierra, y quitar una merma (`borrarMermaLote`, dos toques) lo reabre. **`almTieneSalidas(l)` (despachos o merma) sustituyó a `(l.despachos||[]).length` en los candados** —rehacer «Mandar a almacén», borrar el envío de origen, quitar una variedad de una compra—: un lote con merma ya tuvo salidas igual que uno despachado. La trazabilidad compra → venta/almacén → merma se pidió **fuera de la app** (imagen aparte); no meterla a la app sin que se pida.

  **El cancelado se ve en el estado de cuenta** (nov-2026, a pedido, como el Excel del usuario). Como cancelar borra el cargo, `cuentaCancelados(tipo,nombre)` arma desde `envios` un renglón con la forma de `calcContraparte()` (saldo 0, liquidada, sin pagos, `cancelado:true`) y `cuentaConCancelados()` lo mezcla por fecha con los cargos. Sale **solo en "Todos los cargos" y en el estado de cuenta completo** (`docEstadoFifo(…,true)`), en gris con estatus *Cancelado*: lo que salió y un renglón *Cancelación* con `fechaCancelacion`, el motivo y saldo $0. No suma a ningún total. Cliente: por `e.cliente` y su Folio Cliente; proveedor: envíos `esComer` por `e.proveedor` y su folio de compra.

  Cancelar un envío **no toca sus lotes**, igual que no toca el almacén en el resto de los casos: la mercancía guardada sigue siendo real.

- **Frambuesa: registros → nómina → finanzas.** `framFinanzas` guarda en `gastoIds` las referencias a los gastos que generó, para el mismo ciclo de vida que arriba.

  **Prestamo ya no genera gasto** (ago-2026, decisión del usuario). De los cinco descuentos del Registro de Finanzas, cuatro siguen creando su gasto `autoGen` —Intereses, Planta, Inocuidad, Material— y **Prestamo no**. El campo se sigue capturando, se sigue guardando en `descPrestamo` y se sigue restando del pagado; lo único que se quitó es la generación del gasto. Por eso salió del arreglo `descuentos` de `guardarRegistroFinanzasFram()` y no de ningún otro lado.

  Los gastos históricos ya se borraron a mano, así que no hubo migración; aun así, al reguardar un registro viejo se suelta su `gastoIds.prestamo` (y se borra el gasto si todavía existiera), para no dejar un `autoGen` que ya nadie regenera ni limpia. La categoría `Pago Prestamo` sigue en `CATS.fram` para capturarlo a mano cuando toque.

- **Frambuesa: facturación con varios precios por caja** (ago-2026, spec en `docs/superpowers/specs/2026-08-17-facturacion-multiples-precios-frambuesa-design.md`). El paso "2. Facturación" del Registro de Finanzas captura N renglones en vez de un solo par de campos. El registro guarda `facturacion:[{cajas,precio}]` (columna `facturacion` jsonb en `fram_finanzas`) y **`cajas`/`precio` pasaron a ser derivados**: `cajas` = Σ cajas y `precio` = **promedio ponderado, guardado sin redondear**.

  Esa elección es lo que mantiene funcionando, sin tocarlas, las ocho pantallas que calculan el facturado como `(f.cajas||0)*(f.precio||0)`: dashboard financiero, ingresos por mes/ciclo, `rfrComputeSemMetrics()`, tarjeta de Por semana, `rfrRefsHistoricas()`, tarjetas y gráfica de Por ciclo, resumen por negocio/EDR e historial. Suma donde se suma, ponderado donde se pondera. **No redondear `precio` al guardar**: con 206.67 en vez de 206.66666…, `1500 × precio` daría 310,005 en lugar de 310,000 y el total facturado se desviaría en las ocho a la vez.

  El formulario captura en `ffFactTemp`, con `renderFramFactRows()` / `agregarFramFactRow()` / `removeFramFactRow()` y el helper `ffFactTotales()`. Siempre queda al menos un renglón y la `×` solo aparece del segundo en adelante; el sub-resumen con total de cajas y ponderado solo se pinta con dos o más. Los `oninput` mutan `ffFactTemp` y llaman `recalcFramFin()`, que **no repinta la lista** — repintar por tecla le quitaría el foco al input, la misma trampa que `dgSetKg()`.

  Los registros anteriores no traen `facturacion`: `initFramFinForm()` los siembra desde `cajas`/`precio`. **No quitar ese fallback**, o la caja de Facturación abriría vacía para todo lo ya capturado y guardar lo borraría. En el Historial, un registro con dos o más renglones pinta una etiqueta por precio; con uno o ninguno conserva las etiquetas de siempre.

- **Envíos cancelados** (ago-2026, spec en `docs/superpowers/specs/2026-08-11-envios-cancelados-design.md`). El envío lleva `cancelado` / `motivoCancelacion` / `fechaCancelacion` (persistencia dual completa). Un envío cancelado **no se borra**: conserva sus dos folios y, sobre todo, **mantiene el consecutivo reservado** — `getNextNumEnvio()` saca el siguiente número escaneando los envíos existentes, así que borrarlo haría que otro envío heredara ese folio.

  **`envioTotal(e)` devuelve `0` si `e.cancelado`.** Ese `return` temprano es el único punto de corte: los ocho lugares donde se suman ventas (reportes, EDR, resumen por negocio, ingresos por mes/ciclo) pasan todos por ahí, así que no hay que filtrar cancelados pantalla por pantalla. Si algún día se suma `e.total` directo en vez de `envioTotal(e)`, ese lugar contará los cancelados.

  `abrirCancelarEnvio()` / `confirmarCancelarEnvio()` / `reactivarEnvio()`. Al cancelar: las **deudas siempre se borran** (nadie cobra ni paga un envío cancelado, no se pregunta), y de los gastos `autoGen` se elige uno por uno cuáles borrar — hay casos reales donde el flete de compra sí se pagó aunque la venta se cancelara. Los gastos conservados **pierden `autoGen`** para que una reedición del envío no los regenere encima. **Cancelar no toca el almacén**: la ruta real es almacén → venta → cancelación, o sea que la mercancía ya salió y los kg siguen descontados del lote.

  **`gastosAutoGenDeEnvio(e)` no depende solo de `e.gastoCosechaIds`.** Ese campo ya se persiste (columna `gasto_cosecha_ids`, ago-2026), pero los envíos guardados antes de esa migración no lo traen, así que la función lo usa como fuente adicional y además identifica por criterios propios: `desc` exacto en comercializadora y en el flete único (el `num` los hace únicos), y en jal/nay `desc` + `fechaVal` + `proveedor`/cliente, porque ahí el `desc` (`'Cosecha Camote Jalisco Sector 1'`) se repite entre envíos. Mantener las dos vías: la heurística cubre el histórico.

## Trampas conocidas (no son bugs a "arreglar" sin avisar)

Hay **definiciones duplicadas**; por hoisting gana siempre la última:

- `fmt()` en 3182 y **12442** — gana la de 12442 (`parseFloat(n)||0`, tolera basura; la primera hace `Number(n)` y da `$NaN`).
- `updateClientesDatalist()` en 12058 y **12338** — gana la de 12338, que **está vacía**. Las llamadas a esa función no hacen nada. Si necesitas ese comportamiento, el código real está en 12058.
- `VARIEDADES` en 8793 y 12117 — mismo contenido, inofensivo por ahora, pero editar solo uno no surte efecto.
- `confirmarNuevoCliente()` — ya existía uno (línea ~12385, alta rápida de cliente/comercializadora en Ventas). Al agregar el catálogo de Clientes de Deudas (ago-2026) se necesitaba una función con el mismo propósito, y **se nombró distinto a propósito** (`confirmarNuevoClienteCatalogo()` / `abrirNuevoClienteCatalogo()`) para no chocar. Si algún día se renombra cualquiera de las dos, verificar que no vuelvan a coincidir.

Antes de modificar cualquier función, `grep` por `function nombre(` para confirmar que no exista otra definición más abajo.

## Supabase

URL y clave publicable están en duro al inicio del script (líneas ~1911-1912). La clave es *publishable*, no secreta — la seguridad real depende de las políticas RLS del proyecto, no de ocultarla. El repo es público, así que ese archivo es visible para cualquiera: **RLS es la única defensa real de los datos.**

Tablas: `gastos`, `ingresos`, `categorias_ingresos`, `envios`, `alm_lotes`, `fram_registros`, `fram_finanzas`, `fram_cosechas`, `maiz_registros`, `intermediarios`, `receptores_factura`, `choferes`, `deudas`, `pagos_deuda`, `contrapartes`, `clientes`, `proveedores`, `proveedores_comer`, `clientes_comer`, `deudores`, `acreedores`, `bancos`, `bancos_saldos`, `programados`, `trabajadores`, `categorias`.

`bancos_saldos` y `programados` se crearon en sep-2026 con el rediseño de Deudas, ya con RLS y la misma política `for all to authenticated` de las otras.

`alm_lotes.origen_envio_id` se agregó en sep-2026 para «Mandar a almacén» (ver ese acoplamiento). Es el envío del que salió el lote; vacío en los lotes de compra normales.

`envios.folio_compra` y `alm_lotes.folio_compra` (text, default `''`) se agregaron en sep-2026 para el folio de compra (ver "Folio de compra").

Si una tabla regresa vacía teniendo datos, casi siempre es RLS — el código ya avisa esto por consola para `fram_registros`.

### Login y RLS (sep-2026)

Spec en `docs/superpowers/specs/2026-09-01-login-y-rls-design.md`. Hasta el 1-sep-2026 las **24** tablas estaban abiertas a cualquiera con la clave publishable — 19 sin RLS y 5 con RLS activo pero una política `FOR ALL TO public USING (true)`, que el advisor no marcaba porque técnicamente "tienen RLS". Ya no.

**Una cuenta compartida, correo + contraseña**, dada de alta a mano en el panel; el registro público está **cerrado** (sin eso, cualquiera se registraría y quedaría `authenticated`). No hay roles: la regla es la misma en las 24 tablas —

```sql
create policy "sesion_total_<tabla>" on public.<tabla>
  for all to authenticated using (true) with check (true);
```

**La compuerta de sesión en el arranque no es opcional.** Cuando RLS niega un `SELECT`, PostgREST responde **200 con arreglo vacío, no un error**. Sin sesión, `sb.from('gastos').select(...)` pasaría el chequeo de conexión (`sbOnline=true`), dispararía `cargarDesdeSB()`, y ésta **pisaría las claves `cc_*` de localStorage con vacío**: la app se vería sin datos y encima borraría su caché, sin un solo mensaje de error. Por eso `initSupabase()` consulta `sb.auth.getSession()` y solo llama `conectarYCargar()` si hay sesión. **No quitar ese candado.**

Funciones nuevas, todas globales: `iniciarSesion()`, `cerrarSesion()`, `entrarALaApp()`, `conectarYCargar()`, `mostrarLogin()`, `ocultarLogin()`, `loginError()`, `pintaBotonSalir()`. `#login-screen` arranca **visible** en el markup y se esconde al confirmar sesión, para que no se alcance a ver la app antes de validar.

Un `alter table ... disable row level security` revierte una tabla al instante si algo se rompe.

**Consecuencia para el candado de previsualización:** solo envuelve `sb.from`, no `sb.auth`, así que el login funciona normal en el preview local.

Verificado el 1-sep-2026: lectura anónima con la clave publishable devuelve **0 filas en las 24 tablas** (antes: 1,369 gastos y 162 deudas); escrituras anónimas responden 401, o 204 con **cero filas afectadas** (un `DELETE` no encuentra nada que borrar porque las filas le son invisibles — no es un hueco). Advisor de seguridad sin hallazgos de RLS.

## Flujo de trabajo

**Claude publica los cambios; el usuario no sube archivos a mano.** Se suben **directo a `main`** y el usuario los revisa **en la página en vivo** (regla del 8-sep-2026, que retira el paso de previsualización local que hubo entre el 1 y el 8 de sep). El ciclo de cada cambio es:

1. Editar `index.html` en este clon local.
2. `git add` + commit descriptivo + `git push origin main` — GitHub Pages despliega solo.
3. Decirle en una o dos líneas dónde mirar en la app en vivo. El usuario prefiere ver el resultado a que se lo expliquen.
4. Iterar según lo que pida, con el mismo ciclo.

**No levantar el preview local ni pedirle aprobación antes de subir**: le resulta un paso de más. Si rechaza el cambio, se revierte con otro commit. La tarea no termina hasta que está en `main` remoto: no dejar commits locales sin pushear.

El candado de previsualización y el `.claude/launch.json` siguen existiendo (ver "Desplegar y probar") por si hace falta revisar la consola o probar algo local, pero ya no son parte del flujo normal.

### Recomendar el modelo antes de empezar

El usuario tiene **plan mensual**: no paga por token, pero sí consume cuota, y no quiere gastar cuota de un modelo pesado en tareas simples. Claude **no puede cambiar el modelo de la sesión** — eso lo hace el usuario en el selector de la app.

Por eso: **al inicio de cada tarea, antes de tocar código, decir en una línea qué nivel de modelo conviene.** Si es más bajo que el actual, el usuario decide si baja antes de que arranque el trabajo. Nada de recomendar a media tarea.

| Nivel | Cuándo | Ejemplos en esta app |
|---|---|---|
| **Haiku 4.5** | Cambio localizado, sin lógica: texto, color, emoji, agregar un elemento a un arreglo existente | Renombrar una categoría, sumar una variedad a `VARIEDADES`, corregir una etiqueta, ajustar un `var(--color)` |
| **Sonnet 5** | Cambio autocontenido en una función o pantalla, siguiendo un patrón que ya existe | Agregar un campo a un formulario que ya guarda bien, un filtro más en Historial, una columna a una tabla, reestilizar una tarjeta |
| **Opus 5** | Cualquier cosa que cruce módulos o toque invariantes | La regla de los cuatro lugares (persistencia dual), acoplamientos envío→gastos/deudas, almacén→envíos, frambuesa→nómina→finanzas, lógica de ciclos, gráficas de Chart.js, o cualquier cambio que exija leer partes grandes del archivo para no romper algo |

Ante la duda entre dos niveles, recomendar el más alto: repetir el trabajo por un modelo corto gasta más cuota que haberlo hecho bien la primera vez.

### Cuidar el consumo de contexto

`index.html` pesa 624 KB. **Leerlo completo son ~150-200 mil tokens** — más que decenas de tareas normales juntas, en cualquier modelo. Es el mayor consumidor de cuota del proyecto, muy por encima del nivel del modelo.

- **Nunca leer el archivo entero.** Ubicar con `grep` y leer solo la ventana de líneas relevante.
- **Editar quirúrgicamente**, no reescribir bloques grandes.
- **No lanzar subagentes aquí.** Arrancan en frío y tienen que releer el archivo para entender el contexto: se paga la lectura otra vez a cambio de un modelo más barato. Es falsa economía salvo que el usuario lo pida.

### Mantener este archivo al día

**Después de cualquier cambio importante al código, actualizar `CLAUDE.md` en el mismo commit.** "Importante" significa cualquier cosa que vuelva obsoleto algo escrito aquí:

- Se agrega, quita o renombra un negocio, ciclo, categoría o pantalla.
- Cambia el esquema de una tabla de Supabase, o se agrega/quita una tabla o clave de localStorage.
- Cambia una convención (helpers de Chart.js, patrón de render, manejo de ciclos).
- Se resuelve una de las "trampas conocidas" — hay que borrarla de esa lista.
- Se agrega un acoplamiento nuevo entre módulos.
- Se mueven mucho las líneas: los números de línea citados aquí dejan de servir.

Un arreglo puntual que no altere nada de lo documentado no requiere tocar este archivo.

## Git

Todo el proyecto es un archivo de 10,700 líneas, así que un diff que mezcla varios cambios es ilegible. Hacer **commits chicos y descriptivos**, uno por cambio lógico.

`main` es producción y sale en vivo al instante. Pushear solo cuando el cambio esté probado.

`core.autocrlf=true` en este equipo: el archivo en disco usa CRLF y git lo normaliza a LF al commitear. Es transparente — si `git status` marca `index.html` como modificado sin que hayas tocado nada, es señal de otra cosa, no de finales de línea.

## Inicio de sesión: ojo

**Ojo para ver la contraseña** (27-nov-2026, pedido del usuario, igual en las 4 apps): en el inicio de sesión, un botón con un ojo a la derecha del campo muestra u oculta lo escrito; al dar Entrar se vuelve a tapar. Es un bloque `<style>` + `<script>` al final de `index.html` ("Ojo para ver la contraseña") que envuelve cualquier `input[type=password]` en `.ojo-caja` y le pone `.ojo-btn`; si se cambia, cambiarlo igual en las 4 apps.
