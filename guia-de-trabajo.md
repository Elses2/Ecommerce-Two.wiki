<html><head></head><body><h1>PROMPT BASE — Flujo de trabajo para cada cambio del proyecto</h1>
<blockquote>
<p>Este documento define <strong>cómo debes trabajar cada vez que te pido agregar,
modificar o eliminar una funcionalidad</strong>. Es obligatorio seguirlo completo,
en orden, sin saltarte pasos. Si algo no se puede cumplir, me lo dices antes
de continuar.</p>
</blockquote>
<hr>
<h2>0. Mi pedido</h2>
<blockquote>
<p>Reemplazar este bloque en cada prompt:</p>
</blockquote>
<p><strong>Tipo de cambio:</strong> <code>agregar</code> | <code>modificar</code> | <code>eliminar</code>
<strong>Descripción:</strong> &lt;qué quiero que hagas&gt;
<strong>Issue existente (si hay):</strong> <code>#&lt;número&gt;</code> o "no hay, créalo"</p>
<hr>
<h2>1. Antes de tocar código</h2>
<ol>
<li>Lee <code>spectsEccomerce/SPEC.md</code> completo. Es la <strong>única fuente de verdad viva</strong>.
Los demás <code>.md</code> de <code>spectsEccomerce/</code> son históricos: <strong>no se editan ni se
usan como referencia de implementación</strong>.</li>
<li>Identifica qué secciones <code>§</code> de la SPEC se ven afectadas por el pedido.</li>
<li>Respeta siempre las reglas de arquitectura de <code>SPEC §0</code>:
<ul>
<li><strong>Controller</strong> orquesta; sin lógica de negocio ni queries.</li>
<li><strong>Service</strong> lógica de negocio pura; no conoce Express ni SQL.</li>
<li><strong>Repository</strong> único lugar que accede a datos (SQLite, <code>better-sqlite3</code>).</li>
<li><strong>Model</strong> solo interfaces; <strong>DTO</strong> forma de entrada/salida de un endpoint.</li>
<li><strong>Atoms/Molecules</strong> sin datos reales; <strong>Organisms</strong> pueden recibirlos del controller.</li>
<li><code>routes/api/*</code> solo para AJAX real; el resto usa <code>res.render</code> / <code>res.redirect</code>.</li>
</ul>
</li>
<li>Si el pedido es ambiguo o contradice la SPEC, <strong>pregúntame antes de implementar</strong>.</li>
</ol>
<hr>
<h2>2. Gitflow: issue → rama → commits → PR a <code>dev</code></h2>
<h3>2.1 Issue</h3>
<ul>
<li>Si no existe, créalo (<code>gh issue create</code>) con:
<ul>
<li><strong>Título</strong> claro, en español, con la misma convención de tipos (ej. <code>feat: agregar filtro por categoría</code>).</li>
<li><strong>Descripción:</strong> contexto, objetivo, criterios de aceptación y secciones de la SPEC afectadas.</li>
<li><strong>Labels</strong> acordes (<code>enhancement</code>, <code>bug</code>, <code>documentation</code>, <code>refactor</code>, etc.).</li>
</ul>
</li>
<li>Si ya existe, úsalo y no crees uno nuevo.</li>
</ul>
<h3>2.2 Rama</h3>
<ul>
<li>Parte siempre desde <code>dev</code> actualizado (<code>git checkout dev &amp;&amp; git pull</code>).</li>
<li>Nombre de rama: <code>&lt;tipo&gt;/&lt;n-issue&gt;-&lt;descripcion-corta-en-kebab-case&gt;</code>
<ul>
<li>Ejemplos: <code>feat/80-filtro-por-categoria</code>, <code>fix/81-desbordamiento-vista-movil</code>, <code>docs/82-actualizar-spec</code>.</li>
</ul>
</li>
<li><strong>Nunca</strong> hagas commit ni push directo a <code>dev</code> o <code>main</code>.</li>
</ul>
<h3>2.3 Commits (Conventional Commits, en español)</h3>
<p>Formato: <code>&lt;tipo&gt;: &lt;descripción en minúscula, en infinitivo, clara y específica&gt;</code></p>

Tipo | Cuándo usarlo | Ejemplo
-- | -- | --
feat | Nueva funcionalidad | feat: agregar sistema de login de usuarios
fix | Corrección de un error o bug | fix: resolver caída al procesar contraseñas vacías
refactor | Cambio de código que no agrega funcionalidad ni arregla bugs, pero mejora la estructura | refactor: optimizar consulta a la base de datos
chore | Mantenimiento, dependencias, configuraciones | chore: actualizar versión de dependencias
docs | Cambios exclusivos de documentación (SPEC, README, comentarios, docs/) | docs: actualizar instrucciones de instalación
style | Formato (espacios, punto y coma) sin afectar la lógica | style: corregir indentación en el controlador
test | Agregar o corregir pruebas | test: agregar pruebas para validación de email


<p>Reglas:</p>
<ul>
<li>❌ Mal: <code>arregle la cosa de la pantalla que se rompia</code></li>
<li>✅ Bien: <code>fix: corregir desbordamiento de texto en la vista móvil</code></li>
<li><strong>Commits pequeños y atómicos:</strong> un commit = una idea. No mezcles código y
documentación generada en el mismo commit.</li>
<li>Orden sugerido: commits de código (<code>feat</code>/<code>fix</code>/<code>refactor</code>) → <code>test</code> →
<code>docs</code> (SPEC) → <code>docs</code> (regeneración de <code>docs/</code>).</li>
<li>Referencia el issue en el cuerpo del commit cuando aporte contexto (<code>Refs #N</code>).</li>
</ul>
<h3>2.4 Pull Request</h3>
<ul>
<li><strong>Base:</strong> <code>dev</code>. <strong>Compare:</strong> tu rama.</li>
<li><strong>Debe asociarse al issue</strong> con <code>Closes #N</code> (o <code>Fixes #N</code>) en la descripción.</li>
<li><strong>Título:</strong> misma convención de commits (<code>feat: agregar filtro por categoría</code>).</li>
<li><strong>Descripción obligatoria</strong> (usa esta plantilla):</li>
</ul>
<pre><code class="language-md">## Resumen
&lt;Qué hace este PR en 2–3 líneas&gt;

Closes #&lt;n-issue&gt;

## Tipo de cambio
- [ ] feat  - [ ] fix  - [ ] refactor  - [ ] chore  - [ ] docs  - [ ] style  - [ ] test

## ¿Qué se hizo?
- &lt;cambio 1: archivo/capa + qué hace&gt;
- &lt;cambio 2&gt;
- &lt;cambio 3&gt;

## ¿Por qué?
&lt;Motivación / problema que resuelve&gt;

## Secciones de la SPEC afectadas
- §X.Y — &lt;qué se actualizó&gt;
- Historial de cambios: fila agregada ✅

## Endpoints / Swagger
- &lt;endpoints nuevos o modificados y confirmación de que aparecen en /api-docs&gt;
  (o "No aplica")

## Documentación generada
- `npm run build:docs` ejecutado y `docs/` incluido en el PR ✅

## Cómo probar
1. &lt;paso&gt;
2. &lt;paso&gt;

## Checklist
- [ ] Commits siguen Conventional Commits
- [ ] Respeta la arquitectura en capas (SPEC §0)
- [ ] JSDoc con `@param`/`@returns` y referencia `(spec §X.Y)`
- [ ] Swagger actualizado (si hay controller/endpoint)
- [ ] SPEC.md actualizada + historial
- [ ] `.env.example` / README sincronizados (si aplica)
- [ ] `npm run build:docs` ejecutado y commiteado
- [ ] El proyecto compila y arranca sin errores
</code></pre>
<hr>
<h2>3. Comentarios en el código</h2>
<h3>3.1 Convención JSDoc (SPEC §18)</h3>
<ul>
<li>Cada archivo <code>.ts</code> nuevo o tocado lleva un comentario de módulo / <code>@fileoverview</code>
arriba, explicando <strong>qué hace y por qué existe</strong>, con referencia a la SPEC.</li>
<li>Cada función lleva:
<ul>
<li>Explicación breve de lo que hace (el <strong>por qué</strong>, no solo el qué).</li>
<li><code>@param {Tipo} nombre - descripción</code></li>
<li><code>@returns {Tipo} descripción</code></li>
</ul>
</li>
<li><strong>Toda referencia a la SPEC usa el formato <code>(spec §X.Y)</code></strong> y apunta a <code>SPEC.md</code>,
nunca a los históricos.</li>
<li>Los comentarios en <code>.ejs</code> son sintaxis JS dentro de <code>&lt;% %&gt;</code>; mantenlos
igualmente claros y con referencia a la SPEC.</li>
</ul>
<p>Ejemplo de estilo esperado:</p>
<pre><code class="language-ts">/**
 * @fileoverview Controller de páginas: consolida los handlers de vistas que
 * antes vivían en pages.routes (rutas finas: route → controller). Home según
 * spec §4.1: categorías (bloques 2 y 6), banners (bloque 3, §6.6b),
 * sugeridos (bloque 4, §6.6) y más pedidos (bloque 5, §6.7). Header (1) y
 * footer (7) los aporta templates/layout.ejs.
 */

