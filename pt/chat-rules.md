# Regras do chat

Boas-vindas! Ajuda a manter este chat acolhedor e respeitoso para que todas as pessoas possam participar na conversa.

As mensagens podem ser moderadas por moderadores, filtros automáticos ou ferramentas de IA, e podem ser bloqueadas ou
removidas se violarem as regras. Os utilizadores que violem as regras também podem ser impedidos de publicar, de forma
temporária ou permanente.

## Regras gerais: o que não é permitido

- Publicar conteúdo ilegal, fraudulento ou difamatório, ou partilhar informações que se sabe serem falsas ou enganosas.
- Publicar conteúdo ameaçador, de assédio, abusivo, de ódio ou discriminatório.
- Fazer-se passar por outra pessoa ou alegar falsamente uma ligação ao site, ao serviço de chat, a um moderador ou a
  qualquer outra pessoa.
- Enviar spam, anúncios ou promoções não solicitados, exceto se o proprietário do site o tiver permitido
  expressamente.
- Propagar vírus, malware ou outro código ou ficheiros nocivos, deliberadamente ou por negligência.
- Interromper o chat ou interferir com o serviço, os respetivos sistemas ou a utilização por outras pessoas.
- Violar a privacidade, a confidencialidade, os direitos de autor ou outros direitos de alguém, ou partilhar conteúdo
  alheio sem ter autorização para o fazer.
- Recolher, armazenar, partilhar ou utilizar de outra forma dados pessoais ilegalmente. Apenas partilha dados
  confidenciais de outras pessoas, os teus próprios dados confidenciais num chat privado, ou informações sobre
  condenações ou infrações penais se a lei o permitir.
- Promover, facilitar ou criar ligações para conteúdo, serviços ou atividades ilegais.
  {{#aiModeration}}

## Regras definidas pelo proprietário do site

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtros neste chat

{{#profanityFilter}}

- **Filtro de palavrões:** Este filtro pode substituir os palavrões detetados por um emoji ou bloquear a mensagem
  inteira antes de aparecer no chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Filtro de palavras personalizado:** Este filtro pode substituir as palavras da lista personalizada do site por um
  emoji ou bloquear a mensagem inteira antes de aparecer no chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtro de links externos:** Este filtro pode mostrar os links externos como texto simples, substituí-los por um
  emoji ou bloquear a mensagem inteira antes de aparecer no chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtro de dados pessoais:** Este filtro pode substituir os dados pessoais detetados por um emoji ou bloquear a
  mensagem inteira antes de aparecer no chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
