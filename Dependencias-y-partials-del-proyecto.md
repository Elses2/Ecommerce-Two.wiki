## Dependencias
- layers         --> para inyectar los partials en las pages, esto es muy necesario para poder inyectar los HEADER FOOTER y demas 
- tailwind       --> Nos ahorramos los css, mas limpio
- path           --> Path absolutos.
- swager         --> Ser capaz de ver el contrato api rest en tiempo real, de esa forma podran saber exactamente como usarlos
- watch tailwing --> Es como el tsx o nodeamon que me permite ver los cambios en tiempo real, pero para tailwind
- concurrently   --> Para poder correr 2 procesos con una mismo comando y terminal: watchtailwing y tsx
- routes         --> para las rutas 

Ejemplo: 
  ejemplo: 

```json
  {
  "type": "module",
  "main": "dist/app.js",
  "scripts": {
    "dev:ts": "tsx --watch src/app.ts",
    "dev:css": "npx tailwindcss -i ./src/index.css -o ./public/css/style.css --watch",
    "dev": "concurrently \"npm run dev:ts\" \"npm run dev:css\"",
    "build:css": "npx tailwindcss -i ./src/index.css -o ./dist/public/css/style.css --minify",
    "build": "tsc && npm run build:css && cpx \"src/views/**/*.ejs\" dist/views",
    "start": "node dist/app.js"
  }
``` 

## Partials:

1- Header

2- Footer

3- Listado de categorías

<img width="481" height="56" alt="image(1)" src="https://github.com/user-attachments/assets/b5019396-1356-410f-818f-9128483fbf3c" />

no se si este ultimo es considerado un hero, pero yo le nombre categories.ejs ya fue :v 
