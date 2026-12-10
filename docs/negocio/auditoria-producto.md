# Auditoría de producto: e-irene hacia los primeros clientes pagando

Fecha: 12 de octubre de 2026 · Situación: 0 clientes pagando · Mercado: Colombia · Equipo: 2 personas, sin presupuesto

## Fuentes y límites de esta auditoría

- **No existe `docs/negocio/viabilidad.md`.** No aparece en este worktree, ni en el repositorio principal, ni en Relevo. Por eso las recomendaciones se apoyan en las hipótesis que se explican en la sección 0. Cuando exista el análisis de viabilidad, hay que contrastarlas con su veredicto.
- **Se revisaron:**
  - `CLAUDE.md`, las rutas de `app/(app)`, `app/admin`, `app/join/[token]`, `app/enlace/[token]` y la landing.
  - Las últimas 50 entradas de `git log`.
  - `lib/plans.ts`, `lib/providers`, `lib/video`, `docs/COMPLIANCE.md`, `docs/revision-clinica-riesgo.md` y `docs/legal/`.
- **Recorrido en el navegador:** en local (Supabase local, `localhost`), con la clínica sintética "Consultorio Demo", la profesional "Doctora Demo" y "Paciente Demo" (`paciente@example.com`).
  - Lo que funcionó: registro, código OTP, contraseña con aceptación legal, panel inicial, verificación, creación del paciente, enlace de consentimiento, agenda y planes.
  - Lo que hubo que forzar: la aprobación de la verificación profesional se marcó directamente en la base de datos local, porque en el producto la hace un admin a mano.
  - Lo que no se completó: la firma del consentimiento ni la videollamada. En local Daily corre simulado.
- **No se usó ningún dato real ni se tocó producción.** Tampoco se pudo confirmar qué canales están configurados en producción; eso se revisa en `/admin/canales`.

---

## 0. Hipótesis de negocio en las que se apoya todo

1. **El cliente que paga primero es el psicólogo independiente**, no la clínica. Ese psicólogo ya atiende por Meet, Zoom o WhatsApp, o en presencial, y lo que le duele es **el papeleo**: notas de evolución e historia clínica. La landing ya lo dice: "Tu tiempo es para el paciente, no para el papeleo".
2. **Lo que justifica el pago es la nota clínica automática**: transcripción, borrador de reporte y validación. La videollamada no lo es. Hay muchas alternativas gratis de video; una nota bien hecha en 2 minutos no la tiene ninguna.
3. **Los primeros 10 clientes no van a llegar por la web.** Van a llegar por ventas directas de Henry y Federico: red personal, colegios de psicólogos, grupos de WhatsApp profesionales y las **11 cuentas heredadas** que ya existen. Eso significa que la demo en vivo y el tiempo hasta el primer "ajá" importan más que el autoservicio.
4. **Con 2 personas y sin dinero, cada día de ingeniería que no acorte el camino a la primera nota validada y a la primera factura es un día perdido.**

---

## 1. Mapa del producto actual

El producto está **funcionalmente muy completo**. Tiene más funcionalidad que tracción. En el código no hay "próximamente", TODO ni funciones a medio hacer: lo que falta es comercial y legal, no técnico.

