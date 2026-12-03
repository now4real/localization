# Regole della chat

Ti diamo il benvenuto! Aiutaci a mantenere questa chat cordiale e rispettosa, così che tutte le persone possano
partecipare alla conversazione.

I messaggi possono essere moderati da moderatori, filtri automatici o strumenti di IA e possono essere bloccati o
rimossi se violano le regole. Agli utenti che violano le regole può anche essere impedito di pubblicare messaggi, in via
temporanea o indefinita.

## Regole generali: cosa non è consentito

- Pubblicare contenuti illegali, fraudolenti o diffamatori, oppure condividere informazioni che sai essere false o
  fuorvianti.
- Pubblicare contenuti minacciosi, molesti, offensivi, d’odio o discriminatori.
- Fingere di essere qualcun altro o dichiarare falsamente di avere un legame con il sito, il servizio di chat, un
  moderatore o qualsiasi altra persona.
- Inviare spam, pubblicità o promozioni indesiderate, a meno che il proprietario del sito non lo abbia esplicitamente
  consentito.
- Diffondere virus, malware o altro codice o altri file dannosi, intenzionalmente o per negligenza.
- Disturbare la chat o interferire con il servizio, i suoi sistemi o l’uso da parte di altre persone.
- Violare la privacy, la riservatezza, il diritto d’autore o altri diritti di qualcuno, oppure condividere contenuti
  altrui senza averne il diritto.
- Raccogliere, archiviare, condividere o utilizzare in altro modo i dati personali illegalmente. Condividi dati
  sensibili di altre persone, i tuoi dati sensibili in una chat non pubblica o informazioni su condanne o reati penali
  solo se la legge lo consente.
- Promuovere, agevolare o pubblicare collegamenti a contenuti, servizi o attività illegali.
  {{#aiModeration}}

## Regole stabilite dal proprietario del sito

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtri in questa chat

{{#profanityFilter}}

- **Filtro delle parolacce:** Questo filtro può sostituire le parolacce rilevate con un’emoji o bloccare l’intero
  messaggio prima che appaia nella chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Filtro delle parole personalizzato:** Questo filtro può sostituire le parole dell’elenco personalizzato del sito con
  un’emoji o bloccare l’intero messaggio prima che appaia nella chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtro dei link esterni:** Questo filtro può mostrare i link esterni come testo semplice, sostituirli con un’emoji o
  bloccare l’intero messaggio prima che appaia nella chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtro dei dati personali:** Questo filtro può sostituire i dati personali rilevati con un’emoji o bloccare l’intero
  messaggio prima che appaia nella chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
