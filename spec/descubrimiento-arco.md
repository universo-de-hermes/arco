# ARCO — Cuestionario de descubrimiento
**Proyecto:** Recepcionista-filtro por estrato/barrio + agendamiento de visitas
**Objetivo:** responder esto ANTES de escribir una línea de código.

> Regla de oro: si una pregunta no cambia el comportamiento del bot, no va.

---

## ✅ DECISIONES CONFIRMADAS (6/10/2026)

| Tema | Decisión |
|---|---|
| Ciudad | **Barranquilla** |
| Nombre del bot | **Sacul** |
| Canal | WhatsApp |
| Número | **3112493877** — solo de la empresa |
| Estrato | **Solo 4, 5 y 6** · distribución 15% / **70%** / 15% → el foco real es **estrato 5** |
| Barrios autorizados | Riomar · Villa Carolina · Ciudad Jardín · Villa Country · Golf · Caujaral · Pradomar · **Tabor · Mallorquín · Villa Campestre** |
| Cliente no calificado | **Cordial y cierra** — "Gracias por escribir a ARCO, por ahora no atendemos esa zona." (sin referido, sin lista de espera, sin pasarle el caso a Juan) |
| **Filtro 2 — proyectos que SÍ** | Remodelación completa de apto/casa · cocinas · baños · closets y vestieres · diseño de interiores (planos/renders, sin obra) · decoración, mobiliario a medida e iluminación · locales comerciales u oficinas · arreglos pequeños |
| **Filtro 2 — proyectos que NO** | Obra gris, ampliaciones, segunda planta · fachadas, terrazas, piscinas → **cierra cordial** (mismo trato que fuera de zona) |
| Suministro | **Todo a costo** (materiales + mano de obra). Sin pedido mínimo ni máximo. |
| **Datos que pide Sacul** | Barrio (filtro) · tipo de proyecto (filtro) · **dirección exacta** · **fotos del espacio** · nombre |
| NO pregunta | Estrato · presupuesto · propietario/arrendatario · urgencia · cómo nos conoció |
| Flujo de datos | **Ciudad (fija: Barranquilla)** → barrio → proyecto → dirección exacta → fotos → nombre |
| Precios | **Sacul nunca habla de plata.** Siempre: "el valor exacto lo da el arquitecto en la visita, sin compromiso." |
| Cliente que no llega | **Nada automático.** Lo cuadra Juan directamente. Sacul no rastrea inasistencias (el recordatorio previo sí se mantiene). |
| Casos raros | Sacul: **"un momento, te contacta un asesor"** + aviso por correo a Juan. Nunca improvisa respuestas raras. |
| **Correo ARCO** | Una sola cuenta. Sacul manda ahí; Juan y Carlos la leen. Asunto indica para quién: *"Visita - Juan Diaz - [fecha]"* / *"Visita - Carlos Otero - [fecha]"*. |
| **Correo ARCO** | **gerencia@arcoluxury.com** — única cuenta. Sacul manda ahí; Juan y Carlos la leen. Asunto: *"Visita - Juan Diaz - [fecha]"* / *"Visita - Carlos Otero - [fecha]"*. |
| **Marca ARCO** | **Negro + Blanco** · Tipografía: **Montserrat** · Sin color de acento (si surge uno, se añade). |
| **Logo** | `VECTOR ARCO LOGO.ps` (en carpeta del proyecto) |
| **Meta Business ARCO** | *Pendiente: el hermano es dueño; Jota pedirá acceso. Si no existe, se crea y Jota administra.* |
| Horario de atención | Sacul atiende **24/7** (asumido) |
| Visitadores | **Juan Diaz** y **Arq. Carlos Otero** (2 agendas) |
| Días de visita | Todos, excepto **jueves, domingo y festivos** |
| Franjas | 9:00–12:00 y 14:00–17:00 |
| Cupo | **Máx 5 visitas/día** |
| Duración visita | 1 h 30 |
| Reparto | **Juan Diaz 80% / Carlos Otero 20%** · ambos atienden cualquier cliente · el cliente **no** elige |
| Regla derivada | Juan = principal (**4 cupos/día**), Carlos = apoyo (**1 cupo/día**) → 5/día = 80/20 exacto |
| Cobro | *(aplazado)* |
| Aviso de visita a ARCO | **Por correo** *(correo destino: pendiente)* |
| Visual | **Panel web propio** — clon de la agenda de CJ Medical, con logo/marca de ARCO. **Deprioritizado: se hace al final.** |
| Aviso al cliente | Asumido: confirmación al agendar + recordatorio el día anterior |
| Migración del WhatsApp | *(último paso — se pilota en número de prueba)* |