| Área | Qué hay | Estado | Comentario de producto |
|---|---|---|---|
| Registro y acceso | Registro con OTP, contraseña, aceptación legal con hash/IP/versión y consentimiento opcional de marketing | Completo | Pide clínica y nombre **dos veces** |
| Verificación profesional | Subir cédula y tarjeta profesional; revisión **manual** en `/admin/verificaciones`; bloqueo por RLS | Completo | Bloquea todo uso clínico hasta que un humano apruebe |
| Pacientes | Ficha, edición, expediente, exportación, notas iniciales, antecedentes y contacto de emergencia | Completo | Solo el nombre es obligatorio; bien |
| Consentimiento del paciente | Firma presencial en canvas o enlace `/enlace/[token]` (vence en 7 días), reglas de edad desde 14 años y revocación | Completo | Sin un canal de envío configurado, el profesional copia el enlace a mano |
| Escalas | PHQ-9 y GAD-7 en la app o por enlace; alerta de riesgo con PHQ-9 | Completo | |
| Agenda | Citas presenciales o por video, recordatorios por correo o WhatsApp (WhatsApp solo en el plan Clínica) | Completo | |
| Videollamada | Daily.co, sala de espera `/join/[token]` y entrada a pedido del paciente | Completo | **No está en Free; en los planes pagos se cobra aparte a $9.000 por llamada** |
| Consulta en vivo | Aviso de transcripción, transcripción en vivo (Deepgram) y el audio no se guarda | Completo | Es el núcleo del valor |
| Análisis con IA | Sentimiento, patrones, alertas de riesgo y borrador de reporte de 8 secciones (OpenAI), en todos los planes | Completo | **La detección de riesgo no tiene validación clínica**: 16 casos sin revisar |
| Reporte | Edición SOAP, validación (pasa a ser historia clínica) y PDF firmado | Completo | Es lo que hay que mostrar en cada demo |
| Seguimiento | Brief antes de la sesión, evolución, plan terapéutico y avisos de consultas sin revisar | Completo | Valor de retención, no de adquisición |
| Facturación | Wompi (tarjeta y PSE), cobro recurrente con token, prorrateo, gracia, bolsa de horas, packs de video y correo de confirmación | Completo | Webhook sin validar con un evento real del sandbox (README). **No emite factura electrónica** |
| Equipo | El admin crea miembros con una contraseña que él asigna | Básico | No hay invitación por correo |
| Cuenta y derechos | Exportación JSON, eliminación con 30 días de margen, PQR, avisos legales con 15 días hábiles y retiro de comunicaciones | Completo | Muy por encima de lo que exige una etapa con 0 clientes |
| Consola de plataforma | Clínicas, doctores, citas, planes, canales, verificaciones, avisos, PQR, rotación de clave y créditos de video | Completo | |
| Landing | Propuesta de valor, privacidad, 5 planes y documentos legales | Completo con problemas | 8 tarjetas de "Recursos" sin enlace, ningún CTA por plan, sin demo, sin prueba social |

**Lectura del historial reciente:** de los últimos 50 commits, alrededor del 80 % son cumplimiento, legal o retención: consentimiento, PQR, eliminación de cuenta, purga de identificación, avisos legales, rotación de clave e IVA. Casi ninguno trata de activación, demo o adquisición. El trabajo legal era necesario, pero la pendiente ya cambió: **el siguiente cuello de botella es comercial, no de cumplimiento técnico.**

---

## 2. Fricción: de la clínica registrada a la primera consulta pagada

### Recorrido real, paso a paso

| # | Paso | Quién | Espera externa | Observación del recorrido |
|---|---|---|---|---|
| 1 | Landing → "Empezar gratis" | Profesional | | La landing no tiene CTA por plan ni demo |
| 2 | Formulario: clínica, nombre, correo | Profesional | | Un independiente no tiene "clínica"; el campo confunde |
| 3 | Código OTP por correo | Profesional | Correo | Funciona. Lo envía el SMTP de Supabase Auth: confirmar la entregabilidad en producción |
| 4 | Clínica y nombre **otra vez**, contraseña y casilla de declaración legal | Profesional | | Campos duplicados del paso 2. Un bloque legal largo en el primer minuto |
| 5 | Panel: "Tu cuenta aún no está verificada" | Profesional | | El panel muestra cuatro contadores en cero y acciones que no se pueden usar |
| 6 | Intentar "Nuevo paciente" → redirige a `/verificacion` | Profesional | | **Primer muro**: no se puede probar nada |
| 7 | Profesión, tarjeta profesional, cédula y 2 archivos | Profesional | | Pedir documentos de identidad a alguien que todavía no ha visto valor |
| 8 | **Esperar a que un admin apruebe** | Henry o Federico | **Horas o días, sin SLA** | **Aquí se cae la mayoría.** No hay "ajá" antes de la espera |
| 9 | Crear paciente | Profesional | | Rápido; bien |
| 10 | Consentimiento: generar enlace y enviarlo | Profesional | | Solo sale por correo y exige que el paciente tenga email. Sin canal configurado, copiar y pegar a mano |
| 11 | El paciente firma | Paciente | **Días** | Documento largo, pero necesario y bien escrito |
| 12 | Si es video: el plan Free no tiene video → subir de plan **y** comprar créditos | Profesional | Pago Wompi | **Segundo muro**: hay que pagar dos veces para hacer una videollamada |
| 13 | Crear cita por video y enviar el enlace | Profesional | | |
| 14 | Consulta, transcripción y análisis | Ambos | | Aquí, recién, llega el "ajá" |
| 15 | Revisar y validar el reporte, y generar el PDF | Profesional | | El momento de valor real |
| 16 | Pagar el plan (si no pagó en el 12) | Profesional | | El disparador de pago no es claro: Free alcanza para 5 consultas y 5 pacientes |

