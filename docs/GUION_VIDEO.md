# Guion del video explicativo · PetCare Actividad 3 (v3, verificado contra producción)

Duración objetivo: **6–8 minutos**. Grabación: pantalla + narración propia (OBS o grabadora del navegador). Este guion está verificado ruta por ruta contra el sistema desplegado en https://petcare.nanohexalia.com: cada pantalla, botón y cifra que se nombra aquí existe hoy en producción. Estructura alineada con la rúbrica: funcionamiento, decisiones de diseño, valor agregado, herramientas de Design Thinking, impacto de esas herramientas en el MVP, y resultados de pruebas con mejoras.

Cada paso trae dos partes: **EN PANTALLA** (qué hacer) y **QUÉ DECIR** (narración con el porqué técnico, para explicarlo con propiedad).

## Preparación antes de grabar (20 minutos)

1. Verificar que https://petcare.nanohexalia.com responde y es la última versión.
2. Dos navegadores o perfiles separados:
   - **Navegador A (cliente)**: cuenta de cliente con una mascota registrada (se crea en vivo durante la demo).
   - **Navegador B (negocio)**: la cuenta propia ya promovida: rol global de equipo (`admin_negocio`) y membresía en el negocio de la demo. Nota: el alta de negocio por UI deja el rol global como `dueno` y la cola exige rol de equipo; la promoción se hace por base de datos antes de grabar (comandos fuera de este repo público).
3. Sembrar datos de demo en el negocio: al menos **2 reservas en estado Solicitada** (una para confirmar, otra para rechazar) y una reserva Confirmada para completar la atención.
4. Pestañas abiertas y listas: `docs/TRACEABILITY.md`, `docs/RETROSPECTIVA_AGIL.md`, `docs/usabilidad/EVALUACION_HEURISTICA.md`, `docs/usabilidad/RESULTADOS.csv`, historial de commits del repo en GitHub, User Flow v2 y CJM v2.

## Bloque 1 — Apertura y problema (0:00 – 1:00)

- **EN PANTALLA**: portada del catálogo público.
- **QUÉ DECIR**: presentar PetCare, plataforma de servicios para mascotas con dos roles: propietarios (clientes) y negocios proveedores (veterinarias, estéticas). Recordar el problema de la fase de análisis y las personas que salieron de la empatía. Cerrar con la evolución honesta: «nacimos como prototipo local y hoy operamos como sistema real en producción, con cuentas, base de datos PostgreSQL y dominio propio».

## Bloque 2 — Funcionamiento del sistema real (1:00 – 3:30) · grabar pantalla

Demo guiada con las dos sesiones ya abiertas para no esperar validaciones:

1. **Catálogo y buscador** (`/`)
   - **EN PANTALLA**: recorrer el catálogo (negocios, servicios, precios, reseñas agregadas); buscar una palabra en el buscador; probar una búsqueda sin resultados.
   - **QUÉ DECIR**: «el catálogo es público, sin registro; el buscador filtra en vivo y es honesto: muestra cuántos resultados hay y cuando no encuentra, lo dice en palabras claras, no con una pantalla vacía».
2. **Registro** (`/registro`)
   - **EN PANTALLA**: crear la cuenta cliente en vivo: radios de tipo de cuenta, dirección obligatoria, check de WhatsApp (oculta el campo alterno), ojo para ver la contraseña, checkbox del aviso de privacidad.
   - **QUÉ DECIR**: «el registro pide lo mínimo útil y valida todo en servidor; el checkbox del aviso de privacidad es obligatorio: es el consentimiento previo que exige la Ley 1581 de datos personales antes de tratar datos».
3. **Mascotas** (`/mascotas`)
   - **EN PANTALLA**: dar de alta la mascota en vivo (nombre, especie, raza), ver la ficha con foto e historial.
   - **QUÉ DECIR**: «cada reservación vive sobre una mascota concreta de un dueño concreto; la ficha guarda el historial de atenciones del animal».
