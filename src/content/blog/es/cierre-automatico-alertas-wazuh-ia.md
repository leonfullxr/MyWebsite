---
title: "Cuándo puede un agente de IA cerrar una alerta de Wazuh"
date: "2026-12-03"
description: "El SOC de Elastic deja que sus agentes cierren automáticamente un tramo estrecho de casos. Aquí está ese diseño reconstruido con Wazuh: cerrar el caso y conservar la alerta, exigir cinco condiciones simples, y que solo las decisiones humanas cuenten como historial."
tags: ["Security", "Wazuh", "Artificial Intelligence", "Detection Engineering"]
image: "/images/blog/covers/wazuh-ai-auto-close.png"
lang: "es"
translation: "ai-auto-close-wazuh-alerts"
---

Casi todos los equipos de SOC acaban haciéndose la misma pregunta sobre el triaje con IA: no si un modelo puede escribir una nota de investigación decente, sino si se le debe permitir cerrar algo sin una persona. Las respuestas habituales son «nunca» o «cuando esté seguro», y ambas son demasiado vagas para construir sobre ellas.

[Maggie Musquez, de Elastic Security Labs](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases), publicó una respuesta concreta el 3 de diciembre de 2026, en *How Elastic's SOC decided to let AI close 12% of cases on its own*. Sus agentes cierran ya una clase estrecha de casos sin analista, y el artículo explica exactamente qué condiciones deben cumplirse, de dónde sale el umbral de confianza y cómo puede un auditor reconstruir el trabajo del modelo. Es el texto más útil que he visto sobre la frontera entre «la IA ayuda» y «la IA decide».

Su pila es Elastic Security, los casos de Kibana y las herramientas de agentes de Elastic. La mía es Wazuh. No he construido esto, y ninguna de las cifras de abajo es una medición mía. Lo que me interesa del artículo es el diseño, y preguntarme en qué se convierte cada pieza cuando la plataforma es Wazuh: un gestor que escribe alertas, un indexador que las guarda, ningún sistema de casos integrado, y reglas que también pueden usarse, de forma peligrosa, para hacer desaparecer alertas.

## Lo que decidió Elastic

Las cifras de esta sección son de Elastic, de su propio SOC, no mías.

Elastic informa de que sus agentes de triaje con IA cierran ya el 12% de los casos del SOC sin un analista, y de que los analistas despejan otro 16% con un solo clic en un botón que confirma que la IA acertó. El titular que ponen a ese resultado es que menos del 30% de sus casos se trian ahora a mano.

También publican un desglose más detallado del mes anterior. De los casos que llegaron a la cola de analistas, después de fusionar y filtrar, el 71% se cerró o recibió apoyo directo de la IA y de la automatización:

| Parte de la cola de analistas | Lo que informa Elastic |
| --- | --- |
| 28% | Resueltos por el triaje con IA con poco o ningún trabajo manual: el 12% se cerró solo, sin analista, y el 16% se cerró con un clic |
| 19% | Cerrados con asistencia de la IA, con analistas consultando casos y alertas en lenguaje natural a través de su servidor MCP interno de respuesta a incidentes |
| 24% | Gestionados por otra automatización: el 11% se cerró después de que el usuario confirmara que la actividad era suya, y el 13% los fusionaron los analistas |
| 71% | Cerrados o apoyados de forma directa por la IA y la automatización, las tres filas anteriores |

El mismo artículo remite a la primera parte de su serie, donde dicen que pasaron el triaje de alertas con IA del 60% al 92% de acierto. Esa cifra es suya, del post anterior, no un resultado que yo haya medido ni el estudio de 30 días que aparece más abajo.

La regla detrás de ese 12% es deliberadamente estrecha. Un caso se cierra solo si se cumplen las cinco condiciones:

- La alerta es de severidad media.
- El veredicto del agente investigador es benigno.
- La confianza del agente es del 90% o más.
- La regla es común, es decir, ha saltado al menos tres veces en los últimos 30 días.
- Al menos el 90% de los últimos 50 casos de esa regla fueron cerrados por analistas como falso positivo o benigno.

Otras dos decisiones de diseño importan tanto como los umbrales. La comprobación final es una condición `IF` simple con llamadas a API, no otro agente, de modo que no queda margen de interpretación. Y los casos cerrados automáticamente nunca cuentan como historial para alertas posteriores, así que cada cierre automático se remonta a algo que un analista decidió a mano.

