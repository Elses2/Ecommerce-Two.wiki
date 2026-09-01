# Estructura

```bash
src/
├── app.ts                          # App principal
├── config/
│   └── database.ts                 # Inicialización de la DB
├── models/                         # Entities y models
├── dtos/                           # Data Transfer Objects
├── repositories/
│   └── usuario.repo.ts             # INSERT, SELECT, etc.
├── routes/                         # Define las rutas y llama al controller
├── controllers/                    # Recibe req/res, valida input, llama al service
├── services/                       # Lógica de negocio (cálculos, validaciones)
├── assets/                         # Recursos estáticos
└── views/
    ├── partials/                   # Componentes reutilizables
    ├── pages/                      # Vistas principales
    └── style.css                   # Tailwind CSS
``` 