### Diagnóstico

- **Hay 16 pasos y 3 esperas externas antes del primer valor.** El "ajá" (ver un reporte clínico generado de una sesión) está en el **paso 14**, detrás de la aprobación manual (paso 8) y la firma del paciente (paso 11).
- **Sobran al menos 5 pasos para llegar al primer valor:**
  - El 4 duplica campos del 2.
  - Los pasos 6 a 8 deberían ir **después** de probar el producto con datos sintéticos, no antes.
  - El 12 obliga a dos compras.
  - El 10 no tiene un canal que funcione sin configurar nada.
- **Lo que aleja el pago es un efecto de cómo está armado el paquete:** el plan gratis no incluye video, pero en los pagos el video también se cobra aparte. Para quien busca "telemedicina", ningún plan resuelve la consulta remota completa sin una compra adicional. Y para quien busca "notas automáticas", Free alcanza 5 consultas sin presión para pagar.
- **La verificación profesional no se debe quitar.** Protege la historia clínica y es parte de la promesa de confianza. **Lo que hay que mover es el momento en que se pide:** probar con datos sintéticos primero, y verificar antes de registrar al primer paciente real.

---

## 3. Lista priorizada: QUITAR / SIMPLIFICAR / AÑADIR

Impacto se refiere al efecto sobre ventas en los próximos 60 días. Esfuerzo está en días de una persona. Nada de esta lista toca alertas de riesgo, RLS, retención ni consentimiento, salvo para **reforzarlos**.

### QUITAR

| # | Qué | Impacto | Esfuerzo | Justificación |
|---|---|---|---|---|
| Q1 | Las 8 tarjetas de "Recursos" sin enlace en la landing | Medio | 0,25 | Parecen contenido de relleno con fechas de 2025. Le restan credibilidad a un producto que vende confianza. Mejor nada que tarjetas vacías |
| Q2 | Plan **Enterprise** visible en la landing | Bajo | 0,25 | Dos personas no pueden atender un ciclo de venta empresarial. Reemplazarlo por "¿Más de 5 profesionales? Escríbenos" |
| Q3 | Plan **Esencial** (fusionarlo con Profesional) | Medio | 0,5 | Esencial ($59k / 20 consultas) y Profesional ($99k / 30) solo se diferencian en 10 consultas. Es una decisión inútil para el cliente. Con tres planes (Gratis / Profesional / Clínica) se decide más rápido. Precio de Profesional a validar en las primeras ventas |
| Q4 | Pedir "Nombre de la clínica" como obligatorio en el registro | Medio | 0,25 | El cliente probable es independiente. Valor por defecto "Consultorio de {nombre}", editable después |
| Q5 | Cualquier funcionalidad nueva que no sea de activación o venta, durante 6 semanas | Alto | 0 | El producto ya tiene más de lo que se puede vender. Congelar el alcance libera a una de las dos personas para vender |
| Q6 | Promesas de la landing que todavía no se pueden sostener: "cumplimiento colombiano desde el diseño" mientras haya documentos sin revisión legal, sin DPA y con la S.A.S. sin constituir | Alto (riesgo) | 0,25 | Un cliente o un abogado de clínica lo va a preguntar. Ya se corrigió algo parecido en `7e9cf58`. Decir lo que es verificable (cifrado, el audio no se guarda, borrado a 7 días) y no más |

### SIMPLIFICAR

