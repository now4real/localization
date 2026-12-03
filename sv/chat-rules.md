# Chattregler

Välkommen! Hjälp till att hålla chatten vänlig och respektfull så att alla kan delta i samtalet.

Meddelanden kan modereras av moderatorer, automatiska filter eller AI-verktyg och kan blockeras eller tas bort om de
bryter mot reglerna. Användare som bryter mot reglerna kan också hindras från att publicera, tillfälligt eller tills
vidare.

## Allmänna regler: vad som inte är tillåtet

- Att publicera olagligt, bedrägligt eller förtalande innehåll, eller dela information som du vet är falsk eller
  vilseledande.
- Att publicera hotfullt, trakasserande, kränkande, hatiskt eller diskriminerande innehåll.
- Att utge sig för att vara någon annan eller falskeligen påstå att du har en koppling till webbplatsen, chattjänsten,
  en moderator eller någon annan.
- Att skicka skräppost eller oönskad reklam eller marknadsföring, om inte webbplatsens ägare uttryckligen har tillåtit det.
- Att sprida virus, skadlig programvara eller annan skadlig kod eller skadliga filer, avsiktligt eller av
  oaktsamhet.
- Att störa chatten eller tjänsten, dess system eller någon annans användning av den.
- Att kränka någons integritet, sekretess, upphovsrätt eller andra rättigheter, eller dela någon annans innehåll utan
  rätt att göra det.
- Att samla in, lagra, dela eller på annat sätt använda personuppgifter olagligt. Dela endast någon annans känsliga
  uppgifter, dina egna känsliga uppgifter i en chatt som inte är offentlig eller information om fällande domar eller
  brott om lagen tillåter det.
- Att främja, underlätta eller länka till olagligt innehåll, olagliga tjänster eller aktiviteter.
  {{#aiModeration}}

## Regler som fastställts av webbplatsens ägare

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filter i den här chatten

{{#profanityFilter}}

- **Svordomsfilter:** Det här filtret kan ersätta upptäckta svordomar med en emoji eller blockera hela meddelandet innan
  det visas i chatten.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Anpassat ordfilter:** Det här filtret kan ersätta ord på webbplatsens anpassade lista med en emoji eller blockera
  hela meddelandet innan det visas i chatten.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filter för externa länkar:** Det här filtret kan visa externa länkar som vanlig text, ersätta dem med en emoji eller
  blockera hela meddelandet innan det visas i chatten.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Personuppgiftsfilter:** Det här filtret kan ersätta upptäckta personuppgifter med en emoji eller blockera hela
  meddelandet innan det visas i chatten.
  {{/personalDataFilter}}
  {{/hasFilters}}
