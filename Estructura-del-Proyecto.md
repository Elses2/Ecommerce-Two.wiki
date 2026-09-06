```bash
src/
├── app.ts                          # arranca Express, monta middlewares globales y routes/index
├── config/
│   ├── database.ts                 # inicializa conexión SQLite
│   └── env.ts                      # carga y valida variables de entorno
├── controllers/
│   ├── pages/
│   │   └── pages.controller.ts     # todos los res.render() (una página, un método)
│   └── api/
│       └── cart.controller.ts      # único API real por ahora: res.json()
├── services/
│   ├── category.service.ts
│   ├── product.service.ts
│   └── cart.service.ts
├── repositories/
│   ├── category.repository.ts      # hardcode hoy, SQLite mañana
│   ├── product.repository.ts
│   └── cart.repository.ts
├── models/
│   ├── category.model.ts           # solo forma de los datos (interface/type)
│   ├── product.model.ts
│   └── cart.model.ts
├── dtos/
│   ├── add-cart-item.dto.ts        # forma del body que espera cada endpoint
│   └── update-cart-item.dto.ts
├── middlewares/                    # ojo: corregido de "midlewares"
│   ├── error-handler.middleware.ts
│   └── validate.middleware.ts
├── routes/
│   ├── index.routes.ts             # junta pages.routes + api/index
│   ├── pages.routes.ts
│   └── api/
│       ├── index.routes.ts         # junta todos los routers de /api
│       └── cart.routes.ts          # único que existe por ahora
├── views/
│   ├── layout.ejs
│   ├── pages/
│   │   ├── index.ejs
│   │   ├── products.ejs
│   │   ├── cart.ejs
│   │   ├── checkout.ejs
│   │   ├── login.ejs
│   │   └── register.ejs
│   └── partials/
│       ├── header.ejs
│       ├── footer.ejs
│       ├── categories.ejs
│       └── hero.ejs                # lo mencionaste antes, faltaba en el árbol
└── styles.css

```