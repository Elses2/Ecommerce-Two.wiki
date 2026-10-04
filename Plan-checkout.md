# Plan de ejecución: Checkout (síncrono, `better-sqlite3`)

> **Para el agente que implementa.** Leé este documento completo antes de tocar código.
> **Fuente de verdad del proyecto:** `spectsEccomerce/SPEC.md` (citar como `(spec §X.Y)` en JSDoc).
> **Reemplaza** al plan anterior `CHECKOUT-PLAN.md` generado por Copilot, que tenía errores de diseño (ver "Decisiones").
> **Rama sugerida:** `feat/checkout` desde `dev`. **Un PR**, commits por fase.

---

## 0. Objetivo

Reemplazar el placeholder de `/checkout` (spec §6.5) por un checkout real:

1. Mostrar formulario de envío + resumen del carrito.
2. Validar datos en backend (frontend es solo comodidad).
3. Crear la orden **de forma atómica**: orden + ítems + descuento de stock, todo o nada.
4. Vaciar el carrito solo si la orden se creó.
5. Mostrar página de confirmación.

**Fuera de alcance (NO implementar):** login/registro/JWT, `user.service`, `user.controller`, rutas de auth (solo se crea el `user.repository.ts` mínimo de D5), pasarela de pagos, emails, WebSockets, panel de admin, historial de compras, tablas nuevas.

---

## 1. Decisiones ya tomadas (no re-discutir)

| #   | Decisión                                                                                                                                                                                                                                                                                                                                                      | Por qué                                                                                                                                                                                                                                                                                                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | **Se queda `better-sqlite3` síncrono.** No migrar a `sqlite3`/async.                                                                                                                                                                                                                                                                                          | Las consultas a SQLite local tardan micro/milisegundos. Con código síncrono, Node no puede intercalar otro request en medio de una función, así que no hay race conditions *dentro* del proceso. Pasar a async las **introduce** (cada `await` permite que otro request se meta en medio de una transacción). |
| D2  | **La seguridad ante concurrencia sale de la DB**, no de async: transacción real + `UPDATE` atómico de stock.                                                                                                                                                                                                                                                  | Funciona aunque algún día corran 2 procesos sobre la misma DB.                                                                                                                                                                                                                                                |
| D3  | **Nunca leer stock, comparar en JS y escribir `stock - n`.** Usar `UPDATE ... SET stock = stock - ? WHERE id = ? AND stock >= ?` y verificar `changes`.                                                                                                                                                                                                       | Es el patrón read-then-write el que causa la sobreventa.                                                                                                                                                                                                                                                      |
| D4  | **Precios siempre desde la DB, leídos dentro de la transacción.** Nunca del body ni de la sesión.                                                                                                                                                                                                                                                             | Spec §1.3 y §6.4.                                                                                                                                                                                                                                                                                             |
| D5  | **Usuario "guest" temporal**, creado por `ensureGuestUser()` en un `user.repository.ts` **mínimo**. `orders.user_id` es `NOT NULL` con FK a `users`; el `userId = 1` hardcodeado de Copilot rompe si `users` está vacía. **No** se crea `user.service`, `user.controller` ni rutas de auth: el login/registro/JWT es una implementación posterior y separada. | Es un parche para cumplir la FK, no el diseño de usuarios. Cuando exista auth real, `placeOrder` recibirá el id del usuario autenticado y `ensureGuestUser` se elimina. Las decisiones y el plan de reemplazo quedan documentados en `spectsEccomerce/contexto-usuarios-auth.md` (ver Fase 7).                |
| D10 | **No se crea ninguna tabla nueva.** `orders` (compra + usuario) y `order_items` (productos comprados) ya existen (spec §1.1); solo se les agregan columnas.                                                                                                                                                                                                   | Evita duplicar el modelo de datos.                                                                                                                                                                                                                                                                            |
| D6  | **Idempotencia con `checkout_token` único** (columna `UNIQUE` en `orders`), generado al renderizar el form.                                                                                                                                                                                                                                                   | Evita órdenes duplicadas por doble clic/reenvío, y la garantía la da la DB (un token en sesión no alcanza por posibles requests simultáneos).                                                                                                                                                                 |
| D7  | **La confirmación se accede por token**, no por `orders.id` secuencial.                                                                                                                                                                                                                                                                                       | Sin login, `/order-confirmation/1,2,3…` permitiría ver datos personales de cualquier orden.                                                                                                                                                                                                                   |
| D8  | **Stock se descuenta al crear la orden** (estado `pending`).                                                                                                                                                                                                                                                                                                  | Reserva el stock. Cuando haya pagos, si el pago falla se devuelve (fase futura, §12).                                                                                                                                                                                                                         |
| D9  | **No se piden ni guardan datos de tarjeta.** `payment_method` es solo una preferencia declarada.                                                                                                                                                                                                                                                              | No hay pasarela; guardar tarjetas sería un problema de seguridad grave.                                                                                                                                                                                                                                       |