## Cerrar el caso, no la alerta

Lo primero que cambiaría para Wazuh es el verbo. Elastic cierra un caso: la alerta y su evidencia siguen en la plataforma, y el caso lleva una etiqueta y una nota que dice que lo cerró la IA. Wazuh no tiene un objeto equivalente. Genera alertas, las escribe en `alerts.json` y las envía al indexador. Los casos viven en otro sitio: DFIR-IRIS, TheHive, un sistema de tickets, o el flujo de trabajo que hayas montado con consultas guardadas.

Eso importa porque Wazuh ofrece una segunda forma, mucho más peligrosa, de «cerrar» algo. Una regla de nivel 0 se ignora: el evento se procesa y después no se produce ninguna alerta. Una búsqueda en una lista CDB puede alimentar esa decisión. Bien hecho, es una buena herramienta de ajuste. Hecho como salida de un veredicto de IA, elimina evidencia, y lo hace antes de que ningún analista vea el volumen de lo descartado.

Mi regla sería esta: a la IA solo se le permite cerrar el caso en el sistema que guarda los casos. La alerta se queda en el indexador, sin modificar. Cualquier cambio en el conjunto de reglas, incluida una regla de nivel 0 o una entrada nueva en una lista CDB, es un cambio aparte, revisado por una persona, que ocurre más tarde y usa el historial de la IA como una entrada más. Es la misma separación que defendí en [el asistente de Wazuh basado en evidencia](/en/blog/evidence-first-ai-soc/) (en inglés): el modelo tiene acceso de lectura y escribe una recomendación, y no edita lo que produce la evidencia.

<figure>
  <img src="/diagrams/wazuh-autoclose-gates.svg" alt="Los agentes de Wazuh alimentan al gestor, que escribe alertas en el indexador. Una capa de triaje prefiltra las alertas, ejecuta un agente de triaje de solo lectura y guarda el historial de casos cerrados por analistas. Un script simple comprueba cinco condiciones: banda de nivel y veredicto benigno, confianza de IA del 90 por ciento o más, y una regla común con al menos un 90 por ciento de cierres benignos pasados. Si se cumplen las cinco, el caso se etiqueta y se cierra con un resumen en el chat. Si falla alguna, el caso pasa a la cola de analistas. La alerta sigue indexada y no se crea ninguna regla de nivel 0." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>El diseño de cinco condiciones de Elastic, redibujado para Wazuh. La capa de triaje está fuera de Wazuh y solo lee de él. La puerta es un script simple, y pasarla cierra el caso, nunca la alerta. Es un dibujo de diseño, no una captura de una canalización desplegada.</figcaption>
</figure>

## Las cinco condiciones, llevadas a Wazuh

Cada condición de Elastic tiene su equivalente en Wazuh, aunque no siempre limpio.

**Severidad.** Elastic empieza solo con severidad media, porque sus analistas ya revisan media, alta y crítica, y la baja es informativa. En Wazuh el campo natural es `rule.level`. No copiaría un número del entorno de nadie. Elige la banda que tu equipo ya trata como rutinaria y saca de ella de forma explícita las reglas que siempre deben pasar por una persona. Elastic lo hace con una etiqueta `NO_AUTOCLOSE` y subiendo la severidad de las detecciones que siempre necesitan a alguien. En Wazuh puede cumplir ese papel un grupo de reglas o un campo en tu sistema de casos.

**Veredicto.** El agente de triaje tiene que producir un veredicto de un conjunto cerrado, y solo los benignos cuentan. Un veredicto sospechoso nunca se cierra solo. Haz estricto el esquema de salida y trata un campo ausente o mal formado como «no benigno».

**Confianza.** Vuelvo sobre ella, porque es la condición con más probabilidades de dar una falsa tranquilidad.

**Unicidad.** Elastic llama rara a una regla que ha producido menos de tres casos en los últimos 30 días, y envía las alertas raras a un analista porque no hay una línea base contra la que cerrar. En Wazuh es un recuento de alertas agrupadas por `rule.id` durante 30 días en el indexador, idealmente acotado también por grupo de agentes o entorno.

**Tasa benigna pasada.** Es la proporción de los últimos 50 casos cerrados de esa regla que un analista cerró como falso positivo o benigno. No puede salir de Wazuh, porque Wazuh no sabe qué decidieron los analistas. Tiene que venir del sistema de casos, lo que obliga a tus analistas a cerrar con un motivo estructurado y no con texto libre.

