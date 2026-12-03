# Chatregeln

Willkommen! Hilf mit, diesen Chat freundlich und respektvoll zu halten, damit alle an der Unterhaltung teilnehmen können.

Nachrichten können von menschlichen Moderatoren, automatischen Filtern oder KI-Tools moderiert und bei einem Verstoß
gegen die Regeln blockiert oder entfernt werden. Personen, die gegen die Regeln verstoßen, kann vorübergehend oder
dauerhaft das Schreiben untersagt werden.

## Allgemeine Regeln: Was nicht erlaubt ist

- Das Posten illegaler, betrügerischer oder verleumderischer Inhalte oder das Teilen von Informationen, von denen du
  weißt, dass sie falsch oder irreführend sind.
- Das Posten von bedrohenden, belästigenden, beleidigenden, hasserfüllten oder diskriminierenden Inhalten.
- Sich als eine andere Person auszugeben oder fälschlich eine Verbindung zur Website, zum Chatdienst, zu einem Moderator
  oder zu einer anderen Person zu behaupten.
- Das Versenden von Spam oder unerwünschter Werbung oder Werbeaktionen, sofern der Websitebetreiber dies nicht
  ausdrücklich erlaubt hat.
- Das Verbreiten von Viren, Schadsoftware oder anderem schädlichem Code oder schädlichen Dateien, absichtlich oder aus
  Fahrlässigkeit.
- Das Stören des Chats oder das Beeinträchtigen des Dienstes, seiner Systeme oder der Nutzung durch andere Personen.
- Das Verletzen der Privatsphäre, Vertraulichkeit, des Urheberrechts oder anderer Rechte einer Person oder das Teilen
  fremder Inhalte ohne die entsprechende Berechtigung.
- Das rechtswidrige Erheben, Speichern, Teilen oder anderweitige Verwenden personenbezogener Daten. Teile sensible Daten
  anderer Personen, deine eigenen sensiblen Daten in einem nicht öffentlichen Chat oder Informationen über strafrechtliche
  Verurteilungen oder Straftaten nur, wenn dies gesetzlich zulässig ist.
- Das Bewerben, Ermöglichen oder Verlinken illegaler Inhalte, Dienste oder Aktivitäten.
  {{#aiModeration}}

## Vom Websitebetreiber festgelegte Regeln

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filter in diesem Chat

{{#profanityFilter}}

- **Beleidigungsfilter:** Dieser Filter kann erkannte Schimpfwörter durch ein Emoji ersetzen oder die gesamte Nachricht
  blockieren, bevor sie im Chat erscheint.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Benutzerdefinierter Wortfilter:** Dieser Filter kann Wörter aus der benutzerdefinierten Liste der Website durch ein
  Emoji ersetzen oder die gesamte Nachricht blockieren, bevor sie im Chat erscheint.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filter für externe Links:** Dieser Filter kann externe Links als reinen Text anzeigen, durch ein Emoji ersetzen oder
  die gesamte Nachricht blockieren, bevor sie im Chat erscheint.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filter für personenbezogene Daten:** Dieser Filter kann erkannte personenbezogene Daten durch ein Emoji ersetzen
  oder die gesamte Nachricht blockieren, bevor sie im Chat erscheint.
  {{/personalDataFilter}}
  {{/hasFilters}}