---

## 2. Reglas inquebrantables (spec §0 y §9)

- **Controller** orquesta; sin SQL ni lógica de negocio.
- **Service** no conoce Express ni SQL.
- **Repository** es el único que toca `db`. **La transacción vive en el repository.**
- **Model** = interfaces. **DTO** = forma de lo que entra/sale del endpoint.
- Rutas "No es AJAX" → `res.render` / `res.redirect`. **No** crear rutas bajo `routes/api` para el checkout.
- Seguir el estilo de módulos/exports de los repositories y services existentes (mirar `product.repository.ts` y `cart.service.ts` antes de escribir).
- JSDoc en todo (`@fileoverview`, `@param`, `@returns`, `(spec §X.Y)`) — spec §18.
- Variables EJS con `<%= %>` (escapado), nunca `<%- %>` con datos del usuario.
- Mobile-first con Tailwind; reutilizar clases `.btn-primary`, `.btn-secondary`.
- `npx tsc --noEmit` debe pasar al cerrar **cada fase**.

---

## 3. Fase 0 — Lectura previa (sin cambios de código)

Leer y resumir en 5–10 líneas lo que se encuentre, antes de empezar:

- `src/config/database.ts` (cómo se define la ruta de la DB, cómo funciona `bootstrapSchema`).
- `src/config/env.ts`.
- `src/repositories/product.repository.ts` (nombres existentes: `findById`, etc.).
- `src/services/cart.service.ts` (cómo recibe la sesión: `addItem`, `clear`, `getCartWithDetails`).
- `src/controllers/pages/pages.controller.ts` (`getCheckoutPlaceholder`) y `src/routes/pages.routes.ts`.
- `src/models/order.ts`, `src/models/orderItem.ts`, `src/dtos/cart.dto.ts` (estilo de DTOs).
- `src/views/templates/pages/register.ejs`, `atoms/input.ejs`, `public/js/register-validation.js` (para replicar el patrón).
- `scripts/seed.ts` y cómo se ejecuta (`package.json`).
- Dónde está tipada la sesión (`req.session.cart`) — declaración de `express-session`.

**Frenar y preguntar** si algo de lo anterior no coincide con SPEC §14.

---

## 4. Fase 1 — Esquema, modelos y DTOs

### 1.1 Migración aditiva en `bootstrapSchema`

El bootstrap usa `CREATE TABLE IF NOT EXISTS`, que **no modifica tablas ya existentes** (la `dev.db` actual tiene `orders` con solo `id, user_id, created_at`). Hay que agregar columnas con `ALTER TABLE` **de forma idempotente**:

- Crear helper `addColumnIfMissing(table, column, ddl)` que consulte `PRAGMA table_info(<table>)` y ejecute `ALTER TABLE ... ADD COLUMN` solo si falta.
- Columnas nuevas en `orders` (todas nullable o con `DEFAULT`, porque `ADD COLUMN NOT NULL` exige default):

