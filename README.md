# Normativa Tributaria

Lo que el **Servicio de Impuestos Internos** de Chile ha resuelto, con la cita literal, el
documento que la respalda, su vigencia y los límites dichos. Circulares, resoluciones y oficios de
**1974 a 2026**, el articulado de la ley, las sentencias de los tribunales tributarios y lo que la
doctrina académica discute de todo eso.

Se usa conversando con Claude. No hay base que consultar ni buscadores que combinar: se pregunta en
palabras —las de un caso o las de una duda sobre la norma— y la respuesta vuelve con su fundamento
y con lo que no cubre.

---

## Qué resuelve

**Un caso, contado como lo cuenta quien lo vive.** «Vendí un departamento que heredé.» «Mi cliente
emitió una factura exenta y ahora se la rechazan.» El insumo es la situación, no su traducción
técnica.

**Una pregunta sobre la norma.** «¿Las contribuciones las pagan los mayores de 65?» «¿Qué grava el
IVA en un arriendo?» «¿Desde cuándo rige esto?»

**El texto de un artículo**, con su historia de modificaciones y las circulares que lo instruyen.

**Qué han dicho los tribunales** sobre un artículo, separado de lo que dice el Servicio: una
sentencia no es doctrina administrativa.

**Un dato periódico por fecha** — UF, tablas de reajuste, tramos del impuesto único —, que se busca
por cuándo rige y no por tema.

Lo que **no** hace: no calcula impuestos, no liquida, no llena formularios y no da asesoría.
Entrega el criterio con su fuente para que un profesional decida.

### La cobertura, en cifras

| | |
|---|---|
| Documentos del SII | **15.604**, serie 1974–2026 |
| · circulares | 3.783 · 2.147 con texto citable |
| · resoluciones | 3.971 · 3.807 con texto citable |
| · oficios | 7.850 · 7.832 con texto citable |
| Articulado | 13 cuerpos legales: 7 permanentes y 6 supletorios |
| Sentencias de tribunales | 3.544, serie 2008–2026, todas con texto íntegro |
| Doctrina académica | 443 piezas de dos revistas arbitradas, 2010–2026 · 1.557 documentos anotados |
| Datos periódicos | 1.023 planillas de valor |
| Última cosecha | oficios, circulares y resoluciones al 6 de noviembre de 2026 |

**La diferencia entre «publicado» y «citable» es parte de la respuesta, no letra pequeña.** De los
15.604, hay **1.818 que están catalogados y cuyo texto no tenemos**: el SII los publica, los
tenemos con su título, su fecha y su dirección, y no se pueden citar literalmente ni buscar por
contenido. El servicio lo dice cuando toca uno, en vez de responder como si lo hubiera leído.

El servicio responde su cobertura en vivo: pregúntale «¿qué cubres?» y la dice con las cifras del
día, no con las de este documento.

---

## Cómo se usa

Hay dos formas de conectarlo, y se pueden tener las dos a la vez.

### El conector

El servidor MCP, al que Claude se conecta directamente:

```
https://normativa-tributaria.mcp.mindthecontext.ai/mcp
```

Se añade desde el directorio de Claude, o como conector personalizado pegando esa URL. Al
conectarlo, Claude abre el inicio de sesión: es OAuth 2.0 y la sesión la gestiona nuestro proveedor
de identidad, así que **nunca escribes una contraseña dentro de Claude**.

### El plugin

El paquete que acompaña al conector. Trae dos guías que le enseñan a Claude cómo trabajar este
dominio —en qué orden buscar, cuándo abstenerse, cómo citar, qué no prometer— y apunta al mismo
servidor. Con las dos cosas instaladas ves un solo conjunto de herramientas, no dos.

| Guía | Para qué |
|---|---|
| `empezar-aqui` | orienta a quien acaba de instalarlo y no sabe qué pedir |
| `resolver-un-caso` | el procedimiento completo: buscar, comprobar que el documento resuelve, filtrar por vigencia, citar y declarar los límites |

La segunda es la que importa. Sin ella se puede llamar a las herramientas y obtener citas, pero sin
el procedimiento que garantiza que esas citas están vigentes, que el documento decide de verdad el
punto y que lo que falta se declara.

### Qué hace falta antes de conectar

Una cuenta y un **asiento** en un contrato vigente del servicio.

