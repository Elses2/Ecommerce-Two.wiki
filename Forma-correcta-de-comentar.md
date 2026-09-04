Esto es lo que nos hablaron los profes de practica de como deberiamos trabajar
# Forma de comentar: 

| Tipo | Cuándo usarlo | Ejemplo |
|---|---|---|
| feat | Cuando añades una nueva funcionalidad. | `feat: agregar sistema de login de usuarios` |
| fix | Cuando corriges un error o bug. | `fix: resolver caída al procesar contraseñas vacías` |
| refactor | Cambios en el código que no añaden funcionalidades ni arreglan bugs, pero mejoran la estructura. | `refactor: optimizar consulta a la base de datos` |
| chore | Tareas de mantenimiento, actualización de dependencias, configuraciones. | `chore: actualizar versión de dependencias` |
| docs | Cambios exclusivos en la documentación (README, comentarios). | `docs: actualizar instrucciones de instalación` |
| style | Cambios de formato (espacios, puntos y comas) que no afectan la lógica. | `style: corregir indentación en el controlador` |
| test | Cuando añades o corriges pruebas unitarias/integración. | `test: agregar pruebas para validación de email` |

❌ Mal: arregle la cosa de la pantalla que se rompia

✅ Bien: fix: corregir desbordamiento de texto en la vista móvil



## Estructura de ramas(gitflows)

Ahora no trabajaremos mas usando ramas sprints, desde ahora usaremos: 


- **main** (o master): Producción. Es la rama sagrada. El código aquí es el que está usando el cliente final. Nunca se programa directamente en esta rama. Solo recibe código 100% probado.

- develop (o **dev**): Integración. Es donde se junta el trabajo de todos los programadores. Representa el próximo lanzamiento.

- **feature/***: Trabajo diario. Cada programador crea una rama para una sola tarea específica a partir de dev.


