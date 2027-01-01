# Cambios · Normativa Tributaria

<!-- Generado al derivar el paquete desde cambios.yaml. No editar a mano. -->

Qué cambia para quien usa este saber, versión por versión. Lo que corre de verdad el servicio lo dice su herramienta `ver_cambios`; esto es la copia del paquete.

## v0.3.157 · 2027-01-01

Añade 2 documentos que el SII publicó desde la versión anterior (la resolución 195 de 2026 y la resolución 196 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.156 · 2026-12-30

El conector ahora ofrece su propio skill por MCP (skills-over-MCP): quien usa Normativa Tributaria como conector —sin instalar el plugin— recibe el skill «empezar-aqui», que orienta sobre qué puede pedirle al saber. Es el primero; los demás llegan en versiones siguientes. Para quien ya usa el plugin no cambia nada: ese skill ya le llegaba con el plugin.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.155 · 2026-12-30

No llegó a publicarse. Se etiquetó para llevar el skill del conector a staging, pero el empaquetado dejaba el skill fuera de la imagen y el despliegue falló; ninguna instancia sirvió esta versión. Su contenido se publica, ya corregido, en la 0.3.156.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.154 · 2026-12-30

Para ciertos artículos, el ACN del SII entrega los datos correctos del título pero el cuerpo de OTRO artículo. Ahora el saber lo detecta y lo avisa antes del texto: dice que el cuerpo servido abre con otro artículo y que no se cite como el pedido. Son tres casos hoy —el artículo 1 del IVA (sirve el texto del artículo 2), el crédito del N° 5 del artículo 54 de la Renta (sirve el 56) y el inciso 7 del artículo 88 del Código Tributario (abre con el 87)—, confirmados contra el ACN en vivo. Para el artículo 1 del IVA, además, se cita su texto real —una sola frase— tomado del Diario Oficial/LeyChile, porque el ACN no lo publica. El aviso se computa al servir y se retira solo si el SII corrige el texto. No cambió ningún dato de la ley.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.153 · 2026-12-30

Cada aviso del articulado ahora dice en qué se apoya. Al pedir un artículo cuyo texto servido quedó atrás, junto al aviso aparece si el cambio ya lo instruyó el SII —hay una circular, resolución u oficio citable en el corpus— o si por ahora se apoya sólo en la ley o un decreto leídos en el Diario Oficial, cuando el SII todavía no emite la instrucción. Así quien lee no confunde una señal legislativa nuestra con el criterio del Servicio. Es una señal añadida; no cambió ningún texto de la ley ni ningún aviso existente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.152 · 2026-12-30

Corrige un caso en que, al pedir un numeral o inciso de un artículo, el saber lo marcaba como derogado porque otro numeral que comparte exactamente el mismo texto sí lo estaba. El ACN guarda juntos los numerales que comparten cuerpo, y la marca del Servicio se leía sobre todo el grupo en vez de sobre la parte pedida. Se notaba sobre todo en el artículo 56 de la Renta: su N° 1 está derogado y comparte el inciso 1° con el N° 2, el N° 3 —el crédito de primera categoría— y el N° 5, que rigen, y los cuatro salían marcados como derogados. Ahora la marca es de la parte servida: sólo se avisa de la que el Servicio marca a ella. No cambió el texto de la ley ni ningún dato.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.151 · 2026-12-30

Añade avisos en más artículos cuyo texto servido quedó atrás, cada uno con respaldo oficial. Un grupo se apoya en documentos del SII que ya están en el saber (circulares y resoluciones sobre el IVA, el Código Tributario y la Renta). Otro grupo se apoya sólo en la ley o el decreto, leídos en el Diario Oficial, cuando el SII todavía no instruye el cambio: los tramos del precio del cobre de la renta presunta minera, que un decreto reajusta cada año, y varios artículos del Código Tributario que la Ley 20.322 —la que creó los Tribunales Tributarios y Aduaneros— derogó y el texto servido aún trae. En cada aviso se dice de dónde viene el respaldo. El texto de la ley no se tocó.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.150 · 2026-12-30

Al pedir ciertos artículos de la ley, el saber ahora advierte —antes del texto— qué cambia el 1 de enero de 2027 y cuándo lo que entrega ya quedó atrás. Añade avisos en 10 artículos: entre lo que cambia en enero están el impuesto a la venta de acciones con presencia bursátil (artículo 107) y la restitución del crédito de primera categoría (artículos 14, 38 bis, 56, 63 y 74), más el reajuste de los mínimos de la Ley de Timbres. Corrige además dos avisos anteriores: el de las tasas de Timbres (artículo 2) y el del artículo 121 del Código Tributario, cuya regla de transición cambió con las Leyes 21.806 y 21.850. El texto de la ley no se tocó.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.149 · 2026-12-30

Añade 9 documentos que el SII publicó desde la versión anterior.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.148 · 2026-12-29

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 186 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.147 · 2026-12-25

Los avisos que acompañan a las respuestas se presentan como avisos de MindTheContext y con su texto exacto, para que no se confundan con una comunicación del SII.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.146 · 2026-12-25

El saber puede entregar avisos junto a sus respuestas a quien lo usa con el plan gratuito: por ejemplo, hasta cuándo dura un período sin límite de créditos. Hoy no hay ninguno cargado, así que nada cambia todavía para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.145 · 2026-12-25

Añade 2 documentos que el SII publicó desde la versión anterior (la resolución 184 de 2026 y la resolución 185 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.144 · 2026-12-24

Las respuestas no cambian. Desde esta versión, quien conecta el saber sin tener un contrato ya no queda rechazado: entra con un plan gratuito de 25 créditos al mes, después de aceptar los términos de uso y autorizar el tratamiento de sus datos en la página de Mi Cuenta. A quien tiene acceso por el contrato de su organización no le cambia nada. Los términos, la política de privacidad y los límites del plan están en mindthecontext.ai.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.143 · 2026-12-24

Al pedir ciertos artículos de la ley, el saber ahora advierte —antes del texto— cuándo lo que entrega quedó desactualizado por una reforma posterior o necesita una precisión, y cita la norma que lo cambió con la evidencia que lo respalda en el propio corpus. Siete artículos llevan ya ese aviso, entre ellos el artículo 2 de la Ley de Timbres y Estampillas, cuyas tasas servidas (0,166 % sin plazo, 0,033 % por mes, tope 0,4 %) son las anteriores al 1 de enero de 2016: la Ley 20.780 las reemplazó por el doble. El texto de la ley no se tocó; el aviso lo acompaña para que no se cite una tasa derogada como vigente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.142 · 2026-12-24

Añade 6 documentos que el SII publicó desde la versión anterior (la circular 53 de 2026, la circular 54 de 2026, la circular 55 de 2026, la resolución 181 de 2026, la resolución 182 de 2026 y la resolución 183 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.141 · 2026-12-23

Las respuestas no cambian. El saber queda preparado para pedir, a quien lo usa con créditos y sin contrato, que acepte los términos de uso y autorice el tratamiento de sus datos antes de la primera consulta: el aviso lleva el enlace a la página donde se hace. Todavía no se le pide a nadie; se probará primero en el entorno de pruebas.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.140 · 2026-12-23

Las respuestas no cambian. Quien usa el saber con créditos, sin contrato, tiene desde ahora un límite de documentos completos por día y por mes, aparte de los créditos: al alcanzarlo, las búsquedas siguen respondiendo y el aviso dice cuándo podrá abrir más. Hoy los créditos están activos sólo en el entorno de pruebas.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.139 · 2026-12-23

Añade 5 documentos que el SII publicó desde la versión anterior (la resolución 176 de 2026, la resolución 177 de 2026, la resolución 178 de 2026, la resolución 179 de 2026 y la resolución 180 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.138 · 2026-12-22

Las respuestas no cambian. Desde esta versión se cuenta qué herramientas usa cada persona y cuántos documentos completos abre, para dimensionar el servicio; no se guarda qué se consultó ni qué documento se abrió.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.137 · 2026-12-20

Incorpora la corrección que el SII hizo al oficio 2750 de 2021 y el oficio 2381 de 2023 sin anunciarla: el texto que el saber cita de esos documentos es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.136 · 2026-12-19

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 175 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.135 · 2026-12-18

Añade 4 documentos que el SII publicó desde la versión anterior (la circular 52 de 2026, el oficio 3286 de 2026, la resolución 173 de 2026 y la resolución 174 de 2026) y lista 1 documento más que entra al catálogo sin texto que citar (el oficio 1086 de 2002 —sin que conste por qué—): se encuentra por su materia y sus artículos, pero no se puede citar literalmente; revísalo antes de publicar.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.134 · 2026-12-12

Añade 1 documento que el SII publicó desde la versión anterior (el oficio 3253 de 2026). Y la opinión que se da sobre una respuesta ya no se pierde cuando otra conversación, u otra persona, usó la misma clave para registrarla: ahora la clave vale sólo para quien opina y por unos minutos, lo justo para que un reintento no cuente dos veces.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.133 · 2026-12-11

Añade 5 documentos que el SII publicó desde la versión anterior (la circular 50 de 2026, la circular 51 de 2026, el oficio 3224 de 2026, el oficio 3243 de 2026 y la resolución 172 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.132 · 2026-12-06

Añade 6 documentos y 4 sentencias de tribunales que el SII publicó desde la versión anterior, incorpora la corrección que el SII hizo a la resolución 154 de 2026 sin anunciarla (el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy) y deja de servir el texto de la resolución 168 de 2026 porque el SII reemplazó su PDF por un escaneo sin capa de texto: se apartó el texto anterior y el documento queda servido sin texto, pendiente de recuperarlo por OCR.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.131 · 2026-12-04

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 170 de 2026) y completa el texto de 1 documento que ya estaba en el corpus sin él (la circular 45 de 2026): hasta ahora se encontraba por su materia y sus artículos, y desde esta versión se puede citar literalmente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.130 · 2026-12-03

El nombre legible de cada herramienta viaja ahora donde el directorio lo lee, así que las dieciséis aparecen con su título —«Buscar en todas las rutas a la vez», «Leer el artículo de la ley»— y no con el nombre técnico. En 0.3.129 el título estaba puesto, pero en un campo que el formulario del directorio no mira. Los datos y las respuestas no cambian.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.129 · 2026-12-03

El repositorio público del plugin pasa a tener una página de verdad —qué resuelve el saber, cómo se conecta, las dieciséis herramientas, las reglas que cumple cada respuesta y lo que NO cubre— donde antes sólo había un aviso de que el paquete se genera solo. Dice también, por primera vez en un sitio público, qué se guarda cuando das tu impresión de una respuesta: quince herramientas sólo leen y una escribe. Los datos y las respuestas no cambian.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.128 · 2026-12-03

Añade 1 documento que el SII publicó desde la versión anterior (la circular 46 de 2026, sobre la exención transitoria de IVA a la venta de viviendas nuevas de la Ley 21.850), lista 1 documento más que entra al catálogo sin texto que citar (la circular 45 de 2026, sobre la exención del impuesto territorial a los mayores de 65 años: el SII la lista en su índice y la dirección que publica devuelve 404): se encuentra por su materia y sus artículos, pero no se puede citar literalmente. Y completa el texto de 4 sentencias que ya estaban en el corpus sin él: hasta ahora se encontraban por su materia y sus artículos, y desde esta versión se pueden citar literalmente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.127 · 2026-12-02

Añade 1 documento que el SII publicó desde la versión anterior (el oficio 3179 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.126 · 2026-12-01

Añade 4 documentos que el SII publicó desde la versión anterior (el oficio 3164 de 2026, la resolución 167 de 2026, la resolución 168 de 2026 y la resolución 169 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.125 · 2026-11-28

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 166 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.124 · 2026-11-25

Añade 3 documentos que el SII publicó desde la versión anterior (la resolución 163 de 2026, la resolución 164 de 2026 y la resolución 165 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.123 · 2026-11-21

Añade 2 documentos que el SII publicó desde la versión anterior (la resolución 161 de 2026 y la resolución 162 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.122 · 2026-11-19

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 160 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.121 · 2026-11-18

Añade 7 documentos que el SII publicó desde la versión anterior.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.120 · 2026-11-17

Añade 6 documentos que el SII publicó desde la versión anterior (el oficio 2591 de 2023, el oficio 3044 de 2026, el oficio 3053 de 2026, la resolución 156 de 2026, la resolución 157 de 2026 y la resolución 158 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.119 · 2026-11-13

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 155 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.118 · 2026-11-12

Añade 1 documento que el SII publicó desde la versión anterior (el oficio 3017 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.117 · 2026-11-11

Añade 5 documentos publicados desde la versión anterior: las circulares 42 y 43 de 2026 del SII, y tres sentencias —los roles 70-2025 y 71-2025 de la Corte de Apelaciones de Talca, sobre alza del avalúo fiscal, y el RIT GR-06-00007-2026 del Tribunal Tributario y Aduanero de la Región de Coquimbo, sobre el impuesto al lujo—. Completa además el texto de nueve sentencias que ya estaban en el corpus sin él: hasta ahora se encontraban por su materia y sus artículos, y desde esta versión se pueden citar literalmente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.116 · 2026-11-10

Añade 2 documentos que el SII publicó desde la versión anterior (el oficio 2927 de 2026 y la resolución 154 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.115 · 2026-11-09

EL ARTÍCULO 20 DE LA LEY DE LA RENTA DEJA DE SERVIR LA TASA DE 2015. Preguntado por su nombre —«artículo 20 de la Ley de la Renta»—, `ver_articulo` entregaba hasta hoy el texto titulado «Artículo 20 N°1 letra a) (vigente al 31.12.2015)», que dice «Establécese un impuesto de 22,5%». Esa es la tasa de primera categoría de antes de la reforma de 2014: hoy son 25% en el Régimen Pro Pyme y 27% en el régimen de la letra A del artículo 14. Se entregaba como «fuente primaria», banda 1, y sin ninguna advertencia. Desde esta versión se sirve el texto vigente, y las tres piezas de 2015 siguen pidiéndose por su nombre con `parte`, ahora acompañadas del aviso de que el ACN las marca como terminadas: lo que ya no rige puede ser la respuesta correcta para hechos de su época, y lo que cambia es que no sea la respuesta por defecto. Si citaste la tasa del artículo 20 de este saber antes de hoy, conviene comprobarla.

LA CAUSA ERA UNA PALABRA. El ACN del SII dice que un texto dejó de regir de dos maneras —«(vigente hasta el 31.12.2019)» y «(vigente al 31.12.2015)»— y el saber leía una. A la pieza de 2015 le bastaba escapar a esa lectura para ganar, porque la regla con que se elige qué servir es «la más extensa que el ACN no marque»: mide 8.877 caracteres contra 6.938 de la vigente. De las 1.136 entradas del articulado, las marcadas pasan de 53 a 56, y las tres que entran son las letras a), b) y c) del N° 1 de este artículo. Y LA FECHA ES PARTE DE LA MARCA, no un adorno: sin exigirla, «vigente al» caza prosa corriente de las glosas —«vigente al momento del pago del impuesto», en el artículo 55 del Código Tributario— y habría marcado como terminados dos artículos que rigen, que es el daño simétrico y peor. LO QUE ESTO NO ARREGLA: cuando el ACN no marca, el saber no tiene con qué saberlo. El N° 3 del artículo 31 de la Renta sigue publicando la devolución del impuesto de primera categoría como pago provisional, que la Ley 21.210 eliminó desde el 1 de enero de 2024, y su texto es idéntico al que el ACN publica hoy. Eso va declarado en `lo_que_NO_es_derivable` de cada respuesta, y para saber si una parte concreta sigue rigiendo hay que mirar las circulares y oficios que la interpretan.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.114 · 2026-11-08

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.113 · 2026-11-07

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.112 · 2026-11-06

LA RESOLUCIÓN 151 DE 2026 ES OTRO DOCUMENTO desde hoy, y el saber lo avisa en vez de cambiarlo en silencio. Hasta ayer, `resolucion:2026:151` servía una resolución del 29 de octubre que dejaba sin efecto la Res. Ex. N° 12 de 2026 sobre acceso a la API de inicio de actividades. El SII reemplazó el fichero que publica en esa dirección por otro —el convenio de intercambio de información con el Servicio Nacional de Pesca y Acuicultura, del 3 de noviembre— y cambió su ficha del índice. Los dos textos se autodeclaran «N° 151 de 2026». Se sirve el nuevo, y `ver_documento` de la 151 y de la 148 trae ahora una nota curada que lo dice con esas palabras: quien citó «Resolución Exenta SII N° 151 de 2026» antes de hoy NO estaba citando este convenio. El acto desplazado no se pierde: su contenido lo sirve la `resolucion:2026:148`, con la que coincide en 96,4% y de la que no difiere en nada dispositivo. Y añade la resolución 153 de 2026, que el SII publicó el 4 de noviembre.

POR QUÉ SE SIRVE EL NUEVO, y son tres razones independientes. Es el que el SII publica hoy en `reso151.pdf`; su propio índice lo dice (título, materia y fecha); y la numeración de 2026 va por fecha y sin huecos —148 y 149 el 27 de octubre, 150 el 28, 151 y 152 el 3 de noviembre, 153 el 4—, así que entre el 150 y el 151 NO HAY NÚMERO y la numeración del Servicio no admite una resolución del 29 de octubre. QUÉ ESTÁ MEDIDO Y QUÉ ES LECTURA NUESTRA, porque no es lo mismo y la nota lo separa. Medido: los sha256 y los tamaños de los tres ficheros; la fecha y las firmas electrónicas del cuerpo de cada uno; el 96,4% de parecido entre el desplazado y la 148; que la numeración no tiene huecos. Lectura nuestra: que el desplazado sea una copia re-firmada del acto de la 148 que el SII publicó un tiempo bajo el número 151. Es lo que explica todo lo medido, y el Servicio no lo declara en ninguna parte. NO IMPLICA que el documento desplazado no existiera: existió, se sirvió desde el 29 de octubre y su original está guardado. Y LAS NOTAS CURADAS LLEGAN AHORA A LAS RESOLUCIONES Y A LAS CIRCULARES, no sólo a los oficios. El campo `lo_que_sabemos_y_el_documento_no_dice` se construía dentro de la ficha del oficio, así que una nota sobre cualquier otro documento no llegaba nunca a quien lo citaba. Lo encontró una guarda que ya comprobaba TODAS las notas curadas, no sólo las de oficios.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.111 · 2026-11-05

Avisa cuándo una ley posterior dejó atrás lo que un oficio resolvió, y lo hace PUNTO POR PUNTO. En 96 oficios, `ver_documento` trae ahora `criterio_superado_por_ley`: qué punto de ese oficio dejó de regir, cuál rige hoy sólo para un régimen transitorio y cuál sigue vigente, cada uno con la cita literal del oficio y la del documento posterior que lo deja atrás. De los 96, 55 quedan superados en parte, 25 del todo y 16 sólo para un régimen transitorio. No deroga el oficio ni cambia su `rige_hoy`: un punto que cayó no anula los demás, y el aviso dice expresamente que no implica que el oficio estuviera mal cuando se dictó ni que deje de servir para los hechos anteriores a la ley. En las listas de `buscar_por_ancla` viaja un resumen —`superado_por_ley`— para que la decisión de abrir un documento se tome sabiendo esto. LO REVISARON DOS FAMILIAS DE MODELOS Y NINGÚN TRIBUTARISTA, y cada oficio lo declara en su propio aviso. Además, al abrir una resolución su ficha dice ahora qué LEYES MODIFICATORIAS invoca —`ley:21850`, `ley:21210`, `ley:20780`— con el rol (trata o menciona) y la cita literal de su cláusula VISTOS: 1.165 anclas del eje `ley_modificatoria` en 824 resoluciones y 116 leyes, 492 que la tratan y 673 que la mencionan, que los oficios ya traían desde la 0.3.110 y las resoluciones no. AL REVÉS NO SE PUEDE, y las anclas lo declaran con `navegable_por_ancla: false`: `buscar_por_ancla` contesta «no derivable» para una ley, porque este saber indexa por cuerpo legal y artículo, no por ley modificatoria. Y añade 2 documentos que el SII publicó desde la versión anterior (el oficio 2937 de 2026 y la resolución 152 de 2026) e incorpora la corrección que el SII hizo al oficio 2899 de 2026 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

POR QUÉ POR PUNTO Y NO POR OFICIO, con el caso que lo decidió. El oficio 39 de 2001 resuelve cuatro cosas. Tres las dejó atrás la reforma de 2014 que suprimió el impuesto único de primera categoría desde 2017; la cuarta —que el heredero adquiere las acciones el día en que muere el causante— sigue vigente. Una marca por oficio habría tumbado las cuatro, y habría quitado del saber un criterio que nadie ha cambiado. Por eso la marca es por punto, y por eso un oficio puede decir «en parte» en vez de «todo». QUÉ SE PUEDE Y QUÉ NO SE PUEDE CONCLUIR DE ESTO. Que un oficio NO lleve la marca no significa que siga vigente entero: significa que el método con que se buscaron no lo encontró, y ese método se concentró en el artículo 17 N° 8 de la Ley de la Renta. Y cuando un oficio resolvió puntos que no se revisaron, o en que las dos lecturas no coincidieron, el aviso lo dice —`lo_que_no_cubre`— en vez de afirmar un «todo» que su evidencia no sostiene: 74 de los 96 declaran cobertura completa y 22 declaran lo que les falta. DE DÓNDE SALE CADA MARCA. Cada punto lleva su banda: 2 cuando el documento posterior declara el cambio con sus palabras, 3 cuando es lectura nuestra a partir de los dos textos. Las 248 marcas se derivan por script de las verificaciones, no se escriben a mano, y la colección se reproduce byte a byte desde ellas. Lo revisaron Claude y Codex —dos familias de modelos— y en 14 oficios hizo falta una tercera lectura de la misma familia, que esos oficios declaran. Y 28 puntos en los que las dos familias no se pusieron de acuerdo NO se marcan: van declarados aparte, en `puntos_en_disputa`, esperando a una persona. EL EJE DE LA LEY LLEGA TARDE A LAS RESOLUCIONES, y no por un fallo. El extractor lo producía desde la 0.3.110, pero la derivación sólo recalcula lo que una entrada nueva toca, y esa noche no entró ninguna resolución: el paso se saltó y dejó su salida con el código anterior. Se publicó declarando la derivación pendiente para que la corrida de hoy derivara entero. La regla de propagación que lo evitaría sigue abierta. ESTA ENTRADA SE CORRIGIÓ EL MISMO DÍA, y queda dicho porque el paquete publicado de la v0.3.111 lleva la versión sin corregir y no se puede mover. Decía «preguntar por una ley trae ahora las resoluciones que la invocan», y eso es FALSO: la puerta `buscar_por_ancla` rechaza una ley a propósito. La cifra salía del fichero de datos y nadie había ejercido la puerta que la frase prometía. Se cazó sondeando staging después de etiquetar.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.110 · 2026-11-04

Añade 1 documento que el SII publicó desde la versión anterior (el oficio 2901 de 2026) y corrige la identidad con que se servía el oficio 2899 de 2025, que pasa a servirse como `oficio:2026:2899`. El documento es el mismo y su texto no cambia: lo que estaba mal era la clave con que lo nombrábamos.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.109 · 2026-11-03

Añade 11 documentos que el SII publicó desde la versión anterior.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.108 · 2026-11-02

Incorpora la corrección que el SII hizo al oficio 3040 de 2021 y el oficio 214 de 2024 sin anunciarla: el texto que el saber cita de esos documentos es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.107 · 2026-11-02

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.106 · 2026-11-01

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.105 · 2026-10-31

El oficio 2.232 de 1997 vuelve a encontrarse por su artículo. Preguntar qué ha resuelto el SII sobre el artículo 17 N° 8 de la Ley de la Renta vuelve a traerlo desde hoy: se había quedado sin ancla el 29 de octubre, y no por una decisión sino por un efecto. Ese documento ya no tiene texto propio —la página que el SII publicaba bajo su dirección es la de otro oficio, y así está declarado desde el veredicto 14—, y al retirar el texto se retiró también su ancla. Pero el ancla no salía del texto: sale de la referencia legal que el propio Servicio publica de ese documento, «Renta - Actual Ley sobre Impuesto a la - Art. 17°, N° 8, letra g)», y seguía siendo cierta sin él. Con esto el 2.232 vuelve a aparecer entre los pronunciamientos de ese artículo, con su número, su fecha y su materia, y diciendo que de su texto no disponemos.

QUÉ LO HACÍA INVISIBLE, porque es más interesante que el arreglo. El saber tiene un paso que retira lo que se derivó de un texto ajeno, y su lista de qué retirar incluía las anclas. La pregunta que nadie había hecho es de dónde saca cada cosa su dato: las descripciones en lenguaje corriente las escribe una persona LEYENDO el documento, así que si leyó el cuerpo equivocado lo que escribió no vale; el ancla, en cambio, se acuña de un campo del índice del propio SII y no se lee del cuerpo. Lo primero hay que retirarlo y lo segundo no. TRES FUENTES DEL SERVICIO DECÍAN LO MISMO, y las tres se consultaron antes de restaurar: la referencia legal del índice apunta al artículo 17 N° 8 letra g); la curaduría por artículo del SII le atribuye ese mismo artículo y el anterior; y la glosa oficial de la letra g) —«el mayor valor obtenido en la adjudicación de bienes en liquidación de la sociedad conyugal»— es palabra por palabra la materia del documento. No había duda que resolver. LO QUE NO CAMBIA: el 2.232 sigue sin texto citable y su ficha lo sigue diciendo. Lo que vuelve es la puerta para llegar a él.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.104 · 2026-10-30

Sin cambios en lo que el saber responde. El paquete lleva el ícono de MindTheContext.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.103 · 2026-10-30

Sin cambios en lo que el saber responde. El paquete declara su licencia —Apache-2.0— y la política de privacidad de MindTheContext, y enlaza a su repositorio público.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.102 · 2026-10-30

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 151 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.101 · 2026-10-29

Añade 2 documentos que el SII publicó desde la versión anterior (la resolución 149 de 2026 y la resolución 150 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.100 · 2026-10-28

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 148 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.99 · 2026-10-27

Cuando una respuesta se apoya en un criterio del SII, el saber revisa ahora si un tribunal resolvió lo contrario, y lo dice con tribunal, rol y fecha. Antes el camino hacia la jurisprudencia llevaba a los fallos más recientes del artículo, que rara vez son los del caso que se está resolviendo. Cambian cuatro cosas: `buscar` devuelve `tribunales_sobre_este_caso` con la llamada ya armada; `buscar_por_ancla` indica en qué orden vienen los fallos y cuáles son los del caso; `buscar_jurisprudencia` con `materia` pesa cada palabra por lo rara que es, desempata por lo más reciente y conserva la materia al pasar de página; y el procedimiento de `resolver-un-caso` gana un paso que obliga a mirarlo antes de cerrar. Añade además la resolución 147 de 2026, que el SII publicó el 26 de octubre.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.98 · 2026-10-26

Corrige el registro de la 0.3.97, que decía «Sin cambios para quien lo usa» sobre la versión que hizo encontrables 301 circulares por significado. Lo escribió la corrida por defecto y nadie lo revisó antes de etiquetar. El paquete de la 0.3.97 ya salió con el texto equivocado y eso no se puede reescribir; lo que sí se arregla es que de aquí en adelante el registro cuente lo que pasó. Sin cambios funcionales.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.97 · 2026-10-26

Las circulares se encuentran por significado. Entran 2.758 descripciones en lenguaje corriente: 2.457 de oficios que estaban escritas sin consolidar, y 301 de circulares, que es la primera vez que una serie distinta de los oficios tiene descripción. Una pregunta hecha con palabras propias ya puede traer una circular, no sólo por su texto literal o por el artículo que cita. Los oficios sin descripción bajan de 2.913 a 456. Las 568 circulares de serie periódica —tablas de UF, reajustes, escalas— quedan fuera a propósito: dicen lo mismo con otros números y se sirven por `buscar_dato_periodico`.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.96 · 2026-10-26

La procedencia dice de qué SERIE habla la cifra de descripciones. Hasta ahora contaba sólo contra el catálogo de oficios y lo declaraba como si fuera todo el corpus: con circulares descritas habría afirmado una carencia sin mencionar que una serie entera quedó cubierta. Las circulares de serie periódica —tablas de UF, reajustes, escalas— se declaran aparte: no se describen a propósito y se sirven por `buscar_dato_periodico`. El corpus servido no cambia en esta versión.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.95 · 2026-10-25

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.94 · 2026-10-24

Añade 6 documentos que el SII publicó desde la versión anterior y incorpora la corrección que el SII hizo al oficio 933 de 2004 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.93 · 2026-10-23

La ficha de un oficio dice ahora QUÉ FUENTES coinciden en su número, no sólo de qué renglón se leyó el sello. En el campo `de_donde_sale_el_numero` verás una de tres cosas: que el índice del SII lo numera y el propio documento dice lo mismo —dos lecturas, de sitios distintos, que coinciden—; que el índice NO lo numeró y el número sale del sello del propio documento, sin que nada más lo haya confirmado nunca, que le pasa a 195 oficios; o que el índice lo numera con un número DISTINTO del que el documento lleva impreso, y servimos el del documento. Son tres grados de confianza que hasta ahora se servían iguales. No cambia ningún identificador ni ningún texto: cambia lo que la ficha te cuenta sobre ellos, para que decidas tú.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.92 · 2026-10-22

Veinticuatro documentos cambian de cómo se identifican o de cómo se describen, y conviene mirarlos si citaste alguno. DIECISIETE pasan a servirse con su NÚMERO en vez de con el nombre de su página: el que antes era «Oficio sn-ja3647 de 1995» es el oficio 633 de 1995, y el que era «Oficio sn-4139_88 de 1998» es el 4139 de 1988. El identificador viejo sigue funcionando y la ficha dice por cuál se encontró, así que una cita anterior no se rompe — pero la correcta es la nueva. SIETE pasan a describirse con la materia de su propia página, porque el índice del SII los describía con la de OTRO documento: el oficio 553 de 1994 figuraba como una consulta sobre donaciones al Teatro Municipal de Chillán y trata de empresas constructoras y del artículo 27 bis del DL 825. Eso afectaba a la búsqueda: quien buscaba esas donaciones recibía un oficio sobre constructoras. La descripción del índice se conserva en la ficha, dicha como tal. Y entra 1 documento nuevo del SII, el oficio 4139 de 1988.

Esta entrada se escribió a mano. La que `anotar_cambio.py` derivó para la 0.3.91 decía «la corrección que el SII hizo a el oficio sn-4139_88 de 1998 sin anunciarla», y eso era FALSO: el SII no corrigió nada — nuestro lector recuperó el número del documento y su clave cambió. Es el defecto de NOR-241, que atribuye a la fuente lo que hacemos nosotros, y es la tercera vez en la semana. Además omitía los 24 documentos que de verdad cambian, que es lo que un changelog existe para decir. La 0.3.91 no llegó a producción; esta versión la reemplaza y no aporta otro cambio de datos.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.91 · 2026-10-22

Entra 1 documento que el SII publicó desde la versión anterior, el oficio 4139 de 1988. Esta versión no llegó a producción: la reemplazó la 0.3.92, que cuenta lo que de verdad cambió.

ESTE RESUMEN SE CORRIGIÓ A MANO. El derivado decía «incorpora la corrección que el SII hizo a el oficio sn-4139_88 de 1998 sin anunciarla», y era falso: el SII no corrigió nada — nuestro lector recuperó el número del documento y su clave cambió de oficio:1998:sn-4139_88 a oficio:1988:4139. Es NOR-241, que atribuye a la fuente lo que hacemos nosotros.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.90 · 2026-10-22

Sin cambios para quien lo usa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.89 · 2026-10-22

Añade 1 documento que el SII publicó desde la versión anterior (la resolución 142 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.88 · 2026-10-22

El oficio 1207 de 2008 deja de entregar texto: la página que el SII publica hoy bajo esa dirección sirve el cuerpo de OTRO oficio, el N° 1.582 del 29-07-2008. Su ficha se conserva —número, fecha, materia y referencia legal— y pierde el texto y el enlace. Y mejora la lectura de identidad: 55 oficios más pueden verificarse contra el sello de su propio documento.

ESTA ENTRADA SE REESCRIBIÓ EL 22-10-2026, y la original decía lo contrario: «incorpora la corrección que el SII hizo a el oficio 1207 de 2008 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy». Era falso en los dos extremos. El SII no corrigió ese documento, y el saber NO cita el texto que el Servicio publica hoy — lo retiró precisamente porque es de otro oficio.
QUÉ PASÓ DE VERDAD, verificado. El snapshot del 04-07-2008 de esa misma página del SII sirve el 1207 auténtico, sobre donaciones con fines culturales, que es lo que su ficha dice. En algún momento posterior el SII sobrescribió esa página con el cuerpo del 1.582. No es una corrección del Servicio: es una página rota en la fuente, y hay prueba fechada.
QUÉ SIGNIFICA PARA QUIEN LO USA. Preguntar por el oficio 1207 de 2008 devuelve su ficha sin texto, en vez de devolver el texto de otro oficio con el encabezado equivocado. Es menos información y es información correcta. El 1.582 sigue entregándose completo bajo su propio identificador.
POR QUÉ LA ENTRADA ORIGINAL SALIÓ ASÍ. La escribe `anotar_cambio.py`, que ve que un documento cambió de texto y lo atribuye al SII sin saber si fue el Servicio quien lo corrigió o nosotros quienes lo retiramos. Es la segunda vez en dos días que hay que reescribir a mano una entrada suya por el mismo motivo. Queda en NOR-241.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.87 · 2026-10-20

Añade cuatro documentos que el SII publicó en octubre: la Circular N° 41 del 15-10 y las Resoluciones Exentas N° 139 y 140 del 16 y N° 141 del 19 de octubre. También incorpora la corrección que el SII hizo a la Resolución Exenta N° 119, del 03-09-2026, sin anunciarla. Y DOS DOCUMENTOS DEJAN DE TENER UNA CLAVE QUE NUNCA FUE SUYA. No se pierde nada: el saber los seguía bajo un identificador mal derivado y ahora los sirve por el que les corresponde. `oficio:1996:sn-ene131` es el Oficio N° 4.432, del 13.12.1994 —el año 1996 no salía ni del índice, que es de 1995, ni del documento, que se firma con esa fecha— y se pide como `oficio:1994:4432`. `oficio:1997:263` es el Oficio N° 2.630, del 31.10.1997, que el SII publica en dos páginas: una en facsímil, con una cabecera que es de otro oficio, y otra transcrita; se pide como `oficio:1997:2630`. Quien pida una de las claves viejas no recibe un «no encontrado»: recibe adónde ir y por qué, con el documento entero bajo su clave buena.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.86 · 2026-10-19

Doscientos veinte documentos dejan de recibir una explicación que describía otro caso. CUANDO EL SABER NO PUEDE DAR LA FECHA DE UN OFICIO, dice por qué. A 227 oficios les daba este motivo: «el índice del SII rotula este oficio con el número de otro, y esa entrada trae también la fecha del otro». Para siete es verdad. Para los otros 220 no: el SII publicó esos documentos SIN NÚMERO, y el identificador sale del nombre de su página —`sn-Diciembre14` es la entrada de diciembre, no una referencia a ningún oficio—. Ahora cada uno recibe el motivo de su caso. POR QUÉ IMPORTA MÁS QUE UN TEXTO MAL PUESTO. El motivo equivocado le decía a quien lee que la fecha servida es la de OTRO documento. Quien se lo creía descartaba un dato correcto; quien no, no sabía a cuál de los tres campos de la ficha hacerle caso. Un hueco se nota; una explicación falsa, no. LO QUE NO CAMBIA, y conviene decirlo: la fecha de esos 220 sigue sin poder derivarse, y por la razón que siempre tuvo —el índice del SII no publica el día, pone el 1 del mes—. Lo único que estaba mal era la explicación. Si el documento lleva su fecha impresa, sigue estando en `sello_del_documento`. Y el motivo ya no manda mirar un campo que esa respuesta no trae: decía `id_en_el_indice_del_sii`, que se emite en otras puertas, donde el campo se llama `id_segun_indice`.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.85 · 2026-10-19

Ochocientos cuarenta y cuatro oficios vuelven a mostrar el sello que llevan impreso. Es el número y la fecha que el propio documento se atribuye —«OFICIO NO. 3809, DE 13.10.1993»— y es con lo que quien cita comprueba, ante el PDF, que el documento es el que el saber dice. Esos 844 lo tenían impreso y la ficha respondía que no se sabía: de 6.905 documentos con sello servido se pasa a 7.749, y los que de verdad no dejan leerlo bajan de 915 a 71. Dicho de otro modo: se puede verificar el 99% del catálogo de oficios en vez del 88%. NO ES QUE EL CORPUS CAMBIARA, es que había DOS lectores del mismo sello y el que alimentaba la ficha iba por detrás del otro. El suyo exigía «N°» seguido de dígitos y se perdía los que escriben «NO.» con punto, entre muchas otras formas. Y DE PASO SE CORRIGEN CATORCE ACUSACIONES FALSAS. El lector viejo confundía con el sello las CITAS que un oficio hace a otro en su línea de materia: el oficio 1751 de 2001 figuraba con el número 600 de 2000, que es el documento cuya reconsideración pide. Esos catorce dejan de aparecer como documentos cuyo sello desmiente a su identificador, porque nunca lo desmintieron. Cuando el sello trae su número y no una fecha completa —«Oficio N° 879 de abril de 1997», sin día— el saber lo dice en vez de callarlo: entrega el número, declara que la fecha no se puede derivar y remite al PDF. Antes, en ese caso, no decía nada.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.84 · 2026-10-19

El saber ya sabe cuándo su propio identificador no es el del documento, y ha empezado a corregirlo. LO MÁS IMPORTANTE DE ESTA VERSIÓN: dieciséis oficios se servían con el CUERPO DE OTRO oficio y ahora sirven el suyo. Quien pedía el oficio 3809 de 1993 recibía el texto de otro documento distinto, sin que nada lo advirtiera. Son el oficio 3809 de 1993, el oficio 2821 de 1994, el oficio 3056 de 1994, el oficio 3180 de 1995, el oficio 3621 de 1995, el oficio 3654 de 1995, el oficio 215 de 1997, el oficio 483 de 1997, el oficio 1135 de 2000, el oficio 3847 de 2001, el oficio 5052 de 2001, el oficio 3030 de 2002, el oficio 3688 de 2002, el oficio 3788 de 2002, el oficio 432 de 2002 y el oficio 1545 de 2003. LO SEGUNDO: 356 oficios que se servían con un identificador provisional —«sn-marzo07», porque el índice del SII no publicaba su número— pasan a su número real. El texto de cada uno sigue siendo el mismo: lo que cambia es el nombre por el que se le pregunta. Si citabas uno de ellos por su clave vieja, esa clave ya no responde. Y LOS QUE NO DEJAN LEER SU SELLO SE DICEN: de los oficios con texto, los que llevan impreso un número o un año distintos del que los nombra vienen marcados en el sello que acompaña a cada documento, con lo que el propio oficio se atribuye, de modo que quien cite uno pueda ver la discrepancia antes de escribirla. Y de los que no dejan leerlo el saber dice que NO SABE: no es que coincidan, es que nadie lo ha comprobado, y las dos cosas se contaban igual hasta aquí. EL RESTO, en números: 133 documentos que el catálogo ya listaba y de los que no teníamos el texto ahora lo tienen; entran 16 oficios nuevos al catálogo; y a 124 el SII les retocó el texto sin cambiar de documento. De 7.837 oficios catalogados, 7.624 confirman su propio identificador con el sello impreso en su texto. POR QUÉ 0.3.84 Y NO 0.3.83: la 0.3.83 se etiquetó y su publicación se detuvo en la verificación de staging, así que NO llegó a ningún cliente — el paquete seguía en 0.3.81. Una etiqueta empujada no se mueve, de modo que esa versión queda quemada y su contenido es éste. Lo que la detuvo era un caso de prueba que preguntaba por uno de los 356 oficios renombrados, y ahora hay una comprobación local que lo habría visto en dos décimas de segundo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.83 · 2026-10-19  ·  ⚠ QUEMADA

> **Esta versión no debe servirse.** La etiqueta se empujó y su publicación se detuvo en la verificación de staging, así que nadie llegó a recibirla: el paquete seguía en la 0.3.81. No es que su contenido fuera malo —todo viaja en la 0.3.84—. La detuvo uno de los treinta casos de funcionamiento, que preguntaba por `oficio:1998:sn-may06`: una de las 356 claves que esta misma versión renombraba. Ese fichero se ejecuta contra el servicio DESPLEGADO, así que el fallo no aparecía al correr las guardas en local, sino en la nube y con la etiqueta ya puesta. Desde la 0.3.84 hay una comprobación local que lo habría visto en dos décimas de segundo (NOR-219).

Traía el mismo cambio que la 0.3.84, que es la que hay que servir.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.81 · 2026-10-16

Añade 3 documentos que el SII publicó desde la versión anterior (la circular 39 de 2026, la circular 40 de 2026 y el oficio 2752 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.80 · 2026-10-15

El saber dice ahora a cuántos oficios NO llega la vía que traduce «me pasó esto». De los 7.826 del catálogo, 2.901 no tienen escrita su descripción en lenguaje corriente, y ésa es la ruta que convierte una situación contada con palabras propias al vocabulario de la norma. Esos 2.901 no desaparecen —se encuentran por su texto y por el artículo que tocan— pero no los alcanza quien describe su caso, que es justamente la entrada recomendada. Hasta hoy eso no se declaraba en ninguna parte: una búsqueda que no los traía se leía igual que si no existieran.

VA EN LA PROCEDENCIA DE TODAS LAS RESPUESTAS Y NO EN LA FICHA DE CADA DOCUMENTO, y la diferencia es el punto: quien sufre un oficio sin descripción es QUIEN NO LO ENCUENTRA, y ése nunca abre su ficha. Ponerlo en el documento se lo contaría sólo a quien ya llegó. LA CIFRA SE CUENTA DEL CORPUS EN CADA ARRANQUE, no está escrita en el texto. Es la lección de la declaración vecina sobre la vigencia de las circulares antiguas: se redactó a mano con sus números, el corpus cambió, y el saber pasó a negar lo que ya sabía —llegó a decir que no podía marcar la Circular 21 de 1991 cuando sí podía— hasta que una prueba lo cazó. El día que no falte ninguna, la frase lo dirá en positivo. POR QUÉ NO SE ESCRIBEN SOLAS, dicho para que no se lea como un descuido: cada descripción sale de leer el documento entero, con una banda de longitud y un validador que rechaza el lote si algo no cuadra. No es un paso que la cosecha pueda hacer de noche, y si algún día lo es será midiendo antes si la calidad aguanta.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.79 · 2026-10-15

Añade los 2 documentos que el SII publicó esta semana —el oficio 2695 y el 2716, ambos de 2026— y los deja buscables por todas las vías, no sólo por sus palabras: con la descripción en lenguaje corriente que permite encontrarlos describiendo un problema, con su eje temático y dentro de los índices semánticos. Además, doscientos noventa y cuatro documentos que ya estaban servidos ganan la etiqueta temática que les faltaba, y ninguno pierde la suya.

LA CLASIFICACIÓN TEMÁTICA NO SE REGENERA SOLA, y ése es el motivo de que 294 documentos la ganen hoy de golpe: el paso que la produce no forma parte de la corrida diaria, así que cada documento incorporado desde la última vez entraba sin ella. Queda anotado como trabajo pendiente; lo de hoy la pone al día, no arregla la causa. DE LOS DOS OFICIOS NUEVOS uno recibió etiqueta y el otro no: su consulta no coincide con ninguno de los patrones reconocidos, que es un resultado legítimo y distinto de no haberlo mirado. Ahora se distinguen.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.78 · 2026-10-14

Seiscientos ocho oficios dejan de presentar como su fecha un día que nadie publicó. El índice del SII no trae la fecha de esos documentos —pone el día 1 del mes, o el 1 de enero cuando tampoco trae el mes— y el propio catálogo lo tiene anotado como marcador; aun así, setenta y cuatro fichas lo servían en el campo que cualquiera lee como la fecha del documento. Un «1 de enero de 1997» no se distingue de una fecha real, y es plausible para un oficio de principios de año, así que quien lo citara no tenía cómo notarlo. Ahora ese campo queda vacío diciendo por qué, y el año —que sí consta— se entrega aparte declarado como lo único que el índice afirma.

NO SE BORRA LA FECHA ENTERA, y la diferencia importa: de los setenta y cuatro, sólo dos llevan además un sello creíble en su propio texto, de modo que anularla sin más habría dejado a setenta y dos documentos sin ninguna forma de datarse y sin año con el que filtrarlos — peor que el problema que se venía a resolver. Lo que se inventa es el día; el año es un hecho que el índice publica. Por eso se declara la precisión en vez de negar el dato, y ninguno de los seiscientos siete que se sirven pierde su año. El que quedaba sin ninguno resultó ser un documento retirado del servicio desde hace semanas.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.77 · 2026-10-14

Un oficio dejaba de confirmar su propio criterio, y la fecha dudosa deja de servirse también al abrir un documento. Lo primero: cuando el índice del SII rotula un oficio con el número de otro, el pie de firma del propio documento —que lleva su número verdadero— se colaba como destino de la remisión, de modo que la ficha mostraba «confirma el criterio de» apuntando al documento que se estaba leyendo, con su cita literal. Esa remisión desaparece y queda declarada como lo que es: una confirmación cuyo destino no se puede identificar. Lo segundo: los cincuenta y ocho sellos incoherentes que la versión anterior dejó de presentar como fecha citable seguían apareciendo enteros al abrir el documento, que es justo donde alguien copia la fecha. Y entra en los datos lo que dos versiones anteriores prometieron y no había llegado: la lista completa de casos de uso de cada oficio y de dónde sale cada etiqueta.

LA REMISIÓN FALSA la encontró una prueba externa abriendo el documento y leyendo la cita, no una comprobación nuestra. Es una relación en todo el corpus, y lo que la hacía invisible es que todo lo demás estaba bien: el efecto, la cita literal y la banda. Queda una comprobación que exige que ninguna declaración de criterio apunte al documento que la emite, comparando contra el número que el documento lleva impreso y no contra el que el índice le puso. LA FECHA AL ABRIR EL DOCUMENTO venía de una segunda copia de la regla dentro de esa puerta. El arreglo de la versión anterior alcanzaba a las otras tres puertas y no a ésta. Ahora hay un solo sitio que arma ese campo, y una comprobación que lo exige. LOS CASOS DE USO: el código de dos versiones atrás ya sabía servir la lista entera, pero los datos que la contienen sólo se regeneran cuando el Servicio publica algo nuevo, y no ha publicado desde el 12 de octubre. Quien filtraba por un caso de uso seguía recibiendo sólo los documentos en que ese caso había ganado por prioridad. Ahora los datos están.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.76 · 2026-10-14

Tres cosas que el saber ya sabía y no miraba antes de afirmar. Una ficha podía servir la conclusión de un oficio junto al texto de otro: pasaba en un documento de 568 con el número corregido, y las dos mitades se leían perfectamente creíbles por separado, que es lo que la hacía peligrosa. Cincuenta y ocho oficios presentaban como «la fecha citable, la que verá quien abra el PDF» un sello que el propio registro tenía marcado como incoherente —el número no era el suyo, o la fecha era anterior al documento—; ahora esos declaran que la fecha no se puede derivar, dicen qué se leyó y remiten al PDF. Y deja de pedirse una impresión después de cada respuesta.

LO DE LA CONCLUSIÓN lo encontró un árbitro sintético que clasificaba otra cosa, y lo encontró porque tenía que citar el pasaje que justificaba cada decisión. El identificador `oficio:2000:1135` es dos cosas a la vez en el registro de identidades corregidas, y de ahí salía el cruce. Donde dos documentos se disputan un mismo número, las dos fichas lo declaran ahora y desde cualquiera se llega a la otra, porque los dos tienen razón: uno lo lleva impreso en su sello y al otro se lo puso el índice del SII. LO DE LOS SELLOS no corrige la lectura, que es otro trabajo: deja de afirmar lo que no se puede verificar. Tres sellos que parecían incoherentes y no lo son siguen sirviéndose — son documentos cuya identidad ya estaba corregida, y comparar su sello contra el número del índice es comparar contra lo que estaba mal. Ningún documento pierde el año con el que se filtra. LA RECOGIDA DE IMPRESIONES se cierra por decisión, y la mecánica queda entera para poder retomarla. Medido antes de cerrarla: estaba preguntando tras cada respuesta y una sesión completa de un usuario real no dejaba ningún registro.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.75 · 2026-10-13

Cuando la respuesta trae sólo una parte de los documentos de un artículo y ofrece cómo pedir los siguientes, esa indicación ya no se salta ninguno. Antes apuntaba al punto donde habría quedado si hubieran cabido todos los que estaban previstos, y no al punto donde de verdad se quedó: en el artículo 31 de la Ley de la Renta, seguir la indicación al pie de la letra dejaba fuera veinte de sus veintisiete circulares. No avisaba de nada, y lo que se obtenía al final se leía igual que un recorrido completo.

Lo encontró un revisor externo mientras comprobaba otra cosa. Queda una comprobación que recorre de principio a fin los documentos de un artículo siguiendo esa misma indicación, y exige verlos todos sin repetir ninguno: novecientos nueve documentos en el artículo que se usa de prueba.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.74 · 2026-10-13

Preguntar qué ha resuelto el SII sobre un artículo concreto devuelve ahora unos ochenta pronunciamientos en vez de cincuenta y uno. No es que antes sobraran: es que el límite contra el que se recortaba estaba mal medido, y cincuenta y uno dejaba fuera documentos que sí respondían. Sobre las preguntas con las que se midió esto, el documento que resuelve pasa de estar presente el 39% de las veces al 63% en los artículos con mucha doctrina acumulada, que son justo donde la lista larga hace falta. El orden sigue siendo por año y no por pertinencia, así que en un artículo grande hay que recorrer y no leer los primeros — la respuesta lo dice.

Cuántos pronunciamientos entran se calcula ahora contra lo que la propia herramienta declara que puede devolver, y midiendo la respuesta ya armada en vez de estimarla: por eso dos artículos distintos devuelven setenta y seis y ochenta y uno, según lo que ocupe cada ficha. Se deja a propósito una quinta parte de ese margen sin usar: una respuesta más larga se paga con la memoria de trabajo de quien pregunta, y no es nuestra.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.73 · 2026-10-13

Las respuestas vuelven a llegar en la conversación en vez de guardarse en un archivo, y no sólo la de «qué cambió»: también las de buscar, abrir un artículo, ver los oficios de una celda y seguir un artículo concreto. Seis de las ocho puertas que se consultan a diario venían entregándose como fichero —entre ellas la entrada principal del saber, la que se usa cuando la pregunta describe una situación en palabras corrientes— y nada lo advertía: el cliente lo guardaba, se leía desde ahí y la respuesta llegaba igual, a costa de un paso extra y de un trato distinto del dato. Ahora cada herramienta declara de antemano cuánto puede devolver, y eso basta para que no se desvíe.

Las cuatro versiones anteriores persiguieron lo mismo acortando las respuestas, y la causa era otra: el límite que las desviaba no es el que se estaba midiendo, y no se resuelve acortando sino declarando. El tamaño que se declara —150.000 caracteres— no es el máximo que permite ese cliente, sino lo que acepta el más estrecho de los que usamos, de modo que la cifra sea una promesa comprobable y no un permiso. Ninguna respuesta de hoy llega a dos tercios de ella.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.72 · 2026-10-12

Preguntar qué cambió dice ahora por qué trae lo que trae. Si pides más entradas de las que caben en una respuesta, se entrega lo que cabe y se declara que se recortó, por qué, y cuántas caben de verdad — antes se recortaba en silencio y el máximo anunciado prometía un número que nunca llegaba, de modo que volver a pedirlo era el gesto natural y no servía de nada. Y el registro deja de tener un hueco: la versión 0.3.23 vuelve a aparecer, marcada como no servible y con el motivo, después de veinte días en que el listado saltaba de la 0.3.24 a la 0.3.22 sin decir nada. Esa versión existió, se publicó y estuvo en producción un día, así que negarla era peor que explicarla.

Las dos cosas son la misma idea aplicada a la misma puerta: un recorte y un hueco sólo son legítimos si dicen su causa. El registro queda con 70 entradas, cuatro de ellas marcadas como versiones que no deben servirse, y una comprobación nueva impide que vuelva a faltar la entrada de una versión etiquetada.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.71 · 2026-10-11

Preguntar qué cambió vuelve a devolver una respuesta y no un fichero. El registro completo ya son 67 versiones y pesaba 132 KB, más de lo que un cliente acepta de una herramienta, así que la respuesta se guardaba en un archivo y había que leerla desde ahí. Un cuarto de ese peso era el mismo registro dos veces: en una lista y repetido en prosa debajo. Ahora llegan las entradas más recientes —33 de las 67, unos 69 KB— y la respuesta dice cuántas trae de cuántas hay y cómo pedir las anteriores: siguiendo esa indicación se recorre el registro completo en tres llamadas, sin huecos y sin repetir ninguna. Lo que no se recorta nunca: en qué versión corre el servicio, desde cuándo hay registro y el aviso de que antes de esa fecha no lo hay.

Es el segundo intento: la 0.3.70 traía lo mismo y está marcada como no servible, con el motivo en su propia entrada. Lo que cambió entre una y otra es cómo se mide: ahora el servidor pesa la respuesta igual que el protocolo la envía, recorta contra eso con margen, y la comprobación llama al servicio de verdad en vez de rehacer la cuenta por su cuenta.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.70 · 2026-10-11  ·  ⚠ QUEMADA

> **Esta versión no debe servirse.** No llegó a publicarse y nadie la recibió: su propia comprobación la detuvo antes, porque la respuesta seguía pasándose del tope por el que el cliente decide si la entrega en la conversación o la vuelca a un fichero. El servidor medía cuánto pesaba lo que servía con una regla distinta de la que usa el protocolo para enviarlo —un 20% menos en este caso— y se acotaba contra una cifra que no era la que viajaba. Todo lo que traía viaja en la 0.3.71, que además pesa lo mismo que viaja y comprueba el peso llamando al servicio de verdad.

Traía el mismo cambio que la 0.3.71: que preguntar qué cambió devuelva una respuesta y no un fichero.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.69 · 2026-10-10

Limpia el eje de artículos: 496 anclas atribuían a una ley los artículos de OTRA norma —el título de un convenio de doble imposición nombra el impuesto del que trata, y «Reglamento LIVS» nombra la ley que reglamenta—. Donde más se notaba: de las 62 veces que aparecía el artículo 7 de la Ley de la Renta, 54 eran doctrina de convenios. Buscar por ese artículo devolvía criterios ajenos, con su cita literal y su id, perfectamente verificables y perfectamente equivocados. 54 oficios que sólo interpretaban un convenio o un reglamento dejan de aparecer al buscar por artículo —siguen encontrándose por texto y por situación— y 22 anclas que faltaban aparecen. Añade además 2 documentos que el SII publicó desde la versión anterior (los oficios 2680 y 2681 de 2026) e incorpora la corrección que el SII hizo a la resolución 123 de 2026 sin anunciarla.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.68 · 2026-10-09

Arregla lo que la versión anterior rompió sin que nada fallara: con cien oficios, la respuesta de `ver_celda` pesaba 137 KB y Claude Code la guardaba en un fichero en vez de entregarla en la conversación. Ahora la ventana se deriva también contra el tope de salida de herramienta del cliente, medido, y no sólo contra el presupuesto que el servicio declara: en una celda grande sirve 51 oficios de 214 en unos 80 KB, y llega entera. La celda chica no cambia.

Lo encontró la primera consulta de una persona, no una guarda, y por una razón que vale dejar escrita: NADA fallaba. El servicio respondía, el cliente volcaba la respuesta a un fichero, el agente lo leía y contestaba bien. El coste era una lectura extra y un comportamiento distinto según el cliente. Las cuentas del presupuesto se hacían además con las tildes sin escapar, un 7% menos de lo que de verdad viaja, y ahora se pesa como se sirve. Queda dicho lo que esto NO arregla: `buscar_por_ancla` sigue por encima del tope del cliente, y ahí lo que no cabe no es la lista de documentos sino el sobre de la respuesta, de modo que recortar la lista costaría documentos sin arreglar la entrega. Se mide aparte.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.67 · 2026-10-09

`ver_celda` deja de servir doce oficios y sirve todos los que caben en el presupuesto de la respuesta: en una celda grande pasa de doce a cien, y dice de dónde sale ese número en vez de llevarlo fijo. Con doce, el oficio que respondía la consulta se quedaba fuera a menudo —medido sobre 325 preguntas con su documento conocido, caía dentro el 34% de las veces en celdas de 26 a 50 oficios y el 22% en las de 51 a 100—, y lo que se perdía no era sólo ese documento: era la celda. Comprobado sobre 26 consultas respondidas dos veces y juzgadas a ciegas por quien no sabía cuál lista era cuál: la vieja resolvió 9 de 26 y la nueva 17, con los ocho casos de diferencia todos en el mismo sentido y ninguno en contra. De las catorce veces que la lista corta dijo «no tengo respaldo para esto», siete eran falsas: el documento existía y no estaba en la lista.

Dos cosas que esto NO arregla, y van dichas en la propia respuesta. Por encima de cien oficios en una misma celda no hay tamaño de lista que alcance, así que ahí lo servido sigue siendo una muestra. Y el orden es por año, no por pertinencia: el documento que responde cae en el percentil 0,29 a 0,43 de ese orden contra 0,50 si fuera al azar, de modo que una celda grande se recorre y no se leen los primeros. El precio es que pesa más: en una celda grande la respuesta de esta herramienta pasa de 23 KB a unos 139 KB, dentro del presupuesto que el servicio declara y siendo ya la herramienta más pesada del saber.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.66 · 2026-10-09

Añade 5 documentos que el SII publicó desde la versión anterior, e incorpora la corrección que el SII hizo a la resolución 119 de 2026 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.65 · 2026-10-08

Un documento al que el SII le cambió el número ya no depende de por cuál se pida: antes, el mismo oficio devolvía una ficha completa si se pedía por el número equivocado y una sin texto ni artículos si se pedía por el correcto —que es el que lleva impreso y el que escribe quien lo tiene delante—. Afecta a 568 oficios. Además, esos mismos documentos dejan de irse al final de los listados por recencia: el más reciente de todos salía en el puesto 111 de 116, detrás de oficios de 1996. Y las citas al Código Civil ya no se cortan: el artículo 1567 se registraba como el 156, que existe y trata de otra cosa. Añade 3 documentos nuevos (el oficio 2598 de 2026 y las resoluciones 136 y 137), que por primera vez quedan buscables y con conclusión el mismo día en que entran.

Las tres correcciones vienen del mismo sitio: cuando el índice del SII rotula un oficio con el número de otro documento, lo corregimos leyendo el sello impreso en el propio oficio. Esa corrección llegaba a la ficha pero no a todo lo que cuelga de ella. En `ver_documento` había dos caminos y el del número correcto devolvía antes de tiempo, sin `texto_integro`, sin `anclas` y sin `rige_hoy`; ahora hay uno solo y la traza de por dónde se llegó viaja en `encontrado_por`. En los listados, ordenar por `fecha_acto` mandaba al final a los que la tienen en null —y la tienen a propósito, porque la fecha del índice es de otro documento—; ahora el orden cae a la fecha del sello cuando no hay otra, y la respuesta lo declara en `ordenados_por_su_sello`. La fecha que se CITA no cambia: sigue siendo `fecha_acto` y sigue en null cuando no se sabe, porque en el 44% de los oficios con sello legible las dos fechas no coinciden. En las anclas, el patrón de artículo admitía tres dígitos y el Código Civil pasa de 2.500: 160 anclas pasan a apuntar al artículo correcto y 156 dejan de apuntar a uno equivocado, verificadas una a una contra el texto que las origina.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.64 · 2026-10-07

Añade 8 documentos que el SII publicó desde la versión anterior, y los deja utilizables el mismo día: hasta ahora un documento recién cosechado se servía con su texto pero sin nada derivado de él —no aparecía al buscar por texto, no tenía conclusión y no contaba para las advertencias— hasta la corrida de la madrugada siguiente. En producción, además, el servicio pasa a tener una instancia siempre encendida, así que la primera consulta del día y la conexión desde claude.ai ya no esperan a que el servidor arranque.

Lo de la espera no era cosmético. Medidos 528 arranques en frío en 30 días —17,6 al día, 7,4 s de media y un 13% por encima de 9,5 s— y el que pagaba la espera era quien preguntaba. El daño se concentra en el primer contacto: cuando alguien agrega el conector, claude.ai pide el documento de descubrimiento antes de que el usuario vea la pantalla de acceso, y esa petición es la que despierta el servicio. Medida contra producción el 07-10, tardó 12,0 s en frío y 0,56 s con la instancia ya despierta. La instancia caliente es sólo para producción: staging sigue escalando a cero. De paso la memoria baja de 2 GiB a 1,5, que es lo que sostiene el consumo medido —mediana 307 MiB, pico 837— en vez de un número heredado.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.63 · 2026-10-05

El texto que el saber cita deja de traer dos cosas que el SII imprimió ENCIMA del documento y no son su texto: las llamadas a nota al pie, que se fusionaban con el número anterior —el corpus servía «el plazo de 906 días» donde el PDF dice «90» con un 6 en volado—, y la marca de agua «Dejada sin efecto», que se intercalaba en medio de las frases. Afecta a 283 de las 868 circulares y a 203 documentos respectivamente. La marca no se pierde: pasa a registrarse como lo que es, un dato sobre el documento, en 41 cabeceras.

Limpiar el texto destapó tres defectos que ya estaban. Un detector de pronunciamientos resolvía el documento citado con el primer número y el primer año del texto, que podían venir de frases distintas: 15 de las 93 relaciones servidas apuntaban al documento equivocado, entre ellas una familia de cinco oficios de 2020. Tres atribuciones de artículo salían de cabeceras que la marca de agua había desplazado. Y un certificado inexistente venía de «certificados24», con la llamada pegada a la palabra.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.62 · 2026-10-05

Conectar el saber desde claude.ai ya no pide pasar por la pantalla técnica de OAuth. El diálogo «Agregar conector personalizado» se quedaba en «No se pudo verificar» y ofrecía «Continuar de todas formas», porque el servidor exigía iniciar sesión incluso para leer la información que dice cómo iniciar sesión. Ahora esa información es pública, como en los demás saberes, y sólo las consultas al saber piden credenciales. Las herramientas, los datos y las respuestas no cambian.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.61 · 2026-10-05

Cuando el saber dice que un documento quedó afectado «en todo», ahora distingue si la fuente lo dijo o si nadie lo dijo. Hasta aquí, 45 de las 283 relaciones servidas afirmaban «todo el documento» como un hecho declarado cuando su única fuente era el índice del SII, que en esos casos sólo dice «Modifica Circular N° 17, de 1995» sin una palabra sobre cuánto. Son cuatro estados distinguibles: una parte nombrada, una parte sin precisar, un silencio de la estampa —que nunca puede decir cuánto— y un silencio del índice, que podía precisarlo y no lo hizo.

Lo encontró una respuesta en staging que leyó el cuerpo del PDF y halló «se modifica EN PARTE la Circular N° 17, de 1995» donde la ficha decía «todo el documento». La guarda que cubría esto no sólo dejaba pasar el defecto: lo fijaba, exigiendo que un «total» del índice se afirmara como declarado. La decisión de cuánto pesa cada silencio se tomó midiendo: el índice acota su alcance en el 17% de sus relaciones y la estampa en el 4%, así que el silencio del índice es evidencia débil y el de la estampa no es evidencia.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.60 · 2026-10-05

El saber dejaba de reconocer lo que ya sabía. Desde la versión anterior, 43 circulares anteriores a 2013 tienen estado de vigencia, pero la declaración de límites seguía anunciando que la vigencia de esos años no era derivable — y una respuesta llegó a decir que no podía marcar la Circular 21 de 1991, la más citada del corpus, cuando el dato estaba ahí. Ahora la declaración dice la verdad y con sus cifras: de 2.903 circulares anteriores a 2013, 43 tienen estado y 2.860 no, y en esas 43 lo que se recoge son actos posteriores a 2013.

Lo encontró la primera prueba en staging de la 0.3.59. Las dos puertas que sirven el documento devolvían el estado correcto; lo que mentía era el aviso de lo no derivable, que FAB-348 no actualizó. Un agente que lee «esto no es derivable» deja de buscar y lo repite con autoridad, así que el modo de fallo es peor que una función que falta. La guarda nueva compara las cifras de esa declaración con las del corpus: si cambian y el texto no, falla.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.59 · 2026-10-05

Cuarenta y tres circulares anteriores a 2013 pasan a decir si siguen rigiendo. Veintitrés estaban sin efecto y el saber lo callaba: la derogación estaba calculada y se descartaba porque el documento derogado era antiguo. Entre ellas, la circular más citada de todo el corpus. Cada una declara que su cobertura es parcial —sólo recoge actos de 2013 en adelante— y tres actos que el grafo describía mal quedan corregidos: dos circulares que salían derogadas por una norma que sólo derogó dos resoluciones, y una que salía derogada entera cuando sólo le reemplazaron un párrafo.

Las relaciones hacia documentos anteriores a 2013 se extraían, se resolvían y se tiraban: `calcular_vigencia` recorría sólo el catálogo moderno. Ahora reciben ficha los que SON destino de un acto —43 de los 2.903 históricos—, y no el resto: dar ficha a todos escribiría «vigente» sobre documentos cuyas cabeceras nadie ha leído. Revisar esas 43 una a una destapó tres errores de alcance que ya estaban en el grafo y que, mientras las relaciones se descartaran, nadie podía ver.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.58 · 2026-10-05

Incorpora la corrección que el SII hizo a la circular 34 de 2018 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.57 · 2026-10-04

Treinta circulares antiguas que el saber citaba sin poder leer ahora se pueden leer. Son las más mencionadas por otros documentos del corpus —la Circular 21 de 1991 aparece en 180, la 3 de 1992 en 166— y el SII las publica como imágenes escaneadas, así que hasta hoy el saber decía «existe, aquí está su URL» y nada más. Además, tres circulares que ya estaban en el corpus recuperan 27 relaciones de vigencia que se perdían por cómo el SII escribe una lista de modificaciones.

QUÉ SE PUEDE HACER AHORA QUE ANTES NO: buscarlas por su contenido y abrirlas. Son 1,7 millones de caracteres de circulares de 1975 a 1993 sobre materias que se siguen citando. Lo que NO cambia todavía es su vigencia: el saber sabe que a algunas las modificaron, pero esa parte aún no llega a sus fichas.
CÓMO SE ELIGIERON, porque no fue por antigüedad: por cuántos documentos del corpus las mencionan. De los 2.010 documentos sin texto, sólo 309 los cita alguien, y 61 se citan diez veces o más. Se rescataron los 30 que vienen en PDF; los demás llegan en otro formato y van en una tanda siguiente.
LAS 27 RELACIONES RECUPERADAS son un arreglo aparte y afectan a documentos que ya se servían. El SII a veces escribe «Modificada por Circulares: N° 64, del 13 de julio de 2015; N° 1, del 2 de enero de 2015; …» —un verbo y una lista— y el lector no reconocía ninguna por los dos puntos. Tres circulares perdían así 27 modificaciones, entre ellas una derogación.
Y UNA COMPROBACIÓN NUEVA antes de publicar texto leído por OCR: que las marcas de vigencia que el documento lleva impresas sigan siendo legibles después. Un texto puede quedar perfectamente leíble para una persona y mudo para el saber, y eso es peor que un documento que consta como no leído, porque nadie lo nota.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.56 · 2026-10-04

Cuando un documento de la lista tiene un cambio de criterio verificado por autores académicos, el aviso dice ahora DE QUÉ TRATA ese cambio y no sólo que existe. Y el procedimiento pide dos cosas nuevas: contrastar la ley con la circular que la instruye cuando la pregunta es de régimen, y agotar lo que ya está a la vista antes de declarar que el corpus no tiene algo.

EL AVISO DECÍA SÓLO QUE HABÍA ALGO. Con `{posturas: 0, cambio_verificado: true}` quien recorre una lista no puede saber si ese cambio toca su pregunta, así que no abre la ficha. En una prueba real el agente escribió que «ningún documento revisado decide si una simple cuenta por pagar basta» para el abono en cuenta, y los documentos que lo deciden estaban en su propia lista con el cambio verificado. Ahora el aviso trae la cuestión entera: cortarla la dejaba a media frase y una pregunta truncada no deja decidir si toca la tuya. Son 68 documentos en todo el corpus y cuesta 0,23% de una respuesta cuando aparece.
LA LEY Y LA INSTRUCCIÓN SE LEEN JUNTAS. Medido sobre cuatro respuestas a la misma pregunta: todas citaron una de las dos voces y ninguna las contrastó. El artículo 14 enumera seis escalones de imputación; la Circular 73 de 2020 añade que uno de ellos sólo debe calcularse cuando hay devolución de capital. Quien respondió sólo con la ley mandó al lector a un cálculo que el propio Servicio declara innecesario. Y si las dos voces no concuerdan, ahora se declara la discrepancia en vez de elegir.
ANTES DE DECIR «NO ENCONTRÉ», tres comprobaciones: abrir el documento que uno mismo nombró, buscar por la materia exacta y mirar la doctrina que la lista ya entregó. De los límites que un agente declaró en una prueba, tres de tres eran falsos y el documento que resolvía estaba a su alcance. Esto NO cambia la abstención, que sigue siendo correcta cuando el corpus no alcanza: lo que cambia es abstenerse sin haber mirado.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.55 · 2026-10-04

Cuando un documento no rige del todo, las listas dicen ahora QUÉ acto lo dejó así y HASTA DÓNDE alcanza. Antes sólo decían «sin efecto», y con eso una respuesta llegó a recomendar buscar la circular que reemplazó a la Circular 73 de 2020, que no existe: lo único que reemplaza algo de ella es una tabla de su página 48. Además, cuando el SII sólo estampa «modificada por» sin decir cuánto, la respuesta ya no lo cuenta como si afectara al documento entero: dice que el alcance no está declarado. Y el bloque de procedencia separa lo que sirve para decidir de lo que sirve para verificar.

«TOTAL» NO ERA SIEMPRE UN HALLAZGO. De las 207 relaciones con alcance total, 103 venían sólo de una estampa —el sello que el SII imprime en el PDF del documento afectado—, y una estampa dice quién lo afectó, nunca cuánto. El saber ponía «total» porque tenía que poner algo. Ahora esas se declaran como alcance no declarado, y las que el texto sí acota conservan su nombre: «sólo Página 48», «sólo Capítulo IV».
LO QUE CUESTA: entre 0,08 y 0,46 KB por respuesta, del 0,1% al 0,5%, y sólo lo llevan los documentos que no rigen sin más.
LA PROCEDENCIA, en dos tramos. Primero lo que un profesional usa para decidir si se fía —hasta cuándo alcanza el corpus, qué no es derivable—; al final, bajo un rótulo que dice para qué sirven, los identificadores técnicos. La huella de cada documento se mantiene COMPLETA: es lo único del bloque con un uso ejecutable, y es lo que permite comprobar una cita sin depender de nosotros. Y el articulado dice ahora cómo comprobarlo, incluido que el SII no publica una página enlazable por artículo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.54 · 2026-10-04

Al pedir el artículo 14 de la Ley de la Renta —el del régimen de las empresas— el saber entregaba el texto que estuvo vigente hasta el 31 de diciembre de 2019, el del régimen de renta atribuida que la Ley 21.210 reemplazó. Lo entregaba como «fuente primaria», sin advertencia, sólo porque es el texto más largo que el SII guarda de ese artículo. Ahora entrega uno que rige, nombra cuál está leyendo y deja la versión antigua a la vista para quien la pida. Lo mismo con los artículos 149 y 150 del Código Tributario, que la Ley 21.713 eliminó: ahora avisan.

EL SII YA LO DECÍA Y EL SABER NO LO LEÍA. El Administrador de Contenido Normativo marca estas situaciones en el propio título o en la glosa —«(vigente hasta el 31.12.2019)», «ELIMINADO por el art. 1 N° 55 de la Ley N° 21.713», «DEROGADO por la Ley N° 20.780»— y esa marca no se miraba. Son 53 de las 1.136 piezas del articulado. En cuatro artículos la pieza marcada era justamente la que se servía: el 14 de la Renta, el 84 de la Renta, y el 60 y el 153 del Código Tributario.
QUÉ CAMBIA AL PEDIR UN ARTÍCULO: se entrega la pieza más extensa que el SII NO marca como derogada; la respuesta dice por su nombre cuál es —antes decía sólo «el texto más extenso», así que no se sabía si se estaba leyendo la letra A) o la D)—; y las piezas derogadas siguen en el índice, marcadas, para poder pedirlas. Si se pide una, se entrega con la frase literal del SII sobre por qué ya no rige.
LO QUE SIGUE SIN PODERSE SABER, y ahora se declara en cada respuesta: el SII no consolida todas las derogaciones. El N° 3 del artículo 31 sigue publicando la devolución del impuesto de primera categoría como pago provisional, que la Ley 21.210 eliminó desde el 1 de enero de 2024, y nada en el texto lo advierte. Se comprobó contra el SII en vivo que su texto es idéntico al que el saber guarda: es un límite de la fuente, no un retraso de la cosecha.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.53 · 2026-10-04

Siete circulares que el saber daba por derogadas enteras vuelven a regir, porque lo que el SII dejó sin efecto en ellas fue sólo una parte. La más importante es la Circular 73 de 2020, la instrucción principal del régimen de empresas de la Ley 21.210: se descartaba de las búsquedas por artículo porque «reemplaza tabla incluida en la página 48» se había leído como un reemplazo de la circular entera. Las otras seis son la 39 de 2022, la 12, la 70 de 2015, la 20 y la 41 de 2014 y la 2 de 2017. Y cuando el cálculo de vigencia del saber no coincide con lo que el SII marca en su índice, la respuesta ya no lo da por seguro: lo dice.

LO DETECTÓ UN AGENTE en una prueba con preguntas de clientes: entró por otra puerta, abrió la circular que supuestamente derogaba a la 73, leyó que sólo cambiaba una tabla y siguió usándola. Estaba así desde la primera versión con registro.
TRES FORMAS DE LEER MAL, corregidas las tres: se perdía lo que limita lo derogado («una tabla», «el apartado 2.8», «en lo pertinente», «salvo el N° 4 de su Capítulo II»); no se entendía el plural «Circulares N°s 20 y 41», y el «parcialmente» que lo precedía se perdía; y una derogación se extendía a las circulares de la lista de referencias, que sólo se citan.
Además, la Circular 40 de 2015 pasa a figurar con partes sin efecto, como dice la Circular 41 de 2021 («Deroga: en parte Circular Nºs 40 de 2015 y 33 de 2015»), que antes no se leía.
LA REGLA NUEVA: si el saber calcula que una circular no rige y el SII no la marca sin efecto —o al revés—, `buscar_por_ancla` ya no la descarta, y la ficha responde `rige_hoy: no_derivable` con la discrepancia y el acto que habría que abrir. Hoy no queda ninguna; la regla es para la próxima mala lectura.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.52 · 2026-10-03

Entrega lo que la 0.3.51 no llegó a publicar. Lo que más se nota: algunos documentos traen ahora lo que autores académicos han escrito sobre ellos —1.557 documentos anotados a partir de 443 artículos de la Revista de Estudios Tributarios (U. de Chile) y la Revista de Derecho Tributario (U. de Concepción), entre 2010 y 2026—, también los anteriores a 2013. Además, 1 documento nuevo del SII y las correcciones que el Servicio hizo sin anunciarlas a las circulares 26 de 2026 y 12 de 2021.

La etiqueta 0.3.51 se empujó y su publicación se detuvo en las pruebas contra staging, así que nadie la recibió. Todo lo suyo viaja aquí, y su entrada de más abajo —que describe la doctrina académica en detalle— se queda como registro de esa etiqueta.
LO ÚNICO QUE CAMBIA RESPECTO DE LO QUE ELLA DESCRIBE: los 272 documentos anotados anteriores a 2013 —136 con posturas o cambios de criterio verificados, justo las circulares antiguas que los autores más discuten— ahora traen su doctrina al abrirlos. En la 0.3.51 se abrían sin ella.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.51 · 2026-10-03  ·  ⚠ QUEMADA

> **Esta versión no debe servirse.** La etiqueta se empujó y su publicación se detuvo en las pruebas contra staging, así que nadie llegó a recibirla. Su contenido era bueno salvo en una cosa: los documentos anteriores a 2013 se abrían SIN su doctrina académica, porque la herramienta los sirve por un camino propio. Lo detectó uno de sus propios casos de prueba —22 de 23—. Todo viaja en la 0.3.52, con eso corregido.

Algunos documentos traen ahora lo que autores académicos han escrito sobre ellos: 1.557 documentos anotados a partir de 443 artículos de la Revista de Estudios Tributarios (U. de Chile) y la Revista de Derecho Tributario (U. de Concepción), entre 2010 y 2026. Aparece al abrir un documento, en un apartado propio, con el autor, el año y la página; en las listas sólo se avisa de que existe. Además añade 1 documento que el SII publicó desde la versión anterior (el oficio 2572 de 2026) e incorpora las correcciones que el SII hizo sin anunciarlas a las circulares 26 de 2026 y 12 de 2021: el texto que el saber cita de esos documentos es ahora el que el Servicio publica hoy.

ES UNA TERCERA VOZ Y NO CAMBIA NINGUNA DE LAS DOS QUE YA HABÍA. Lo que un autor opina no es criterio del SII, no es un fallo y no vincula a nadie, así que va siempre con esa advertencia y nunca mezclado con el criterio, las advertencias del documento ni la jurisprudencia. Que un autor critique un oficio no lo deja sin efecto: el estado de vigencia y el del criterio salen igual que antes, y hay una comprobación que lo exige.
QUÉ TRAE CADA DOCUMENTO: hasta tres posturas, cada una con el documento nombrado, el autor, el año y la página; los cambios de criterio que un autor afirmó Y que se comprobaron contra los dos textos, con su veredicto; las alertas de vigencia —cuando el autor analizó una versión anterior de la ley— y la referencia completa para citar.
LO QUE NO TRAE, y cada cosa por su razón: el texto de las revistas, porque se cita con paráfrasis propia y una frase breve; la tesis de cada artículo, porque al resumirla volvía firme lo que el autor plantea como hipótesis; y los cambios de criterio que los autores afirman y no resistieron la comparación, que son el 26%.
No cambia qué documentos encuentran las búsquedas ni en qué orden. Y las respuestas de búsqueda ahora respetan de verdad el tamaño que declaran: antes el reparto se calculaba con el peso MEDIO de una ficha y las respuestas largas se pasaban del techo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.50 · 2026-10-02

Añade 2 documentos que el SII publicó desde la versión anterior (la resolución 133 de 2026 y la resolución 134 de 2026).

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.49 · 2026-10-02

Cuando una búsqueda avisa de que también hay resultados en el corpus antiguo, ahora dice bien de qué años habla. Lo llamaba «doctrina anterior a 2001» y en realidad llega hasta 2012: de cada cinco documentos de ese corpus, cuatro eran posteriores a 2001, y los propios ejemplos que la respuesta ofrecía lo desmentían. Quien leyera esa etiqueta podía descartar un tramo de once años que sí está y sí se puede leer. El rango se calcula ahora del corpus, así que seguirá siendo cierto cuando crezca. Por dentro, y sin efecto en lo que se responde: la comprobación que vigila que las búsquedas sigan devolviendo lo mismo vuelve a servir de algo. Se renovaba en cada actualización del corpus sin decir qué había cambiado, y así pasó inadvertido en septiembre que doscientos nueve documentos habían dejado de encontrarse. Ahora distingue lo que sólo mueve el orden de los resultados de lo que saca un documento del alcance de las búsquedas, y nombra cuáles.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.48 · 2026-10-01

Un dictamen que este saber dejó de servir en septiembre —porque identifica a una persona— deja también de aparecer en los datos que el saber publica. No llegaba a nadie: el servicio ya lo filtraba al responder. Lo que quedaba era su rastro dentro de los ficheros del corpus, incluidos trescientos de sus términos en el índice de búsqueda, y uno de ellos sólo aparecía en él. De paso, ese documento dejaba de contar en el total con que se calcula el orden de los resultados, de modo que el ranking de todo el corpus se corrige un poco. Y una circular cuya ficha estaba sellada contra un texto que el SII ya había cambiado vuelve a corresponder al texto de hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.47 · 2026-09-30

Tres mil veintisiete circulares y resoluciones anteriores a 2013 ya se pueden abrir y citar. El saber tenía su texto guardado y los encontraba al buscar por palabras, pero al pedir cualquiera de ellos respondía que no lo había cosechado y remitía al sitio del SII: quien encontraba el documento no podía leerlo. Ahora se entregan enteros y sellados, diciendo lo que de ellos no está derivado —a qué artículos tocan y si siguen rigiendo—, y los 1.822 que de verdad sólo constan en el catálogo lo siguen declarando. Con esto el saber declara correctamente lo que cubre: pasa de anunciar 10.517 documentos legibles a los 13.544 que ya tenía.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.46 · 2026-09-30

Doscientos nueve oficios vuelven a encontrarse por búsqueda de texto: estaban en el catálogo y con su texto guardado, pero habían quedado fuera del índice léxico, de modo que preguntar por sus palabras no los devolvía. Y el orden de los resultados en el corpus anterior a 2013 vuelve a ser el correcto: seis circulares que el SII publica comprimidas habían entrado con su contenido ilegible y desplazaban la puntuación de todo ese tramo. Añade además 5 documentos nuevos del Servicio e incorpora la corrección que el SII hizo a la circular 34 de 2018 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.45 · 2026-09-28

El SII publicó un mismo dictamen dos veces —una versión con los datos del consultante y otra sin ellos— y este saber servía las dos. Ahora sirve sólo la anonimizada, y dice que la otra existe.

El ORD. N° 1798, de 17.05.2000 está en dos páginas del sitio del SII. Una reemplaza los datos del consultante por «xxxx»; la otra nombra su cargo diplomático, sus destinaciones y su nombramiento, que juntos identifican a una persona concreta. El saber entregaba una o la otra según por dónde se hubiera preguntado.
El criterio es ser fiel al tratamiento que hace el SII: cuando publica el mismo dictamen anonimizado y sin anonimizar, se sirve el anonimizado. Pedir el retirado ya no responde «no encontrado» —sería falso, el documento existe y el SII lo publica— sino que explica la decisión, dice quién la tomó y remite al que sí se sirve. Y su texto sale de lo servido, que es lo que hace que el dato deje de tratarse y no sólo de difundirse; sigue en el área de trabajo, porque retirar del servicio no es borrar la cosecha.
LO QUE ESTO NO GARANTIZA, y la propia respuesta lo dice: que el corpus esté libre de datos que identifiquen a una persona. Es un documento revisado a mano. La identificación por combinación de atributos —un cargo, unas fechas, un destino— no es detectable automáticamente, y este caso no lleva ni un RUT ni un nombre.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.44 · 2026-09-28

La cobertura distingue lo que está catalogado de lo que se puede leer. De las 3.780 circulares del corpus, 2.903 son fichas sin texto: constan, y no se pueden citar ni buscar por contenido.

Esa diferencia estaba en los datos y no se decía en ninguna parte. La cobertura anunciaba 3.780 circulares desde 1974 y la procedencia de la misma respuesta decía 877: las dos ciertas —una cuenta lo catalogado, la otra lo que tiene texto— y ninguna decía cuál era cuál. Leídas juntas parecían un descuadre; leídas por separado prometían cosas distintas.
Ahora cada capa dice cuántos se pueden leer y cuántos sólo constan, y las dos cifras cuadran.
También se corrigió un motivo que era falso: el saber decía no alcanzar los actos anteriores a 2013 «porque el SII no publica índices de circulares antes de ese año». Sí los publica —la ficha de la Circular 92 de 1974 viene de su índice de 1974—; lo que falta es el texto. Y el criterio que guía las respuestas decía «este corpus sólo tiene circulares desde 2013», que hacía descartar 2.903 documentos que sí constan.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.43 · 2026-09-28

Cuando el saber dice que nadie cambió el criterio de un documento, ahora dice también cuántas declaraciones de cambio tiene detectadas y no pudo atribuir a nadie. Y detecta una forma de confirmar que se le escapaba.

«Ningún documento del corpus declara haber cambiado ni confirmado el criterio de éste» era la frase, y había 145 declaraciones expresas detectadas que no llegaban a ninguna ficha. En la mayoría porque el propio texto no dice sobre qué criterio cambia —«se modifica el criterio de este Servicio», sin nombrar cuál—, que es un límite de la fuente y no del saber. Pero quien leía esa frase no podía saberlo. Ahora la ficha trae la cifra y aclara que ninguna de ellas es necesariamente sobre el documento que se está mirando.
Lo segundo sí era nuestro: un oficio que dice «la interpretación contenida en el Oficio N° 708, de 1986, se encuentra plenamente vigente» está confirmando un criterio, y no lo cazaba ningún patrón porque el verbo no es «confirmar». Son diez casos en el corpus, y siete nombran el documento que confirman.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.42 · 2026-09-28

El registro de cambios puede decir que una versión no debe servirse. La primera así marcada es la 0.3.35, cuya publicación falló a medias y que nadie llegó a recibir.

Hasta ahora, cuando una versión se retiraba, eso sólo constaba en un mensaje de commit. Y revertir el código no mueve lo que cada entorno sirve —es deliberado, y es lo que permite probar antes de que la reciba nadie—, así que una versión retirada podía quedarse servida sin que nada lo dijera. Pasó con la 0.3.23, que estuvo un día entero en producción después de revertirse.
Ahora la marca viaja en el registro, se ve en el CAMBIOS.md del paquete y la lee el script que mueve a producción, que se niega a promover una versión quemada. La marca exige el motivo: no es lo mismo una versión que rompía algo —y entonces nada suyo debe volver— que una cuya publicación falló a medias, como ésta.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.41 · 2026-09-28

Cuando el saber corrige el identificador de un oficio, ahora explica por qué el índice del SII no lo nombraba bien —y son dos motivos distintos, no uno—. Y deja de servir dos notas que se contradicen sobre el mismo par de documentos.

La explicación de las correcciones era una sola frase: «el índice lo rotula con el número del oficio que cita». Eso es cierto en 33 de 566 casos. En los otros 533 el SII sencillamente publicó el documento sin número, y el identificador salía del nombre de su página. La causa estaba en el propio identificador y ahora se lee de ahí.
Lo segundo: cuando alguien había comparado dos documentos a mano y establecido que son el mismo dictamen, la ficha seguía sirviendo además una nota automática que los presentaba como dos oficios distintos y sugería nombrar los dos «para reforzar la cita». Seguir esa sugerencia era citar el mismo dictamen dos veces. Ahora lo derivado calla sobre los pares que ya se miraron, y sólo sobre ésos: los gemelos que nadie ha abierto siguen apareciendo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.40 · 2026-09-28

Una circular sin efecto que conserva trámites en curso ya no muestra la cláusula como si fuera suya: la dicta el acto que la dejó sin efecto, y ahora lo dice. Y la fecha desde la que dejó de regir viene explicada por lo que la produjo, no por otra cosa.

La cláusula que dice «las solicitudes ya presentadas continuarán tramitándose» nunca está en el texto de la circular que la muestra: habla de las circulares que su autor desplaza, así que viene del acto posterior. Quien la citara como texto de la circular que estaba leyendo citaba mal, y ese campo es justamente el que le dice a alguien que no la descarte.
Lo segundo es de la misma familia. La fecha desde la que una circular dejó de regir venía acompañada de un motivo que explicaba una pregunta distinta —por qué no se puede derivar cuándo ENTRÓ en vigencia—. Son dos de las cuatro dimensiones del estado y no se responden con lo mismo. Ahora el motivo nombra el acto que la afectó y aclara qué no está diciendo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.39 · 2026-09-28

Un documento que sabemos que es otro deja de fecharse con la fecha del que no es, y dice por cuál hay que citarlo. Afecta al Oficio 708 de 1986, que en realidad es el N° 774 de 2000.

El SII publicó ese dictamen en dos secciones de su sitio, y a una de las dos copias le puso el número del oficio que el texto CITA. Una revisión a mano de los dos originales lo estableció hace dos días, y esa revisión estaba guardada y no llegaba a la respuesta: la ficha seguía fechando el documento el 28-02-1986, que es la fecha del oficio de 1986.
Ahora la ficha no afirma esa fecha —dice por qué no puede— y trae `citar_por` con el identificador correcto, quién lo estableció y cuándo. La fecha del índice se conserva aparte, porque es la vía por la que el SII lo publica y perderla rompería la traza.
Se remite y no se redirige, a propósito: son dos ficheros distintos con el mismo dictamen, y hacer que uno devuelva el otro daría la copia equivocada a quien pida la correcta.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.38 · 2026-09-28

La procedencia que cierra cada respuesta se escribe en texto plano. Plegarla en un bloque de HTML dejaba los tags a la vista del lector, justo en la parte que sostiene lo verificable.

Las skills decían qué pegar y no decían en qué forma, así que la elegía el asistente. Uno eligió un `<details>` para plegarla —razonable si el cliente renderiza HTML, y la mayoría no lo hace— y el lector se encontró las etiquetas encima y debajo del bloque.
Ahora las dos skills lo dicen y dicen por qué: la procedencia lleva los sellos SHA-256, las fechas de cosecha y lo que no es derivable, así que es el bloque que menos puede verse roto. Es el que le pide a quien lee que se fíe.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.37 · 2026-09-28

Un documento del que no se puede saber de qué año es ya no pasa los filtros por año. Antes atravesaba cualquiera de los dos: los mismos 17 oficios salían pidiendo «hasta 1993» y pidiendo «desde 2026». Ahora quedan fuera, y la respuesta dice cuántos son y cómo verlos.

El año se busca primero donde el SII fecha el documento en su índice y, si ahí no hay nada, en el sello que el propio documento lleva impreso. Así `oficio:1999:sn-jul01` —que el índice no fecha y cuyo texto dice «Oficio Nº 3.116, del 11.08.1999»— se filtra como lo que es, de 1999.
Los que no tienen ninguna de las dos cosas quedan fuera del filtro, porque una consulta por fecha no puede responder por lo que no tiene fecha. Pero no se van en silencio: la respuesta trae cuántos fueron, cuáles, y que se ven repitiendo la consulta sin acotar por año. Lo mismo en `buscar_por_situacion`, donde el defecto era el contrario y dejaba pasar siempre lo indatable.
Salió de la ronda de pruebas de la 0.3.36 y estuvo latente mucho tiempo: mientras la fecha de esos oficios se rellenaba con un valor armado a partir del nombre de la página del SII, ningún documento tenía el campo vacío y el fallo no se veía. Dejar de inventar esa fecha —que además era falsa— lo sacó a la luz.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.36 · 2026-09-27

Entrega lo que la 0.3.35 no llegó a publicar. Lo que más se nota: la serie histórica —3.027 documentos anteriores a 2013 que hasta ahora eran inalcanzables— ya se puede buscar por texto, y esa búsqueda dejó de mezclar corpus: pedir el histórico devolvía documentos del otro índice.

La etiqueta 0.3.35 se empujó y su publicación falló antes de terminar, así que nadie la recibió. Todo lo suyo viaja aquí, y su entrada de más abajo se queda como registro de esa etiqueta.
Lo que cambia para quien pregunta, además de lo anterior: un oficio superado ya no vuelve sólo con «no_aplica», sino diciendo quién se pronunció después; `buscar_por_ancla` deja de ofrecer apartados que el propio texto del documento desmiente; y lo que el saber ha aprendido resolviendo conflictos entre documentos —que existe otra copia del mismo oficio, cuál conviene citar y por qué— ahora viaja con la respuesta, con la procedencia de cada dato para poder rastrear de dónde sale lo que no está escrito en el documento citado.
También incorpora la corrección que el SII hizo a la circular 34 de 2018 sin anunciarla.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.35 · 2026-09-25  ·  ⚠ QUEMADA

> **Esta versión no debe servirse.** La etiqueta se empujó y su publicación falló antes de terminar, así que nadie llegó a recibirla. No es que su contenido fuera malo: todo viaja en la 0.3.36, que es la que hay que servir. El fallo fue una guarda que aprobó con una colección de más y saltó dentro del build, con la etiqueta ya puesta.

Incorpora la corrección que el SII hizo a la circular 34 de 2018 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.34 · 2026-09-24

Termina lo que la 0.3.33 dejó a medias. Las listas de anclas que acompañan a una búsqueda seguían ofreciendo leyes modificatorias como siguiente paso, aunque esa puerta las rechaza, y el mensaje del rechazo mandaba a buscar por el número de la ley —un camino que no funciona—.

La 0.3.33 marcó la ficha de un documento y dejó intactas las listas de `anclas_que_concentran`, que son las que MÁS invitan porque llevan la llamada siguiente escrita. Había tres copias del mismo código armando esa lista y sólo se arregló una; ahora hay una función y las tres la usan.
Y la sugerencia del rechazo estaba rota: buscar «20732», «20.732» o «Ley N° 20.732» devuelve cero documentos aunque el texto de la circular la nombre varias veces, porque el índice léxico no conserva los números con punto de miles. Ahora el mensaje manda a buscar por la MATERIA y declara esa limitación en vez de empujar hacia ella.
La prueba también estaba a medias y por eso pasó con el defecto puesto: cubría una superficie de tres. Ahora exige lo mismo en las listas.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.33 · 2026-09-24

La ficha de un documento ya no ofrece caminos que no llevan a ninguna parte. Cuando cita una ley modificatoria —«ley:21210»— lo dice y advierte que no se puede seguir por ahí; y si aun así se intenta, la respuesta explica QUÉ es esa referencia en vez de decir sólo que no la conoce.

Salió de una impresión de un experto. La lista de anclas de un documento mezclaba dos cosas distintas con la misma forma: un cuerpo legal con su artículo —«LIR:art14», que la puerta gobernada sirve con vigencia y cambios de criterio— y una ley modificatoria que el documento cita, que ninguna puerta sirve. Como las instrucciones dicen «con ese artículo sigue por buscar_por_ancla», tomar la segunda llevaba a un rechazo correcto pero mudo, con el agravante de que el ancla la habíamos ofrecido nosotros.
Son 620 anclas de esa clase en los datos y cero servidas. La circular que responde la consulta sobre contribuciones entrega dos de ellas junto a la buena.
Lo que se exige ahora no es la marca sino el contrato completo: que toda ancla ofrecida se pueda seguir, que toda marcada se rechace explicando, y que la marca no se coma las buenas. Esa última mitad es la que impide arreglarlo marcándolo todo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.32 · 2026-09-24

Dos oficios más se sirven con su identidad real. Uno se llamaba «oficio:2000:2584» y es el Oficio N° 3161 de 26-06-2003; el otro figuraba como de 2020 y es de 2005. Con eso quedan DOS identidades falsas en todo el corpus comprobable, frente a las 73 con que empezó el problema.

Ninguno entró por un solo testigo. El primero lo declaran su propio encabezado, la migaja de navegación y la URL, los tres de acuerdo en 2003.
El segundo tiene un matiz que conviene decir: su número —4.646— sí era correcto y su encabezado lo confirma, pero el año que ese encabezado trae es «205», una errata del SII. El año lo ponen la migaja, la URL y el índice, los tres en 2005, y así queda declarado en la entrada: el número sale del documento, el año no.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.31 · 2026-09-24

Lo mismo que la 0.3.30, que no llegó a publicarse. Cambiar los datos exige volver a sellarlos y declarar el sello nuevo en el manifiesto, y eso se olvidó: la imagen no se construyó porque su propia comprobación detectó que el corpus no era el que su manifiesto declaraba.

La guarda hizo justo lo que debe: paró en la construcción de la imagen, antes de desplegar nada. Ninguna versión mal sellada llegó a servirse.
Queda anotado el descuido, porque es reutilizable: `instantanea.py --check` pasó y por eso se dio por buena la comprobación. Son dos guardas distintas —una cuenta documentos y anclas, la otra sella el CONTENIDO de las 41 colecciones— y sólo la segunda ve un cambio en `identidad_oficios_override.jsonl`. Pasar una no dice nada de la otra.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.30 · 2026-09-24

Siete oficios que se servían sin número —con un identificador provisional como «oficio:2002:sn-ja400»— pasan a llamarse por su número real. Eran documentos que el índice del SII publica sin número en el título, así que la cosecha les puso un nombre derivado del fichero para no inventar una cita falsa. El número sí estaba: en el encabezado que el propio índice guarda al lado, y que nadie estaba leyendo. Ahora se pueden citar por su nombre.

Ninguno entró por una sola fuente. Cada uno se aceptó sólo cuando el encabezado del índice y el del PROPIO DOCUMENTO coinciden en número y año, que es la misma disciplina de dos testigos con la que se aceptaron las 44 identidades anteriores.
De once candidatos quedaron siete. Tres no tienen su texto cosechado, así que no hay segundo testigo y NO se aceptan: se dicen no comprobables en vez de darlos por buenos. Y uno queda fuera por un motivo distinto y más interesante: «oficio:2002:sn-ja246» es el Oficio N° 432 de 2002, pero esa casilla la ocupa hoy otro documento —que a su vez es el Oficio N° 2525 de 2003—. Meterlo dejaría dos documentos respondiendo al mismo nombre según el orden de búsqueda, que es exactamente lo que no se puede hacer.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.29 · 2026-09-24

La pregunta por la calidad de la respuesta ya no se salta. En la 0.3.28 el saber tenía el dato y conocía la regla, y aun así terminaba respuestas largas sin preguntar: el paso iba al final de un procedimiento de siete, justo después de la instrucción que dice «cierra». Ahora la obligación se declara antes de empezar, se dice explícitamente que la procedencia cierra la respuesta pero no el turno, y se nombra el modo de fallo medido. Lo que ves: al terminar una respuesta con cita te va a preguntar cómo te resultó, sin que tengas que pedirlo. El procedimiento además TERMINA en ese paso: antes venían dos secciones después, así que lo último que se leía era otra cosa.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.28 · 2026-09-24

Ahora también responde con el procedimiento completo cuando preguntas por una norma o un impuesto —«¿las contribuciones las pagan los mayores de 65?»— y no sólo cuando cuentas un caso. Antes esas preguntas se contestaban por fuera del procedimiento: con citas, sí, pero sin la comprobación de que están vigentes, de que el documento resuelve de verdad y de que los límites se declaran. Salió de las dos primeras consultas reales de un experto, que fueron las dos de esa clase. Y se arregla el registro de impresiones, que desde 0.3.27 no guardaba NINGUNA: la pregunta de calidad se hacía, la respuesta se recogía y se perdía ahí mismo, porque el servicio no lograba resolver de quién era. Lo que se recogió entre 0.3.27 y esta versión no está.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.27 · 2026-09-24

La pregunta por tu impresión ahora funciona entres por donde entres. En la 0.3.26 el saber sólo decía si la recogida estaba abierta cuando la consulta pasaba por la búsqueda general; si preguntabas por un artículo o abrías un documento, no lo decía y la pregunta no aparecía. Ahora ese dato va en la procedencia, que acompaña a todas las respuestas. Y la recogida queda ACTIVA por defecto: al terminar una respuesta con cita te preguntará cómo te resultó, y tu respuesta y la consulta se guardan para afinar el saber.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.26 · 2026-09-24

Sin cambios para quien lo usa. La 0.3.25 no llegó a publicarse: le faltaba un caso de prueba para la herramienta nueva y la verificación contra staging la rechazó, que es lo que tiene que pasar.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `registrar_impresion`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento` · aparece `registrar_impresion`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.25 · 2026-09-24

Cuando resuelve un caso con cita, ahora puede preguntarte cómo te resultó —resuelto, resuelto con reserva, no sirvió— y pedirte una línea si no quedó limpia. Tu respuesta y la consulta se guardan para afinar el saber, y la pregunta te lo dice. VIENE APAGADO: el servicio declara en qué modo está y mientras esté cerrado no pregunta nada, así que esta versión no cambia lo que ves hasta que se encienda. Nunca pregunta cuando se abstiene: ahí la pregunta útil es otra.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.24 · 2026-09-22

44 oficios que el índice del SII rotula con el número de OTRO documento —el que ellos mismos citan— dejan de contradecirse entre puertas y dejan de fecharse mal. Hasta ahora, encontrar uno buscando por su texto lo devolvía con un identificador y pedir su ficha lo devolvía con otro: quien lo encontraba y después lo pedía recibía otro documento, o nada. Ahora las dos puertas lo nombran igual, y cuando el rótulo del índice difiere del nombre real se entrega también ese rótulo, porque es con el que hay que buscarlo en la fuente para verificarlo. La fecha va con la identidad: la entrada del índice traía también la fecha del otro documento, así que un oficio de 2003 se servía fechado en 1980. Esa fecha deja de darse como suya —se declara como lo que es, la de la entrada del índice— y la fecha citable, la que el propio documento lleva impresa, viaja en su sello. Y uno de ellos deja de llamarse «oficio del año 3003»: su firma traía esa errata, mientras su cabecera, el índice del SII y el catálogo decían los tres 2003. Los demás oficios no cambian.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.23 · 2026-09-22  ·  ⚠ QUEMADA

> **Esta versión no debe servirse.** Esta versión estuvo servida y hacía daño: al renombrar también los ficheros, el servidor quedó buscando nombres que ya no existían y los 41 oficios se entregaban como «sin texto» teniéndolo en disco. El texto se guarda con el número del índice a propósito, porque es con el que se descargó. Se revirtió el mismo día, y aun así siguió en producción un día entero, porque revertir el código no mueve lo que cada entorno sirve. Nada de esta versión debe volver: lo que resuelve el problema de verdad es la 0.3.24, que deja el identificador del índice en el disco y sirve la identidad real por encima, de modo que las dos formas de pedir el documento funcionan. Esta entrada se escribió el 12-10-2026: al revertir se borró del registro, y durante veinte días el registro saltó de la 0.3.24 a la 0.3.22 sin decir por qué.

41 oficios recuperan el número y el año que declara su propio documento. Se servían con el identificador que el índice del SII les puso, que en estos casos es el del oficio al que citan y no el suyo: quien pedía el oficio 1.281 de 1980 recibía el texto del 5.138 de 2003. El saber ya había leído el sello de cada uno y guardaba la corrección sin aplicarla; cada una se contrastó además contra la página del SII antes de usarla, y tres se descartaron por contradecirla. Con esto, los documentos con la advertencia de procedencia no confirmada bajan de 47 a 23.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.22 · 2026-09-22

520 documentos que se entregaban sin materia, sin fecha y sin enlace vuelven a traerlos: su texto estaba en el saber, pero bajo un identificador que el catálogo ya había corregido, y las búsquedas los devolvían sin decir de qué documento eran. De paso, 26 oficios dejan de llevar la advertencia de procedencia no confirmada, porque al corregirse su identificador su texto y su nombre vuelven a coincidir; quedan 47 con esa advertencia. Y los cuatro índices semánticos vuelven a cubrir el corpus completo, así que los documentos incorporados en las dos versiones anteriores ya se encuentran también por significado y no sólo por texto.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.21 · 2026-09-22

Sin cambios para quien lo usa: las mismas búsquedas devuelven los mismos documentos con las mismas puntuaciones. El índice de texto completo pasa a cargarse por filas, y con eso el servicio necesita un tercio de la memoria que necesitaba — 318 MB donde antes usaba unos 700. Se comprobó documento a documento sobre las 131.124 consultas que cubren los 65.362 términos del índice.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.20 · 2026-09-21

Añade 26 documentos que el SII publicó desde la versión anterior, e incorpora la corrección que el SII hizo a la circular 12 de 2021 sin anunciarla: el texto que el saber cita de ese documento es ahora el que el Servicio publica hoy.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.19 · 2026-09-20

Sin cambios para quien lo usa. Arregla que el chequeo de salud del servicio no llegaba a declarar qué versión del corpus sirve: decía que no había manifiesto cuando sí lo había.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.18 · 2026-09-20

Cada respuesta dice ahora de qué versión del corpus salió, no sólo qué versión del saber la produjo. Hoy coinciden —los datos viajan dentro del servicio— pero dejarán de hacerlo cuando el corpus se actualice a diario, y entonces esa distinción es lo que permite verificar una cita.

Por dentro: un manifiesto declara qué colecciones sirve esta versión y con qué huella, y `/readyz?sonda=1` comprueba contra el índice de vectores que ambas mitades del corpus son de la misma versión. Si se reindexara una y no la otra, el saber citaría documentos que su índice ya no conoce sin dar ningún error.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.17 · 2026-09-19

Sin cambios para quien lo usa. Por dentro, todo el texto del corpus se extrae ahora con una sola biblioteca y una sola versión, en vez de depender de la que estuviera instalada en la máquina que cosechara. Es lo que permitirá que la actualización deje de depender de un equipo concreto.

Cambia el espaciado del texto de 6.849 documentos —resoluciones y oficios—, no su contenido: las respuestas a las 165 preguntas de control son exactamente las mismas que antes del cambio. Dos fichas de significado quedan marcadas para relectura porque alguna de sus citas ya no aparece literalmente.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.16 · 2026-09-19

Dos resoluciones de 2026 dejan de mostrar el RUT de un funcionario. El SII lo había borrado de sus propias resoluciones y nosotros seguíamos sirviendo la versión anterior: el documento se había vuelto a descargar, pero su texto no se había rehecho. El saber vuelve a decir lo que dice hoy la fuente.

Afecta a las resoluciones 107 y 109 de 2026. El resto del corpus no cambia, y las respuestas a las preguntas conocidas siguen siendo las mismas.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.15 · 2026-09-18

El saber empieza a ver lo que el SII cambia sin anunciarlo. Dos circulares antiguas —la 34 de 2018 y la 12 de 2021— ahora dicen que fueron modificadas por la Circular 26 de 2026, porque el SII lo añadió a su índice después de publicarlas; y tres documentos que el SII rehízo en silencio se volvieron a descargar, dejando constancia de la huella anterior y de cuándo se detectó el cambio.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.14 · 2026-09-18

La ficha de procedencia ya no dice una fecha de cosecha equivocada. Antes, para circulares y resoluciones, mostraba cuándo se había modificado el fichero en disco —lo advertía, pero mostraba esa— y ahora declara el día en que el catálogo se comprobó de verdad contra el SII.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.13 · 2026-09-18

Entran quince documentos que el SII publicó entre el 2 y el 16 de septiembre: las circulares 36, 37 y 38 de 2026 —reajustes, impuesto único y UF de octubre— y las resoluciones exentas 117 a 128. Y veinticuatro circulares antiguas que informan datos periódicos vuelven a reconocerse como tales: su materia se había extraído vacía del PDF y ahora se toma del índice del SII cuando eso ocurre, declarando de dónde viene el dato.

La cobertura de documentos periódicos pasa de 959 a 986 circulares sin perder ninguna. Una de las quince, la resolución 124 de 2026, es un documento escaneado: entra en el catálogo pero su texto no se puede buscar todavía.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.12 · 2026-09-18

Sin cambios para quien lo usa. Por dentro, las pruebas que autorizan una publicación dejan de fijar los conteos del corpus: ahora comprueban que cada herramienta responde bien, y las cifras se revisan aparte contra los datos. Es lo que permitirá publicar una cosecha nueva sin que la barrera falle por diseño.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.11 · 2026-09-18

Sin cambios para quien lo usa. Por dentro, el chequeo de salud del servicio ahora comprueba que puede leer el registro de contratos: si no puede, el despliegue queda en rojo en vez de pasar en verde con el servicio rechazando a todo el mundo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.10 · 2026-09-17

Cuando una búsqueda cae al respaldo porque Pinecone no responde, la traza ahora dice con precisión cuánto rinde ese respaldo: recupera 11 de los 20 aciertos que se pierden (55 %) y el 80 % de la calidad de orden medida como MRR. Antes decía que recuperaba «cuatro quintas partes de lo que se pierde» junto a los porcentajes de aciertos, y para los aciertos eso no era cierto.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.9 · 2026-09-16

Cuando buscas por palabras filtrando por tipo de documento, el saber ya no te dice que no hay ninguno cuando sí los hay. Antes tomaba los mejores resultados del corpus entero y filtraba después: como los oficios son la gran mayoría, una búsqueda filtrada a circulares podía quedarse sin ninguna y responder «ningún documento de tipo circular calza», aunque varias contenían esas palabras. Ahora busca dentro del tipo pedido, y si de verdad no hay ninguno, dice sobre cuántos documentos lo comprobó.

Lo que esto no cambia: que vengan documentos del tipo pedido no garantiza que venga el que mejor responde. El orden de los resultados sigue siendo el mismo de antes dentro de cada tipo, y las búsquedas sin filtro de tipo no cambian en nada.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.8 · 2026-09-16

El aviso que acompaña al criterio de un oficio ya no contradice a su propia ficha. Decía siempre que no se había derivado si su criterio fue superado, incluso cuando la misma ficha mostraba quién lo superó y con qué cita; ahora dice lo que sí se sabe y hasta dónde llega. Y la versión que aparece en la procedencia de cada respuesta es la desplegada: decía «0.12.0», un número que no correspondía a ninguna versión del saber y que llegaba impreso a la sección de fuentes de las respuestas.

El aviso no se eliminó, porque que no aparezca un cambio de criterio sigue sin significar que el criterio esté vigente. Ahora lo explica: cuántas declaraciones y aristas reúne el grafo de cambios de criterio —leídas de los datos, no escritas a mano—, que su recall no está medido y que no ve los cambios tácitos.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.7 · 2026-09-16

Cuando otro pronunciamiento posterior cambió el criterio de un documento, su ficha ahora lo dice en `criterio`. Antes eso sólo aparecía si el propio Servicio lo había publicado como cambio de criterio bajo el artículo 26 del Código Tributario: en 27 de los 32 documentos superados que el saber conoce, la ficha traía la cita literal de quien lo superó y, en el mismo objeto, un «sin noticia de cambio» que afirmaba que nadie había declarado nada.

Cada entrada declara de qué capa viene —lo que el SII publica por el artículo 26, o la lectura curada de la conclusión del documento que supera—, porque no se saben igual aunque las dos se lean del texto. Lo que un tercero NARRA sobre un documento sigue sin mover el estado, por ser un origen que reconstruimos nosotros, y ahora se declara aparte en vez de quedar como si nadie hubiera dicho nada. Un verbo de supersesión que el saber no sepa interpretar tampoco mueve el estado: se declara y se deja ver.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.6 · 2026-09-16

Si tu cuenta está autenticada pero no tiene habilitado este servicio, ahora te lo dice: el conector aparece conectado, y al usarlo recibes el motivo y a quién pedir la habilitación. Antes aparecía como si faltara autorizar, y volver a autorizar no lo arreglaba. Si el registro de contratos no responde, el aviso de reintentar también llega al usarlo.

La 0.3.5 traía esto mismo, pero sus respuestas de rechazo no cumplían la revisión 2026-07-28 del protocolo y los clientes las descartaban antes de mostrarlas: se veía como si el servicio estuviera caído. La 0.3.5 se quedó en staging y no llegó a producción.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.5 · 2026-09-15

Si tu cuenta está autenticada pero no tiene habilitado este servicio, ahora te lo dice: el conector aparece conectado, y al usarlo recibes el motivo y a quién pedir la habilitación. Antes aparecía como si faltara autorizar, y volver a autorizar no lo arreglaba. Si el registro de contratos no responde, el aviso de reintentar también llega al usarlo.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.4 · 2026-09-14

Si tienes un asiento y es la primera vez que te conectas —o te conectas desde una cuenta que el servicio todavía no conoce, con tu mismo correo—, ahora entras en tu primera consulta. Antes podías recibir «no tienes habilitado este servicio» hasta haber entrado alguna vez a Mi Cuenta.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## v0.3.3 · 2026-09-14

El saber dice qué cambió de una versión a otra y en qué versión está corriendo: aparece `ver_cambios`. Lo que ya respondía sigue igual.

- Herramientas: `buscar`, `buscar_dato_periodico`, `buscar_en_texto`, `buscar_instrumento`, `buscar_jurisprudencia`, `buscar_por_ancla`, `buscar_por_situacion`, `buscar_por_tema`, `listar_cobertura`, `obtener_criterios`, `preguntas_abiertas`, `ver_articulo`, `ver_cambios`, `ver_celda`, `ver_documento`
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

## Línea base · v0.3.2 · 2026-09-14

Así está el saber cuando empieza este registro. Responde cómo el SII ha resuelto casos tributarios en Chile sobre 15.469 documentos de 1971 a 2026 —circulares, resoluciones y oficios—, 3.536 fallos de tribunales y el articulado de la ley, con la cita literal para verificar cada criterio, su vigencia declarada y la condición bajo la cual se resolvió así. Tiene catorce herramientas: `buscar`, la entrada recomendada para una situación descrita en palabras corrientes; `buscar_por_ancla`, cuando la pregunta ya nombra el artículo; y otras para casos parecidos, jurisprudencia, texto literal, documentos, datos periódicos, instrumentos y criterios de interpretación. No es asesoría tributaria ni calcula impuestos: entrega criterios con su fuente para que un profesional decida, y dice qué materias el SII no resuelve antes de concluir que algo no está.

- Herramientas: no derivable
- Skills: `empezar-aqui`, `resolver-un-caso`
- Datos: sin manifiesto

Antes de v0.3.2 no hay registro de cambios.