Sin asiento la sesión se abre igual —el inicio de sesión funciona— y la primera pregunta se
responde con «no tienes habilitado este servicio». Es un servicio contratado, no una demostración
abierta: si te interesa usarlo, escríbenos antes de conectarlo.

---

## Las herramientas

Dieciséis. **Quince leen y una escribe**: `registrar_impresion`, que guarda lo que le pareció la
respuesta a quien la recibió, y sólo cuando esa persona contesta. Está descrita en Privacidad, más
abajo. Las otras quince no modifican nada y lo declaran con la anotación `readOnlyHint` del
protocolo MCP.

| Herramienta | Qué hace |
|---|---|
| `buscar` | Buscar en todas las rutas a la vez (la puerta que más encuentra) |
| `buscar_por_ancla` | Buscar por ancla normativa: qué documentos CITAN un artículo |
| `buscar_por_tema` | Buscar por tema, uniendo las capas que el ancla no une |
| `buscar_por_situacion` | Partir de la situación del cliente, no del artículo |
| `buscar_en_texto` | Buscar en el texto de los documentos (último recurso, sin gobierno) |
| `buscar_instrumento` | Buscar por instrumento: declaración jurada, formulario o certificado |
| `buscar_dato_periodico` | Buscar un dato periódico por fecha |
| `buscar_jurisprudencia` | Qué han resuelto los tribunales sobre un artículo |
| `ver_documento` | Ver el registro completo de un documento |
| `ver_articulo` | Leer el artículo de la ley |
| `ver_celda` | Todo lo que el SII ha resuelto sobre un punto de la ley |
| `listar_cobertura` | Qué cubre este saber y qué no |
| `obtener_criterios` | Criterios para abordar una pregunta en este dominio |
| `preguntas_abiertas` | Lo que este saber NO puede decidir |
| `ver_cambios` | Qué cambió en este saber |
| `registrar_impresion` | Guardar la impresión de quien preguntó |

---

## Las reglas que cumple cada respuesta

Esto es lo que separa una respuesta utilizable de una plausible.

**Lo que se afirma se cita, con el id del documento y su texto literal**, para que se pueda abrir y
verificar. Y cada respuesta cierra con su procedencia: de dónde salió, cuándo se cosechó y qué no
es derivable.

**Vigente no es un sí o un no.** Que un documento no esté derogado no significa que su criterio
siga en pie: un oficio posterior puede haberlo dejado sin efecto sin que el primero lo diga. Y para
un hecho de 2019, el criterio de 2019 puede ser el correcto aunque hoy esté superado. El filtro lo
decide la pregunta, y la respuesta dice cuál aplicó.

**Que un documento aparezca primero no significa que resuelva.** La prosa administrativa genérica
se parece a cualquier pregunta. Antes de citar, el procedimiento exige poder decir en una frase qué
decide ese documento.

**Repetición no es corroboración.** El corpus tiene familias de oficios casi idénticos —la mayor
son 49— que cambian sólo el contribuyente. Cinco copias del mismo criterio no lo hacen más sólido,
y la respuesta lo dice en vez de contarlas como cinco.

**Hay documentos que no contienen criterio**, y se describen como lo que son: el SII declina
competencia, responde por remisión a otro, o condiciona todo a antecedentes que no se
acompañaron.

**Tres voces, y no se mezclan.** El criterio del SII obliga. Una sentencia de un tribunal es otra
cosa, y el corpus no dice si quedó firme. La doctrina académica es **opinión de su autor**: no es
criterio del Servicio, no es un fallo, no vincula a nadie, y que un autor critique un oficio no lo
deja sin efecto.

**Los criterios de método y de dominio los redactó un experto sintético y NINGUNO está validado por
un tributarista.** Vienen declarados así, con la confianza que su propio autor se dio y con dónde
cree que se equivoca. Ordenan el razonamiento; no se citan como doctrina. Lo que se cita es el
documento del SII.

**Decir «no tengo respaldo para esto» es una respuesta correcta**, y el procedimiento obliga a
agotar lo que ya está a la vista antes de decirlo: medido, los límites que se declaran a la ligera
suelen ser falsos y el documento estaba al alcance.

---

## Qué NO cubre

Dicho desde el principio, porque es donde una respuesta inventada no se nota:

- **Si un fallo quedó firme.** El repositorio del SII no publica si fue apelado, revocado o
  confirmado en una instancia superior.
