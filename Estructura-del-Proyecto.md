# Estructura

```bash
src/
├─ app.ts /app principal
├─ config  
│ └─ database.ts -->Aca se inicializa la db
├─ models/ -->Entities y models
├─ dtos/ -->
├─ repositories/ -->
------├─ usuario.repo.ts # Aquí van los INSERT, SELECT, etc.
├─ routes/ -->define las rutas y llama al controller
├─ controllers/ → recibe req/res, valida input, llama al service, arma la respuesta
├─ services/ → lógica de negocio (cálculos, validaciones)
├─ assets
index.css --> esto va a ser para el tailwin
``` 