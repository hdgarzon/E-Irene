# e-irene: viabilidad y plan para los primeros 10 clientes

> Documento interno. No se commitea. Fecha: 12-oct-2026.
>
> **Cómo leer las cifras.** Cada cifra lleva una de dos marcas:
> - **(V)**: verificada. Se indica la fuente: una URL consultada el 11-oct-2026 o un archivo del repo. "(V, repo)" significa que el dato es interno; es cierto para el sistema, no para el mercado.
> - **(E)**: estimación. Se indica cómo se calculó o cómo averiguarla.
>
> Algunas fuentes son de terceros (prensa, blogs, comparadores) y no oficiales. Esas van marcadas "(V, secundaria)".

---

## 1. Veredicto

**Pivotar, y solo seguir si la validación de 3 semanas pasa los umbrales de la sección 3. Confianza: alta (~80 %, E) en que el producto actual, una plataforma completa de telesalud con video propio para clínicas, no es vendible por este equipo. Confianza baja (~35 %, E) en llegar a 10 clientes pagando en 6 meses aun con el pivote, por tres razones: menos de 10 h por semana cada uno, ningún clínico en el equipo y casi ninguna red en el sector.**
El pivote no cambia de mercado. Estrecha el producto a **notas clínicas automáticas en español para psicólogos independientes de consulta particular**, se vende fundador a fundador y se deja de escribir código hasta tener evidencia.
Si en 3 semanas no aparecen dolor real y alguien dispuesto a pagar, la respuesta correcta es **parar**, o pausar hasta sumar un cofundador clínico. Seguir puliendo el producto no lo resuelve.

---

## 2. Análisis de viabilidad

### 2.1 La verdad incómoda primero