- **Si el CRITERIO de un documento sigue en pie.** Se deriva si el DOCUMENTO fue derogado, que no
  es lo mismo, y la respuesta no confunde las dos.
- **La vigencia de casi todas las circulares anteriores a 2013** y la de las resoluciones de ese
  período: su grafo de actos no está construido. La ausencia de ficha de vigencia significa «no
  derivado», nunca «vigente».
- **Las anclas de artículado de la serie histórica.** 3.027 documentos antiguos tienen su texto y
  se citan, pero no pasaron por la derivación de anclas: no se alcanzan preguntando por un
  artículo.
- **La fecha de publicación en el Diario Oficial**, de la que dependen 61 circulares para fijar su
  entrada en vigencia.
- **El texto de 1.818 documentos catalogados**, incluida la circular 32 de 2026, que es un PDF
  escaneado sin capa de texto.
- **Lo que no es competencia del SII**: cobro de deudas, inscripción de propiedades, controversias
  ya judicializadas, materias laborales. Ahí «no encontré» sería falso además de desorientador, y
  el servicio lo dice.
- **El cálculo de un impuesto**, una liquidación o el llenado de un formulario.
- **Nada de esto es asesoría tributaria.** Entrega criterios con su fuente para que un profesional
  decida.

El servicio tiene herramientas para esto: pregúntale qué cubre y qué no, y lo que no puede
decidir, y lo enumera con el motivo de cada ausencia.

---

## Los datos y de dónde vienen

Este paquete **no incluye datos**. Los entrega el servicio, y se cosechan de fuentes públicas:

| Institución | Conjunto |
|---|---|
| Servicio de Impuestos Internos | Circulares, resoluciones y oficios, 1974–2026 |
| Servicio de Impuestos Internos | Administrador de Contenido Jurisprudencial: sentencias, 2008–2026 |
| Biblioteca del Congreso Nacional | Texto del articulado de los cuerpos legales |
| *Revista de Estudios Tributarios*, U. de Chile | Doctrina académica, en paráfrasis propia |
| *Revista de Derecho Tributario*, U. de Concepción | Doctrina académica, en paráfrasis propia |

Cada documento lleva su **SHA-256**: se puede descargar el PDF de su dirección original y
comprobar que el texto citado es el que el SII publica.

De las revistas no se sirve su texto: sólo una paráfrasis propia y, como máximo, una cita breve con
autor, año y página.

---

## Privacidad

**Las consultas se usan para responderlas y no se guardan**, con una excepción, que es la única
herramienta de este servicio que escribe.

Si el asistente te pregunta qué te pareció una respuesta y tú contestas, se guarda lo que dices
—si te resolvió o no, y la explicación que escribas— junto con el texto de la consulta a la que se
refiere, tu identificador de cuenta y datos técnicos sobre cómo se construyó esa respuesta.
**Responder es voluntario**: puedes decir que no, y entonces no se guarda nada. Se usa para
corregir y mejorar el servicio, no para otra finalidad, y no se entrenan modelos con ello.

Se conserva **12 meses** y después se suprime. Puedes pedir la supresión antes.

Aparte de eso, y como en cualquier servicio con sesión, se registran los datos técnicos de cada
petición.

Política completa: <https://mindthecontext.ai/privacidad>

---

## Soporte

- **Un criterio mal citado, una vigencia que no cuadra, un error:** abre un issue en este
  repositorio.
- **Contratación, accesos y todo lo demás:** <contact@mindthecontext.ai>

Si vas a reportar algo, incluye la pregunta que hiciste y la versión que te responde `ver_cambios`:
con eso se reproduce.

---

## Licencia

Apache-2.0. Ver `LICENSE`.

«Normativa Tributaria» y «MindTheContext» son nombres de MindTheContext SpA: la licencia no da
derecho a usarlos para presentar una versión modificada como si fuera la original.

---

**Este README lo genera la fábrica. No se edita aquí.**

Lo genera y lo empuja la fábrica privada <https://github.com/mindthecontext/saber-normativa-tributaria> al etiquetar una versión. Cualquier cambio hecho a mano en este repositorio lo pisa la siguiente publicación, y la protección de rama debería impedirlo antes.

Los catálogos lo referencian por `git-subdir` apuntando a una de sus carpetas —`claude/`, `claude-staging/`, `codex/`, `codex-staging/`— y fijando un `ref`. Las que terminan en `-staging` son el canal de staging (ADR 0006).

Publicado: `v0.3.130`