| # | Qué | Impacto | Esfuerzo | Justificación |
|---|---|---|---|---|
| S1 | **Mover la verificación al momento de crear el primer paciente real**, no al entrar. Mientras tanto, dejar explorar una **clínica de muestra con datos sintéticos** (ver A1) | Alto | 3 a 4 | Elimina el muro del paso 6 y deja el "ajá" antes de pedir documentos. No debilita RLS: los pacientes reales siguen exigiendo verificación igual que hoy, con un test en `rls.test.ts` que lo pruebe |
| S2 | **SLA de verificación con aviso inmediato a Henry y Federico** (correo o WhatsApp interno al recibir documentos) y un objetivo de menos de 2 horas hábiles | Alto | 0,5 | Hoy la espera no tiene dueño. Con pocos clientes, aprobar en 30 minutos es una ventaja de venta que no cuesta nada |
| S3 | Registro en un solo paso: correo → código → contraseña + aceptación, sin repetir clínica ni nombre | Medio | 1 | Quita el paso 4 duplicado. La aceptación legal se queda igual: es obligatoria |
| S4 | **Video incluido en los planes pagos** (por ejemplo, Profesional con 20 videollamadas al mes) en lugar de packs a $9.000 | Alto | 1 a 2 | Hoy cobrar video aparte rompe la promesa de telemedicina y añade una segunda compra. Con Daily, el costo por llamada de 50 minutos es bajo; validar el margen. Alternativa barata: decir explícitamente "usa tu Meet o Zoom y E-Irene escribe la nota" (ver A5) |
| S5 | Consentimiento por enlace: botón **"Enviar por WhatsApp"** (enlace `wa.me` que abre el WhatsApp del propio profesional) además de copiar y correo | Alto | 0,5 | Funciona sin Twilio, sin costo y sin que el paciente tenga email. En Colombia el paciente vive en WhatsApp. El consentimiento sigue siendo el mismo documento |
| S6 | Panel del profesional nuevo: reemplazar los 4 contadores en cero por una **lista de primeros pasos** (Verificar → Paciente → Consentimiento → Primera sesión → Validar reporte) | Alto | 1 | Hoy el panel no dice qué hacer. Una lista guía y sirve para medir dónde se cae cada cuenta |
| S7 | Invitar miembros del equipo por correo en lugar de asignar contraseñas | Bajo | 1,5 | Solo importa para el plan Clínica. Dejarlo para después del primer cliente de ese plan |
| S8 | Página de planes: CTA por plan y un párrafo "¿qué plan me sirve?" | Medio | 0,5 | Hoy `#planes` no tiene ningún botón |

### AÑADIR

| # | Qué | Impacto | Esfuerzo | Justificación |
|---|---|---|---|---|
| A1 | **Clínica de muestra** con "Paciente Demo" y una consulta ya transcrita, analizada y con reporte por validar, todo sintético, visible apenas se crea la cuenta | Alto | 2 a 3 | Es el "ajá" en 2 minutos y no necesita paciente, consentimiento, video ni pago. Sirve también como **demo de ventas** repetible. Datos obviamente sintéticos, marcados "MUESTRA", y fuera de las cuotas del plan |
| A2 | **Ejemplo de reporte PDF descargable** en la landing (sintético) | Alto | 0,5 | Es el entregable que se vende. Un psicólogo decide al ver la nota, no al leer la lista de funciones |
| A3 | **Programa "Clientes fundadores"**: 10 cupos, precio fijo de por vida (por ejemplo, 50 % de descuento) a cambio de una sesión de retroalimentación al mes y permiso para citar su testimonio | Alto | 0,5 | Convierte las primeras ventas en aprendizaje y prueba social. No necesita código: es un cupón o un cambio de plan manual desde `/admin/clinicas` |
| A4 | **Contactar las 11 cuentas heredadas** antes del 18 de octubre: llamada personal, ayuda para verificarse y oferta de fundador | Alto | 1 | Son las personas que ya se registraron. La fecha límite de verificación es una excusa natural para hablarles. Es la fuente más rápida de los primeros 3 pagos |
| A5 | **Modo "consulta en Meet, Zoom o presencial"**: guía y prueba de que la transcripción capta bien las dos voces cuando la llamada ocurre fuera de E-Irene | Alto | 1 a 2 (prueba + guía) | Permite vender la nota sin pedirle al psicólogo que cambie de herramienta de video. Hay que probarlo primero: con audífonos, el micrófono del navegador solo capta al profesional |
| A6 | **Métricas del embudo** en `/admin`: registros → verificados → primer paciente → primer consentimiento → primera consulta → primer reporte validado → pago | Alto | 1,5 | Sin esto no se sabe qué paso arreglar. Pueden ser conteos agregados por fecha, sin ningún dato clínico |
| A7 | **Botón de WhatsApp de contacto** en la landing y dentro del producto | Medio | 0,25 | Con pocos clientes, la conversación humana vende y retiene más que cualquier función |
| A8 | **Página "Seguridad y cumplimiento" honesta**: qué está hecho (cifrado, RLS, borrado a 7 días, el audio no se guarda, consentimiento versionado) y qué está en curso (S.A.S., DPA, revisión legal) | Medio | 1 | Es la pregunta número uno de una clínica. La transparencia sobre lo pendiente genera más confianza que una promesa absoluta |
| A9 | **Validación clínica de la detección de riesgo**: que un psicólogo licenciado revise los 16 casos de `docs/revision-clinica-riesgo.md` | Alto (riesgo y venta) | 0,5 de gestión + horas del revisor | Hoy se vende una alerta que nadie validó clínicamente. Esto **refuerza** la ruta de alertas, no la cambia. Un cliente fundador puede ser el revisor |

