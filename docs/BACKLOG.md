# Product backlog · PetCare MVP (Actividad 3)

Priorización por valor para la funcionalidad principal (reserva de servicios con estados). Estados: **Hecho** (incluido y verificado en el MVP), **Deuda V2** (registrado, no incluido en el alcance del curso), **Fuera de alcance** (declarado explícitamente).

| ID | Épica | Historia / tarea | Criterio de aceptación | Estado | Evidencia |
|---|---|---|---|---|---|
| PC-01 | Reservas | Como propietario quiero reservar un servicio con fecha, hora, mascota y nota | La reserva queda persistida en estado Solicitada y visible en estado.html | Hecho (v0.1) | app.js, QA_STATUS Fase A |
| PC-02 | Reservas | Como proveedor quiero aceptar o rechazar una solicitud | La decisión cambia el estado y respeta BR-06 (sin dos confirmadas en el mismo horario) | Hecho (v0.1) | QA_STATUS Fase B |
| PC-03 | Reservas | Como propietario quiero cancelar una solicitud o reserva | Cancelación en dos pasos (armar/confirmar), estado pasa a Cancelada | Hecho (v0.3) | QA_STATUS Fase C |
| PC-04 | Datos | El sistema debe persistir entre sesiones | Tras F5 y cierre del navegador los datos siguen presentes | Hecho (v0.1) | QA_STATUS Fase D |
| PC-05 | Cuentas | Como visitante quiero crear cuenta con rol | Registro valida nombre/correo/clave, rechaza duplicados, inicia sesión y redirige por rol | Hecho (v0.6) | QA_STATUS v0.6 |
| PC-06 | Cuentas | Como usuario quiero cerrar sesión | "Cerrar sesión" limpiará la sesión y regresa al acceso | Hecho (v0.7) | EVALUACION_HEURISTICA EH-03 |
| PC-07 | Mascotas | Como propietario quiero registrar mis mascotas con sus datos y mi contacto | Alta ligada a mi cuenta; campos: nombre, especie, pariente humano, correo, móvil, información relevante | Hecho (v0.9/v0.10) | QA_STATUS v0.9/v0.10 |
| PC-08 | Mascotas | Como propietario quiero ver y seleccionar mis mascotas para agendar | Tabla "Mis mascotas" con botón "Agendar servicio" que preselecciona la mascota en reservar | Hecho (v0.10) | QA_STATUS v0.10 |
| PC-09 | Consultas | Como propietario quiero consultar los servicios por usuario y por mascota | Historial filtrado por usuario en sesión y filtro por mascota | Hecho (v0.9) | QA_STATUS v0.9 |
| PC-10 | Proveedores | Como cliente quiero ver datos del proveedor para contratarlo | Zona y teléfono del proveedor visibles en la página del servicio | Hecho (v0.9) | QA_STATUS v0.9 |
| PC-11 | Usabilidad | Validación de usabilidad del MVP | Evaluación heurística (Nielsen) documentada + correcciones de hallazgos sev ≥ 2 | Hecho (v0.7) | EVALUACION_HEURISTICA.md |
| PC-12 | Usabilidad | Pruebas con usuarios del perfil objetivo | Sesiones moderadas registradas con RESULTADOS.csv y análisis; mejoras trazadas | **En curso** | docs/usabilidad/ (kit completo) |
| PC-13 | Proveedores | Como proveedor quiero dar de alta mi negocio y su catálogo | CRUD de proveedor y servicios desde la sesión de proveedor | Deuda V2 | QA_STATUS v0.9 (limitación documentada) |
| PC-14 | Cuentas | Recuperación de contraseña | Flujo de recuperación por correo | Deuda V2 | Fuera del alcance académico |
| PC-15 | Mascotas | Como propietario quiero editar los datos de mi mascota | Edición persistida sobre el registro existente | Deuda V2 | Toast rotulado como fuera de alcance |
| PC-16 | Formularios | Errores en línea junto al campo en registro | Mensaje junto al campo además del toast | Deuda V2 | EVALUACION_HEURISTICA EH-05 |
| PC-17 | Plataforma | Backend real y autenticación de producción | Migración de localStorage a backend | Fuera de alcance | Pie de página honesto del MVP |
| PC-18 | Plataforma | Pagos en línea | Integración de pasarela | Fuera de alcance | Aviso de portada |