4. **Reserva completa** (`/reservar`)
   - **EN PANTALLA**: elegir servicio, selector de 3 días, elegir horario, llenar el panel de confirmación de datos de contacto, confirmar; ver el estado **Solicitada** en `/mis-reservas`.
   - **QUÉ DECIR**: «solo se ofrecen turnos libres: los ocupados ni se muestran; y antes de reclamar el turno el sistema confirma los datos de contacto, porque en el testing vimos que la gente reservaba con el teléfono equivocado. La reserva nace en estado Solicitada: el negocio la aprueba, no es automática».
5. **Cola del negocio** (`/operador/cola`, cambiar de navegador)
   - **EN PANTALLA**: ver la cola (solo los negocios donde el operador tiene membresía), **confirmar** una solicitud y **rechazar** la otra.
   - **QUÉ DECIR**: «al confirmar, el turno queda tomado: la base de datos no permite dos reservas confirmadas sobre el mismo horario. Y al rechazar, el turno se libera en el mismo instante; esto lo corregimos: antes el rechazo dejaba el turno ocupado para siempre, lo encontramos en la auditoría previa a la entrega y lo curamos con una prueba de regresión que lo demuestra».
6. **Vista del cliente** (volver al navegador A)
   - **EN PANTALLA**: `/mis-reservas` muestra la Confirmada y la Rechazada; abrir `/mis-notificaciones`; mostrar el cancelar en dos pasos (pedir confirmación).
   - **QUÉ DECIR**: «el cliente ve el estado al instante y recibe notificaciones dentro de la plataforma; cancelar pide confirmación porque es una acción destructiva: es un patrón de diseño de interacción deliberado».
7. **Atención y CRM** (navegador B)
   - **EN PANTALLA**: completar la atención de la reserva Confirmada (`/operador/atencion`); abrir `/operador/clientes` y mostrar el alta asistida: registrar al cliente del mostrador con su mascota sin que él tenga cuenta.
   - **QUÉ DECIR**: «el negocio no vive solo de la agenda: atiende, completa la reserva y arma su propio CRM; el alta asistida captura al cliente que llega en persona, que en la investigación de campo era el caso más común».
8. **Cuenta, privacidad y datos** (navegador A)
   - **EN PANTALLA**: en `/mi-cuenta` cambiar la contraseña (pide la actual); descargar `/mis-datos.json`; abrir `/privacidad`.
   - **QUÉ DECIR**: «el usuario puede exportar todos sus datos en un clic (habeas data) y eliminar su cuenta; cambiar la contraseña exige la actual, para que una sesión abierta no permita secuestrar la cuenta».

Si sobra tiempo: dashboard del negocio (`/admin`): reglas de horario, generación de turnos, servicios, equipo. Si no alcanza, narrarlo con el repo en pantalla.

## Bloque 3 — Decisiones de diseño (3:30 – 4:45)

- **EN PANTALLA**: dejar el sistema visible y narrar; mostrar el UIKit y los tokens.
- **QUÉ DECIR**, decisión por decisión con su porqué:
  - **Integridad de la agenda (regla BR-06)**: nunca dos reservas confirmadas en el mismo horario. Se logra con reclamación atómica del turno: bloqueo de fila (`SELECT FOR UPDATE`) más un índice único en la base de datos que hace imposible la doble confirmación aunque dos operadores cliqueen a la vez.
  - **Aislamiento por negocio (multi-tenant)**: cada negocio solo ve y toca sus reservas, clientes y agenda. Se implementa con RLS (Row Level Security) de PostgreSQL: 28 políticas activas, y las membresías del equipo definen quién puede operar cada negocio. La auditoría de autorización lo atacó de frente: un operador de un negocio ya no puede confirmar ni rechazar reservas de otro, ni reservar con la mascota de otra persona.
  - **Acciones destructivas en dos pasos** y mensajes de error honestos (el 409 de turno tomado dice qué hacer, no solo «error»).
  - **Privacidad por diseño (Ley 1581)**: consentimiento previo registrado con versión, exportación de datos, eliminación de cuenta, contraseñas con hash Argon2 y sesiones firmadas.
  - **Identidad visual conservada**: los tokens y el UIKit de la guía de estilos de A2 pasaron del prototipo al sistema real: coherencia prototipo → producto.

