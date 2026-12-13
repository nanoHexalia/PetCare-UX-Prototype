# Documentación final consolidada · PetCare Actividad 3

Este documento indexa y alinea todos los entregables de la Actividad 3 (MVP funcional, video explicativo y documentación final consolidada), demostrando la correspondencia exigida entre requisitos, historias de usuario, prototipo, interfaz implementada, flujo de navegación y funcionalidad.

## 1. MVP funcional del sistema web

- **Sistema en producción:** https://petcare.nanohexalia.com (HTTPS, dominio propio, operativo). El MVP evolucionó del prototipo local a un **sistema web real con backend**: Node.js 22 + Fastify + TypeScript, base de datos PostgreSQL 17, sesiones firmadas y SSR.
- **Prototipo base (evidencia de evolución):** https://nanohexalia.github.io/PetCare-UX-Prototype/ (HTTPS, 17 páginas; localStorage, sin backend).
- **Repositorio:** https://github.com/nanoHexalia/PetCare-UX-Prototype (público, control de versiones Git/GitHub, historial de commits por iteración).
- **Funcionalidad principal:** reserva de servicios de mascotas con ciclo de estados completo (Solicitada → Confirmada/Rechazada → Completada/No_Show/Cancelada), con rol propietario (cliente) y rol proveedor (negocio): catálogo público con buscador y reseñas, registro e inicio de sesión, mascotas por dueño, reserva de turnos con horarios ocupados excluidos, cola de reservas del negocio (confirmar/rechazar), registro de atenciones (completar/no-show), CRM de clientes con alta asistida desde el mostrador, cambio de contraseña logueado y recuperación por correo con token de un solo uso.
- **Mecanismo de manejo y persistencia de datos:** base de datos PostgreSQL real (no localStorage): modelo relacional usuario/mascota/negocio/servicio/slot/reserva con transacciones, reclamación atómica de turnos (bloqueo de fila) e invariante de agenda "nunca dos reservas confirmadas en el mismo horario" (índice único). Aislamiento multi-tenant por negocio (políticas RLS) y privacidad por diseño: consentimiento previo al tratamiento de datos personales (Ley 1581 de Colombia), contraseñas con hash Argon2.
- **Interfaz:** maquetación HTML/CSS de la Actividad 2 conservada (tokens, UIKit, navegación); adaptabilidad a distintos tamaños de pantalla verificada.
- **Cuentas:** el registro público permite crear cuentas propias de cliente y de negocio; existen datos de demostración sembrados en producción (negocios, servicios y reseñas visibles en el catálogo).

## 2. Correspondencia con las fases anteriores

| Elemento de diseño (A1/A2) | Evidencia | Materialización en el MVP |
|---|---|---|
| ERS e historias de usuario | PetCare_05_ERS (Drive `___Tarea`) · docs/TRACEABILITY.md | Trazabilidad requisito → pantalla en el repo; RF/HU fuera de la interfaz de producto, en documentación |
| Personas y empatía (Design Thinking) | PetCare_01_Protocolo (Drive) | Roles del sistema: propietario de mascotas y proveedor de servicios |
| Prototipo visual y guía de estilos | Figma `8Oa7Av5IlFacpx3ZK76Dlw` · ui-kit.html · figma/wireframes | 17 páginas implementadas con los mismos tokens y componentes, conservadas en el sistema real |
| User Flow v1 | figma/PetCare_UserFlow_v1.svg | **User Flow v2** (figma/PetCare_UserFlow_v2.svg): cuentas, mascotas por dueño, selección desde tabla, slots ocupados, cancelación en dos pasos, cierre de sesión |
| Customer Journey Map v1 | figma/PetCare_CJM_v1.svg | **CJM v2** (figma/PetCare_CJM_v2.svg): recorrido actualizado al comportamiento real del MVP con mejoras identificadas |
| Flujos de solución | PetCare_04_Flujo_Solucion_Web.png (Drive) | Flujo de navegación implementado según User Flow v2 |

## 3. Metodología ágil

- **Iteraciones v0.1 → v0.10** del prototipo con estructura hallazgo → decisión → commit → verificación: docs/RETROSPECTIVA_AGIL.md (consolidado) y docs/QA_STATUS.md (registro operativo).
- **Evolución prototipo → sistema real** en cortes verticales (requisito → diseño → construcción → revisión → despliegue), cada uno con su documentación de requisitos y diseño y su despliegue verificable en producción.
- **Backlog del producto** con historias, criterios de aceptación y estados (Hecho / Deuda V2 / Fuera de alcance): docs/BACKLOG.md.
- Definition of Done binaria por iteración y por corte (QA estático + batería automatizada + verificación en el sitio publicado).

