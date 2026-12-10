# Retrospectiva ágil · PetCare Actividad 3

**Metodología aplicada:** iteraciones cortas sobre el MVP (WIP = 1), estructura fija **hallazgo → decisión → commit → verificación**, con Definition of Done binaria por iteración (QA estático `node --check` + prueba de lógica cuando aplica + QA visual en el sitio publicado). El hallazgo puede venir del QA visual del owner (nano), de la evaluación heurística o del uso real. Todo el registro operativo detallado vive en `docs/QA_STATUS.md`; esta retrospectiva lo consolida como evidencia de metodología ágil para la entrega.

## Iteraciones del MVP (rama main, repo público)

| Iteración | Commit | Origen del hallazgo | Decisión | Verificación |
|---|---|---|---|---|
| MVP base (v0.1) | `d4a127c` | Diseño A2 → MVP funcional | Reserva con estados sobre localStorage (`petcare_db_v1`), sin tocar la maquetación de A2 | QA estático + prueba de lógica PASS |
| v0.3 | `8c39e93` | QA visual del owner (Fases 0–D PASS) | Nota sincronizada con mascota; slots confirmados deshabilitados "· ocupado"; preselección desde borrador; cancelación en dos pasos (acción destructiva) | QA visual owner PASS |
| v0.4 | `0d4810e` | QA visual (datos estáticos vencidos) | Fecha de hoy y catálogo real en buscar; próximas reservas reales en ambos tableros | QA estático PASS |
| v0.5 | `6335149` | Hallazgo del owner: anotaciones de diseño visibles en producto | Sin códigos RF/HU ni notas "UX:" en la interfaz; ui-kit las conserva como documentación; aviso de portada honesto | QA visual owner: APROBADA |
| v0.6 | `ee4b858` | QA del owner: cuentas hardcodeadas y tarjeta demo | Registro real con validación; login valida credenciales contra la base; preselección = última cuenta creada; portada sin tarjeta demo | QA estático + lógica PASS |
| v0.7 | `c7e7fe2` | **Evaluación heurística** (Nielsen, 7 hallazgos) | Slots ocupados marcados en servicio; radios de rol retirados del login; "Cerrar sesión" en navegación; toasts de mascotas honestos. Severidad promedio 2,1 → 0,6 | `node --check` PASS; QA visual owner |
| v0.8 | `ee10163` | QA del owner: "Hola, Laura" hardcodeado | Saludo neutral en HTML + nombre real de la sesión desde JS | `node --check` PASS |
| v0.9 | `37e1626` | Preguntas de modelo de datos del owner | Modelo relacional: mascota→dueño, reserva→usuario+mascota, catálogo con zona/teléfono; alta real de mascotas; consultas por usuario y por mascota | `node --check` + prueba de migración PASS |
| v0.9.1 | `0ebbc7c` | QA del owner: tarjeta "Mis mascotas" del panel hardcodeada | Tarjeta del panel con las mascotas reales del usuario en sesión y estado vacío honesto | `node --check` PASS |
| v0.9.2 | `cb3c307` | QA del owner: mascotas demo visibles pese a recarga fuerte | Causa raíz real: selector `section.card` no coincidía con `article.card`; corregido a `.card`. Lección: verificar el DOM publicado antes de atribuir al navegador | `node --check` PASS; QA visual owner (estado vacío OK) |
| v0.10 | `9b2e59b` | **Propuesta de diseño del owner** (decisión GUI del usuario) | "Mis mascotas" rediseñada: alta con pariente humano/contacto/información relevante; tabla de mascotas del usuario; "Agendar servicio" por fila con preselección `?pet=id` | `node --check` PASS; QA visual pendiente de owner |

## Aprendizajes transversales

1. **El hallazgo empuja la decisión, la decisión empuja el commit:** ninguna iteración empezó sin un hallazgo registrado; ninguna terminó sin verificación.
2. **QA visual del owner como gate:** cada iteración se publica y se verifica en el sitio real antes de darla por cerrada; el cacheo del navegador se maneja con recarga fuerte tras cada deploy.
3. **Verificar antes de atribuir:** el episodio v0.9.1/v0.9.2 mostró que reproducir el DOM publicado encuentra causas raíz que el instinto atribuye al caché.
4. **Honestidad como criterio de producto:** cada dato mostrado es real o está rotulado como fuera de alcance (toasts de edición, aviso de portada, pie de página).
5. **La persistencia local sustituye al backend sin mentir:** el pie de página declara "MVP local · datos persistidos en este navegador".

## Deuda abierta (ver BACKLOG.md)

Alta y edición de proveedores y su catálogo por parte del propio proveedor; errores en línea junto al campo en registro; edición de datos de mascota. Ninguna bloquea la funcionalidad principal del MVP.