### Grilla de horarios derivada (se ofrecen al cliente)

| Franja | Hora | ✓ |
|---|---|---|
| Mañana | 9:00 | ✓ |
| Mañana | 10:30 | ✓ |
| Tarde | 14:00 | ✓ |
| Tarde | 15:30 | ✓ |

→ 4 cupos por visitador × 2 visitadores = 8 cupos brutos, **cortados a 5/día**.
Se ofrecen en :00 y :30, igual que la agenda de CJ Medical.

**Diseño del filtro (decidido):** el bot pregunta **barrio**, no estrato.
El estrato se deriva del barrio y queda como dato de ficha. Preguntar "¿cuál es su
estrato?" suena clasista, invita a mentir y rompe la conversación.

---

## 🗺️ ESTRUCTURA PROPUESTA (de principio a fin)

### Fases de montaje

| Fase | Qué se hace | Requiere de alguien |
|---|---|---|
| **0** | Cerrar el spec (este cuestionario) | Jota + hermano |
| **1** | Sacul conversando y agendando, en el **número de prueba de Meta** | Nadie — yo |
| **2** | **Piloto real**: clientes de ARCO escriben al número de prueba | Hermano — solo compartir el número |
| **3** | **Migrar el 3112493877** a la API oficial de WhatsApp | Hermano — guiado paso a paso |
| **4** | **Panel de ARCO** (marca ARCO) + correo de visitas + recordatorios | Logo y colores de ARCO |
| **5** | Entrega + manual de una página para Juan y Carlos | — |

### Arquitectura — se reutiliza la de CJ Medical

`FastAPI` + `PostgreSQL` + `OpenRouter (DeepSeek)` + `WhatsApp Cloud API` + panel HTML autocontenido.
Nada nuevo que inventar: es clonar, rebautizar y cambiar filtros, sedes, visitadores y marca. Por eso sale rápido.

### Guion de Sacul, paso a paso

1. Cliente escribe → **Sacul**: *"Hola, te habla Sacul de ARCO 👋 Hacemos remodelación y diseño de interiores. ¿En qué barrio queda el espacio?"*
2. *"¿En qué ciudad estás?"* → fija **Barranquilla** (si dice otra → cierra cordial).
3. Cliente dice el barrio → **FILTRO 1 (barrio)**
   - Fuera de los 10 → cierra cordial. **FIN.**
   - Dentro → sigue
3. *"¿Qué necesitas hacer?"* → menú de proyectos → **FILTRO 2 (proyecto)**
   - Obra gris / ampliaciones / segunda planta / fachadas / terrazas / piscinas → cierra cordial. **FIN.**
   - Resto → sigue
4. Cuéntame más + **fotos** del espacio
5. **Nombre** y **dirección** de la visita
6. *"¿Qué día te sirve?"* → Sacul ofrece los cupos libres (sin jueves, domingos ni festivos · máx 5/día)
7. Confirmación: *"Listo [nombre], te visita [Juan/Carlos] el [día] a las [hora]."*
8. **Ficha → correo a ARCO** + queda agendada en el panel
9. **Recordatorio** al cliente el día anterior
10. Si cancela → Sacul reagenda; si no llega → *(pendiente)*

### Lo que falta para cerrar el spec

| # | Pregunta | Estado |
|---|---|---|
| 6 | Qué proyectos hace ARCO y cuáles no | ✅ |
| 7 | Qué más le pregunta al cliente (dirección, fotos…) | ✅ |
| 8 | Si Sacul puede dar precios | ✅ |
| 9 | Cliente que no llega / reagendamiento | ✅ |
| 10 | Quién más contesta el chat · escalamiento a humano | ✅ |
| 11a | Correo ARCO | ✅ **gerencia@arcoluxury.com** |
| 11b | Celulares visitadores | ✅ |
| 11c | Logo / colores de ARCO | ✅ Negro + Blanco · Montserrat · **Logo: VECTOR ARCO LOGO.ps (en proyecto)** |
| 11d | Meta Business de ARCO | ✅ **Pendiente de acceso** — el hermano es dueño; Jota pedirá acceso. Si no existe, se crea y Jota administra. |

---

## 🔴 Las 3 bloqueantes (sin esto no se puede empezar)

- 🔴 **B1.** ¿Cómo define hoy, en la práctica, un cliente que le sirve y uno que no? (ej: "estrato 4+ en X barrios"). Si no hay regla clara, el bot no puede filtrar nada.
- 🔴 **B2.** ¿Por dónde le entran hoy los clientes y quién contesta? (WhatsApp, Instagram, Facebook, llamadas, voz a voz)
- 🔴 **B3.** ¿Con qué número de WhatsApp quiere atender al cliente? ¿Es el mismo que usa para amigos/familia o hay uno de negocio aparte?

