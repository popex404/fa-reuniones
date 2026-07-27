---
type: sesion-cliente
cliente: FA (Francisco Aracena / A&C Soluciones)
sirve_de: Sesión de Acompañamiento N°2 — propuesta de SEO local por comuna
fecha_sesion: 2026-07-27
estado: borrador, pendiente de revisión de Javier antes de compartir
---

# A&C Soluciones — Sesión de Acompañamiento N°2

**Preparado por:** Javier García (Algoritmo García)
**Para:** Francisco Aracena — A&C Soluciones Agrícolas y Urbanas
**Fecha:** 2026-07-27

---

## Resumen ejecutivo

Hoy, si alguien busca "plagas Quillota" o "plagas La Calera" en Google, los primeros resultados son Neoplagas y Megaplaga, no aycmip.cl. Ambos usan una técnica de SEO local estándar: una página web por comuna, con la misma landing pero con metatags, título y encabezados enfocados en esa comuna específica. Esta sesión propone construir lo mismo para aycmip, sin tocar el sitio actual (landing, páginas de servicio y cotizador siguen siendo los mismos), y define el alcance y presupuesto para la Fase 1.

---

## 1. Por qué perdemos estas búsquedas hoy

- **Neoplagas** y **Megaplaga** tienen "plaga(s)" en el nombre de marca y páginas dedicadas por comuna (`fumigaciones-en-quillota`, `control-de-plagas-en-la-calera`).
- **AyC MiP / A&C Soluciones** no tiene el keyword en el nombre y compite solo con la home genérica, sin ninguna página enfocada en una comuna puntual.
- Comparando el nivel de detalle: Megaplaga invierte en contenido único real por comuna (sectores/barrios, precios, testimonios), aunque algunos de esos testimonios (nombre + inicial de apellido, ej. "Eduardo B.") parecen fabricados. Neoplagas es una página mucho más simple, pero hoy rankea mejor. No lo pudimos confirmar con herramientas de SEO (Search Console, Ahrefs), pero lo más probable es una combinación de: (1) Neoplagas opera en 5 regiones (RM, V, VI, VIII, Ñuble según su propio sitio), lo que le da mucho más tráfico y enlaces acumulados a nivel de dominio completo, no solo en esta página; (2) más antigüedad del dominio; (3) más reseñas y mejor calificación en su ficha de Google Business Profile. Estas son señales que Google mide a nivel de todo el sitio, no de una página suelta, así que ninguna cantidad de contenido en la página de Quillota por sí sola la compensa del todo.
- **Conclusión:** no hay que copiar el sitio de ninguno de los dos. Sí conviene copiar el patrón de URL/título/encabezados por comuna, y sí conviene invertir en contenido real (no inventado) por zona.

---

## 2. Qué se construye, y qué no

**Sí:**
- Páginas nuevas por comuna (`aycmip.cl/control-de-plagas-en-[comuna]/`) y por comuna + servicio (`aycmip.cl/control-de-plagas-en-[comuna]/[servicio]/`), generadas a partir de una sola plantilla.
- Metatags, título, H1 y un par de H2 con la comuna y el servicio, más un breadcrumb tipo `Inicio > Cobertura V Región > [Comuna]`.
- Una etiqueta de origen en el cotizador para saber de qué página vino cada cotización.

**No:**
- No se toca la landing actual ni las 9 páginas de servicio en su contenido central, ni la lógica del cotizador.
- No se inventan testimonios ni se declara una sede física en comunas donde AyC no tiene oficina (evita el riesgo de contenido falso y de infringir las normas de Google Business Profile).
- No se lanzan las 36 comunas de una vez.

---

## 3. Qué contenido real ponemos por comuna (candidatos, se decide con Francisco)

AyC ya cubre toda la Quinta Región, así que la pregunta no es "¿tenemos cobertura ahí?" (sí la hay), sino qué bloque de contenido real y automatizable se puede replicar por comuna sin inventar nada. Candidatos para conversar hoy:

- **Cifra real de servicios, con cuidado.** Un número bajo por comuna (ej. "3 servicios en Quillota") juega en contra, no a favor, se lee como negocio chico. Mejor usar un total agregado a nivel región ("cientos de servicios en la V Región desde [año]") en vez de desglosar comuna por comuna, salvo que el volumen real en alguna comuna puntual sea lo bastante alto como para que valga la pena mostrarlo ahí. Se revisa con el dato real de CentralMIP/base de clientes antes de decidir.
- **Confirmación explícita de cobertura + tiempo de respuesta**, usando los mismos tiempos que ya maneja el cotizador (48h normal / 24h urgente / hoy emergencia).
- **Distancia y tiempo de traslado desde la base de operaciones.** En vez de un mapa de "radio de cobertura" (no tiene sentido si el radio real cubre toda la región y alrededores), mostrar algo concreto: "Desde nuestra base hasta [comuna]: ~X km, llegamos en ~Y horas". Es información real y útil para alguien decidiendo si los llama. **Pendiente:** necesitamos que Francisco confirme la dirección/ciudad base de Ángel para calcular esto por comuna.
- **Comunas vecinas atendidas, pero como enlazado técnico, no como contenido para el usuario.** Tiene razón en que no aporta nada a una persona ver "también atendemos en La Cruz" en la página de Quillota, es obviamente el mismo sitio. Se deja como un bloque chico en el footer (texto pequeño, tipo "Zonas cercanas: La Cruz · La Calera · Hijuelas"), solo para que Google encuentre y enlace todas las páginas nuevas entre sí, no como algo pensado para que el usuario lo lea.
- **1-2 preguntas de FAQ con la comuna** (ej. "¿Atienden zonas rurales de X?"), con respuesta genérica reutilizable.
- **Precio de referencia y garantía**, iguales a los que ya están en la home, repetidos en cada página (refuerzan la keyword sin inventar nada nuevo).
- **A evaluar con Francisco, solo si es verídico:** si el tipo de zona (agrícola, costera, urbana densa) realmente predice qué plaga es más frecuente ahí, según lo que ve Ángel en terreno. Si no hay un patrón real y confirmado, se deja fuera, no se supone.

---

## 4. Plan de trabajo

| Paso | Qué incluye |
|---|---|
| **1. Reordenar el repositorio** | Sacar a una carpeta compartida todo lo que hoy se repetiría entre páginas (imágenes, CSS, componentes), para no duplicar el mismo archivo cientos de veces. |
| **2. Plantilla base** | Limpiar la landing y las páginas de servicio actuales, y convertirlas en una plantilla con variables (comuna, servicio) en vez de HTML fijo. |
| **2.a Secciones de SEO local** | Dentro de esa plantilla, secciones que repiten comuna + servicio de forma útil para el usuario (sectores cubiertos, encabezados locales), no relleno artificial. |
| **3. Generador** | Instrucciones y función que toman la plantilla + una lista de comunas/servicios y producen todos los sitios automáticamente. |
| **4. Empaquetado y entrega** | Juntar todos los sitios generados en un `.rar` para mandar a Miguel y que los suba al hosting. Incluye probar que las URLs carguen sin `index.html` visible (`aycmip.cl/termitas` en vez de `aycmip.cl/termitas/index.html`), como en Megaplaga/Neoplagas. **Esto depende de cómo esté configurado el servidor de Miguel, hay que confirmarlo con él antes de comprometer fecha.** |
| **Cotizador** | Agregar un identificador único (`data-source`) por página generada, para saber desde cuál llegó cada cotización. La conexión con la planilla de cotizaciones ya existe, no hay que construirla de nuevo, solo verificar que registre esta columna. |

---

## 5. Alcance: cuántos sitios

**Universo completo:** 36 comunas continentales de la Región de Valparaíso × 9 servicios existentes (arañas, avispas, chinches, cucarachas, hormigas, mosquitos, palomas, ratones, termitas) = 324 páginas combinadas, + 36 páginas de comuna sola, + 9 de servicio (ya existen) + home ≈ **370 páginas** si se cubriera todo de una vez.

**Recomendación:** no lanzar las 36 comunas juntas, aunque haya cobertura en toda la región. Definir hoy con Francisco una **Fase 1** priorizada por otro criterio: población/volumen de búsqueda estimado, dónde ya compiten fuerte Neoplagas/Megaplaga, o cercanía a la base de operaciones (para el dato real de tiempo de respuesta). El generador hace que ampliar de Fase 1 al resto sea repetir el mismo proceso, no reconstruir nada.

### Comunas de la Región de Valparaíso (para marcar cuáles entran en Fase 1)