---

## 4. Riesgos que bloquean vender

Ordenados por gravedad para cobrar el primer peso.

| # | Riesgo | Por qué bloquea | Qué hacer | Dueño | Esfuerzo |
|---|---|---|---|---|---|
| R1 | **La S.A.S. no está constituida**, y los documentos que firma el paciente muestran a una persona natural con su número de cédula como responsable (`lib/legal-documents/politica-datos.ts`). Ese nombre no es el de Henry ni el de Federico | Una clínica o un psicólogo cuidadoso va a preguntar quién responde por los datos. Probablemente la cuenta de Wompi, la factura y los contratos también estén a nombre de esa persona; hay que confirmarlo | Constituir la S.A.S. (es posible hacerlo en línea a bajo costo), o al menos confirmar que la persona natural que figura está de acuerdo y es quien efectivamente opera. Revisar si su cédula debe aparecer completa en un documento público | Henry y Federico | 1 a 2 semanas calendario |
| R2 | **No hay factura electrónica** y los precios dicen "IVA incluido" | En Colombia, si se cobra IVA hay que facturar electrónicamente ante la DIAN. Un cliente con contabilidad pide factura; una clínica no paga sin ella | Definir con un contador si se es responsable de IVA. Si sí, usar el facturador gratuito de la DIAN al principio, a mano. Si no, quitar "IVA incluido" | Henry y Federico + contador | 1 a 3 días |
| R3 | **Documentos legales sin revisión de abogada**: el memo está marcado "obsoleto", siguen marcadores sin llenar y las preguntas de REPS, RNBD y retracto están abiertas | Un error aquí afecta a cada cliente que se firma | Revisión puntual de abogada de los 3 documentos que firma el usuario (vinculación, política de datos y consentimiento del paciente). Buscar un consultorio jurídico universitario o un abogado amigo a cambio de un plan | Federico | 1 a 2 semanas calendario |
| R4 | **Sin DPA con OpenAI ni Deepgram**, pero el consentimiento del paciente dice que los proveedores "están obligados por contrato" | Es una afirmación que hoy no se puede sostener frente a la SIC | Firmar los DPA estándar que ambos ofrecen (suelen ser autoservicio) y confirmar que la retención de datos esté desactivada. Mientras tanto, ajustar el texto | Henry | 1 día |
| R5 | **La detección de riesgo no tiene validación clínica** (16 casos `sin_revisar`) | Si en una demo un psicólogo pregunta "¿quién validó esto?", hoy la respuesta es "nadie". Si una alerta falla con un cliente real, el daño es reputacional y posiblemente legal | Hacer A9 antes de las primeras ventas. No cambiar la ruta de alertas. No usar en la venta "detecta riesgo" sin decir que es un apoyo que el profesional valida (el consentimiento ya lo dice bien) | Henry + revisor clínico | 1 a 2 semanas calendario |
| R6 | **Canales que se simulan en silencio**: sin clave, transcripción, análisis, video, correo y WhatsApp caen al modo simulado sin error (`lib/providers/index.ts`, `lib/video/index.ts`). Una auditoría de agosto registró solo Deepgram y OpenAI configurados en Vercel | Una demo con un cliente donde el correo "se envió" pero no llegó, o donde la sala de video no conecta, mata la venta. Ya pasó dos veces (`978ed9b`) | **Antes de cada demo**, revisar `/admin/canales` en producción. Confirmar Resend, Daily (más el webhook) y la entrega del correo OTP de Supabase. No esconder el problema: que falle de forma visible, como pide `CLAUDE.md` | Henry | 0,5 |
| R7 | **El cobro con Wompi no está probado de punta a punta** con un evento real (README) | Si el primer cliente paga y el plan no se activa, se pierde la confianza en el primer minuto | Hacer un pago real pequeño de punta a punta en producción con una cuenta propia y reembolsarlo | Henry | 0,5 |
| R8 | **Telesalud (Res. 2654/2019)**: el producto no tiene un flujo propio de consentimiento para la atención remota; solo lo menciona el consentimiento general | Una clínica habilitada lo va a preguntar | Confirmar con la abogada si basta con la cláusula séptima del consentimiento actual. Si no, añadir el texto. Es una obligación del profesional, pero la plataforma debe facilitarla | Federico | 1 a 3 días |
| R9 | **Demo frágil**: no hay datos de muestra y la demo depende de un paciente de verdad, un consentimiento firmado y créditos de video | Cada demo cuesta 20 minutos de preparación y puede fallar | A1 resuelve esto | Henry | (en A1) |