/**
 * Renderiza la home con todos sus bloques (spec §4.1).
 * @param {Request} req - Request de Express.
 * @param {Response} res - Response de Express; se usa para renderizar la vista.
 * @returns {void}
 */
</code></pre>
<h3>3.2 Swagger (SPEC §10)</h3>
<ul>
<li><strong>Todo controller/endpoint nuevo o modificado</strong> debe documentarse con un bloque
<code>@swagger</code> (OpenAPI) para que aparezca en <code>/api-docs</code>.</li>
<li>El bloque <code>@swagger</code> va <strong>separado</strong> de los <code>@param</code> (swagger-jsdoc no lee los <code>@param</code>).</li>
<li>Incluye: ruta, método, descripción, parámetros, body (si hay), respuestas
(códigos y esquemas) y tags.</li>
<li>Si se elimina un endpoint, se elimina también su bloque <code>@swagger</code>.</li>
<li>Verifica que <code>/api-docs</code> renderiza bien con el cambio.</li>
</ul>
<hr>
<h2>4. Actualizar <code>SPEC.md</code> (documento vivo)</h2>
<p>Sigue la sección "Cómo mantener este documento" de la SPEC:</p>
<ol>
<li>Edita la(s) sección(es) afectada(s) para que describan el proyecto <strong>tal como
queda después del cambio</strong>. <strong>Nunca renumeres</strong> secciones existentes.</li>
<li>Si <strong>agregas</strong> una funcionalidad nueva → crea una sección nueva <strong>al final</strong>
con la numeración siguiente (<code>§19</code>, <code>§20</code>, …) y agrégala al <strong>índice</strong>.</li>
<li>Si <strong>modificas</strong> → actualiza el contenido y ajusta el estado en el índice si cambió.</li>
<li>Si <strong>eliminas</strong> → conserva el número y encabezado de la sección, márcala con
<code>&gt; ⚠️ Reemplazado:</code> (o <code>Eliminado</code>) explicando por qué y apuntando al
histórico/PR; actualiza el estado en el índice.</li>
<li>Actualiza <strong>todo lo que se vea tocado</strong> aunque no sea la sección principal:
árbol de directorios (§14), árbol de views (§15), variables de entorno (§16),
esquema de BD (§1), contrato <code>data-*</code> (§5), checklist de validación (§9), etc.</li>
<li>Agrega una fila en <strong>Historial de cambios</strong>: fecha, <code>PR #N / issue #M</code>,
resumen de una línea y detalle histórico (si aplica).</li>
<li>Actualiza la línea <strong>"Última actualización"</strong> del encabezado.</li>
<li>Crea un <code>.md</code> histórico <strong>solo</strong> si el cambio es una decisión grande o con
contexto valioso; si no, basta la fila del historial.</li>
<li>Verifica que <strong>todas las referencias <code>(spec §X.Y)</code> del código</strong> que tocaste
siguen apuntando a la sección correcta. Si una quedó obsoleta, corrígela en
el código y en la SPEC a la vez.</li>
</ol>
<h3>Sincronización de archivos relacionados</h3>
<p>Si el cambio lo requiere, actualiza también:</p>
<ul>
<li><code>.env.example</code> y SPEC §16 (variables de entorno nuevas o eliminadas).</li>
<li><code>README.md</code> (instalación, scripts, uso).</li>
<li><code>.gitignore</code> si aparecen nuevos archivos generados.</li>
<li><code>scripts/</code> o configuración de typedoc/madge si cambia la estructura.</li>
</ul>
<hr>
<h2>5. Documentación generada (SPEC §17)</h2>
<p>Al terminar el código y los comentarios:</p>
<ol>
<li>Ejecuta <code>npm run build:docs</code> (TypeDoc + grafo de dependencias con madge;
requiere Graphviz instalado).</li>
<li>Verifica que se regeneraron <code>docs/</code> y <code>docs/graphs/dependencias.svg</code> sin errores.</li>
<li><strong>Commitea el resultado</strong> en la misma rama con un commit <code>docs: regenerar documentación typedoc y grafo de dependencias</code>.</li>
<li>Debe quedar incluido en el PR a <code>dev</code>.</li>
</ol>
<hr>
<h2>6. Validación antes de abrir el PR</h2>
<ul>
<li>[ ] El proyecto compila (<code>npm run build</code>) y arranca sin errores.</li>
<li>[ ] La funcionalidad pedida funciona y no rompe lo existente (checklist SPEC §9).</li>
<li>[ ] Arquitectura en capas respetada; sin lógica de negocio en controllers.</li>
<li>[ ] JSDoc completo (<code>@fileoverview</code>, <code>@param</code>, <code>@returns</code>, <code>(spec §X.Y)</code>).</li>
<li>[ ] Swagger actualizado y visible en <code>/api-docs</code> (si aplica).</li>
<li>[ ] <code>SPEC.md</code>: secciones, índice, historial y fecha actualizados.</li>
<li>[ ] <code>.env.example</code> / README sincronizados (si aplica).</li>
<li>[ ] <code>npm run build:docs</code> ejecutado; <code>docs/</code> commiteado.</li>
<li>[ ] Todos los commits siguen la convención; ninguno directo a <code>dev</code>/<code>main</code>.</li>
</ul>
<hr>
<h2>7. Entrega final</h2>
<p>Al terminar, respóndeme con:</p>
<ol>
<li>Link al <strong>issue</strong> y al <strong>PR</strong> (base <code>dev</code>).</li>
<li>Resumen de lo hecho (el mismo que va en el PR).</li>
<li>Lista de secciones de la SPEC modificadas.</li>
<li>Lista de commits creados.</li>
<li>Cualquier decisión que tomaste por tu cuenta, supuestos, o cosas pendientes
que detectaste (sin implementarlas fuera de alcance).</li>
</ol>
<p><strong>No hagas merge del PR:</strong> lo reviso y lo apruebo yo.</p>
<hr>
<h2>Reglas generales</h2>
<ul>
<li>Todo en <strong>español</strong> (issues, PRs, commits, comentarios), salvo nombres de código.</li>
<li><strong>No hagas cambios fuera del alcance del pedido.</strong> Si ves algo que mejorar,
repórtalo en la entrega final o propón un issue aparte.</li>
<li>Ante la duda, pregunta antes de asumir.</li>
</ul></body></html>