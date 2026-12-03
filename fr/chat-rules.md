# Règles du chat

Bienvenue ! Aidez-nous à préserver un espace chaleureux et respectueux afin que chacun puisse participer à la conversation.

Les messages peuvent être modérés par des modérateurs, des filtres automatiques ou des outils d’IA, et ils peuvent être
bloqués ou supprimés s’ils enfreignent les règles. Les personnes qui enfreignent ces règles peuvent également être
empêchées de publier, temporairement ou indéfiniment.

## Règles générales : ce qui est interdit

- Publier du contenu illégal, frauduleux ou diffamatoire, ou partager des informations que vous savez fausses ou
  trompeuses.
- Publier du contenu menaçant, harcelant, abusif, haineux ou discriminatoire.
- Se faire passer pour une autre personne ou prétendre à tort avoir un lien avec le site, le service de chat, un
  modérateur ou toute autre personne.
- Envoyer des spams, des publicités ou des promotions non sollicitées, sauf si le propriétaire du site l’a expressément
  autorisé.
- Propager des virus, des logiciels malveillants ou d’autres codes ou fichiers nuisibles, délibérément ou par négligence.
- Perturber le chat ou gêner le service, ses systèmes ou l’utilisation qu’en font les autres.
- Porter atteinte à la vie privée, à la confidentialité, aux droits d’auteur ou aux autres droits d’autrui, ou partager
  le contenu d’une autre personne sans y être autorisé.
- Collecter, stocker, partager ou utiliser de toute autre manière des données personnelles de façon illégale. Ne partagez
  les données sensibles d’autrui, vos propres données sensibles dans un chat non public ou des informations sur des
  condamnations ou des infractions pénales que si la loi le permet.
- Promouvoir, faciliter ou renvoyer vers du contenu, des services ou des activités illégaux.
  {{#aiModeration}}

## Règles définies par le propriétaire du site

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtres de ce chat

{{#profanityFilter}}

- **Filtre de grossièretés :** Ce filtre peut remplacer les grossièretés détectées par un émoji ou bloquer l’intégralité
  du message avant qu’il n’apparaisse dans le chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Filtre de mots personnalisés :** Ce filtre peut remplacer les mots figurant dans la liste personnalisée du site par
  un émoji ou bloquer l’intégralité du message avant qu’il n’apparaisse dans le chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtre de liens externes :** Ce filtre peut afficher les liens externes sous forme de texte brut, les remplacer par
  un émoji ou bloquer l’intégralité du message avant qu’il n’apparaisse dans le chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtre de données personnelles :** Ce filtre peut remplacer les données personnelles détectées par un émoji ou
  bloquer l’intégralité du message avant qu’elles n’apparaissent dans le chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