| Columna                | Tipo                              | Notas                                                                   |
| ---------------------- | --------------------------------- | ----------------------------------------------------------------------- |
| `status`               | `TEXT NOT NULL DEFAULT 'pending'` | valores válidos en TS: `'pending' \| 'paid' \| 'failed' \| 'cancelled'` |
| `total`                | `REAL NOT NULL DEFAULT 0`         |                                                                         |
| `checkout_token`       | `TEXT`                            | + índice único (ver abajo)                                              |
| `shipping_name`        | `TEXT`                            | nombre + apellido                                                       |
| `shipping_email`       | `TEXT`                            |                                                                         |
| `shipping_phone`       | `TEXT`                            |                                                                         |
| `shipping_address`     | `TEXT`                            |                                                                         |
| `shipping_city`        | `TEXT`                            |                                                                         |
| `shipping_postal_code` | `TEXT`                            |                                                                         |
| `shipping_country`     | `TEXT`                            |                                                                         |
| `payment_method`       | `TEXT`                            |                                                                         |

- Índice: `CREATE UNIQUE INDEX IF NOT EXISTS idx_orders_checkout_token ON orders(checkout_token);` (SQLite permite múltiples `NULL` en un índice único).
- Actualizar también el `CREATE TABLE` de `orders` para instalaciones nuevas, de modo que ambos caminos den el mismo esquema final.

### 1.2 `DB_PATH` configurable

Los tests de la Fase 6 no deben tocar `dev.db`. Si `database.ts` tiene la ruta hardcodeada, permitir `process.env.DB_PATH` con **default idéntico al actual**. Documentar en spec §16 y `.env.example` (comentado).

### 1.3 Modelos y DTOs

- `src/models/order.ts`: agregar los campos nuevos + tipo `OrderStatus`.
- `src/dtos/checkout.dto.ts`:
  - `CheckoutRequestDto`: `firstName, lastName, email, phone, address, city, postalCode, country, paymentMethod, checkoutToken`.
  - `PaymentMethod = 'transfer' | 'cash_on_delivery' | 'card'` (sin datos de tarjeta; D9).
  - `CheckoutResultDto` (unión discriminada): `{ ok: true, orderToken, orderId, total }` | `{ ok: false, errors: string[] }`.

**Criterio de aceptación:** al arrancar dos veces el server sobre una `dev.db` vieja, no hay errores y `PRAGMA table_info(orders)` muestra todas las columnas una sola vez.

---

## 5. Fase 2 — Repositories

### 2.1 `product.repository.ts` — descuento atómico

Agregar `decrementStockIfAvailable(productId, quantity): boolean`:

```ts
const result = db
  .prepare("UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?")
  .run(quantity, productId, quantity);
return result.changes === 1;
```

Una sola sentencia: la comprobación y la resta son indivisibles. **No** usar `findById` + `updateStock` para esto.

### 2.2 `user.repository.ts` (nuevo)

- `ensureGuestUser(): number` — busca por email `guest@local`; si no existe lo inserta con un `password_hash` inutilizable (p. ej. `"!"`) y devuelve el id. Es idempotente.
- **Es la única función de este archivo.** No agregar `findByEmail`, `create`, etc.: eso pertenece a la futura implementación de auth. Marcar el archivo con un JSDoc `@deprecated Temporal: se elimina al implementar auth (ver spectsEccomerce/contexto-usuarios-auth.md)`.
- **No** crear `user.service.ts`: `checkout.service` llama directo a `ensureGuestUser()` desde el repository, y esa llamada es la que desaparecerá después.

### 2.3 `order.repository.ts` (nuevo) — **la pieza central**

- `placeOrder(input): PlacedOrder` implementado con `db.transaction(...)` y ejecutado con **`.immediate()`** (toma el lock de escritura al inicio; evita `SQLITE_BUSY` por upgrade de lectura→escritura si hay más de un proceso).
- Dentro de la transacción, en este orden:
  1. `INSERT` en `orders` con `status='pending'`, `total=0`, datos de envío y `checkout_token`. *(Si el token ya existe, el `UNIQUE` lanza error y la transacción se revierte sola: nada se descontó.)*
  2. Por cada línea del carrito:
     - leer el producto **dentro** de la transacción (precio real). Si no existe → `ProductNotFoundError`.
     - `decrementStockIfAvailable(...)`. Si devuelve `false` → lanzar `OutOfStockError(productName)`.
     - `INSERT` en `order_items` con `unit_price` = precio leído (congelado, spec §1.1).
     - acumular total.
  3. `UPDATE orders SET total = ?` (redondeado a 2 decimales: `Math.round(total * 100) / 100`).
  4. devolver `{ orderId, total }`.
