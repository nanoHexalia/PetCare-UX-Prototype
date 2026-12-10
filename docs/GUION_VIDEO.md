# Guion del video explicativo · PetCare Actividad 3

Duración objetivo: **6–8 minutos**. Grabación recomendada: pantalla + narración propia (OBS o la grabadora de pantalla del navegador). Estructura alineada con lo que la rúbrica exige evidenciar en el video: funcionamiento, decisiones de diseño, valor agregado, herramientas de Design Thinking, impacto de esas herramientas en el MVP, y resultados de pruebas con mejoras.

## Bloque 1 — Apertura y problema (0:00 – 1:00)

- Presentar el proyecto: PetCare, plataforma de servicios para mascotas con dos roles: **propietarios de mascotas (clientes)** y **proveedores de servicios (negocios)**.
- Recordar el problema definido en la fase de análisis (A1) y las personas/usuarios objetivo que salieron de la empatía.
- Título en pantalla: "MVP funcional · reserva de servicios con estados".

## Bloque 2 — Funcionamiento del sitio (1:00 – 3:00) · grabar pantalla

Demo guiada (tener la cuenta de prueba ya creada para no esperar validaciones):

1. **Portada y login**: entrar con la cuenta propia; señalar que el saludo muestra el nombre del usuario en sesión.
2. **Mis mascotas**: registrar una mascota en vivo (nombre, especie, pariente humano, correo, móvil, información relevante); mostrar la tabla y cómo queda ligada al usuario.
3. **Reserva completa**: "Agendar servicio" desde la tabla (mascota preseleccionada) → elegir fecha y hora (señalar que los horarios ocupados aparecen deshabilitados) → revisar resumen → enviar → estado "Solicitada" con timeline.
4. **Rol proveedor**: cerrar sesión, entrar como proveedor → bandeja de solicitudes → aceptar → mostrar la agenda (confirmada/en revisión/disponible) y cómo el propietario ve el cambio de estado.
5. **Consultas**: historial filtrado por usuario y por mascota.
6. **Persistencia**: recargar la página y mostrar que los datos siguen (declarar honestamente: "los datos persisten en este navegador; el MVP es local, sin backend").

## Bloque 3 — Decisiones de diseño (3:00 – 4:15)

- **Guía de estilos de A2 conservada**: mismos tokens, UIKit, navegación (coherencia prototipo→producto).
- Decisiones concretas de UX, cada una con su porqué:
  - Cancelación en dos pasos (acción destructiva).
  - Horarios ocupados deshabilitados y regla BR-06 (nunca dos confirmadas en el mismo horario).
  - Modelo relacional: mascota→dueño, reserva→usuario+mascota (evita confusiones de datos sin dueño).
  - Sin anotaciones de diseño en la interfaz; códigos RF/HU solo en documentación.
  - Mensajes honestos de alcance (portada y pie de página).
- Mostrar brevemente el UIKit y los artefactos (User Flow v2 y CJM v2) en pantalla.

## Bloque 4 — Design Thinking y metodología ágil (4:15 – 5:30)

- Cómo las herramientas de Design Thinking impactaron el MVP: empatía/personas → requisitos e historias de usuario → prototipo A2 → MVP con trazabilidad requisito-pantalla (mostrar docs/TRACEABILITY.md).
- Metodología ágil: iteraciones v0.3 a v0.10 con la estructura **hallazgo → decisión → commit** (mostrar docs/RETROSPECTIVA_AGIL.md y el historial de commits en GitHub: cada hallazgo del QA o de pruebas terminó en un commit verificable).
- Control de versiones: repo público en GitHub con GitHub Pages (mostrar la URL y el historial).

## Bloque 5 — Pruebas y mejoras (5:30 – 6:45)

- **Evaluación heurística** (Nielsen, 10 principios): explicar el método, la escala de severidad y que se documentó rotulada como evaluación de experto (mostrar docs/usabilidad/EVALUACION_HEURISTICA.md). Citar 2 hallazgos corregidos: sin cierre de sesión (sev. 3 → botón "Cerrar sesión") y radios de rol confusos en el login (sev. 3 → retirados).
- **Pruebas con usuarios del perfil objetivo**: presentar cómo se ejecutaron las sesiones moderadas con el protocolo del kit (consentimiento, guion, hoja de registro, SUS) y las dificultades encontradas; las mejoras implementadas a partir de ellas (citar las reales según RESULTADOS.csv).
- Mencionar la mejora nacida de la prueba con el propio owner: rediseño de "Mis mascotas" con tabla y selección de mascota para agendar (iteración v0.10).

## Bloque 6 — Valor y cierre (6:45 – 7:30)

- Valor agregado: flujo completo de reserva con estados en un solo lugar, datos por usuario y mascota, proveedores contactables, y honestidad de alcance.
- Cierre: qué viene después (backlog V2: alta de proveedores, edición de mascotas, errores en línea) mostrando docs/BACKLOG.md.
- Despedida con la URL del sitio y del repositorio en pantalla.

## Checklist de coherencia antes de grabar

- [ ] Sitio publicado con la última versión (Run workflow ejecutado y verificado con recarga fuerte).
- [ ] Cuenta de prueba con una mascota ya registrada (para agilizar la demo) y otra creada en vivo.
- [ ] RESULTADOS.csv y análisis de las sesiones con usuarios ya diligenciados (Bloque 5 se narra con datos reales).
- [ ] User Flow v2 y CJM v2 visibles (figma/ del repo, también insertados en el informe).
- [ ] Historial de commits de GitHub a mano para mostrarlo en 10 segundos.
