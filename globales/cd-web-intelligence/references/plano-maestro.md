# Plano maestro · contrato entre investigador, diseñador y desarrollador

## Entregable único por proyecto (rellenar, no copiar literalmente)
1. Resumen: negocio, nicho/ubicación, objetivo principal, conversión secundaria, público/tareas, fuentes y restricciones aprobadas.
2. Diagnóstico: problema, oportunidad, objeciones, propuesta de valor, prueba de cada afirmación y faltantes. Línea base si disponible.
3. Investigación: al menos cinco referentes relevantes, búsqueda e intención, evidencia local, mapa de competencia (sin copiar identidad), tabla de hallazgos y grado de respaldo.
4. Estrategia: CTA principal por página + secundarios no competidores; recorrido entrada → comprensión → confianza → decisión → confirmación. Diseña recuperación de errores, rutas alternativas y contacto accesible.
5. Arquitectura: URL/slug, intención, función, titular H1, sección necesaria, CTA, enlaces internos, contenido/propietario, requisitos metadata/indexabilidad. Si hay SEO Blueprint aprobado, reutilizar; no crear páginas duplicadas sin una intención distinta.
6. Wireframes responsivos: describe bloques en orden móvil/escritorio. Hero: oferta concreta, relevante, prueba verificable cuando aplique, CTA y activo adecuado. Después barreras y respuestas en orden de decisión. Navegación: nombres familiares, foco visible, estados menú abierto/cerrado. Sin pantallas intersticiales innecesarias.
7. Sistema visual: tokens CSS de color HEX por rol (fondo, tinta, primario, acción, foco, error/éxito); contrastes medidos de pares normales, hover y focus; verifica indicador de foco frente al control y superficies adyacentes, no solo contra fondo; si el anillo simple es insuficiente, prueba foco doble con separador y contorno contrastados, verificando cada adyacencia. Tipos/weights/licencia/fallback; escala y espacios, geometría/radio, sombras, iconografía SVG coherente y labels accesibles. Fotos: sujetos, escena, encuadre, iluminación, formatos/aspectos, derechos y texto alternativo según función. Ofrece dos rutas solo si plantean decisión material; elige y documenta con hipótesis de prueba.
8. Copy por bloque: promesa específica respaldada, prueba, detalle, objeciones, microcopy (incluye error, espera, confirmación), CTA con verbo. No usar incentivo falso. Localización CRC/₡, dirección/horarios reales, trato según marca.
9. Especificación de componentes: props/contenidos, estados default/hover/focus/disabled/loading/error/empty/success, navegación por teclado, layout responsive, variantes y límites. Reutiliza sistema existente.
10. Ingeniería/SEO: stack, entorno, assets y tamaños, presupuestos de transferencia/JS/imágenes definidos según dispositivo y red; HTML semántico, metadatos, sitemap/robots/canonical adecuados, redirecciones, WCAG 2.2 AA, CWV, privacidad, seguridad y mantenimiento. No declarar aprobación de mediciones no ejecutadas.
11. Medición: evento principal y denominador, eventos de diagnóstico, guardas (errores/fricción, accesibilidad), aprobación de recogida de datos. Prueba de tarea móvil y escritorio, A/B solo si viable.
12. Criterios de aceptación y salida: casos de prueba verificables, archivos, responsables, bloqueos; no despliegue implícito.

## Tabla obligatoria de trazabilidad
| ID | Necesidad/objeción | Evidencia observable o estudio | Decisión visual/técnica | Alternativa | Prueba medible | Alcance/estado |
|---|---|---|---|---|---|---|
| EJ-01 | Cliente urgente necesita contactar | Confirmación de negocio + inspección móvil de referentes | Botón llamar visible y número de respaldo | Hero con carrusel (descartado por pasos extra) | Encontrarlo y activar llamada de prueba sin enviar llamada real | Hipótesis a validar |

## Brief ejecutable (ejemplo hipotético, no plantilla universal)
Pizzería de barrio: pedido por WhatsApp, menú validado, zona y horario. Móvil: nombre y zona → pizza real y desde/precio solo aprobado → CTA Ver menú → menú de categorías/filtros → pedido claro → entrega/horario → mapa/contacto. Desktop conserva jerarquía en dos columnas. Plan de contraste de CTA sobre fondo; imagen AVIF/WebP con fallback, no texto incrustado en imagen. Evento de clic WhatsApp no es venta; confirmación de pedido separada. Prueba cinco tareas (encontrar precio, ingredientes, modalidad, ordenar, recuperar error) con datos de ejemplo y sin realizar pedido real.
