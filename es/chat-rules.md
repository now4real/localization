# Reglas del chat

¡Te damos la bienvenida! Ayuda a mantener un ambiente cordial y respetuoso para que todas las personas puedan participar
en la conversación.

Los mensajes pueden ser moderados por moderadores, filtros automáticos o herramientas de IA, y pueden bloquearse o
eliminarse si incumplen las reglas. También se puede impedir que los usuarios que las incumplan publiquen mensajes de
forma temporal o indefinida.

## Reglas generales: qué no está permitido

- Publicar contenido ilegal, fraudulento o difamatorio, o compartir información que se sabe que es falsa o engañosa.
- Publicar contenido amenazante, acosador, abusivo, de odio o discriminatorio.
- Hacerse pasar por otra persona o afirmar falsamente que se tiene algún vínculo con el sitio, el servicio de chat, un
  moderador o cualquier otra persona.
- Enviar spam o anuncios o promociones no solicitados, salvo que el propietario del sitio lo haya permitido expresamente.
- Propagar virus, malware u otros códigos o archivos dañinos, de forma intencionada o por negligencia.
- Interrumpir el chat o interferir en el servicio, en sus sistemas o en el uso que hagan de él otras personas.
- Violar la privacidad, la confidencialidad, los derechos de autor u otros derechos de alguien, o compartir contenido
  ajeno sin tener derecho a hacerlo.
- Recopilar, almacenar, compartir o utilizar datos personales de cualquier otra forma de manera ilegal. Comparte datos
  sensibles de otras personas, tus propios datos sensibles en un chat que no sea público o información sobre condenas o
  delitos penales solo si la ley lo permite.
- Promover, facilitar o enlazar contenido, servicios o actividades ilegales.
  {{#aiModeration}}

## Reglas establecidas por el propietario del sitio

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtros de este chat

{{#profanityFilter}}

- **Filtro de palabras malsonantes:** Este filtro puede sustituir las palabras malsonantes detectadas por un emoji o
  bloquear todo el mensaje antes de que aparezca en el chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Filtro de palabras personalizado:** Este filtro puede sustituir las palabras de la lista personalizada del sitio
  por un emoji o bloquear todo el mensaje antes de que aparezca en el chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtro de enlaces externos:** Este filtro puede mostrar los enlaces externos como texto sin formato, sustituirlos
  por un emoji o bloquear todo el mensaje antes de que aparezca en el chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtro de datos personales:** Este filtro puede sustituir los datos personales detectados por un emoji o bloquear
  todo el mensaje antes de que aparezca en el chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
