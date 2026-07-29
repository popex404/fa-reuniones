<style>
:root {
  --naranja: #D96A0E;
  --naranja-dark: #b55909;
  --verde: #3A6B28;
  --verde-dark: #2d5420;
  --bg-warm: #FFF8F2;
  --ink: #2b2b2b;
  --muted: #6b7280;
  --card-bg: #ffffff;
  --border: #eee0d4;
}
html, body { background: #fdfaf7 !important; color-scheme: light !important; }
.brochure { font-family: -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; max-width: 880px; margin: 0 auto; background: #fdfaf7; color: var(--ink); color-scheme: light; }
.brochure code { background: #f1ece4; color: var(--ink); padding: 1px 5px; border-radius: 4px; }

/* Portada */
.cover { background: linear-gradient(135deg, var(--verde) 0%, var(--verde-dark) 100%); color: #fff; border-radius: 14px; padding: 40px 44px; margin-bottom: 28px; }
.cover .eyebrow { text-transform: uppercase; letter-spacing: 0.08em; font-size: 12px; opacity: 0.85; margin-bottom: 8px; }
.cover h1 { font-size: 30px; margin: 0 0 10px 0; line-height: 1.2; }
.cover .meta { font-size: 13px; opacity: 0.9; margin-top: 18px; }
.cover .cover-summary { font-size: 14px; line-height: 1.6; margin-top: 10px; opacity: 0.96; max-width: 640px; }

/* Fila de cifras */
.stat-row { display: flex; gap: 14px; flex-wrap: wrap; margin: 24px 0 32px 0; }
.stat-tile { flex: 1 1 190px; background: var(--card-bg); border: 1px solid var(--border); border-radius: 12px; padding: 18px 16px; text-align: left; }
.stat-tile .value { font-size: 34px; font-weight: 600; line-height: 1; }
.stat-tile .value.naranja { color: var(--naranja); }
.stat-tile .value.verde { color: var(--verde); }
.stat-tile .label { font-size: 13px; color: var(--muted); margin-top: 8px; }

/* Secciones */
.section { margin: 36px 0; }
.section h2 { color: var(--naranja); font-size: 21px; border-bottom: 3px solid var(--verde); padding-bottom: 8px; margin-bottom: 16px; }
.section p, .section li { font-size: 14.5px; line-height: 1.6; color: var(--ink); }
.lead-text { font-size: 15.5px !important; line-height: 1.65 !important; }

/* Grilla de imágenes */
.img-grid { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 16px; }
.img-grid img { border: 1px solid var(--border); border-radius: 10px; width: 100%; }
.img-grid.cols-2 > figure { flex: 1 1 46%; }
.img-grid.cols-3 > figure { flex: 1 1 30%; }
.img-grid.cols-4 > figure { flex: 1 1 22%; }
figure { margin: 0; }
figcaption { font-size: 12px; color: var(--muted); text-align: center; margin-top: 6px; }

/* TL;DR pareado — 2 filas, ancho completo, máximo tamaño visible */
.tldr-grid { display: flex; flex-direction: column; gap: 14px; margin-bottom: 4px; }
.tldr-grid figure { width: 100%; }
.tldr-grid img { width: 100%; height: auto; display: block; border: 1px solid var(--border); border-radius: 10px; }

/* Imagen + texto en 2 columnas — min-width:0 evita que las fotos (tamaño intrínseco grande)
   se nieguen a encogerse dentro del flex y se sobrepongan al texto */
.split { display: flex; gap: 18px; align-items: center; }
.split .split-img { flex: 1 1 45%; min-width: 0; }
.split .split-img img { width: 100%; max-width: 100%; height: auto; border: 1px solid var(--border); border-radius: 10px; display: block; }
.split .split-text { flex: 1 1 50%; min-width: 0; }
.split .split-text p { margin: 0; }
.split-pair { display: flex; gap: 8px; min-width: 0; }
.split-pair img { width: 50%; max-width: 50%; height: auto; min-width: 0; border: 1px solid var(--border); border-radius: 10px; display: block; }

/* Imagen ancha apilada (para gráficos que necesitan más espacio) */
.wide-figure { margin-bottom: 10px; }
.wide-figure img { width: 100%; max-width: 100%; height: auto; display: block; border: 1px solid var(--border); border-radius: 10px; }

/* Mini gráfico de barras (sección 3) */
.mini-bars { display: flex; flex-direction: column; gap: 9px; }
.mini-bar-row { display: flex; align-items: center; gap: 8px; }
.mini-bar-label { flex: 0 0 90px; font-size: 14.5px; color: var(--muted); }
.mini-bar-track { flex: 1 1 auto; background: var(--bg-warm); border-radius: 4px; height: 18px; overflow: hidden; }
.mini-bar-fill { height: 100%; background: var(--naranja); border-radius: 4px; }
.mini-bar-value { flex: 0 0 38px; font-size: 14.5px; font-weight: 600; text-align: right; color: var(--ink); }

/* Nota destacada por sección (texto "fancy" junto a foto) */
.feature-note { background: var(--card-bg); border: 1px solid var(--border); border-radius: 10px; padding: 14px 16px; border-top: 3px solid var(--naranja); }
.feature-note.verde { border-top-color: var(--verde); }
.feature-note-title { font-weight: 600; font-size: 16px; margin-bottom: 7px; color: var(--ink); }
.feature-note p { margin: 0; font-size: 15px; line-height: 1.6; }

/* Bloque de ideas sin presupuesto (lluvia de ideas) */
.idea-box { border: 2px dashed var(--verde); border-radius: 12px; padding: 18px 20px; margin: 16px 0; background: #fff; }
.idea-box .idea-title { font-weight: 600; font-size: 15.5px; margin-bottom: 4px; }
.idea-box .idea-sub { font-size: 12.5px; color: var(--muted); margin-bottom: 10px; }
.idea-box ul { margin: 8px 0 0 0; padding-left: 20px; }
.idea-box li { font-size: 13.5px; line-height: 1.6; margin-bottom: 7px; }

/* Callout */
.callout { border-left: 4px solid var(--naranja); background: var(--bg-warm); border-radius: 0 10px 10px 0; padding: 14px 18px; margin: 16px 0; }
.callout.verde { border-left-color: var(--verde); }
.callout p { margin: 0; }

/* Tabla */
table { width: 100%; border-collapse: collapse; margin: 14px 0; font-size: 14px; }
th { background: var(--verde); color: #fff; text-align: left; padding: 10px 12px; }
td { padding: 10px 12px; border-bottom: 1px solid var(--border); }
tr:nth-child(even) td { background: var(--bg-warm); }

/* Cards de propuestas — columnas compactas */
.proposal-grid { display: flex; gap: 12px; margin: 16px 0; }
.proposal-card { flex: 1 1 0; min-width: 0; background: var(--card-bg); border: 1px solid var(--border); border-radius: 12px; padding: 16px 12px; text-align: center; }
.proposal-card .icon { font-size: 28px; margin-bottom: 6px; }
.proposal-card h3 { margin: 0 0 8px 0; font-size: 13.5px; color: var(--verde-dark); }
.proposal-card p { margin: 0; font-size: 12px; text-align: left; }

.closing { background: var(--bg-warm); border-radius: 12px; padding: 18px 22px; margin-top: 28px; font-size: 14px; }
</style>

<div class="brochure">

<div class="cover">
  <div class="eyebrow">A&amp;C Soluciones · Sesión de Acompañamiento N°1</div>
  <h1>Resumen de Proyecto y Datos</h1>
  <div class="cover-summary">aycmip.cl ya lleva 2 versiones pagadas (v1 en marzo, v2.3 en mayo de 2026) y genera cotizaciones reales cada semana. Esta sesión resume qué dicen los datos reales del sitio y deja las propuestas y el presupuesto para el próximo ciclo: ordenar la información del negocio, mejorar redes sociales, y una v3 del sitio con todo lo que salga de aquí.</div>
</div>

<div class="stat-row">
  <div class="stat-tile"><div class="value naranja">570</div><div class="label">Usuarios únicos en el sitio</div></div>
  <div class="stat-tile"><div class="value verde">710</div><div class="label">Sesiones totales registradas</div></div>
  <div class="stat-tile"><div class="value naranja">61</div><div class="label">Cotizaciones reales (06/05 → 07/07)</div></div>
  <div class="stat-tile"><div class="value verde">79%</div><div class="label">De las cotizaciones son por ratones</div></div>
</div>

<div class="section tldr">
<h2>Lo esencial en 5 minutos</h2>
<div class="tldr-grid">
  <figure><img src="recursos/clarity-01-ideas.png"><figcaption>Fricciones: 7,61% clics fallidos, embudos sin configurar</figcaption></figure>
  <figure><img src="recursos/clarity-02-rendimiento.png"><figcaption>Rendimiento: 84/100, INP a mejorar</figcaption></figure>
</div>
<div class="callout verde">
<p>👉 Con esto ya tienes el diagnóstico de un vistazo. El detalle está en las secciones siguientes; propuestas y presupuesto en <a href="#propuestas">Propuestas</a> y <a href="#presupuesto">Presupuesto</a>.</p>
</div>
</div>

<div class="section">
<h2>Resumen ejecutivo</h2>
<p>El sitio ya genera demanda real y el embudo mobile funciona. El problema no es el sitio: una parte del tráfico pagado llega a Santiago (fuera de la zona de cobertura) y no convierte nada, y hoy no hay forma de saber cuántas de las 61 cotizaciones terminaron en venta. Esos dos puntos son el foco de las propuestas de esta sesión.</p>
</div>

<div class="section">
<h2>1. Quién visita el sitio</h2>
<div class="img-grid cols-2">
  <figure><img src="recursos/clarity-dispositivos.png"><figcaption>Sesiones por dispositivo</figcaption></figure>
  <figure><img src="recursos/clarity-pais.png"><figcaption>Sesiones por país</figcaption></figure>
</div>
<p class="lead-text">Mobile 83,66% (594 sesiones), PC 16,06% (114). Chile 95,35% (677 sesiones), el resto es tráfico marginal (EE.UU. 3,10%, otros 1,55%). Cualquier ajuste de diseño o de embudo tiene que priorizar mobile primero.</p>
</div>

<div class="section">
<h2>2. De dónde viene el tráfico, y cuándo</h2>

<div class="split-pair" style="margin-bottom: 10px;">
  <img src="recursos/clarity-wow-canal.png">
  <img src="recursos/clarity-wow-origen.png">
</div>
<div class="feature-note naranja" style="margin-bottom: 16px;">
  <div class="feature-note-title">📉 Canal y origen</div>
  <p><strong>PaidSearch domina con 545 sesiones</strong>, con un pico marcado el 18/05 (~120 sesiones) y una caída sostenida a ~10-20 desde inicios de junio. <code>google.com</code> es el origen que explica casi todo ese volumen.</p>
</div>

<div class="wide-figure"><img src="recursos/clarity-wow-ciudades.png"></div>
<div class="feature-note verde">
  <div class="feature-note-title">📍 Ciudades</div>
  <p>Santiago es la ciudad con más sesiones (338), con el mismo pico y caída que PaidSearch. A&amp;C opera en la V Región, no en la RM — y en la sección 6 se confirma que <strong>ninguna de las 61 cotizaciones reales viene de Santiago</strong>.</p>
</div>
</div>

<div class="section">
<h2>3. Qué páginas visitan</h2>
<div class="wide-figure"><img src="recursos/clarity-paginas.png"></div>
<div class="feature-note naranja">
  <div class="feature-note-title">📄 Páginas principales</div>
  <div class="mini-bars">
    <div class="mini-bar-row"><span class="mini-bar-label">Home</span><div class="mini-bar-track"><div class="mini-bar-fill" style="width:100%"></div></div><span class="mini-bar-value">428</span></div>
    <div class="mini-bar-row"><span class="mini-bar-label">Ratones</span><div class="mini-bar-track"><div class="mini-bar-fill" style="width:31%"></div></div><span class="mini-bar-value">134</span></div>
    <div class="mini-bar-row"><span class="mini-bar-label">Termitas</span><div class="mini-bar-track"><div class="mini-bar-fill" style="width:10%"></div></div><span class="mini-bar-value">41</span></div>
    <div class="mini-bar-row"><span class="mini-bar-label">Cucarachas</span><div class="mini-bar-track"><div class="mini-bar-fill" style="width:8%"></div></div><span class="mini-bar-value">35</span></div>
  </div>
  <p style="margin-top:12px;">La página de ratones ya destaca sola, antes incluso de cruzarla con los datos del cotizador.</p>
</div>
</div>

<div class="section">
<h2>4. Cómo interactúan: heatmaps</h2>

<div class="split-pair" style="margin-bottom: 10px;">
  <img src="recursos/clarity-heatmap-mobile-1.png">
  <img src="recursos/clarity-heatmap-mobile-2.png">
</div>
<div class="feature-note naranja" style="margin-bottom: 16px;">
  <div class="feature-note-title">📱 Mobile</div>
  <p>El calor se concentra en el <strong>hero</strong> (CTA "Cotiza en ## segundos") y en el <strong>FAQ</strong>. La gente sí llega hasta las preguntas frecuentes y las abre.</p>
</div>

<div class="wide-figure"><img src="recursos/clarity-heatmap-desktop-1.png"></div>
<div class="wide-figure"><img src="recursos/clarity-heatmap-desktop-2.png"></div>
<div class="feature-note verde" style="margin-bottom: 16px;">
  <div class="feature-note-title">🖥️ Desktop</div>
  <p>Mismo patrón que mobile: el calor se concentra en el <strong>hero</strong> y en el <strong>FAQ</strong>.</p>
</div>

<div class="callout">
<p>💡 <strong>El FAQ concentra actividad real en ambos formatos y hoy no tiene ningún CTA.</strong> Es la oportunidad más rápida y barata de la sección: agregar un botón de WhatsApp o "Cotiza aquí" al final de las preguntas frecuentes, justo donde la gente ya está prestando atención.</p>
</div>
</div>

<div class="section">
<h2>5. Fricciones detectadas</h2>
<div class="wide-figure"><img src="recursos/clarity-03-integraciones.png"></div>
<p style="font-size:12px;color:var(--muted);margin-top:-4px;">Estado de integraciones · captura de señales de fricción: ver "Lo esencial en 5 minutos" arriba</p>
<ul>
  <li><strong>Clics fallidos ("dead clicks"): 7,61%</strong> (54 sesiones) — gente tocando algo que no responde.</li>
  <li>Retrocesos rápidos: 1,55% (11 sesiones).</li>
  <li>Embudos de conversión sin configurar en Clarity.</li>
  <li><strong>Clarity no está conectado a Google Analytics ni a Google Ads</strong> — gratis de conectar, cruzaría estos datos automáticamente.</li>
</ul>
</div>

<div class="section">
<h2>6. Lo que ya está funcionando: el cotizador real</h2>
<p>Datos del registro de cotizaciones, descartando las 11 primeras filas que son pruebas internas (30/04–05/05):</p>
<table>
<tr><th>Métrica</th><th>Dato</th></tr>
<tr><td>Cotizaciones reales (06/05 → 07/07)</td><td><strong>61</strong></td></tr>
<tr><td>Plaga dominante</td><td>Ratones — 48/61 (≈79%)</td></tr>
<tr><td>Vía de ingreso</td><td>Modal rápido 53/61 (≈87%) vs. página /cotizar 8/61 (≈13%)</td></tr>
<tr><td>Zona geográfica real</td><td>Quillota, Viña del Mar, Villa Alemana, Quilpué, La Calera, Valparaíso</td></tr>
<tr><td>Cotizaciones desde Santiago</td><td><strong>0</strong></td></tr>
<tr><td>Cotizaciones marcadas "Cerrado/Vendido"</td><td><strong>0</strong> — todo queda como "Potential Lead"</td></tr>
</table>
<div class="callout verde"><p>La gente prefiere resolver todo en el modal rápido antes que ir a la página completa del cotizador — vale la pena tenerlo en cuenta si se rediseña ese flujo.</p></div>
</div>

<div class="section">
<h2>7. Rendimiento técnico</h2>
<p style="font-size:12px;color:var(--muted);margin-top:0;">(captura completa: ver "Lo esencial en 5 minutos" arriba)</p>
<p>84/100 de puntuación de rendimiento. LCP 2,1s (bueno) y CLS 0,029 (bueno). INP 280ms es lo único que "necesita mejoras". Errores de JavaScript mínimos (0,14%, 1 error total).</p>
</div>

<div class="section">
<h2>8. Diagnóstico consolidado</h2>
<div class="callout">
<p>El sitio capta bien la intención de compra cuando el tráfico es correcto: mobile lleva a la gente al CTA, y el cotizador ya produce 61 leads reales en 2 meses con una plaga (ratones) claramente dominante. El problema no es el sitio, es que <strong>una parte del gasto en tráfico pagado está llegando a Santiago, fuera de la zona de cobertura, y no convierte ni una sola cotización</strong>. En paralelo, en desktop el diseño no dirige tan bien la atención como en mobile, y <strong>no existe visibilidad de cuántos de esos 61 leads terminaron en venta real</strong>.</p>
</div>
</div>

<div class="section">
<h2 id="propuestas">9. Propuestas</h2>
<div class="proposal-grid">
  <div class="proposal-card"><div class="icon">🗂️</div><h3>9.1 · Ordenar la información</h3><p>Workspace + conciliación financiera + Clarity↔GA4↔Ads, todo apuntando a lo mismo: un solo dashboard donde ver y analizar el negocio completo, de forma eficiente.</p></div>
  <div class="proposal-card"><div class="icon">📱</div><h3>9.2 · Redes sociales</h3><p>Enfocadas en ventas, sin comisión por ahora. Requiere atribución (UTMs, GA4) antes de medir impacto real.</p></div>
  <div class="proposal-card"><div class="icon">🌐</div><h3>9.3 · Sitio v3</h3><p>Cotizador con precios reajustados + test A/B, CTAs en el FAQ, subpáginas nuevas y backlinks. Todo lo que salga de este ciclo, empaquetado como una actualización.</p></div>
</div>

<div class="idea-box">
  <div class="idea-title">💭 Ideas para conversar (sin presupuesto aún)</div>
  <div class="idea-sub">Lluvia de ideas de nuevos CTAs y formas de conversión — se cotiza recién cuando se decida cuál de estas vale la pena.</div>
  <p style="margin:0;font-size:13.5px;">Hoy el sitio depende 100% de WhatsApp para convertir un lead. Algunas ideas para ampliar los canales sin perder el control:</p>
  <ul>
    <li>Que el formulario también pueda enviar el mensaje por <strong>correo electrónico</strong>, no solo por WhatsApp.</li>
    <li>Guardar la cotización <strong>directo en el sitio</strong> (local), sin depender de que el cliente tenga WhatsApp instalado o abierto.</li>
    <li>En cualquiera de esos dos casos, que le llegue una <strong>notificación automática a Francisco</strong> (WhatsApp, correo, o ambos) para que ningún lead se pierda por elegir un canal distinto al de siempre.</li>
    <li>Botón de <strong>"Llamar ahora"</strong> además de WhatsApp, sobre todo para los casos marcados "emergencia" en el cotizador.</li>
    <li><strong>"Te llamamos nosotros"</strong>: el cliente deja su teléfono y Francisco o Ángel llaman — para quienes prefieren no escribir.</li>
    <li>Reusar el mismo mecanismo para el <strong>CTA del FAQ</strong> (sección 4), así no es un canal aparte que mantener.</li>
  </ul>
  <p style="margin:10px 0 0 0;font-size:13.5px;">No tiene presupuesto todavía porque depende de qué tan lejos quiera llegar Francisco (desde un link "mailto:" simple hasta un formulario con backend propio). Se conversa en la sesión y de ahí se cotiza lo que se decida.</p>
</div>
</div>

<div class="section">
<h2 id="presupuesto">10. Presupuesto de trabajo</h2>
<div class="callout verde">
<p><strong>💵 Esta sesión: $25.000 CLP</strong> (tarifa de sesión de asesoría). Igual que v1 (marzo 2026) y v2 (mayo 2026) del sitio, cada entrega de este acompañamiento es un pago aparte del presupuesto de los entregables de abajo.</p>
</div>
<table>
<tr><th>Propuesta</th><th>Prioridad</th><th>Tiempo estimado</th><th>Costo / modalidad</th></tr>
<tr>
  <td><strong>9.1 · Ordenar la información</strong><br><span style="font-size:12px;color:var(--muted)">Workspace + conciliación financiera + Clarity↔GA4↔Ads</span></td>
  <td>A definir con Francisco</td>
  <td>≈ 8-10 h</td>
  <td>$90.000 CLP (pago único)</td>
</tr>
<tr>
  <td><strong>9.2a · Redes sociales — instalación</strong><br><span style="font-size:12px;color:var(--muted)">Setup de atribución (UTMs + eventos GA4)</span></td>
  <td>A definir con Francisco</td>
  <td>≈ 3-4 h</td>
  <td>$40.000 CLP (pago único)</td>
</tr>
<tr>
  <td><strong>9.2b · Redes sociales — gestión periódica</strong><br><span style="font-size:12px;color:var(--muted)">Posts, campañas, metas y análisis mensual</span></td>
  <td>A definir con Francisco</td>
  <td>Recurrente</td>
  <td>≈ $90.000 CLP/mes (tentativo, se ajusta según cadencia de posts)</td>
</tr>
<tr>
  <td><strong>9.3 · Sitio v3</strong><br><span style="font-size:12px;color:var(--muted)">Cotizador + precios + A/B, CTAs en FAQ, subpáginas nuevas, backlinks</span></td>
  <td>A definir con Francisco</td>
  <td>≈ 14-18 h</td>
  <td>$90.000 - $160.000 CLP (según alcance final)</td>
</tr>
</table>
<p style="font-size:13px;color:var(--muted)">Precios tentativos, ajustados para ser claros en qué se cobra por qué. La prioridad y el orden se conversan en vivo con Francisco — esta tabla es la agenda de la sesión 2.</p>
</div>

<div class="closing">
<strong>Próxima sesión:</strong> se revisa resultado contra lo aprobado en la sección 10, no se repite este diagnóstico. Las versiones siguientes de este documento (v2, v3…) registran qué se probó, contra qué se comparó (A/B), y qué cambió en los datos de Clarity/GA4/cotizador respecto a este v1.
</div>

</div>
