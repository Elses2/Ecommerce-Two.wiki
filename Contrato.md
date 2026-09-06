

## AJAX del carrito para /cart.ejs esto es para no andar recargando.

Acción	Método HTTP
Agregar producto al carrito	POST /api/cart/items
Cambiar cantidad	PATCH /api/cart/items/:id
Quitar producto	DELETE /api/cart/items/:id
Ver carrito	GET /api/cart



# LO de abajo lo tengo que pasar a service porque esto es monolitico no tiene sentido hacer un contrato api rest 
**CATEGORIAS**: 
```sql
GET  /api/categories                        → lista todas las categorías
GET  /api/categories/:id/products → productos de una categoría
```
**PRODUCTOS**:
```sql
GET  /api/products
     ?category=3
     &search=zapatilla
     &sort=price_asc | price_desc
     &page=1&limit=20

GET  /api/products/:id                      -> Un producto en especifico
GET  /api/products/:id/related        → relacionados (misma categoría)
GET  /api/products/suggested        → sugeridos (destacados/random/últimos)

```
**CARRITO**: 
```sql
GET    /api/cart                 → carrito actual (recalculado con precios reales)
POST   /api/cart/items           → body: { productId, quantity }
PATCH  /api/cart/items/:productId → body: { quantity }
DELETE /api/cart/items/:productId
DELETE /api/cart                 → vaciar
POST   /api/cart/checkout        → crea la orden desde el carrito de sesión
```

**Órdenes**:
```sql
POST /api/orders          → alias de checkout, o resultado del checkout
GET  /api/orders          → historial del usuario logueado
GET  /api/orders/:id      → detalle de una orden
```
**Auth**:
```sql
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/users/me
```