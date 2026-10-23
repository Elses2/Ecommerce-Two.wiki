 Flujo simple: login → cookie → navegación

 ### 1. Cuando el cliente pide una página

 - El navegador pide, por ejemplo, /.
 - layout.ejs cargue auth.js (se ejecuta en el cliente) y attachUser (middleware del servidor).
 - Si ya hay una cookie auth_token, el servidor la lee y dice: "sí, el usuario está logueado → pinto el header con su nombre".
 - Si no hay cookie (nuevo usuario): el servidor dice "no hay usuario → pinta el header como invitado".

 │ Clave: la cookie NO la crea auth.js. La crea el servidor cuando el login es exitoso.

 ---

 ### 2. Login: qué pasa del formulario hasta la cookie

 ```
   Cliente                          Servidor
   -------                          --------
   1. Rellena formulario → envía
                                  2. Recibe {email, password} (en texto)
   3. <--- 4. Cookie creada (token JWT firmado)
 ```

 Paso a paso:

 1. Cliente: el usuario escribe email y password en el formulario y le dice "enviar". auth.js intercepta y hace:
    ```js
      fetch("/api/auth/login", {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        credentials: "same-origin",   // manda cookies existentes
        body: JSON.stringify({email, password})
      })
    ```
    El navegador envía el body en texto plano (el servidor lo recibe así).

 2. Servidor: auth.controller.login recibe el body con email y password en texto plano. Llama a authService.login(email, password).

 3. auth.service:
     - Busca el usuario en la BD: userRepository.findByEmail(email)
     - Obtiene el password_hash que ya está almacenado en la BD
     - Hace: bcrypt.compare(password, user.password_hash)
     - Si coincide → login OK → crea un token JWT con signToken(user)
     - Devuelve {user, token}

 4. auth.controller (luego del login OK):
    ```js
      setAuthCookie(res, token)  // <-- crea la cookie en el servidor
      res.json({user})           // respuesta: {user}, SIN el token
    ```
    El servidor envía una respuesta HTTP con:
     - Cuerpo: {user: {id, name, email, role}} (el token NO va en el body)
     - Header: Set-Cookie: auth_token=<JWT>; httpOnly; SameSite=Lax; Path=/

 5. Cliente: el navegador recibe la cookie y la guarda automáticamente. auth.js no la toca (es httpOnly). Luego hace:
    ```js
      window.location.href = currentNext()  // redirige a la página que quería
    ```

 ────────────────────────────────────────────────────────────────────────────────

 ### 3. La password nunca viaja como texto plano de regreso ni hay salt visible

 - En el registro: el password se recibe en texto plano (password del formulario). El servidor lo guarda hasheado con bcrypt
   (passwordHash = await bcrypt.hash(password, 12)). El salt se incluye dentro del hash de bcrypt (no se almacena por separado).
 - En el login: el servidor recibe password en texto plano del cliente, la compara con bcrypt.compare(password, user.password_hash). El
   cliente nunca ve ni envía el hash.

 ────────────────────────────────────────────────────────────────────────────────

 ### 4. Resumen visual del login

 ```
   User fills form (email, password)
           ↓
   auth.js → fetch POST /api/auth/login (body: {email, password} en texto)
           ↓
   auth.controller.login (recibe texto plano)
           ↓
   authService.login → bcrypt.compare(password, hash_de_BD)
           ↓
   authService.signToken(user) → JWT firmado
           ↓
   setAuthCookie(res, token) → Set-Cookie: auth_token=<JWT>
           ↓
   Browser guarda cookie (httpOnly, no la puede leer JS)
           ↓
   auth.js redirige a /destino
           ↓
   Próximas peticiones → navegador manda cookie sola (credentials: "same-origin")
 ```