Hacer de la puerta un script tiene una ventaja: cada cierre omitido puede registrar qué condición falló. El flujo de Elastic escribe el valor de cada umbral cuando se niega, y yo haría lo mismo: cuando se omite un cierre, la primera pregunta siempre es qué condición dijo que no.

## Un número de confianza hay que ganárselo

Un modelo de lenguaje te da un número si se lo pides. Ese número no es una probabilidad hasta que lo has contrastado con lo que los analistas decidieron después.

Lo que Elastic hizo bien es dar significado a la escala dentro del prompt. Sus niveles benignos están atados a evidencia que el agente debe mostrar: por debajo del 90% hay pasos sin terminar o hace falta confirmación del usuario; del 90 al 94% exige haber completado todos los pasos de investigación con resultados no vacíos y casos pasados casi idénticos; y los niveles altos exigen un caso previo cerrado por un analista para la misma regla, con la misma entidad y el mismo comportamiento. Los cierres anotados como no confirmados, fusionados, por lotes o automáticos no cuentan. Un «90%» se parece más a «esta lista de comprobación se superó» que a una sensación.

Después lo midieron. Durante 30 días compararon el veredicto del agente con lo que un analista decidió de forma independiente, usando cuatro campos del caso: el motivo de cierre del analista, una marca que pone el analista cuando la IA se equivocó, el veredicto de la IA y su confianza. Un caso cuenta como acierto cuando el veredicto coincide con el resultado del analista y la marca de IA incorrecta no está puesta. En el texto dicen que por encima del 90% de confianza los agentes casi siempre aciertan, que la precisión no es del 100%, y que el umbral exacto depende de la tolerancia al error de cada equipo.

El gráfico publicado es una tabla titulada «Correctness by AI Confidence». Su texto alternativo afirma que el triaje de alertas con IA fue preciso en el 98,1% de los casos con una confianza del 90% o más. La captura muestra dos filas de ese conjunto de 30 días. Cito esas filas tal como aparecen. La consulta del artículo también agrupa las confianzas 100, 70 y el total, pero esas filas no están en la imagen, así que no las inventaré.

| Confianza | Benignos (aciertos / errores) | Precisión en benignos | Sospechosos (aciertos / errores) | Precisión total |
| --- | ---: | ---: | ---: | ---: |
| 90 | 102 / 2 | 98,1% | 1 / 0 | 98,1% |
| 80 | 358 / 30 | 92,3% | 4 / 0 | 92,3% |

La fila 90 es la que el texto alternativo describe como confianza del 90% o más: 102 casos benignos coincidieron con el analista, 2 no, y el único caso sospechoso de ese agrupamiento fue correcto, el 98,1% en total. La fila 80 es más amplia: 358 benignos correctos y 30 incorrectos, más cuatro casos sospechosos todos correctos, el 92,3% en total. En las preguntas frecuentes, Elastic también dice que ha visto tasas de acierto muy similares entre los casos maliciosos (90% o más). Las cifras de sospechosos en la tabla son pequeñas, y por eso las incluyo en lugar de destacar un 100%.

En este artículo Elastic no publica una cifra de horas o minutos ahorrados por caso. Lo que sí dice es que cada alerta repetitiva y bien comprendida que cierra la IA deja al analista más tiempo para los casos que necesitan juicio humano.

Para Wazuh exigiría el mismo bucle antes de permitir un solo cierre: registrar el veredicto y la confianza de la IA en cada caso en modo sombra, dejar que los analistas cierren como harían de todos modos, y comparar. El umbral es un resultado de esa comparación, no una entrada. Si el primer mes muestra que el 90% no es suficientemente preciso para tus reglas, la respuesta es una puerta más alta, una banda más estrecha, o no cerrar automáticamente.

Hay una trampa sobre la que escribí en [mi artículo sobre el contexto de usuario en el triaje con LLM](/en/blog/llm-context-in-soc-triage/) (en inglés). En el laboratorio de Kulkarni, el modelo cerró una enumeración de grupos de dominio hecha por un administrador porque el rol y el horario encajaban, mientras su propia nota decía que la confianza era solo media porque el equipo era compartido. Una justificación fluida no es evidencia. El diseño de Elastic resuelve ese caso de forma estructural: los niveles de confianza exigen historial coincidente y pasos completados, y el prompt contiene una línea que dice al agente que no asuma benigno solo por el historial cuando el comportamiento actual difiere.

