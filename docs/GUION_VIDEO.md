# Guion del video explicativo · PetCare Actividad 3 (v2, plataforma real)

Duración objetivo: **6–8 minutos**. Grabación recomendada: pantalla + narración propia (OBS o la grabadora de pantalla del navegador). Este guion presenta el **sistema real desplegado en producción** (https://petcare.nanohexalia.com), que evolucionó del prototipo de GitHub Pages durante el curso. Estructura alineada con la rúbrica: funcionamiento, decisiones de diseño, valor agregado, herramientas de Design Thinking, impacto de esas herramientas en el MVP, y resultados de pruebas con mejoras.

Preparación antes de grabar: dos navegadores o perfiles (uno como cliente con la cuenta demo, otro como negocio), la cuenta del negocio con reservas Solicitadas pendientes para la demo, y los docs del repo abiertos en pestañas.

## Bloque 1 — Apertura y problema (0:00 – 1:00)

- Presentar el proyecto: PetCare, plataforma de servicios para mascotas con dos roles: **propietarios de mascotas (clientes)** y **negocios proveedores de servicios** (veterinarias, estéticas).
- Recordar el problema definido en la fase de análisis (A1) y las personas/usuarios objetivo que salieron de la empatía.
- Título en pantalla: "MVP funcional en producción · reserva de servicios con estados".
- Señalar la evolución honesta: "nacimos como prototipo local y hoy operamos como sistema real con cuentas, base de datos y dominio propio".

## Bloque 2 — Funcionamiento del sistema real (1:00 – 3:30) · grabar pantalla

Demo guiada en https://petcare.nanohexalia.com (tener sesiones ya abiertas para no esperar validaciones):

1. **Catálogo público y buscador**: mostrar el catálogo con los negocios, sus servicios, precios y reseñas agregadas; probar el buscador con una palabra (señalar el contador de resultados y el vacío honesto "No encontramos...").
2. **Registro y login**: crear una cuenta en vivo (radios de tipo de cuenta, dirección obligatoria, check de WhatsApp que oculta el campo alterno); señalar el ojo para ver la contraseña y el mensaje legal con el aviso de privacidad (Ley 1581).
3. **Reserva completa**: entrar como cliente → reservar un servicio → elegir fecha y horario (señalar que los turnos ocupados no se ofrecen) → confirmar → estado "Solicitada" en Mis reservas.
4. **Rol negocio**: cambiar al otro navegador → dashboard del negocio → cola de reservas → **confirmar** la solicitud (señalar que el turno queda tomado y el cliente ve el cambio de estado) → **rechazar** otra (señalar que el turno se libera para otra reserva).
5. **Atención y CRM**: completar una atención; mostrar el CRM de clientes y el alta asistida: el negocio registra al cliente del mostrador con su mascota.
6. **Cuenta y seguridad**: en Mi cuenta, cambiar la contraseña (pide la actual); mencionar la recuperación por correo con respuesta anti-enumeración.
7. **Persistencia real**: recargar y cambiar de dispositivo si es posible: "los datos viven en una base de datos PostgreSQL real, con sesiones firmadas; no es localStorage".

## Bloque 3 — Decisiones de diseño (3:30 – 4:45)

- **Identidad visual conservada del prototipo**: mismos tokens y UIKit de la guía de estilos de A2 (coherencia prototipo→producto real).
- Decisiones concretas, cada una con su porqué:
  - Regla BR-06 heredada y reforzada: **nunca dos reservas confirmadas en el mismo horario** (reclamación atómica del turno con bloqueo de fila e índice único en la base de datos).
  - Aislamiento por negocio (multi-tenant): cada negocio solo ve y toca sus reservas, clientes y agenda.
  - Cancelación en dos pasos (acción destructiva) y mensajes honestos de error (409 de turno tomado en otra ventana).
  - Privacidad por diseño: consentimiento previo al tratamiento de datos (Ley 1581), teléfono y dirección validados, contraseñas con hash Argon2.
- Mostrar brevemente en pantalla el UIKit y los artefactos (User Flow v2 y CJM v2).

## Bloque 4 — Design Thinking y metodología ágil (4:45 – 6:00)

- Cómo las herramientas de Design Thinking impactaron el producto: empatía/personas → requisitos e historias de usuario → prototipo A2 → MVP con trazabilidad requisito-pantalla (mostrar docs/TRACEABILITY.md).
- Metodología ágil: iteraciones v0.3 a v0.10 del prototipo con la estructura **hallazgo → decisión → commit** (mostrar docs/RETROSPECTIVA_AGIL.md y el historial de commits en GitHub), y la evolución posterior: del prototipo al sistema real en cortes verticales (cada corte = requisito → diseño → construcción → revisión → despliegue).
- Control de versiones: repos en GitHub con historial verificable de cada iteración.

## Bloque 5 — Pruebas y mejoras (6:00 – 7:15)

- **Batería automatizada**: más de 240 pruebas end-to-end y de dominio que cubren los flujos de reserva, estados, autorización y regresiones (mostrar el repo con la suite en verde).
- **Auditoría integral previa a la entrega**: método de revisión por campos (autorización, lógica transaccional, lógica de negocio) con sondas dinámicas contra base de datos de prueba; citar un hallazgo corregido: el rechazo de una reserva no liberaba el turno (quedaba ocupado para siempre) y se curó liberando el turno en la misma transacción.
- **Evaluación heurística** (Nielsen, 10 principios): método, escala de severidad, documentada rotulada como evaluación de experto (docs/usabilidad/EVALUACION_HEURISTICA.md); citar 2 hallazgos corregidos.
- **Pruebas con usuarios del perfil objetivo**: sesiones moderadas con el protocolo del kit (consentimiento, guion, hoja de registro, SUS) y las mejoras implementadas a partir de ellas (citar las reales según RESULTADOS.csv).

## Bloque 6 — Valor y cierre (7:15 – 8:00)

- Valor agregado: flujo completo de reserva con estados en un solo lugar, sistema real en producción con dominio propio (no una maqueta), datos por usuario y mascota, agenda confiable para el negocio y honestidad de alcance.
- Cierre: qué viene después (backlog: verificación de correo, planes y reportes del negocio, marketplace) mostrando docs/BACKLOG.md.
- Despedida con la URL del sistema (https://petcare.nanohexalia.com) y del repositorio en pantalla.

## Checklist de coherencia antes de grabar

- [ ] Sistema en producción con la última versión desplegada (verificar https://petcare.nanohexalia.com antes de grabar).
- [ ] Sesión de cliente con una mascota ya registrada y otra creada en vivo; sesión de negocio con al menos 2 reservas Solicitadas para confirmar y rechazar.
- [ ] RESULTADOS.csv y análisis de las sesiones con usuarios ya diligenciados (Bloque 5 se narra con datos reales).
- [ ] User Flow v2 y CJM v2 visibles (figma/ del repo, también insertados en el informe).
- [ ] Historial de commits de GitHub a mano para mostrarlo en 10 segundos.
- [ ] Si alguna mejora del sistema no alcanza a entrar en la grabación, narrarla con el repo en pantalla; no grabar funciones que no estén desplegadas.