---

## 5. Top 5 para hacer esta semana

| # | Acción | Por qué esta semana | Esfuerzo |
|---|---|---|---|
| 1 | **Llamar a las 11 cuentas heredadas** (A4): ayudarles a verificarse antes del 18 de octubre y ofrecerles el programa de fundadores (A3) | La fecha límite es en 6 días y son las únicas personas que ya mostraron interés. Es la vía más corta al primer pago | 1 día (Federico) |
| 2 | **Revisar canales y probar el cobro en producción** (R6 + R7): `/admin/canales` en verde, el OTP llega, un pago real de punta a punta con reembolso | Sin esto, cualquier venta de la acción 1 puede fallar en el primer minuto | 1 día (Henry) |
| 3 | **Definir la entidad y la factura** (R1 + R2): arrancar la constitución de la S.A.S., consultar a un contador sobre IVA y factura, y decidir qué nombre aparece como responsable | Es el bloqueo legal de fondo para cobrar. Tarda en calendario, así que hay que empezarlo ya | 1 día de gestión (los dos) |
| 4 | **Clínica de muestra + PDF de ejemplo** (A1 + A2) | Es el "ajá" en 2 minutos, para la web y para cada demo. Es lo que más acorta el embudo con lo que ya existe | 3 días (Henry) |
| 5 | **Quitar fricción barata**: SLA de verificación con aviso inmediato (S2), botón "Enviar por WhatsApp" para el consentimiento (S5), quitar las tarjetas de Recursos (Q1) y ajustar promesas de cumplimiento (Q6) | Son cambios de horas que eliminan el muro de espera y el problema de "el paciente no tiene correo" | 1 día (Henry) |

**Decisiones que se recomienda que firmen Henry y Federico** en Relevo:

1. El cliente de entrada es el psicólogo independiente.
2. Se congela el alcance 6 semanas (Q5).
3. Pasar de 5 planes a 3 (Q3).
4. Video incluido en los planes pagos, o vender explícitamente "usa tu propio video" (S4 / A5).

---

## Anexo: observaciones sueltas del recorrido

- El enlace de consentimiento generado en local apunta a `https://e-irene.co/enlace/...` y no a la URL del entorno. No afecta a producción, pero confunde en demos sobre un entorno distinto.
- El aviso "Link generado, pero el envío por correo no está activo" es correcto (falla de forma visible). Bien hecho; ese criterio hay que llevarlo también a transcripción, análisis y video.
- La ficha del paciente dice "Consultas: Requiere consentimiento". Es claro, pero no dice cómo resolverlo en un solo clic: falta un acceso directo a "enviar consentimiento".
- El panel de un profesional sin verificar muestra "Acciones rápidas" que redirigen a la verificación sin explicar por qué.
- El correo del OTP lo envía el SMTP de Supabase, no Resend. Revisar el remitente y la entregabilidad en producción (el SMTP por defecto de Supabase tiene límites muy bajos de envío).