| Provincia | Comunas |
|---|---|
| Valparaíso | Valparaíso, Viña del Mar, Concón, Quintero, Puchuncaví, Casablanca |
| Marga Marga | Quilpué, Villa Alemana, Limache, Olmué |
| San Antonio | San Antonio, Cartagena, El Tabo, El Quisco, Algarrobo, Santo Domingo |
| Quillota | Quillota, La Calera, Hijuelas, La Cruz, Nogales |
| Petorca | La Ligua, Cabildo, Petorca, Zapallar, Papudo |
| San Felipe de Aconcagua | San Felipe, Llay-Llay, Putaendo, Santa María, Catemu, Panquehue |
| Los Andes | Los Andes, San Esteban, Calle Larga, Rinconada |

*(Se excluyen Juan Fernández e Isla de Pascua, son islas sin alcance de servicio real.)*

**A considerar aparte, solo si hay cobertura real confirmada:**
- Región Metropolitana (límite con Valparaíso): Til Til, Curacaví, María Pinto, Melipilla, San Pedro, Alhué.
- Región de Coquimbo (límite con Petorca): Los Vilos, Illapel, Canela.

---

## 6. Riesgos a conversar con Francisco

- **Contenido duplicado:** si cada página de comuna es solo un find-replace del nombre, Google puede tratarlas como páginas de baja calidad y sacarlas del índice. Por eso la sección 3, hay que salir de la reunión con al menos 2-3 de esos bloques reales confirmados, no solo el find-replace.
- **URLs limpias dependen del servidor de Miguel**, no de nosotros. Hay que confirmar con él si el servidor puede servir `carpeta/` sin mostrar `index.html` antes de prometer esa fecha.
- **Con 370 páginas posibles, Google no las indexa todas de inmediato.** Por eso la Fase 1 acotada, no es solo un tema de presupuesto, es de cómo indexa Google.
- **No es una promesa de ranking #1.** Es una apuesta razonable basada en lo que ya le funciona a la competencia, no una garantía.

---

## 7. Presupuesto de trabajo

Tres bloques de cobro, separados porque son entregables distintos:

**1. Análisis SEO + plan de trabajo — $25.000 CLP.**
Tarifa de sesión de asesoría, igual que las anteriores. Ya cubre el análisis competitivo (Neoplagas/Megaplaga) y este documento.

**2. Construcción de los sitios web.**
El alcance esta vez es grande (no es 1 página, son decenas), así que separamos precio fijo de precio variable en vez de un número único:

| Parte | Qué es | Costo |
|---|---|---|
| Setup técnico | Reordenar repositorio, plantilla base con las secciones de SEO local, generador, tracking de origen en el cotizador. Trabajo de una sola vez, no se vuelve a cobrar aunque después se agreguen más comunas. | $180.000 - $220.000 CLP |
| Primer lote (Fase 1) | Generación + empaquetado + entrega a Miguel de las primeras comunas, sugerido hasta 8 para partir (a confirmar con Francisco hoy). | $150.000 - $180.000 CLP |
| **Total sugerido hoy** | | **≈ $350.000 CLP** |
| Comunas adicionales, más adelante | Una vez que el generador ya existe, agregar comunas nuevas es mucho más barato que el setup. | $15.000 - $20.000 CLP por comuna |
| Subpáginas de servicio nuevas (Moscas, Garrapatas, Sanitización) | Si Francisco las pide, es contenido y diseño nuevo desde cero, no generación por comuna. **Fuera de este presupuesto.** | Se cotiza aparte |

*Los rangos se cierran en la sesión según cuántas comunas entren en la Fase 1.*

**3. Análisis y mantenimiento a futuro — a definir, cobro aparte.**
Hay un tema técnico pendiente de resolver, no de cobrar todavía: hoy GA4 y Clarity funcionan con una sola instalación para todo el sitio, así que agregar el tag en cada página nueva no cuesta extra, sale de la misma plantilla. Lo que sí es trabajo nuevo es construir una forma de ver el desempeño **por comuna** (tráfico, cotizaciones, conversión) en vez de revisar cada página suelta a mano, esto conecta directo con el Dashboard BI que ya estaba pendiente en el roadmap (Fase 3). Se cotiza aparte una vez que la Fase 1 esté en producción y haya datos reales que mostrar, no hoy.

---

## 8. Próxima sesión

Revisar Fase 1 ya construida y en producción, con datos reales de tráfico/cotizaciones por comuna (gracias al tracking de origen del cotizador), antes de decidir si se amplía a más comunas.
