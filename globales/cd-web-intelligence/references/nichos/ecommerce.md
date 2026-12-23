# E-commerce
Fecha base: 23/12/2026. Candidatos de diseño HIP para investigar, no efecto demostrado. Verifica contraste y marca; no atribuyas CSS, CWV, ventas, móvil ni accesibilidad a una página por su extracción textual.

## Matriz operativa
| Nicho / objetivo | Cliente, necesidad/barreas y estado | Dirección visual candidata (H) | Arquitectura y copy / CTA / confianza (O→H) | Validación / riesgos |
|---|---|---|---|---|
| E-commerce: compra completada y rentable | Visitante explora categoría, sabe qué producto necesita o repite pedido. Barreras disponibilidad, precio total, variantes, calidad, plazo, costo envío, devoluciones, desconfianza de pago; desea claridad y seguridad. | Fondo #FFFFFF o #F8FAFC, texto #1F2937, color primario #075985; un solo acento CTA candidato #166534. Formas simples y rejilla uniforme, tarjetas comparables, tipografía de alta legibilidad decimal; fotografía real frontal y contexto de uso, zoom controlado; iconos con texto para carrito, búsqueda, entrega y cambio; densidad media-alta según catálogo, con filtrado claro. | Búsqueda, familias/tareas de compra, categorías y filtros relevantes, ficha con características reales, variaciones, precio total, existencia, envío y devolución, compra fácil o cotización si no hay checkout. CTA agregar/comprar según capacidad real y guardar/repetir sólo si útil; razón social, contacto, devoluciones explícitas y reseñas auténticas. WB07–11. | Usabilidad: localizar SKU y variante, calcular costo entrega, encontrar política y terminar compra en móvil. Métricas añadir/carrito, inicio y fin checkout, ingreso/margen, tickets de soporte, devoluciones. Riesgos: costos ocultos, countdown falso, pop-up invasivo, fotos irreales, filtros irrelevantes, resultados muertos. |

## Referentes primarios (observación semántica)
| ID | Nicho / sitio / URL | Hallazgo documentado en página y aprendizaje no causal |
|---|---|---|
| WB07 | Ecommerce — [IKEA USA](https://www.ikea.com/us/en/) | Inicio con ofertas por categoría de estancia y productos de temporada; enlaces a promociones; categorías de muebles y artículos para hogar. Alt confirma fotos de productos situados en habitaciones concretas y fichas con nombre/medidas. Distinguir foto de ambiente para imaginar uso y foto descriptiva para verificar el producto. |
| WB08 | Ecommerce — [Patagonia](https://www.patagonia.com/home/) | Guía estacional para regalos, productos por mujeres/hombres/niños/equipo; información de envío, garantías y contenidos de impacto; imagen descrita de surfista en entorno real y guías deportivas. Une catálogo a contexto de uso, políticas y valores de marca; no extender promesas ambientales sin evidencia. |
| WB09 | Ecommerce — [Decathlon America](https://www.decathlon.com/) | Navegación por deporte y tipo de persona, subcategorías de la actividad y productos con denominaciones técnicas; ofertas, tarjetas de productos y novedades observadas en página. Ayuda a usuarios que buscan por actividad o artículo; controlar complejidad del menú. |
| WB10 | Ecommerce — [Apple Store](https://www.apple.com/store) | Búsqueda, principales familias de producto; sección de novedades con precios y opciones de cuota; apartados de personalización, ofertas y regalos. Alt de recurso promocional navideño identifica elementos gráficos y algunas tonalidades; NO representa paleta general. Lección: combinar categorías claras, precio de entrada y diferencia entre variantes. |
| WB11 | Ecommerce — [Walmart Costa Rica](https://www.walmart.co.cr/) | Buscador, cómo comprar, teléfono nacional, listas, cuenta, pedidos, carrito, rebajas y categorías cotidianas. No se pudo verificar hero visual ni checkout mediante extractor. Para mercados locales: facilitar descubrimiento de producto, recompras, ayuda y canal de soporte, adaptar surtido y términos al país. |

Antes de decidir en el negocio real, confirma objetivo, público y oferta; inspecciona páginas rendereadas actuales, especialmente móvil, y prueba la ruta a conversión.

## Muestra visual de escritorio (OBS-visual)
Chrome 1363×936, 23/12/2026. Observación puntual; sin móvil, WCAG integral, CWV, conversión.
- WB11
- https://www.walmart.co.cr/
- Dos bandas azules visuales no medidas, buscador blanco/lupa amarilla, categorías iconos lineales azules en círculos con texto; body #FFFFFF, cabecera #FFFFFF BogleWeb/Montserrat 13–14px, menú #3F3F40 Fabriga 16px. Parte baja y algunos iconos sin renderizar, hero/catálogo no juzgados.
