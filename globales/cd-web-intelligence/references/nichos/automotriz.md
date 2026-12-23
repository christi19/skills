# Servicios automotrices
Fecha base: 23/12/2026. Candidatos de diseño HIP para investigar, no efecto demostrado. Verifica contraste y marca; no atribuyas CSS, CWV, ventas, móvil ni accesibilidad a una página por su extracción textual.

## Matriz operativa
| Nicho e IDs | Audiencia, necesidad, estado emocional y objeciones | Candidato visual y por qué (H) | Arquitectura, texto, CTA y seguridad | Validación |
|---|---|---|---|---|
| Servicios automotrices D11–15 | Persona con mantenimiento programado o avería; busca confiar vehículo, precio, disponibilidad y explicación diagnóstica. Dudas de cobro extra, piezas falsas, tiempo fuera de servicio o garantía. | Fondo #F6F8FA, texto #15232D, acento azul #1A5276 o terracota #9E3F27 según marca. Fichas rectangulares por servicio, forma de botones consistente; sans legible, cifras grandes sólo cuando relevantes, fotos reales de taller, herramientas y técnicos trabajando. Iconos freno/aceite/batería más texto; densidad media. | Identificar necesidad, sucursal más cercana, marca/modelo únicamente si se necesita. Horario, precio desde con condición explícita, estimación y cita, diagnóstico previo y evidencia, capacitación/garantía comprobables. CTA reservar cita/cotizar; no forzar cuenta ni vender servicio innecesario. | Encontrar servicio, citar en móvil y entender garantía. Medir reserva iniciada/completada, asistencia real, cancelaciones y reclamos por precio. Ensayo de reserva directa vs cotización asistida. |

## Referentes primarios (observación semántica)
| ID | Nicho / empresa y URL exacta | Observación verificable y deducción limitada |
|---|---|---|
| D11 | Automotriz / [Firestone Complete Auto Care](https://www.firestonecompleteautocare.com/) | CTA agendar reiterado, menú por servicio (frenos, motor, aceite, alineación), tienda, cotización, garantía/ofertas. Selector año/marca/modelo y ZIP para compatibilidad/precio; ficha local con horarios, teléfono, mapa e imagen identificada de tienda. |
| D12 | Automotriz / [Midas](https://www.midas.com/) | Menú de cita, cupones, llantas, estimar reparación. Localizador por postal/ciudad y servicios por falla/sistema (frenos, aceite, llantas, batería, etc.). Garantías y financiamiento. La página extraída advierte JS deshabilitado; no afirmar cómo se renderiza en navegador normal. |
| D13 | Automotriz / [Jiffy Lube](https://www.jiffylube.com/) | Titular de servicio rápido, cupón y oferta cambio de aceite con promesa temporal declarada; artículos prácticos. Alt describe auto saliendo del taller, técnico cambiando aceite, batería, frenos. Vincular rapidez al tiempo real medido, no reproducir promesa ajena. |
| D14 | Automotriz / [Meineke](https://www.meineke.com/) | Lista de servicios frecuentes, e-inspección para explicar falla y reparación, recompensas y empleos. Alt de resultados de inspección. Patrón: reducir asimetría de información con evidencia visual y diagnóstico. |
| D15 | Automotriz / [Purdy Center CR](https://www.purdycenter.cr/) | Titular taller multimarca, CTA solicitar cita, 3 cifras declaradas (centros/marcas/años), logotipos marcas autorizadas, imágenes descritas de mecánica y servicios; asesor, ubicación, horarios, teléfono y mapas. Adaptar reserva local sencilla, acreditaciones y marcas sólo comprobadas. |

Antes de decidir en el negocio real, confirma objetivo, público y oferta; inspecciona páginas rendereadas actuales, especialmente móvil, y prueba la ruta a conversión.

## Muestra visual de escritorio (OBS-visual)
Chrome 1363×936, 23/12/2026. Observación puntual; sin móvil, WCAG integral, CWV, conversión.
- D15
- [Purdy Center](https://www.purdycenter.cr/)
- Header blanco; hero gradiente navy visible en captura, hero Montserrat 51.2px/800 blanco #FFFFFF. Body texto #303368, H2 #1B1F52. CTA “Sacá tu cita” fondo #FAC707 texto #1B1F52, radio 8px, 16px/700; icono calendario; tres números declarados de respaldo bajo CTA; burbuja verde WhatsApp. Navegación 13px/600.
- Servicio principal y CTA se reconocen sin depender de foto; excelente distinción visual entre CTA comercial y nav. No replicar cifras. Es ejemplo de branding navy+amarillo frente a otros automotrices; los colores son marcas, no prueba psicología universal.