- Si algo lanza, `better-sqlite3` hace **ROLLBACK automático** y re-lanza. **No** escribir `BEGIN/COMMIT/ROLLBACK` a mano.
- Además: `findByCheckoutToken(token)` y `findItemsByOrderId(orderId)` (con nombre de producto vía JOIN, para la confirmación).
- Errores tipados (`OutOfStockError`, `ProductNotFoundError`) en `src/utils/errors.ts` o donde encaje con el estilo del repo.

> ⚠️ Un `await` jamás va dentro de `db.transaction`. La función debe ser 100 % síncrona.

**Criterio de aceptación:** compila; ningún `BEGIN/COMMIT` manual en el código; `placeOrder` es la única función que escribe en `orders`/`order_items`.

---

## 6. Fase 3 — Service

`src/services/checkout.service.ts` (sin Express, sin SQL):

- `validateCheckoutInput(dto): string[]` — devuelve lista de errores en español:
  - nombre, apellido, dirección, ciudad, CP, país: no vacíos tras `trim()`, con largo máximo razonable (p. ej. 100–200).
  - email: formato válido.
  - teléfono: entre 7 y 15 dígitos (ignorando espacios, `+`, `-`, paréntesis).
  - `paymentMethod`: debe pertenecer a la lista permitida.
  - `checkoutToken`: formato `^[a-f0-9]{32}$`.
- `createOrder(cartLines, dto): CheckoutResultDto`:
  1. Validar → si hay errores, `{ ok: false, errors }`.
  2. Si `cartLines` está vacío → error "El carrito está vacío".
  3. `ensureGuestUser()` → `userId`.
  4. Llamar `orderRepository.placeOrder(...)` dentro de `try/catch`:
     - `OutOfStockError` → `{ ok: false, errors: ["«X» ya no tiene stock suficiente"] }`.
     - `ProductNotFoundError` → error amigable.
     - **violación `UNIQUE` de `checkout_token`** (`err.code === 'SQLITE_CONSTRAINT_UNIQUE'`) → es un reenvío: buscar la orden por token y devolver `{ ok: true, ... }` con la orden existente (**idempotente**, no se duplica nada).
     - cualquier otro error → **re-lanzar** (lo captura el error handler → 500, spec §6.2).
- `getOrderForConfirmation(token)`: orden + ítems, o `null`.
- `generateCheckoutToken()`: `crypto.randomBytes(16).toString("hex")`.

Las líneas del carrito que llegan al service son solo `{ productId, quantity }` (nunca precios del cliente).

**Criterio de aceptación:** el service no importa `express` ni `better-sqlite3`.

---

## 7. Fase 4 — Controller y rutas

### 4.1 `src/controllers/pages/checkout.controller.ts` (nuevo)

Tres handlers, todos finos:

| Handler            | Ruta                                | Comportamiento                                                                                                                                                                                                                                                                                                                                                        |
| ------------------ | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `showCheckout`     | `GET /checkout`                     | Carga carrito (`cartService.getCartWithDetails`). Si está vacío → `redirect('/cart')`. Genera `checkoutToken` y renderiza `templates/pages/checkout` con `cart`, `checkoutToken`, `values: {}`, `errors: []`.                                                                                                                                                         |
| `submitCheckout`   | `POST /checkout`                    | Arma el DTO desde `req.body` (solo campos esperados; ignorar el resto). Toma las líneas **de la sesión**, no del body. Llama `checkoutService.createOrder`. Si `!ok` → status **400**, re-renderiza el form con `errors`, `values` y el **mismo** token; el carrito queda intacto. Si `ok` → `cartService.clear(...)` y `redirect('/checkout/confirmation/<token>')`. |
| `showConfirmation` | `GET /checkout/confirmation/:token` | Valida formato del token (`^[a-f0-9]{32}$`, si no → 404). Busca la orden; si no existe → 404. Renderiza `templates/pages/order-confirmation`.                                                                                                                                                                                                                         |

