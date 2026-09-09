Esto puede ser para el sprint 4, donde tendremos que transformar nuestro proycto en una api rest 

```bash
GET /
  → routes/pages.routes.ts
    → controllers/pages/pages.controller.ts (getHome)
      → services/category.service.ts (findAll)
        → repositories/category.repository.ts (findAll — hardcode o SQLite)
      → services/product.service.ts (getHero)
        → repositories/product.repository.ts (getHero)
    → res.render("pages/index", { categories, heroProducts })
      → views/pages/index.ejs
        → include partials/hero.ejs
        → include partials/categories.ejs

POST /api/cart/items
  → routes/api/cart.routes.ts
    → controllers/api/cart.controller.ts (addItem)
      → services/cart.service.ts (addItem)
        → repositories/cart.repository.ts (addItem)
        → repositories/product.repository.ts (findById — valida que exista)
    → res.json({ items, total })
```