## 4. Pruebas y calidad

- **Batería automatizada:** 251 pruebas en 26 suites (end-to-end, de dominio, de seguridad RLS, de propiedad y de experiencia de usuario) que cubren los flujos de reserva, el ciclo de estados, los gates de acceso por rol y membresía, y las regresiones de cada corte; la batería se ejecuta completa contra una base de datos de prueba efímera antes de cada despliegue.
- **Auditoría integral previa a la entrega:** revisión por campos (autorización, lógica transaccional, lógica de negocio, validación de campos) con sondas dinámicas de comportamiento contra base de datos de prueba. Encontró 6 hallazgos y los 6 fueron corregidos con su prueba de regresión antes de esta entrega: confirmar/rechazar sin verificar la membresía del negocio (web y API), el rechazo que no liberaba el turno (curado liberando el turno dentro de la misma transacción), reservar con la mascota de otra persona, reservar con un servicio de otro negocio y aceptar fechas inválidas.
- **Kit completo de pruebas de usabilidad** (protocolo, consentimiento, guion del moderador, hoja de registro, SUS, plantilla de resultados y análisis): carpeta docs/usabilidad/.
- **Evaluación heurística de experto** (10 principios de Nielsen, severidad 0–4) documentada con 7 hallazgos y correcciones trazadas: docs/usabilidad/EVALUACION_HEURISTICA.md. Severidad promedio 2,1 → 0,6 tras v0.7. Rotulada como evaluación heurística, no como prueba con usuarios.
- **Pruebas con usuarios del perfil objetivo:** kit completo listo para ejecutar las sesiones moderadas conforme al protocolo; **estado: pendiente de ejecutar** (reclutamiento en curso). Cuando se realicen, los resultados y dificultades se registrarán en docs/usabilidad/RESULTADOS.csv con su análisis, y este documento se actualizará. **Regla dura:** esta sección solo se escribe con datos reales; sin sesiones ejecutadas no se reportan resultados de usuarios.
- Mejoras transversales ya derivadas de evaluación heurística y del QA con el owner: botón "Cerrar sesión", marcado de horarios ocupados, retirada de elementos confusos del login, saludo con el nombre del usuario, toasts honestos de alcance, y el rediseño de "Mis mascotas" nacido de una propuesta de usuario durante el uso del MVP (v0.10).

## 5. Video explicativo

- Guion completo alineado con los criterios de la rúbrica (funcionamiento, decisiones de diseño, valor agregado, Design Thinking, impacto en el MVP, resultados de pruebas y mejoras): docs/GUION_VIDEO.md.
- El video fue grabado siguiendo el guion con el **sistema real en producción** (https://petcare.nanohexalia.com); el prototipo y los artefactos de Design Thinking se muestran como evidencia del proceso.

## 6. Autoevaluación frente a la rúbrica

| Criterio | Estado | Evidencia |
|---|---|---|
| Sitio web (contenido e interactividad) | Cumplido | Sistema real operativo end-to-end con base de datos y sesiones; ciclo de estados completo; dos roles; adaptabilidad verificada; control de versiones |
| Diseño y creatividad | Cumplido | Coherencia prototipo→producto; UIKit; artefactos UX actualizados (User Flow v2, CJM v2); rediseño iterado con base en hallazgos |
| Argumentación | Cumplido | Trazabilidad requisito→pantalla; decisiones justificadas registro a registro (RETROSPECTIVA, QA_STATUS, EVALUACION_HEURISTICA); auditoría con hallazgos y curas documentadas |
| Contenido del video | Cumplido | Video grabado siguiendo el guion sobre el sistema real en producción; resultados de pruebas presentados solo de evaluaciones realmente ejecutadas |

## 7. Declaración de alcance (honestidad del entregable)

El entregable principal es un **sistema web real en producción con backend y base de datos** (no una maqueta): https://petcare.nanohexalia.com. El prototipo local (localStorage, sin backend) se conserva publicado como evidencia del proceso de Design Thinking y de las iteraciones ágiles. Sin pagos reales. Deuda declarada del sistema real, registrada con su causa: la verificación de correo está pendiente (las cuentas de alta asistida reciben su contraseña provisional en el mostrador); el alta de negocio por la interfaz deja el rol global del creador como dueño, por lo que habilitar al equipo del negocio para operar la cola requiere una promoción manual en base de datos; y el flujo de recuperación de contraseña no tiene límite de tasa (mitigado por el token único vivo por usuario). Los 6 hallazgos de la auditoría previa a la entrega fueron corregidos y verificados antes de esta entrega. Los resultados de pruebas presentados corresponden únicamente a sesiones y evaluaciones realmente ejecutadas.