---

## Bloque 1 — El negocio

1. ARCO ¿qué hace exactamente? (remodelación completa, cocinas, closets, diseño, obra gris, decoración…)
2. ¿Cuáles son los 3–5 servicios que más vende?
3. ¿Cuánto cuesta en promedio un trabajo? Rango mín / máx.
4. ¿Trabaja en Medellín o en varias ciudades?
5. ¿Atiende proyectos residenciales y comerciales, o solo residencial?

## Bloque 2 — El filtro (el corazón del proyecto)

6. Barrios o zonas que SÍ atiende (y hasta dónde está dispuesto a desplazarse).
7. Barrios o zonas que quiere DESCARTAR de entrada.
8. ¿Cuál es el estrato mínimo? ¿Estrato 3, 4, 5? ¿Es un "no" absoluto o solo indica que es menos probable cerrar?
9. ¿Qué otros filtros quiere aplicar?
   - Presupuesto declarado (¿mínimo cuánto?)
   - Es propietario o arrendatario
   - Vivienda propia/o renovación de apto en arriendo
   - Tipo de proyecto (solo cotiza obra, solo diseño…)
   - Urgencia (¿para cuándo lo necesita?)
10. Cuando el cliente NO califica, ¿qué debe decirle exactamente el bot? ¿Se descarta en silencio, se le da referido, se le deja como "lista de espera"?
11. ¿El filtro es para protegerse de tiempo perdido, de clientes difíciles, o de visitas en zonas muy lejos? (Esto cambia el diseño.)
12. Cliente que miente o exagera el estrato/presupuesto: ¿qué debe pasar?

## Bloque 3 — Canales de entrada

13. ¿El bot debe atender WhatsApp? ¿Instagram DM? ¿ambos?
14. ¿Va a ser la recepcionista principal del negocio (todo contacto pasa por ella) o solo un filtro que manda a él?
15. Aparte del teléfono, ¿dónde están hoy los datos de clientes? (Excel, cuaderno, cuentas de zapato…)
16. ¿Alguien más contesta el chat en el negocio?

## Bloque 4 — Visitas y agenda

17. ¿Quién hace la visita? Él, un vendedor, un arquitecto?
18. ¿Cuántas visitas puede hacer al día / a la semana sin desordenarse?
19. Días y horarios en que quiere que le agenden visitas.
20. ¿Cuánto dura una visita típica? (para calcular cuántas caben)
21. Cuando el bot agenda, ¿contra qué calendario? ¿Google Calendar? ¿Aplica igual para los tres (él y su equipo)?
22. ¿Qué pasa con la visita agendada y el cliente no llega? ¿Se reagenda solo o lo llama él?

## Bloque 5 — Qué pasa después (handoff)

23. Cliente que SÍ califica: ¿qué quiere que reciba él? (nombre, celular, dirección, servicio, estrato, barrio, presupuesto, fecha de visita)
24. ¿Cómo quiere enterarse en el momento? (WhatsApp a él, correo, panel web)
25. ¿El bot puede hablar de precios? ¿Da rangos, "desde X", o siempre "el asesor le da el valor"?
26. ¿El bot puede cerrar la cotización o eso es siempre de él?
27. ¿Quiere que el bot haga seguimiento a los que no contestan o no cierran? ¿Cada cuánto?

## Bloque 6 — Técnico y permisos

28. El WhatsApp que use hoy, ¿es personal (WhatsApp normal) o ya es WhatsApp Business con número aparte?
29. ¿Autoriza conectar ese número a una integración oficial (Meta podría mostrar el mensaje de "número conectado a un servicio") o prefiere un número nuevo para el bot?
30. ¿Cuánto está dispuesto a pagar mensual por el servicio? (hosting + API + IA)
31. Piloto: ¿probamos 15 días con su número y unos 20 clientes reales antes de entregar?

---

## Lo que necesito yo de la respuesta técnica (después)

- Número definitivo de WhatsApp + quién administra el Meta Business de ARCO
- Google Calendar al que se agendan las visitas (cuenta y permiso)
- Lista de barrios cerrada (para codificarla en el filtro)
- Texto exacto de los mensajes de descarte / de confirmación

---

## Cómo usarlo

Mandarlo en **6 bloques, uno por mensaje**, no todo de golpe.
Si solo quiere contestar lo mínimo: **B1, B2, B3, 6, 8, 18, 23** — con eso ya se puede diseñar el flujo completo.