- Eliminar `getCheckoutPlaceholder` de `pages.controller.ts` y su ruta.
- Agregar `express.urlencoded` si todavía no está montado (verificar `app.ts`).
- Bloques `@swagger` para los 3 handlers, **separados** de los `@param` (spec §10). **Agregar** `src/controllers/pages/checkout.controller.ts` a `apis` en `src/config/swagger.ts`, o no aparecerán en `/api-docs`.

### 4.2 `src/routes/pages.routes.ts`

```ts
router.get("/checkout", checkoutController.showCheckout);
router.post("/checkout", checkoutController.submitCheckout);
router.get("/checkout/confirmation/:token", checkoutController.showConfirmation);
```

> **Por qué en `pages.routes.ts` y no en `routes/api`:** el controller es un archivo propio, pero sus rutas se registran en el router de páginas existente. Spec §0: `routes/api/*` es solo para AJAX real (carrito); todo lo que hace `res.render`/`res.redirect` va por `controllers/pages` + `pages.routes.ts`. No crear un router nuevo.

> Nota: el spec §9 pide `normalizeId` para IDs numéricos en URL. Acá el parámetro es un token hexadecimal, no un id; se valida con regex en el controller. Documentarlo en la spec (Fase 7).

**Criterio de aceptación:** `GET /checkout` con carrito vacío redirige a `/cart`; `POST /checkout` válido crea la orden y redirige; reenviar el mismo POST no crea una segunda orden.

---

## 8. Fase 5 — Vistas y JS

### 5.1 `templates/pages/checkout.ejs` (reemplaza el placeholder)

- Layout: resumen del carrito (nombre, cantidad, subtotal, total) + formulario. Mobile-first, una columna; dos columnas en `md:`.
- Campos con `name` exactos: `firstName, lastName, email, phone, address, city, postalCode, country, paymentMethod` + `<input type="hidden" name="checkoutToken" value="<%= checkoutToken %>">`.
- Reutilizar `atoms/input.ejs` si su interfaz lo permite (spec §3); si no encaja, inputs inline — no crear atoms nuevos que se usen una sola vez (spec §9).
- Bloque de errores del servidor (lista) arriba del form; conservar valores ingresados con `values`.
- Botón submit `.btn-primary` con `data-checkout-submit`; link "← Volver al carrito" a `/cart`.
- `<form data-checkout-form method="POST" action="/checkout" novalidate>`.

### 5.2 `templates/pages/order-confirmation.ejs`

- Mensaje de éxito, número de orden, lista de ítems (nombre, cantidad, precio unitario congelado, subtotal), total, datos de envío, estado, botón "Volver al inicio".

### 5.3 `public/js/checkout-validation.js`

- Mismo patrón que `register-validation.js`: mensajes por campo, sin dependencias.
- **Obligatorio:** al hacer submit válido, deshabilitar el botón (`disabled` + texto "Procesando…") para evitar doble clic. (La garantía real es el token único de D6; esto es UX.)
- Importarlo con `defer` solo en `pages/checkout.ejs`.

### 5.4 Estilos

- Solo clases utilitarias de Tailwind + las existentes en `src/styles.css`. Si hace falta algo nuevo, definirlo ahí.

**Criterio de aceptación:** funciona en viewport mobile (360 px) y desktop; los errores del servidor no pierden lo que el usuario escribió.

---

## 9. Fase 6 — Tests de concurrencia e integridad

Crear `scripts/test-checkout.ts` + script npm `test:checkout` (usar el mismo runner que `npm run seed`). **Debe usar una DB temporal** vía `DB_PATH` (borrarla al final) y salir con código ≠ 0 si algo falla.

