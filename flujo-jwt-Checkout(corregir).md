 Checkout + Auth: flujo simple

 ### 1. Acceso a /checkout (página protegida)

 ```
   Usuario entra a /checkout
           ↓
   attachUser (middleware global) lee cookie auth_token
           ↓
   requirePageAuth (middleware de ruta):
     - Si hay req.user → pasa al controller → renderiza checkout.ejs (cascarón vacío)
     - Si NO hay req.user → 302 a /login?next=/checkout   ← servidor decide, sin parpadeo
 ```

 │ Clave: la redirección a login la hace el servidor (302), no el JS. El usuario ve /checkout, si no está logueado ve /login y tras
 │ loguearse vuelve a /checkout.

 ────────────────────────────────────────────────────────────────────────────────

 ### 2. Checkout.ejs = cascarón + JS que carga datos

 La página renderizada por el servidor no trae productos ni totales. Trae solo el HTML vacío. Luego:

 ```js
   // checkout.js (cliente) se ejecuta al cargar
   await window.Auth.fetch("/api/checkout")  // manda cookie sola
 ```

 ────────────────────────────────────────────────────────────────────────────────

 ### 3. GET /api/checkout (API protegida)

 ```
   Cliente: fetch con cookie
           ↓
   authenticate middleware → req.user = {id, role}
           ↓
   checkoutApiController.showCheckout:
     - Genera NUEVO checkoutToken (32 hex, para idempotencia D6)
     - Lee carrito de Redis del userId (cartService.getCartWithDetails)
     - Devuelve: { checkoutToken, cart: { items, total, count } }
 ```

 El carrito siempre se lee de Redis + precios de SQLite (no se cachea, no-store).

 ────────────────────────────────────────────────────────────────────────────────

 ### 4. Usuario rellena formulario y envía

 - checkout-validation.js valida en cliente (UX, igual que register)
 - Si pasa → checkout.js hace:

 ```js
   window.Auth.fetch("/api/checkout", {
     method: "POST",
     headers: {"Content-Type": "application/json"},
     body: JSON.stringify({firstName, lastName, email, phone, address, city, postalCode, country, paymentMethod, checkoutToken})
   })
 ```

 Importante: el checkoutToken que devolvió el GET va en el body (idempotencia D6).

 ────────────────────────────────────────────────────────────────────────────────

 ### 5. POST /api/checkout (crea la orden)

 ```
   Cliente → POST con cookie + body (datos envío + checkoutToken)
           ↓
   authenticate → req.user.id
           ↓
   checkoutApiController.submitCheckout:
     - cartService.getLines(userId)  ← Redis FUERA de transacción SQLite
     - checkoutService.createOrder(lines, dto, userId)
           ↓
     checkoutService:
       1. Valida dto (server es la autoridad)
       2. Idempotencia: si checkoutToken YA tiene orden → devuelve ESA orden (reenvío)
       3. Carrito vacío → error
       4. orderRepository.placeOrder (transacción SQLite):
            - Inserta order + order_items
            - Descuenta stock atómico
            - Precios desde DB (unit_price congelado)
       5. Si OK → cartService.clear(userId)  ← vacía Redis SOLO si se creó la orden
 ```

 Respuesta: { confirmationToken: "el_mismo_checkoutToken" }

 ────────────────────────────────────────────────────────────────────────────────

 ### 6. Redirección a confirmación

 ```js
   // checkout.js recibe 201
   window.location.href = `/checkout/confirmation/${confirmationToken}`
 ```

 ────────────────────────────────────────────────────────────────────────────────

 ### 7. Confirmación (GET /checkout/confirmation/:token)

 - Página pública (no requiere auth)
 - Busca la orden por checkout_token (no por orders.id — D7)
 - Renderiza order-confirmation.ejs con datos de la orden + items

 ────────────────────────────────────────────────────────────────────────────────

 ### Resumen visual

 ```
   ┌─────────────────────────────────────────────────────────────────────┐
   │ /checkout (página)                                                  │
   │   requirePageAuth → 302 si no hay cookie                            │
   └─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
   ┌─────────────────────────────────────────────────────────────────────┐
   │ checkout.js (cliente)                                               │
   │   Auth.fetch("/api/checkout")  ← cookie viaja sola                 │
   └─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
   ┌─────────────────────────────────────────────────────────────────────┐
   │ GET /api/checkout (API)                                             │
   │   authenticate → req.user.id                                        │
   │   cartService.getCartWithDetails(userId)  ← Redis + SQLite precios  │
   │   checkoutService.generateCheckoutToken()  ← 32 hex (D6)            │
   │   Respuesta: { checkoutToken, cart }                                │
   └─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼ (usuario rellena + submit)
   ┌─────────────────────────────────────────────────────────────────────┐
   │ POST /api/checkout (API)                                            │
   │   authenticate → req.user.id                                        │
   │   cartService.getLines(userId)  ← Redis                            │
   │   checkoutService.createOrder(lines, dto, userId)                   │
   │     → validate + idempotencia (D6) + placeOrder (transacción)       │
   │     → cartService.clear(userId)  ← vacía carrito                   │
   │   Respuesta: { confirmationToken }                                  │
   └─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
   ┌─────────────────────────────────────────────────────────────────────┐
   │ /checkout/confirmation/:token (página pública)                      │
   │   checkoutService.getOrderForConfirmation(token)                    │
   │   Render order-confirmation.ejs                                     │
   └─────────────────────────────────────────────────────────────────────┘
 ```

 │ Puntos clave:
 │ - La cookie auth_token viaja siempre (fetch credentials: "same-origin"), el cliente no la toca.
 │ - El carrito es por usuario (Redis key = userId).
 │ - Idempotencia (D6): el checkoutToken evita órdenes duplicadas si el usuario hace doble click o recarga.
 │ - Confirmación por token (D7): nunca se expone orders.id en la URL.