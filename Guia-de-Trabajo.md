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


<h3>5.2 Cómo actualizarlo</h3>
<ol>
<li>Lee el README completo antes de editarlo; mantén su estructura y tono.</li>
<li>Edita <strong>solo lo afectado</strong>: no reescribas secciones que no cambiaron.</li>
<li>Elimina del README todo lo que el cambio dejó obsoleto (comandos, variables,
funcionalidades quitadas). <strong>Un README desactualizado es peor que uno corto.</strong></li>
<li>Verifica que los comandos y rutas que escribas <strong>funcionan de verdad</strong>
(ejecútalos o compruébalos).</li>
<li>Mantén coherencia con la SPEC: el README resume y enlaza, la SPEC detalla.
No dupliques contenido largo; enlaza a <code>spectsEccomerce/SPEC.md</code> y a
<code>/api-docs</code>.</li>
<li>Commit separado: <code>docs: actualizar README con &lt;qué cambió&gt;</code>.</li>
</ol>
<h3>5.3 Qué debe contener como mínimo (si falta, agrégalo)</h3>
<ul>
<li>Descripción breve del proyecto y stack.</li>
<li>Requisitos previos e instalación.</li>
<li>Variables de entorno (referencia a <code>.env.example</code>).</li>
<li>Scripts disponibles (<code>dev</code>, <code>build</code>, <code>build:docs</code>, seed, etc.).</li>
<li>Cómo ver la documentación (<code>/api-docs</code>, <code>docs/</code>, SPEC).</li>
<li>Estructura general del proyecto.</li>
<li>Flujo de contribución (gitflow, convención de commits, PR a <code>dev</code>).</li>
</ul>
<hr>
<h2>6. Documentación generada (SPEC §17)</h2>
<p>Al terminar el código y los comentarios:</p>
<ol>
<li>Ejecuta <code>npm run build:docs</code> (TypeDoc + grafo de dependencias con madge;
requiere Graphviz instalado).</li>
<li>Verifica que se regeneraron <code>docs/</code> y <code>docs/graphs/dependencias.svg</code> sin errores.</li>
<li><strong>Commitea el resultado</strong> en la misma rama con un commit <code>docs: regenerar documentación typedoc y grafo de dependencias</code>.</li>
<li>Debe quedar incluido en el PR a <code>dev</code>.</li>
</ol>
<hr>
<h2>7. Validación antes de abrir el PR</h2>
<ul>
<li>[ ] El proyecto compila (<code>npm run build</code>) y arranca sin errores.</li>
<li>[ ] La funcionalidad pedida funciona y no rompe lo existente (checklist SPEC §9).</li>
<li>[ ] Arquitectura en capas respetada; sin lógica de negocio en controllers.</li>
<li>[ ] JSDoc completo (<code>@fileoverview</code>, <code>@param</code>, <code>@returns</code>, <code>(spec §X.Y)</code>).</li>
<li>[ ] Swagger actualizado y visible en <code>/api-docs</code> (si aplica).</li>
<li>[ ] <code>SPEC.md</code>: secciones, índice, historial y fecha actualizados.</li>
<li>[ ] <code>.env.example</code> sincronizado (si aplica).</li>
<li>[ ] <code>README.md</code> revisado y actualizado, o indicado como "no aplica" en el PR.</li>
<li>[ ] <code>npm run build:docs</code> ejecutado; <code>docs/</code> commiteado.</li>
<li>[ ] Todos los commits siguen la convención; ninguno directo a <code>dev</code>/<code>main</code>.</li>
</ul>
<hr>
<h2>8. Entrega final</h2>
<p>Al terminar, respóndeme con:</p>
<ol>
<li>Link al <strong>issue</strong> y al <strong>PR</strong> (base <code>dev</code>).</li>
<li>Resumen de lo hecho (el mismo que va en el PR).</li>
<li>Lista de secciones de la SPEC modificadas y si se actualizó el README (qué cambió o por qué no aplica).</li>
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