## El historial tiene que ser humano

La frase más importante del artículo de Elastic, a mi juicio, es la discreta: los casos cerrados automáticamente nunca cuentan como historial. Si el cierre de un modelo puede convertirse en el precedente del siguiente, un error temprano se acumula. Cada alerta nueva que se le parece parece una confirmación, y ya no hay ninguna persona en el bucle.

La consecuencia es un arranque en frío deliberado. La primera vez que salta una regla, el agente normalmente no puede llegar al 90% porque no hay un caso equivalente cerrado por un analista, así que lo revisa una persona. El cierre automático solo empieza cuando casos parecidos siguen a un cierre humano, y el volumen que gestiona queda acotado por lo que los analistas ya han visto.

<figure>
  <img src="/diagrams/wazuh-autoclose-history.svg" alt="Salta una regla de Wazuh desconocida y un analista cierra el caso con un motivo y una marca de IA incorrecta, lo que lo añade al historial de casos cerrados. La escala de confianza benigna del agente sube de menos del 90 por ciento a entre 90 y 94 por ciento cuando todos los pasos están hechos, y a entre 95 y 99 por ciento cuando la misma regla, entidad y comportamiento coinciden con un caso pasado cerrado por un analista. Las barreras del prompt limitan la escala: el comportamiento debe coincidir, los resultados nulos fallan y los cierres débiles no cuentan. Con un 90 por ciento y veredicto benigno el caso se cierra solo, pero los casos cerrados automáticamente quedan excluidos del historial y cada cierre guarda un rastro de consultas y los pasos del manual para auditoría." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>El bucle que mantiene honesto el cierre automático. Solo las decisiones de los analistas alimentan el historial del que razona el agente, y los casos cerrados automáticamente quedan excluidos de forma explícita. Los niveles de confianza son de Elastic; son un punto de partida que recalibrar, no valores que copiar.</figcaption>
</figure>

En términos de Wazuh, guardaría el resultado del caso con un campo estructurado de quién lo cerró: un analista o la canalización. La consulta de historial filtra entonces solo por cerrados por analistas. Si tu sistema de casos no puede distinguirlos, arréglalo antes de construir nada más.

## Enseñar el trabajo

Elastic añadió un paso de auditoría antes de permitir el cierre automático: cada consulta que ejecuta el agente va a los comentarios del caso con el motivo por el que se ejecutó y lo que devolvió. Lo llaman ES|QL Investigation Trail, y además hacen que el agente liste qué pasos de la guía de investigación de la detección completó y cuáles quedan.

Las reglas de Wazuh no traen guías de investigación como las de Elastic, así que aquí hay un requisito previo que no tiene nada que ver con la IA. Las reglas de tu banda de cierre automático necesitan un manual: las consultas que haría un analista, los resultados esperados y el resultado que significa «para». Es el [trabajo de pasar de la detección a la respuesta](/es/blog/respuesta-incidentes-desde-deteccion/) que casi todos los equipos se saltan, y es la forma más barata de que la lista de comprobación de un modelo signifique algo. Una regla sin manual no debería estar en la banda.

El rastro es la misma idea con datos de Wazuh: cada consulta al indexador o llamada a la API de Wazuh, el motivo, y el resultado, escritos en el caso en el orden en que se ejecutaron. Un resultado vacío debe registrarse como vacío y no contar como paso completado. Tiene que ser posible que una persona lea el comentario y discrepe del modelo sin volver a ejecutar la investigación.

El agente también necesita credenciales para leer del indexador y de la API. Es el problema que traté en [la serie de credenciales](/es/blog/credenciales-fuera-agentes-ia/). Dale un rol de solo lectura acotado a los índices y puntos finales que necesita, y no le dejes un token que pueda cambiar reglas o ejecutar respuesta activa.

## Dónde van las supresiones

Cerrar automáticamente y ajustar son trabajos distintos, y Elastic los separa. Etiquetan los casos cerrados automáticamente para que el equipo de detección vea qué reglas se cierran a menudo, y el plan es revisar esos patrones como candidatas a ajuste. Ese es el lugar de las herramientas de supresión de Wazuh, con una persona en el bucle.

Cuando una regla es benigna de forma constante por un motivo concreto y entendido, un ajuste muy acotado suele ser mejor que un modelo cerrando la misma alerta para siempre. Por ejemplo, un escáner aprobado que sondea SSH puede tratarse con una lista CDB y una regla hija que ignora la alerta solo para ese origen:

```xml
<group name="local,triage,">
  <rule id="100210" level="0">
    <if_sid>5710</if_sid>
    <list field="srcip" lookup="address_match_key">etc/lists/approved-scanners</list>
    <description>Reviewed as benign: approved scanner probing SSH.</description>
  </rule>
</group>
```

El fichero de la lista guarda una entrada `clave:valor` por línea, por ejemplo `192.0.2.10:`, y hay que declararlo en la sección `<ruleset>` de la configuración del gestor. He tomado la sintaxis de la referencia del conjunto de reglas y no he ejecutado este fragmento, así que trátalo como la forma del cambio y no como algo probado. Lo que sí exigiría es el proceso: el cambio sale de una pull request revisada, tiene un responsable y un motivo, y es tan estrecho que el escáner es lo único que se oculta.

## Lo que no automatizaría

Elastic dice que planea ir en la dirección contraria con los casos sospechosos de alta confianza: aislar equipos y restablecer sesiones. Wazuh tiene respuesta activa para ese tipo de acción, scripts que se ejecutan en un agente o en el gestor cuando una regla coincide. Aquí sería prudente. Un falso positivo que cierra un caso le cuesta a un analista una segunda mirada más tarde. Un falso positivo que desactiva una cuenta o bloquea una dirección le cuesta a un usuario su trabajo. Mantendría la contención dirigida por el modelo como una sugerencia con aprobación de un clic hasta que el lado benigno tenga un historial largo y aburrido, y la dejaría fuera de la primera iteración.

Tampoco ampliaría rápido la banda de severidad. Elastic la extiende solo después de que el nivel medio le parezca bien, y conserva la etiqueta de no cerrar automáticamente para todo lo que siempre necesita a una persona.

## Cómo empezaría

1. Elegir una banda de reglas que ya tengan manual y un volumen estable de cierres benignos.
2. Ejecutar el agente de triaje en modo sombra durante varias semanas. Registra veredicto, confianza y rastro de consultas en cada caso, y no cierra nada.
3. Comparar sus veredictos con los cierres de los analistas por tramo de confianza, y fijar el umbral a partir de eso, no de una cifra publicada.
4. Activar la puerta con el script para una regla, con un registro de omisiones que nombre la condición fallida, y dejar que los analistas revisen cada caso cerrado automáticamente durante las primeras semanas.
5. Solo entonces revisar las reglas que más se cierran solas como candidatas a ajuste, por el proceso de cambios normal.

<aside role="note" style="margin-block: 2rem; padding: 1rem 1.2rem; border: 1px solid var(--post-line); border-radius: 14px; background: color-mix(in srgb, var(--post-accent) 7%, var(--post-surface));">
<p style="margin: 0 0 0.35rem; font-family: var(--font-display); font-size: 0.78rem; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; color: var(--post-accent);">Aún por registrar</p>
<p style="margin: 0; font-size: 0.98rem; line-height: 1.6; color: var(--post-text);">No he ejecutado esta canalización contra mi propio laboratorio de Wazuh. Cuando lo haga, registraré la precisión de los veredictos del agente por tramo de confianza frente a los cierres de los analistas en modo sombra, qué banda de reglas es lo bastante común y benigna como para merecer la puerta, cuántas alertas eliminan el prefiltro y la deduplicación antes de que las vea el agente, si el rastro de consultas al indexador o a la API de Wazuh es lo bastante legible como para que un analista pueda discrepar, y si el fragmento de lista CDB y regla de nivel 0 de arriba carga y se comporta como describo en la versión de mi gestor.</p>
</aside>

El diseño de este artículo viene del texto de Maggie Musquez, [How Elastic's SOC decided to let AI close 12% of cases on its own](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases), incluidas las cinco condiciones, la escala de confianza, la regla del historial y todos los porcentajes citados. La traducción a Wazuh, la regla de cerrar el caso y no la alerta, y el despliegue en modo sombra son mi lectura de cómo llevarlo a esta plataforma. Si quieres un requisito previo antes de nada de esto, empieza por [una evaluación de madurez de tu ingeniería de detección](/es/blog/modelo-madurez-ingenieria-deteccion/): un modelo solo puede cerrar alertas con seguridad donde las detecciones y sus manuales ya estén en buen estado.
