# Rúbrica de auditoría · 100 puntos (propuesta CD Digitales, no estándar científico)

Aplicar a alcance representativo, identificar URL, build, dispositivo/red, navegador, fecha, herramientas y evidencia. No redondear falsos resultados. Cada criterio recibe 0 (falla), 0,5 (parcial) o 1 (cumplimiento evidenciado) por los subcriterios explícitos; pondera por promedio de subcriterios evaluados. Lo no medido se registra N/M, nunca se considera aprobado. Reporta cobertura (peso evaluado/100) y puntuación sobre peso evaluado; no extrapoles a 100 ni emitas GO si falta un control crítico.

| Dimensión | Peso | Criterios subevaluables |
|---|---:|---|
| Comprensión del consumidor | 10 | propósito/público confirmado; tarea prioritaria; objeciones y señales justificadas |
| Coherencia con nicho y marca | 10 | diferenciación y activos reales; dirección adaptada con referentes; coherencia de tokens y tono |
| Calidad visual | 10 | jerarquía legible; consistencia y composición; fotografía pertinente y responsiva |
| Claridad comercial | 10 | oferta y contacto comprensibles; CTA con destino correcto; precios/condiciones/evidencia verídicos |
| Usabilidad | 12 | tarea primaria sin bloqueos; navegación móvil/escritorio; recuperación de estado/errores |
| Accesibilidad | 12 | teclado/foco/semántica; contraste/zoom/reflow; formularios/alternativas/labels |
| Persuasión ética y potencial de conversión | 10 | ausencia de engaño; fricción razonable; prueba y medición de decisiones sin prometer resultados |
| SEO | 9 | páginas/intención + títulos y enlaces; indexabilidad/canonicals/robots; datos locales/estructurados verificables |
| Rendimiento | 9 | presupuestos acordados; medición de laboratorio reproducible; CWV de campo cuando existan |
| Calidad técnica, privacidad y seguridad | 8 | formularios/estados; no secretos/exposición; mantenimiento y regresiones |
| Total | 100 | |

**Decisión interna provisional** (pesos y umbral diseñados para CD Digitales, no inferidos de estudios): GO heurístico si ≥85/100 con cobertura completa de controles pertinentes, ningún crítico, y tarea clave probada. 70–84: correcciones y retest. <70: NO-GO. Si falta medición esencial, PARCIAL/PENDIENTE, independientemente del cálculo. No confundir este GO con certificación WCAG, seguridad integral ni resultado comercial. Datos reales de campo requieren tiempo y tráfico; si aún no existen, marca campo pendiente y separa GO técnico/heurístico de validación comercial.

## Fallos críticos (bloquean GO, incluso con nota alta)
- CTA/conversión principal imposible o incorrecta (teléfono/dominio/precio/ubicación falsos u obsoletos, pago o formulario roto).
- Datos personales/secretos expuestos, transmisión insegura o pérdida/corrupción de datos; contenido engañoso/consentimiento forzado.
- Navegación esencial inaccesible por teclado, foco atrapado, texto o acción indispensable ilegible, zoom/reflow impide tarea. Incumplimiento WCAG A/AA confirmado en función esencial.
- Página principal/función crítica no carga en móvil representativo; errores JS bloqueantes; ruta no autorizada o sitio incorrectamente noindex si debía ser indexable.
- Afirmaciones de salud/finanzas/seguridad no verificadas, precios/certificaciones ficticios, derechos de imágenes no resueltos.
- Falta de autorización de publicación o alcance, o datos comerciales no confirmados que hacen inviable el flujo.

## Pruebas reproducibles
- Capturas/inspección en 320/390/768/1440 CSS px (métricas propuestas de proyecto; más tamaños según audiencia), zoom 200%, teclado Tab/Shift+Tab/Enter/Escape, lector de pantalla si disponible; herramientas automáticas complementan la inspección manual.
- Tarea real con inputs sintéticos: iniciar, encontrar, comparar, contactar, formulario con error+éxito, back/refresh, rutas/404; nunca realizar compra, enviar mensajes o exponer datos sin autorización.
- SEO: respuesta HTTP, title/H1/robots/canonical/sitemap, URLs renderizadas y enlazables, Search Console si autorizada, datos estructurados con validador oficial. Indexación y ranking no garantizados.
- Lighthouse/PageSpeed o equivalente con configuración repetible; laboratorio varias corridas, reportar mediana/variación, no comparar sesiones distintas como causalidad. CWV p75 campo por dispositivo: buenas LCP ≤2,5 s, INP ≤200 ms, CLS ≤0,1 según web.dev; ausencia de datos no es éxito. Rendimiento no se sustituye por score Lighthouse único.
- Seguridad: dependencias/secretos, inputs/validación servidor, HTTPS, permisos mínimos, datos/retención, controles proporcionales; no ejecutar escaneo invasivo sin autorización.
- Entrega de auditoría: hallazgo | evidencia | severidad | impacto en tarea | corrección | responsable | retest | puntuación. Antes de publicar, repetir pruebas críticas y obtener permisos necesarios.
