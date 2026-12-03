# Chat rules

Welcome! Help keep this chat friendly and respectful so everyone can join the conversation.

Messages may be moderated by human moderators, automated filters or AI tools, and may be blocked or removed if they
break the rules. Users who break the rules may also be prevented from posting, either temporarily or indefinitely.

## General rules: what’s not allowed

- Posting illegal, fraudulent or defamatory content, or sharing information you know is false or misleading.
- Posting threatening, harassing, abusive, hateful or discriminatory content.
- Pretending to be someone else or falsely claiming a connection with the site, the chat service, a moderator or anyone
  else.
- Sending spam or unsolicited ads or promotions unless the site owner has explicitly allowed it.
- Spreading viruses, malware or other harmful code or files, deliberately or through carelessness.
- Disrupting the chat or interfering with the service, its systems or anyone else’s use of it.
- Violating someone’s privacy, confidentiality, copyright or other rights, or sharing someone else’s content without the
  right to do so.
- Collecting, storing, sharing or otherwise using personal data unlawfully. Only share someone else’s sensitive data,
  your own sensitive data in a chat that isn’t public, or information about criminal convictions or offenses if the law
  permits it.
- Promoting, facilitating or linking to illegal content, services or activities.
  {{#aiModeration}}

## Rules set by the site owner

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filters in this chat

{{#profanityFilter}}

- **Profanity filter:** This filter can replace detected swear words with an emoji or block the entire message before it
  appears in the chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Custom word filter:** This filter can replace words on the site’s custom list with an emoji or block the entire
  message before it appears in the chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **External link filter:** This filter can show external links as plain text, replace them with an emoji, or block the
  entire message before it appears in the chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Personal data filter:** This filter can replace detected personal data with an emoji or block the entire message
  before it appears in the chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
