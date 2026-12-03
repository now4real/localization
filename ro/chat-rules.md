# Regulile chatului

Bun venit! Ajută-ne să păstrăm acest chat prietenos și respectuos, astfel încât oricine să poată participa la conversație.

Mesajele pot fi moderate de moderatori, filtre automate sau instrumente cu IA și pot fi blocate sau șterse dacă
încalcă regulile. Utilizatorilor care încalcă regulile li se poate interzice temporar sau pe termen nelimitat să
publice mesaje.

## Reguli generale: ce nu este permis

- Publicarea de conținut ilegal, fraudulos sau defăimător ori distribuirea unor informații pe care le știi ca fiind false
  sau înșelătoare.
- Publicarea de conținut amenințător, hărțuitor, abuziv, instigator la ură sau discriminatoriu.
- Pretinderea că ești altcineva sau afirmarea falsă a unei legături cu site-ul, serviciul de chat, un moderator sau orice
  altă persoană.
- Trimiterea de spam, reclame sau promoții nesolicitate, cu excepția cazului în care proprietarul site-ului a permis
  acest lucru în mod explicit.
- Răspândirea de viruși, programe malware ori alt cod sau fișiere dăunătoare, intenționat sau din neglijență.
- Perturbarea chatului ori interferarea cu serviciul, sistemele sale sau utilizarea acestuia de către alte persoane.
- Încălcarea confidențialității, a drepturilor de autor ori a altor drepturi ale unei persoane, sau distribuirea
  conținutului altei persoane fără a avea dreptul de a face acest lucru.
- Colectarea, stocarea, distribuirea sau utilizarea în alt mod a datelor cu caracter personal în mod ilegal. Distribuie
  datele sensibile ale altor persoane, propriile date sensibile într-un chat care nu este public ori informații despre
  condamnări sau infracțiuni penale numai dacă legea permite acest lucru.
- Promovarea, facilitarea sau inserarea de linkuri către conținut, servicii ori activități ilegale.
  {{#aiModeration}}

## Reguli stabilite de proprietarul site-ului

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtre în acest chat

{{#profanityFilter}}

- **Filtru pentru limbaj vulgar:** Acest filtru poate înlocui cuvintele vulgare detectate cu un emoji sau poate bloca
  întregul mesaj înainte ca acesta să apară în chat.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Filtru pentru cuvinte personalizate:** Acest filtru poate înlocui cuvintele din lista personalizată a site-ului cu
  un emoji sau poate bloca întregul mesaj înainte ca acesta să apară în chat.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtru pentru linkuri externe:** Acest filtru poate afișa linkurile externe ca text simplu, le poate înlocui cu un
  emoji sau poate bloca întregul mesaj înainte ca acesta să apară în chat.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtru pentru date cu caracter personal:** Acest filtru poate înlocui datele cu caracter personal detectate cu un
  emoji sau poate bloca întregul mesaj înainte ca acesta să apară în chat.
  {{/personalDataFilter}}
  {{/hasFilters}}