| #   | Caso                                                                                                                                                        | Esperado                                                                                          |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| T1  | Producto con stock 1; dos `createOrder` seguidos con la misma línea y **tokens distintos**                                                                  | 1 éxito, 1 error de stock; `stock = 0`; exactamente 1 orden                                       |
| T2  | Carrito con 2 productos; el segundo sin stock suficiente                                                                                                    | error; el stock del primero **no cambió**; no existe fila en `orders` ni `order_items` (rollback) |
| T3  | Mismo `checkoutToken` dos veces                                                                                                                             | ambos devuelven `ok`, misma orden; stock descontado **una sola vez**; 1 fila en `orders`          |
| T4  | Cambiar `products.price` después de comprar                                                                                                                 | `order_items.unit_price` no cambia                                                                |
| T5  | **Multi-proceso:** lanzar N (p. ej. 5) procesos hijos (`child_process`) que intentan comprar al mismo tiempo la última unidad contra el mismo archivo de DB | exactamente 1 éxito; `stock = 0`; nunca negativo; ningún `SQLITE_BUSY` sin manejar                |
| T6  | Validación: email inválido, teléfono corto, método de pago no permitido, token malformado                                                                   | `ok: false` con mensajes específicos                                                              |

> Por qué T5 es el importante: dentro de un solo proceso síncrono la carrera no puede ocurrir, así que T1 por sí solo no demuestra nada sobre concurrencia. T5 usa procesos reales y valida que la protección está en la DB.

**Criterio de aceptación:** `npm run test:checkout` pasa en verde y deja la `dev.db` intacta.

---

## 10. Fase 7 — Documentación y cierre

- `SPEC.md` (spec §"Cómo mantener este documento"):
  - §1.1: nuevo esquema de `orders` + índice.
  - §6.5: marcar `> ⚠️ Reemplazado:` y apuntar a **§19**.
  - §4.6: quitar "Checkout" de "Páginas sin mockup".
  - §5: agregar `data-checkout-form` y `data-checkout-submit`.
  - §10: reflejar el nuevo controller en Swagger.
  - §14: agregar los archivos nuevos.
  - §16: `DB_PATH` (si se agregó).
  - **Nueva §19 "Checkout"**: decisiones D1–D9, flujo, transacción atómica, idempotencia por token, limitaciones y por qué no es async.
  - Tabla de historial: fila con fecha, PR y resumen.
- **Crear `spectsEccomerce/contexto-usuarios-auth.md`** (documento de traspaso para la próxima implementación: JWT + login + registro). Es un `.md` de contexto/histórico, como los demás de esa carpeta (`resultado-primer-sprint.md`, etc.): no se edita después. Escribirlo **al final**, con los nombres reales de archivos y funciones tal como quedaron implementados, en español, con estas secciones:
  1. **Por qué existe este documento** — el checkout se implementó antes que el login; acá se registra lo que quedó provisorio.
  2. **Estado de usuarios al terminar el checkout** — qué existe (`users` con `name, email, password_hash`, spec §1.1; vistas de login/register sin backend, spec §4.4/§4.5; `routes/api/auth.routes.ts` scaffold sin backend, spec §14) y qué no existe (service, controller, hashing, JWT).
  3. **El parche del usuario guest** — qué hace `ensureGuestUser()`, en qué archivo vive, por qué se creó (FK `NOT NULL` de `orders.user_id`), que está marcado `@deprecated` y que **todas las órdenes creadas hasta ahora pertenecen a `guest@local`**.
  4. **Qué hay que cambiar al implementar auth** (checklist accionable): reemplazar `ensureGuestUser()` por el id del usuario autenticado en `checkout.service`/`placeOrder`; proteger `/checkout` con middleware de auth (o decidir explícitamente que se permite compra como invitado y entonces hacer `orders.user_id` nullable con migración); eliminar `user.repository.ts` temporal o ampliarlo; decidir qué hacer con las órdenes de `guest@local`; actualizar spec §19 y el JSDoc.
  5. **Cómo se accede hoy a una orden** — por `checkout_token` (D7), sin login. Con auth, evaluar si se agrega vista "Mis compras" por `user_id` (existe `molecules/product-row.ejs` sin uso para eso, spec §3) y si se mantiene o no el acceso por token.
  6. **Sesión y JWT: tensión a resolver** — hoy `express-session` se usa **solo para el carrito** y no para auth (spec §6.4). Al introducir JWT hay que decidir: dónde se guarda el token (cookie `httpOnly` vs header), cómo convive con la sesión del carrito, y qué pasa con el carrito de un invitado al loguearse (fusionar o descartar). **No está decidido**; dejarlo como pregunta abierta, no inventar una respuesta.
  7. **Qué NO se hizo a propósito** — sin CSRF, sin recuperación de contraseña, sin roles, sin verificación de email.
  8. **Preguntas abiertas** — lista corta de decisiones pendientes para quien implemente auth.
  - Debe incluir además un enlace cruzado: `SPEC.md` §19 menciona este documento, y este documento cita `(spec §X.Y)` donde corresponda.
