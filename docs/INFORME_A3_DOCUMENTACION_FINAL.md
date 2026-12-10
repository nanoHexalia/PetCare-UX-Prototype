# Documentación final consolidada · PetCare Actividad 3

Este documento indexa y alinea todos los entregables de la Actividad 3 (MVP funcional, video explicativo y documentación final consolidada), demostrando la correspondencia exigida entre requisitos, historias de usuario, prototipo, interfaz implementada, flujo de navegación y funcionalidad.

## 1. MVP funcional del sistema web

- **Sitio publicado:** https://nanohexalia.github.io/PetCare-UX-Prototype/ (HTTPS, 17 páginas).
- **Repositorio:** https://github.com/nanoHexalia/PetCare-UX-Prototype (público, control de versiones Git/GitHub, historial de commits por iteración).
- **Funcionalidad principal:** reserva de servicios de mascotas con ciclo de estados completo (Solicitada → Confirmada/Rechazada → Completada/Cancelada), con rol propietario (cliente) y rol proveedor (negocio).
- **Mecanismo de manejo y persistencia de datos:** base local `petcare_db_v1` en localStorage con migraciones sin pérdida entre versiones; borrador de reserva en sessionStorage; modelo relacional mascota→dueño y reserva→usuario+mascota; catálogo de servicios con proveedor, precio, zona y teléfono.
- **Interfaz:** maquetación HTML/CSS de la Actividad 2 conservada (tokens, UIKit, navegación); adaptabilidad a distintos tamaños de pantalla verificada (QA Fase D).
- **Cuenta de demostración:** demo@petcare.local / petcare123 (semilla); el registro permite crear cuentas reales propias.

## 2. Correspondencia con las fases anteriores

| Elemento de diseño (A1/A2) | Evidencia | Materialización en el MVP |
|---|---|---|
| ERS e historias de usuario | PetCare_05_ERS (Drive `___Tarea`) · docs/TRACEABILITY.md | Trazabilidad requisito → pantalla en el repo; RF/HU fuera de la interfaz de producto, en documentación |
| Personas y empatía (Design Thinking) | PetCare_01_Protocolo (Drive) | Roles del sistema: propietario de mascotas y proveedor de servicios |
| Prototipo visual y guía de estilos | Figma `8Oa7Av5IlFacpx3ZK76Dlw` · ui-kit.html · figma/wireframes | 17 páginas implementadas con los mismos tokens y componentes |
| User Flow v1 | figma/PetCare_UserFlow_v1.svg | **User Flow v2** (figma/PetCare_UserFlow_v2.svg): cuentas, mascotas por dueño, selección desde tabla, slots ocupados, cancelación en dos pasos, cierre de sesión |
| Customer Journey Map v1 | figma/PetCare_CJM_v1.svg | **CJM v2** (figma/PetCare_CJM_v2.svg): recorrido actualizado al comportamiento real del MVP con mejoras identificadas |
| Flujos de solución | PetCare_04_Flujo_Solucion_Web.png (Drive) | Flujo de navegación implementado según User Flow v2 |

## 3. Metodología ágil

- **Iteraciones v0.1 → v0.10** con estructura hallazgo → decisión → commit → verificación: docs/RETROSPECTIVA_AGIL.md (consolidado) y docs/QA_STATUS.md (registro operativo).
- **Backlog del producto** con historias, criterios de aceptación y estados (Hecho / Deuda V2 / Fuera de alcance): docs/BACKLOG.md.
- Definition of Done binaria por iteración (QA estático + lógica + QA visual del owner en el sitio publicado).

## 4. Pruebas de usabilidad y mejoras

- **Kit completo de pruebas** (protocolo, consentimiento, guion del moderador, hoja de registro, SUS, plantilla de resultados y análisis): carpeta docs/usabilidad/.
- **Evaluación heurística de experto** (10 principios de Nielsen, severidad 0–4) documentada con 7 hallazgos y correcciones trazadas: docs/usabilidad/EVALUACION_HEURISTICA.md. Severidad promedio 2,1 → 0,6 tras v0.7. Rotulada como evaluación heurística, no como prueba con usuarios.
- **Pruebas con usuarios del perfil objetivo:** kit completo listo para ejecutar las sesiones moderadas conforme al protocolo; **estado: pendiente de ejecutar** (reclutamiento en curso). Cuando se realicen, los resultados y dificultades se registrarán en docs/usabilidad/RESULTADOS.csv con su análisis, y este documento se actualizará. **Regla dura:** esta sección solo se escribe con datos reales; sin sesiones ejecutadas no se reportan resultados de usuarios.
- Mejoras transversales ya derivadas de evaluación heurística y del QA con el owner: botón "Cerrar sesión", marcado de horarios ocupados, retirada de elementos confusos del login, saludo con el nombre del usuario, toasts honestos de alcance, y el rediseño de "Mis mascotas" nacido de una propuesta de usuario durante el uso del MVP (v0.10).

## 5. Video explicativo

- Guion completo alineado con los criterios de la rúbrica (funcionamiento, decisiones de diseño, valor agregado, Design Thinking, impacto en el MVP, resultados de pruebas y mejoras): docs/GUION_VIDEO.md.
- El video se graba siguiendo el guion con el sitio publicado en su versión final.

## 6. Autoevaluación frente a la rúbrica

| Criterio | Estado | Evidencia |
|---|---|---|
| Sitio web (contenido e interactividad) | Cumplido | Funcionalidad principal operativa end-to-end con persistencia; 17 páginas; adaptabilidad verificada; control de versiones |
| Diseño y creatividad | Cumplido | Coherencia prototipo→producto; UIKit; artefactos UX actualizados (User Flow v2, CJM v2); rediseño iterado con base en hallazgos |
| Argumentación | Cumplido | Trazabilidad requisito→pantalla; decisiones justificadas registro a registro (RETROSPECTIVA, QA_STATUS, EVALUACION_HEURISTICA) |
| Contenido del video | Pendiente de grabación | Guion listo; requiere las sesiones con usuarios ejecutadas y registradas, y el sitio publicado final |

## 7. Declaración de alcance (honestidad del entregable)

El MVP funciona con persistencia local en el navegador (sin backend ni pagos reales); el pie de página y la portada del sitio lo declaran explícitamente. La alta de proveedores y su catálogo por parte del propio proveedor quedó registrada como deuda V2 (docs/BACKLOG.md, PC-13). Los resultados de pruebas presentados corresponden únicamente a sesiones y evaluaciones realmente ejecutadas.
