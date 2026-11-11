
 2. ¿Pide un token JWT al backend y lo guarda en window.AUTH?

 No. Bajo la versión actual (cookie httpOnly):

 - El navegador nunca lee ni guarda el JWT en JavaScript. La cookie auth_token es httpOnly, así que el navegador la envía
   automáticamente en cada petición al mismo origen, pero ningún script puede leerla ni escribirla.
 - No hay window.AUTH que represente la cookie. El archivo declara window.Auth (con "h" minúscula), que es un objeto pequeño que solo
   contiene el método fetch. No almacena el token.
 - El server pone la cookie al hacer login/register y responde solo con { user } (sin token).

 Esto es distinto de la versión antigua (antes del PR #105), donde el JWT sí se guardaba en localStorage y auth.js tenía que adjuntar
 manualmente el header Authorization: Bearer.