## Bloque 4 — Design Thinking y metodología ágil (4:45 – 6:00)

- **EN PANTALLA**: abrir `docs/TRACEABILITY.md` y narrar UNA fila como historia completa.
- **QUÉ DECIR**: «de la empatía salió el requisito, del requisito la pantalla, y esa pantalla vive hoy en producción». Ejemplo: la persona del dueño preocupado por perder el turno → HU-04/RF-06 → `reservar.html` en el prototipo → hoy es `/reservar` en el sistema real, con el panel de confirmación de datos de contacto antes de reclamar el turno.
- **EN PANTALLA** (10 segundos): User Flow v2 y CJM v2.
- **QUÉ DECIR**: «la empatía nos dijo que había dos roles con necesidades opuestas: el cliente quiere agendar sin llamadas, el negocio quiere una agenda confiable; todo lo que vieron en la demo sale de ahí».
- **EN PANTALLA** (10 segundos): `docs/RETROSPECTIVA_AGIL.md` y el historial de commits de GitHub.
- **QUÉ DECIR**: «cada iteración del prototipo, de la v0.3 a la v0.10, quedó registrada con la estructura hallazgo → decisión → commit → verificación, trabajando de a una cosa a la vez (WIP = 1) con definición de terminado binaria por iteración. Y al sistema real llegamos igual: cortes verticales donde cada entrega fue requisito → diseño → construcción → revisión → despliegue».

## Bloque 5 — Pruebas y mejoras (6:00 – 7:15)

- **EN PANTALLA**: repo del sistema con la suite de pruebas en verde.
- **QUÉ DECIR**:
  - **Batería automatizada**: 251 pruebas automatizadas en 26 archivos (end-to-end, dominio, seguridad RLS, propiedad), que corren contra una base de datos efímera por corrida: cubren los flujos de reserva, los estados, la autorización y las regresiones.
  - **Auditoría integral previa a la entrega**: método de revisión por campos (autorización, lógica transaccional, lógica de negocio) con sondas dinámicas contra base de datos de prueba. Encontró 6 hallazgos de seguridad y lógica, y los 6 están corregidos con sus pruebas de regresión. Citar el estrella: **el rechazo de una reserva no liberaba el turno** (quedaba ocupado para siempre y generaba huecos huérfanos en la agenda); se curó liberando el turno dentro de la misma transacción, y hoy una prueba lo verifica en cada corrida.
  - **Evaluación heurística (Nielsen)**: los 10 principios con escala de severidad, documentada y rotulada honestamente como evaluación de experto (`docs/usabilidad/EVALUACION_HEURISTICA.md`); citar 2 hallazgos corregidos.
  - **Pruebas con usuarios del perfil objetivo**: sesiones moderadas con el protocolo del kit (consentimiento, guion, hoja de registro, SUS) y las mejoras implementadas a partir de ellas (citar las reales según `RESULTADOS.csv`).

## Bloque 6 — Valor y cierre (7:15 – 8:00)

- **QUÉ DECIR**: valor agregado: el flujo completo de reserva con estados en un solo lugar, sistema real en producción con dominio propio (no una maqueta), datos por usuario y mascota, agenda confiable para el negocio y honestidad de alcance. Qué viene después (verificación de correo, planes y reportes del negocio, marketplace: `docs/BACKLOG.md`). Despedida con la URL del sistema y del repositorio en pantalla.

## Checklist de coherencia antes de grabar

- [ ] Sistema en producción verificado justo antes de grabar.
- [ ] Cuenta del negocio promovida (rol global de equipo + membresía) y con la cola accesible.
- [ ] 2 reservas Solicitadas sembradas (confirmar y rechazar) + 1 Confirmada para completar.
- [ ] Cuenta cliente lista para crear mascota y reservar en vivo.
- [ ] `RESULTADOS.csv` y análisis de sesiones con usuarios diligenciados (Bloque 5 se narra con datos reales).
- [ ] User Flow v2 y CJM v2 visibles; historial de commits a mano.
- [ ] No grabar funciones que no estén desplegadas; si algo no alcanza, narrarlo con el repo en pantalla.