- Agregar fila en el historial de `SPEC.md` que referencie `contexto-usuarios-auth.md` como detalle histórico.
- Actualizar `.env.example` si corresponde.
- `npm run build:docs` y commitear `docs/` (spec §17).
- Checklist final spec §9, en particular: ningún controller con SQL, `req.session.cart` intacto, `npx tsc --noEmit` limpio.

---

## 11. Archivos

**Nuevos**

```
src/controllers/pages/checkout.controller.ts
src/services/checkout.service.ts
src/repositories/order.repository.ts
src/repositories/user.repository.ts
src/dtos/checkout.dto.ts
src/utils/errors.ts                      (o equivalente)
src/views/templates/pages/order-confirmation.ejs
public/js/checkout-validation.js
scripts/test-checkout.ts
spectsEccomerce/contexto-usuarios-auth.md   (doc de traspaso para la futura implementación de auth, ver Fase 7)
```

**Modificados**

```
src/config/database.ts          (migración aditiva, DB_PATH)
src/config/env.ts / swagger.ts  (según corresponda)
src/repositories/product.repository.ts   (+ decrementStockIfAvailable)
src/models/order.ts
src/controllers/pages/pages.controller.ts  (- placeholder)
src/routes/pages.routes.ts
src/views/templates/pages/checkout.ejs
package.json                    (+ test:checkout)
spectsEccomerce/SPEC.md, .env.example, docs/
```

---

## 12. Fase futura (NO implementar ahora): pagos

Cuando se integre una pasarela (Mercado Pago, Stripe…), **ahí sí** aparece la asincronía real, sin cambiar de driver:

1. Transacción corta y síncrona: crear orden `pending` + reservar stock (lo que ya existe).
2. **Fuera de la transacción**, con `await`: llamar a la pasarela.
3. Con el resultado: `UPDATE orders SET status = 'paid'` o `'failed'` (y, si falló, **devolver el stock** en otra transacción corta).

Regla de oro: **nunca dejar una transacción abierta mientras se espera un servicio externo.** `async` en controllers + llamadas síncronas a `better-sqlite3` conviven sin problema. Solo se justifica migrar de driver si se pasa a una DB remota (PostgreSQL).

---

## 13. Cuándo frenar y preguntar

- Si el código real difiere de SPEC §14 en algo que afecte este plan.
- Si agregar `DB_PATH` o columnas rompe el seed o el store de sesiones.
- Si `atoms/input.ejs` no sirve y la alternativa implicaría crear componentes nuevos.
- Si surge la tentación de usar `async/await` dentro de una transacción, de agregar auth (incluido un `user.service` o hashing de contraseñas), o de guardar datos de tarjeta: **no hacerlo**; consultar.
- Si algo del tema usuarios no se puede resolver con el parche guest (D5), **no improvisar**: registrarlo en `contexto-usuarios-auth.md` como pregunta abierta y consultar.

## 14. Conocidos / deuda asumida

- Sin protección CSRF (el proyecto no la tiene; la cookie `sameSite: lax` mitiga POST cross-site). Anotar en spec.
- `price` es `REAL`: se redondea el total a 2 decimales; migrar a centavos enteros queda como deuda.
- Stock reservado en órdenes `pending` que nunca se paguen: requerirá un job de expiración cuando existan pagos.