| Hecho | Fuente | Por qué importa |
|---|---|---|
| 0 clientes pagando. En septiembre había 12 clínicas registradas, todas en Free, con 9 consultas y 0,2 h transcritas | (V, repo) `docs/costos-vs-planes-2026-09.md` | Me dijeron que son casi todas cuentas de prueba propias, así que **la demanda real medida es cero** |
| Ninguno de los dos es clínico y no hay un aliado clínico | (V) respuesta de ustedes | En salud mental la confianza la vende un par. Sin clínico no hay credibilidad, no hay red y nadie valida las alertas |
| Menos de 10 h por semana cada uno: unas 480 h-persona en 6 meses | (E) 2 × 10 h × 24 semanas | Alcanza para **una sola cosa**: vender o construir. No para las dos |
| Ningún caso del arnés de riesgo fue revisado por un clínico (0 de 16) | (V, repo) `docs/revision-clinica-riesgo.md` | Hoy las alertas de riesgo son un pasivo, no un argumento de venta (ver 2.6) |
| No hay DPA con Deepgram ni con OpenAI | (V, repo) `docs/COMPLIANCE.md` | La política de tratamiento no puede afirmar garantías contractuales en las transferencias de datos |
| La SAS no está constituida. El Responsable del tratamiento figura como persona natural | (V, repo) `docs/protocolo-incidentes-seguridad.md` §3 | Responsabilidad personal ilimitada. Además falta resolver cómo se emite factura electrónica |
| No se emite factura y está sin resolver si los precios llevan IVA | (V, repo) `docs/legal/00-memo-abogada.md`, pregunta 8 | No se puede cobrar en regla hasta resolverlo |
| Según COMPLIANCE.md, en producción faltan credenciales de correo, WhatsApp y Daily, y el video corre simulado | (V, repo) `docs/COMPLIANCE.md`. **Verificar si sigue así** | Si sigue así, la función estrella del producto no funciona en producción |
| La Res. 2654/2019 de telemedicina fue **derogada** por la Res. 1644 del 31-jul-2026, publicada el 07-sep-2026 | (V) [normograma MinTIC](https://normograma.mintic.gov.co/mintic/compilacion/docs/resolucion_minsaludps_1644_2026.htm) | `lib/legal-documents/vinculacion-profesional.ts` todavía cita la 2654. La 1644 trae reglas nuevas sobre IA y plataformas (ver 2.6) |

El producto está técnicamente muy por delante del negocio: tiene RLS, cifrado, rotación de claves, purgas auditadas y prorrateo de planes. Ese desbalance es el diagnóstico. **Se construyó para un cliente que nadie ha conocido todavía.**

### 2.2 El problema real y quién lo paga

**El problema más plausible.** Un psicólogo independiente dedica tiempo no facturable a escribir la evolución o historia clínica de cada sesión, y además debe conservarla en regla. El tiempo exacto **no está medido (E)**. Es justo lo que hay que averiguar en las entrevistas (hipótesis H1).

Los otros problemas que resuelve e-irene son más débiles como motivo de compra:

- **Videoconsulta.** Ya la cubren gratis Meet o Zoom, o la incluyen Saludtools y Doctoralia.
- **PHQ-9.** Es un formulario de 9 preguntas.
- **Reportes PDF.** Son un subproducto de la nota.
- **Alertas de riesgo.** Son valiosas, pero no se pueden prometer sin validación clínica.

| | Clínica o IPS de salud mental | Psicólogo independiente (particular) |
|---|---|---|
| Ticket potencial | Alto: plan Clínica a 249.000 COP/mes o Enterprise (V, repo `lib/plans.ts`) | Bajo: 59.000–99.000 COP/mes (V, repo) |
| Quién decide | Dueño o director médico, a veces con comité. Ciclo de meses (E) | La misma persona que usa el producto. Ciclo de días o semanas (E) |
| Qué exige para comprar | RIPS, facturación a EPS, historia clínica completa, varios roles e integraciones. e-irene no tiene RIPS ni factura electrónica (V, repo) | Que le ahorre tiempo, que sea legal y que sea simple |
| Acceso sin red ni dinero | Muy difícil | Posible: perfiles profesionales públicos en Doctoralia, Instagram y LinkedIn, y grupos de egresados |
| Cuántos hay | Conteo de prestadores de salud mental en REPS **no publicado**. Se averigua en prestadores.minsalud.gov.co con filtro por servicio | 81.923 profesionales de psicología en ReTHUS en 2022 (V, [Colpsic](https://www.colpsic.org.co/wp-content/uploads/2024/03/COMPETENCIAS-DEL-PSICOLOGO-EN-SALUD.pdf)). Cuántos ejercen en consulta particular: **desconocido (E)** |
| Veredicto | **No ahora** | **Sí, como primer segmento** |

**Tarifa por sesión de un psicólogo en Colombia:**

- 60.000 a 150.000 COP según El País (2023), citado por Psyred (V, secundaria, [psyred.org](https://psyred.org/cuanto-cuesta-un-psicologo/colombia/)).
- 70.000 a 250.000 COP en perfiles de Doctoralia en Bogotá (V, [doctoralia.co](https://www.doctoralia.co/psicologo/bogota)).

Conclusión: el plan Profesional, a 99.000 COP, cuesta aproximadamente **una sesión al mes** (E). Es un precio vendible si la herramienta ahorra varias horas al mes.

Psiquiatras: 1.283 en 2022 (V, [ACP](https://psiquiatria.org.co/wp-content/uploads/2023/02/21-02-2023_Comunicado_Colombia-necesita-mas-psiquiatras.pdf)). Es un segmento pequeño, saturado de trabajo y con más poder de pago. Sirve como segundo segmento, no como primero.

### 2.3 Competidores en Colombia

Todos los precios se consultaron el 11-oct-2026. "No publicado" significa que no hay precio público.

| Competidor | Qué ofrece | Precio | Video | IA o notas | Historia clínica | Amenaza para e-irene |
|---|---|---|---|---|---|---|
| **Saludtools** | Historia clínica, agenda, RIPS y factura electrónica, con página propia para psicología y psiquiatría | 89.000 / 147.000 / 168.000 COP por mes y profesional (V, [saludtools.com](https://www.saludtools.com/software-para-psicologos-y-psiquiatras)) | Ilimitado desde Plus | Dictado en Plus. HC por voz y resumen en Premium | Sí | **La más alta.** Por 168.000 COP cubre casi todo e-irene, más RIPS y factura |
| **Doctoralia Pro** | Agenda, perfil y marketplace de pacientes | 249.000 / 279.000 / 329.000 COP/mes con pago anual (V, [pro.doctoralia.co](https://pro.doctoralia.co/precios/para-especialistas)) | En Plus y VIP | Noa como complemento | En Plus y VIP | Alta. Además trae pacientes, cosa que e-irene no hace |
| **Noa Notes** (de Docplanner) | Escriba clínico con IA y notas ilimitadas | 119.900 COP/mes (V, [noa.ai/es-co/precio](https://noa.ai/es-co/precio)). Como complemento de Doctoralia: 169.900 (V). **Las dos cifras no coinciden** | No | Sí | Se integra con otros sistemas | **Directa contra el pivote propuesto**: mismo producto, notas ilimitadas y la marca Doctoralia detrás |
| **AgendaPro** | Agenda y CRM para centros | 29.900 a 510.000 COP/mes (V, [agendapro.com/co](https://agendapro.com/co/planes)) | Complemento desde 45.600 COP/mes | No | Fichas | Baja. Apunta a otro problema |
| **Gestabiz** | Agenda para psicólogos | Plan gratis; Básico desde 89.900 COP/mes (V, [gestabiz.com](https://gestabiz.com/co/blog/software-psicologos-colombia-2026)) | No verificado | No verificado | No verificado | Baja o media |
| **Encuadrado** | Agenda, ficha y transcriptor con IA para psicólogos | 0,6 a 3 UF/mes (V, [encuadrado.com](https://www.encuadrado.com/precio)) | "Online" | Sí | Sí | Hoy no opera en Colombia (solo Chile y México, V). Es el modelo a mirar: mismo segmento y mismo producto |
| **Heidi Health** | Escriba con IA, soporta español | Plan gratis. Planes pagos **no publicados** | No | Sí | No | Media. Plan gratis y español |
| **Upheal, Mentalyc, Freed, Nabla** | Escribas con IA de EE. UU. | USD 19,99 a 119/mes (V, páginas de precios de cada uno) | Solo Upheal | Sí, pero Freed y Nabla **escriben la nota en inglés** (V) | Solo Upheal | Baja en Colombia por idioma y moneda |
| **Selia, Terapify** | Marketplaces de terapia | Sesión desde 100.000 COP en Selia; 143.000 COP en Terapify (V) | Sí | No verificado | No verificado | No compiten por el software. **Podrían ser canal** |
| **Lo que se usa hoy** (Meet o Zoom, WhatsApp, Word) | La alternativa por defecto | 0 COP | Sí | No | Manual | **El competidor real.** Cuánto se usa en Colombia: **no verificado**; no hay encuesta pública. La Res. 1644/2026 prohíbe que WhatsApp o las redes sociales reemplacen las plataformas habilitadas (V, secundaria, [consultorsalud](https://consultorsalud.com/?p=340865)). Puede ser un argumento de venta, pero hay que leerlo en el texto oficial antes de usarlo |
| Medilink, Reservo, Doctocliq, 1DOC3 | Historia clínica o telemedicina | **No publicado** | No verificado | No verificado | Sí | Sin datos. Se averigua pidiendo una demo como prospecto |

**Lectura.** e-irene no tiene una ventaja defendible en video ni en historia clínica general. Su única diferencia posible es **la calidad de la nota clínica en español colombiano, hecha específicamente para psicoterapia**: enfoque terapéutico, PHQ-9 y evolución entre sesiones. Noa ya ataca ese mismo espacio con más marca. Para competir, el precio por debajo de los 119.900 COP de Noa no alcanza: la nota tiene que ser **mejor**, y eso lo tiene que decir un psicólogo, no ustedes.

### 2.4 Modelo de precios actual frente al mercado

| Plan e-irene | Precio con IVA incluido (V, repo) | Topes por ciclo | Ingreso neto si el IVA aplica: precio ÷ 1,19, menos Wompi (E) | Comparable en el mercado |
|---|---|---|---|---|
| Free | 0 | 5 pacientes, 5 consultas, 2 h | — | Heidi Free, Gestabiz gratis |
| Esencial | 59.000 | 20 consultas, 20 h, video aparte | ≈ 46.900 COP | Saludtools Standard 89.000 (sin IA) |
| Profesional | 99.000 | 30 consultas, 30 h, video aparte | ≈ 79.200 COP | Noa 119.900 con **notas ilimitadas** |
| Clínica | 249.000 | 5 profesionales, 75 consultas | ≈ 200.600 COP | 5 × Saludtools Premium = 840.000 |
| Videollamada | 9.000 por consulta | — | — | Saludtools Plus: video **ilimitado** por 147.000/mes |

Para el cálculo de Wompi se usó 2,65 % + 700 COP + IVA sobre la comisión (V, secundaria; la página oficial de Wompi devolvió 403). Si el IVA no aplica, el neto sube a 56.300 / 95.000 / 240.300 COP (E).

**Tres problemas:**

1. **El tope de 30 consultas no alcanza para una agenda real.** Un psicólogo con 15 a 20 sesiones semanales hace 60 a 80 al mes (E: la carga típica no está verificada; hay que preguntarla en las entrevistas). En ese caso Profesional se le queda corto y Noa le ofrece notas ilimitadas por 119.900.
2. **El video como complemento sale carísimo para quien atiende en línea.** 30 sesiones por video cuestan 99.000 + 30 × 9.000 = **369.000 COP/mes** (E, cálculo directo). Eso es más del doble de Saludtools Premium. Para el psicólogo que atiende online, e-irene hoy no compite.
3. **El IVA está sin resolver.** Si el servicio causa IVA, cerca del 16 % de cada pago es impuesto (E). Los márgenes de `costos-vs-planes-2026-09.md` no lo descuentan.

### 2.5 Costos variables por consulta

Las tarifas de los proveedores están verificadas el 11-oct-2026: [Deepgram](https://deepgram.com/pricing), [Daily](https://www.daily.co/pricing/video-sdk/), [OpenAI](https://developers.openai.com/api/docs/pricing). La arquitectura sale del repo: el modo video abre **2 conexiones** a Deepgram y Daily cobra por 2 participantes. Para convertir a pesos se usó una TRM de 3.116 (E: es la del 9-sep-2026 que usa el repo; actualícenla).

| Componente, consulta de 45 min | Presencial | Video |
|---|---|---|
| Deepgram Nova-3, tarifa promocional de USD 0,0048/min (V) | 0,22 USD (1 conexión) | 0,43 USD (2 conexiones) |
| Diarización, +USD 0,0020/min (V) | 0,09 USD | No aplica |
| Daily, USD 0,004 por participante-minuto (V) | — | 0,36 USD |
| gpt-4o, ~10.000 tokens de entrada y ~800 de salida (E, según el repo) | 0,03 USD | 0,03 USD |
| **Total** | **≈ 0,34 USD ≈ 1.070 COP (E)** | **≈ 0,82 USD ≈ 2.560 COP (E)** |
| **Total con la tarifa de lista de Deepgram, USD 0,0077/min** (V: la de 0,0048 es una promoción "por tiempo limitado") | ≈ 0,47 USD ≈ 1.460 COP (E) | ≈ 1,09 USD ≈ 3.390 COP (E) |

**Margen de contribución en el peor caso** (E): todas las consultas del tope, de 60 minutos y presenciales, con tarifa promocional y con IVA descontado.

- Esencial: ~41 %
- Profesional: ~48 %
- Clínica: ~49 %

Con la tarifa de lista, el peor caso de Profesional baja a ~25 %. Con consultas de 45 minutos y uso típico, el margen sube.

**Conclusión: los costos variables no son el problema.** Una consulta cuesta entre el 1 % y el 2 % de lo que cobra el psicólogo (E). El problema es que no hay ingresos.

**Costos fijos:** Vercel Pro USD 20 + Supabase Pro USD 25 = USD 45/mes (V, repo). En septiembre Supabase seguía en el plan Free, que **no sirve para datos clínicos**: no tiene backups diarios ni DPA (V, repo). Verifiquen si ya lo cambiaron.

**Lo que hace falta para que sea un negocio** (E): pagar, aunque sea mínimamente, a dos fundadores (2 × 5 M COP/mes) más la infraestructura exige unos **125 clientes Profesional** con IVA descontado. **Diez clientes son una validación, no un negocio**: 10 × 79.200 ≈ 0,8 M COP/mes netos.

### 2.6 Riesgos regulatorios y de responsabilidad clínica

| Riesgo | Detalle | Gravedad | Qué hacer y cuándo |
|---|---|---|---|
| **Res. 1644/2026, art. 23: IA en telemedicina** | La IA solo puede ser apoyo, hay que informar al paciente y "en ningún caso… podrá sustituir el juicio clínico". Exige trazabilidad y validación, y **registro INVIMA si la IA califica como dispositivo médico** (V, [normograma](https://normograma.mintic.gov.co/mintic/compilacion/docs/resolucion_minsaludps_1644_2026.htm)) | **Alta.** Un detector automático de riesgo suicida podría leerse como software de diagnóstico | Pregunta prioritaria para la abogada: ¿las alertas de riesgo convierten a e-irene en un dispositivo médico? Mientras no haya respuesta, **no vender las alertas como función principal** |
| **Res. 1644/2026, art. 24: plataformas** | La plataforma debe estar "licenciada y certificada en seguridad". El responsable del uso es el prestador. **El software no se habilita en REPS** (V, misma fuente) | Media | Averiguar con la abogada qué certificación exige. Actualizar la cita de la 2654 en `vinculacion-profesional.ts` (eso es trabajo legal; el cambio de código lo deciden ustedes) |
| **Responsabilidad clínica por las alertas** | 0 de 16 casos validados por un clínico (V, repo). Un falso negativo ("e-irene no avisó") ante un suicidio es el peor escenario reputacional y legal | **Alta** | Conseguir un psicólogo clínico que revise los casos *antes* de usar las alertas con pacientes reales. Reforzar en el contrato que la alerta es un apoyo |
| **Ley 1581: datos sensibles y transferencia internacional** | Los datos de salud son sensibles. La Circular SIC 005/2017 incluye a EE. UU. como país adecuado (V, secundaria, [Holland & Knight](https://www.hklaw.com/en/insights/publications/2017/08/changes-in-transfer-of-personal-data-to-other-coun); no leí completo el texto oficial). **No hay DPA** con Deepgram ni OpenAI (V, repo) | Media o alta | Firmar los DPA antes del primer paciente real. El de OpenAI es de autoservicio para la API (E: verificar); el de Deepgram se pide en security@deepgram.com (V, repo). Costo: 0 |
| **RNBD** | Obligatorio solo para sociedades con activos de más de 100.000 UVT. Las micro y pequeñas empresas están exentas, pero igual deben cumplir la Ley 1581 (V, secundaria) | Baja | Nada por ahora |
| **Persona jurídica y facturación** | Un SaaS colombiano debe emitir factura electrónica (V, secundaria, Oficio DIAN 430/2021). Sin SAS, el riesgo cae sobre una persona natural | **Alta para poder cobrar** | Antes del primer pago: RUT y factura electrónica. La DIAN tiene una solución gratuita de facturación (E: verificar si les aplica). Constituir la SAS solo cuando haya 3 pagos |
| **Estatuto del Consumidor** | Está sin resolver si el psicólogo que contrata cuenta como consumidor, con derecho de retracto (V, repo: memo, pregunta 7) | Baja | Validar con la abogada; no bloquea a 10 clientes |
| **Cuentas grandfathered** | 11 cuentas fueron aprobadas sin revisar credenciales; el plazo vence el 18-oct-2026 (V, repo) | Baja: son cuentas de prueba | Dejar que el plazo actúe |

---

## 3. Las 3 hipótesis que hay que validar antes de escribir más código

Las tres se prueban en paralelo durante **2 semanas de prospección, más una tercera para cerrar las entrevistas pendientes**, con 0 COP. El reparto sugerido: Federico hace los contactos y las entrevistas (unas 8 h/semana) y Henry participa en las entrevistas y prepara la demo con sesiones actuadas (unas 4 h/semana). **No se escribe código nuevo** salvo un bloqueo que impida hacer la demo.

### H1. Problema: documentar le cuesta tiempo al psicólogo y aceptaría que una IA transcriba la sesión

- **Por qué es la primera:** si falla, no hay producto.
- **Cómo:** 10 a 12 entrevistas de 20 minutos, **sin mostrar el producto**. Estilo *The Mom Test*: preguntar por el pasado, no por opiniones. Las preguntas:
  - "La última sesión que tuviste, ¿qué hiciste después para dejar registro?"
  - "¿Cuánto tiempo le dedicaste?"
  - "¿Qué herramienta usas y cuánto pagas?"
  - "¿Algún paciente se ha negado a que se registre algo?"
  - "¿Has probado algo para esto? ¿Por qué lo dejaste?"
- **Se cumple si** al menos 7 de 12 dedican 15 minutos o más por sesión a documentar, **y** al menos 6 de 12 no ven un obstáculo en pedir consentimiento al paciente para transcribir.
- **Falla si** la mayoría escribe dos líneas a mano y no le molesta, o si el consentimiento para grabar o transcribir les parece inviable con sus pacientes. En ese caso: **parar**.

### H2. Pago: lo pagarían, y no por debajo de lo que cuesta

- **Cómo:** con quienes cumplan H1, una segunda llamada con demo de 15 minutos. La demo usa **una sesión actuada**, nunca un paciente real, y muestra la nota generada. Al final, una oferta concreta: "Piloto de 30 días gratis; después, 59.000 COP/mes con el precio congelado 12 meses. ¿Lo empezamos esta semana?". Lo que cuenta como señal es un **compromiso con costo**: una fecha de inicio agendada, ponerle tiempo propio, o pagar por adelantado si lo ofrecen. Un "me interesa" no cuenta.
- **Se cumple si** al menos 3 de 8 demos terminan en un piloto con fecha y al menos 1 ofrece pagar o acepta pagar al terminar el piloto.
- **Falla si** la objeción dominante es "uso Noa", "Saludtools ya lo hace" o "no pagaría por esto". En ese caso, pivotar de segmento a psiquiatras, que tienen más poder de pago, o parar.
- **Además se mide:** cuántas sesiones hacen al mes, para recalibrar el tope de 30, y qué usan hoy. Eso responde la pregunta sobre Noa.

### H3. Canal: se puede llegar al cliente sin dinero y sin red

- **Por qué importa tanto aquí:** con menos de 10 h por semana y ninguna red, si el canal en frío no responde, nada de lo demás importa.
- **Cómo:** 100 mensajes personalizados en 2 semanas, 50 por semana, a psicólogos con perfil profesional público: Doctoralia, Instagram profesional, LinkedIn. Se reparten en tres canales para comparar. Se registran en una hoja de cálculo: canal, fecha, respuesta y reunión. **Solo datos de contacto profesional publicados por la persona, sin armar bases de datos masivas**: la Ley 1581 también aplica a la prospección comercial.
- **Se cumple si** responden 10 o más de 100 (10 %) y se agendan 8 o más reuniones.
- **Falla si** responden menos de 5 de 100. En ese caso, el plan de ventas de la sección 4 no es realizable con esta dedicación. Las alternativas son conseguir un cofundador o aliado clínico que abra puertas, o parar.

### Decisión al final de la semana 3

| H1 | H2 | H3 | Decisión |
|---|---|---|---|
| ✓ | ✓ | ✓ | Ejecutar el plan de 6 meses |
| ✓ | ✓ | ✗ | Solo seguir si consiguen un aliado clínico con red en los siguientes 30 días; si no, parar |
| ✓ | ✗ | cualquiera | Probar con psiquiatras 2 semanas más; si tampoco funciona, parar |
| ✗ | cualquiera | cualquiera | **Parar.** Escribir un post-mortem y conservar el código como activo |

**En paralelo, y fuera del presupuesto de horas de ventas:** buscar un psicólogo clínico asesor a cambio de equity entre 0,5 % y 2 % (E: rango habitual para asesores) más el producto gratis. Es la palanca más grande que tienen: credibilidad, red y validación de las alertas. Salgan a buscarlo entre las entrevistas de H1.

---

## 4. Plan de 6 meses

Este plan solo aplica si la sección 3 se cumple. Las metas están dimensionadas para unas 8 h/semana de ventas de Federico y 2 a 4 h/semana de Henry entre onboarding y correcciones.

### 4.1 Cliente ideal

| Atributo | Valor |
|---|---|
| Quién | Psicólogo clínico con tarjeta profesional en Colombia y **consulta particular** (no por EPS) |
| Experiencia | 3 a 12 años: tiene agenda llena pero todavía hace todo solo |
| Volumen | 10 a 25 sesiones por semana, con al menos la mitad **presenciales** (el modo de e-irene con mejor margen) o en Meet o Zoom |
| Señales de que paga | Tiene perfil pago en Doctoralia, página web propia o cobra 100.000 COP o más por sesión |
| Dolor | Escribe la evolución de noche o el fin de semana; se atrasa con la historia clínica |
| Zona | Medellín y Bogotá primero (E: sin dato de concentración; es para poder hacer reuniones presenciales si conviene) |
| Quién no es cliente ideal | Clínicas, IPS, EPS, practicantes, psicólogos que atienden casi todo por WhatsApp, y quien necesita RIPS o factura a EPS |

### 4.2 Precio para los primeros clientes

**Plan Fundador:** las funciones del plan Profesional por **59.000 COP/mes con IVA incluido, congelado 12 meses**, con 30 días de piloto gratis y sin tarjeta.

- **Condiciones:** una llamada de 20 minutos cada dos semanas durante el piloto, permiso para usar un testimonio con nombre si queda satisfecho, y pago mensual o anual (anual: 590.000 COP, equivalente a 10 meses).
- **Límite:** solo los primeros 15 cupos, y se dice así.
- **Por qué este precio:** queda por debajo de Noa (119.900) y de Saludtools Premium (168.000) (V), y aun así deja margen positivo con uso típico (E, sección 2.5). Lo que se busca con estos clientes es aprendizaje y referencias, no ingreso.
- **Riesgo del precio:** en el peor caso de uso, con la tarifa de lista de Deepgram, el margen queda cerca de cero (E). Con 10 clientes la exposición máxima es de unos 200 USD/mes (E). Es aceptable.
- **Video:** en el piloto se incluye sin costo, para medir cuánto lo usan. No se cobran los 9.000 COP por consulta hasta saber si el video importa.
- **Requisito previo al primer cobro:** RUT con la actividad correcta y factura electrónica (sección 2.6).

### 4.3 Metas por mes, con metas semanales

El embudo supuesto (todo **E**, para recalibrar con los datos reales de H3): **respuesta 10 %, de respuesta a demo 60 %, de demo a piloto 40 %, de piloto a pago 50 %**. Para 10 clientes hacen falta ~20 pilotos, ~50 demos y ~85 respuestas, es decir, **unos 850 contactos en 5 meses: 40 por semana**.

| Mes | Foco | Contactos por semana | Demos por semana | Pilotos nuevos en el mes | Pagos acumulados al cierre | Hito o condición para avanzar |
|---|---|---|---|---|---|---|
| **1** (sem. 1–4) | Validación (sección 3) y requisitos previos | 50 | 0 entrevistas → 2–3 demos desde la sem. 3 | 2 | 0 | Decisión de la sem. 3. RUT y factura listos. DPA de OpenAI y Deepgram solicitados. Supabase en Pro. Correo de protecciondedatos funcionando |
| **2** | Primeros pilotos | 40 | 3 | 4 | 0–1 | Primer piloto que usa e-irene en al menos 8 sesiones reales. Asesor clínico conseguido o descartado |
| **3** | Convertir los primeros pilotos | 40 | 3 | 4 | 2 | **Corte:** con menos de 1 pago y menos de 5 pilotos activos, revisar si hay que parar |
| **4** | Referidos | 35 contactos + 1 pedido de referido a cada piloto | 3 | 4 | 4 | Primer cliente que llega por referido |
| **5** | Repetir lo que funcionó | 35 | 3 | 4 | 7 | Retención: 0 cancelaciones entre los que pagan |
| **6** | Cierre | 30 | 2–3 | 2 | **10** | Decidir si seguir y cómo (sección 4.5) |

**Métricas semanales en una hoja compartida, revisadas los lunes en 15 minutos:**

- contactos enviados
- respuestas
- reuniones agendadas
- demos hechas
- pilotos activos
- sesiones usadas por piloto
- pagos
- motivos de "no"

**La métrica que predice todo es el uso del piloto:** un piloto con menos de 4 sesiones en las primeras 2 semanas no se va a convertir en pago (E). Si eso pasa, Henry lo llama ese mismo día.

### 4.4 Guion del primer contacto

**Mensaje en frío por Instagram, LinkedIn o el canal profesional público.** Va personalizado en la primera línea, con menos de 80 palabras y sin enlace:

> Hola [Nombre], vi tu perfil en [Doctoralia/Instagram] y que trabajas [con adolescentes / terapia cognitivo-conductual / en Medellín].
>
> Soy Federico. Estamos investigando cómo los psicólogos de consulta particular en Colombia llevan la historia clínica y cuánto tiempo les quita. No te voy a vender nada en esta llamada: busco entender cómo lo haces hoy.
>
> ¿Tendrías 20 minutos esta semana o la próxima? A cambio te comparto lo que aprendamos de otros colegas.

**Seguimiento a los 4 días si no responde, una sola vez:**

> [Nombre], te escribo de nuevo por si se perdió el mensaje. Si ahora no es buen momento, no hay problema. ¿Hay algún colega al que sí le interese el tema?

**Al cierre de la demo:**

> Por lo que me contaste, pasas unas [X] horas a la semana escribiendo evoluciones. Te propongo probarlo 30 días gratis con tus sesiones reales, con el consentimiento de tus pacientes, que la plataforma ya gestiona. Si al final te ahorra tiempo, quedas como cliente fundador a 59.000 al mes, congelado por un año. ¿Lo arrancamos el [día]? Yo te acompaño en la primera sesión.

Notas:

- **Nunca** prometer "detecta riesgo suicida". La frase segura es: "señala fragmentos para que tú los revises".
- En la demo nunca se muestra información de pacientes reales; se usa una sesión actuada con `Paciente Demo`.

### 4.5 Qué decidir en el mes 6

- **Con 10 o más clientes pagando y retención del 80 % o más:** hay señal. Hay que decidir si uno de los dos pasa a tiempo completo, constituir la SAS, buscar capital pre-semilla o una aceleradora, y calcular el costo de adquirir un cliente vendiendo en persona.
- **Con 4 a 9 clientes:** hay producto pero no hay motor de crecimiento. Las salidas son un cofundador comercial o clínico, o una alianza de distribución con un marketplace (Selia o Terapify), un gremio o una universidad.
- **Con 3 o menos:** parar. Lo construido tiene valor como portafolio o como base para venderlo a un actor existente (E: no hay comprador identificado).

---

## 5. Qué NO hacer en estos 6 meses

1. **No escribir funciones nuevas.** Henry solo corrige lo que bloquee a un piloto. Nada de WhatsApp, Enterprise, cambios de plan, mejoras al video ni nuevos instrumentos psicométricos.
2. **No venderle a clínicas, IPS ni EPS.** Necesitan RIPS y facturación, el ciclo es largo y no tienen red para llegar. Se retoma después de 10 clientes independientes.
3. **No migrar de proveedor de transcripción** (AssemblyAI o Rev.ai) para ganar margen. El margen no es el problema y el cambio pone en riesgo la calidad de las alertas.
4. **No presentar las alertas de riesgo como argumento de venta** hasta que un clínico valide los casos y la abogada responda sobre INVIMA.
5. **No usar pacientes reales en demos ni pruebas**, ni pedirle a un piloto que comparta datos clínicos fuera de la plataforma.
6. **No cobrar sin RUT y factura electrónica**, y no constituir la SAS antes de tener 3 pagos: el dinero y el tiempo hacen más falta en ventas.
7. **No pagar publicidad** (no hay presupuesto, y con 0 clientes no sabrían qué anunciar), **no hacer estrategia de contenido** (no hay horas), **no salir de Colombia** y **no levantar capital** antes de tener 10 clientes.
8. **No empujar el plan Free como adquisición.** El piloto acompañado reemplaza al Free: un usuario Free sin acompañamiento no enseña nada y, con estas horas, nadie lo va a acompañar.
9. **No rediseñar los precios públicos** hasta tener 10 conversaciones de pago. El Plan Fundador es una oferta directa, no una página nueva.
10. **No medir likes, registros ni "me interesa".** Solo cuentan pilotos con uso y pagos.

---

## Anexo: cómo averiguar lo que hoy no se sabe

| Dato que falta | Cómo conseguirlo sin dinero |
|---|---|
| Horas por semana que un psicólogo dedica a documentar | Entrevistas de H1 |
| Cuántas sesiones al mes hace un psicólogo particular | Entrevistas de H1 y H2 |
| Cuántos psicólogos usan Noa, Saludtools o nada | Preguntarlo en cada entrevista; anotar la marca y el precio que pagan |
| Precios de Medilink, Reservo y Heidi | Pedir la demo como prospecto |
| Conteo de prestadores de salud mental | REPS en prestadores.minsalud.gov.co, filtrando por servicio de psicología o psiquiatría |
| Si las alertas de riesgo cuentan como dispositivo médico | Pregunta para la abogada (Res. 1644/2026, art. 23) |
| Qué certificación de seguridad exige el art. 24.2 de la Res. 1644 | Abogada o consulta escrita a MinSalud |
| Si aplica IVA y cómo facturar | Contador (memo, pregunta 8) |
| Si en producción el video y el correo están configurados de verdad | Henry, 15 minutos: hacer una consulta real de prueba en producción |
