# Zasady czatu

Witamy! Pomóż nam utrzymać ten czat w przyjaznej i pełnej szacunku atmosferze, aby każda osoba mogła dołączyć do rozmowy.

Wiadomości mogą być moderowane przez moderatorów, automatyczne filtry lub narzędzia SI. Mogą zostać zablokowane lub
usunięte, jeśli naruszają zasady. Użytkownicy łamiący zasady mogą również zostać czasowo lub trwale pozbawieni
możliwości publikowania.

## Zasady ogólne: czego nie wolno robić

- Publikować treści nielegalnych, oszukańczych lub zniesławiających ani udostępniać informacji, o których wiadomo, że są
  fałszywe lub wprowadzają w błąd.
- Publikować treści zawierające groźby, nękanie, znieważanie, mowę nienawiści lub dyskryminację.
- Podszywać się pod inne osoby lub fałszywie twierdzić, że ma się powiązania z witryną, usługą czatu, moderatorem lub
  kimkolwiek innym.
- Wysyłać spamu ani niechcianych reklam lub promocji, chyba że właściciel witryny wyraźnie na to zezwolił.
- Rozpowszechniać wirusy, złośliwe oprogramowanie lub inny szkodliwy kod bądź pliki, celowo lub przez zaniedbanie.
- Zakłócać działanie czatu lub usługi, jej systemów albo korzystania z niej przez inne osoby.
- Naruszać czyjąś prywatność, poufność, prawa autorskie lub inne prawa, a także udostępniać cudze treści bez
  uprawnienia.
- Gromadzić, przechowywać, udostępniać lub w inny sposób wykorzystywać dane osobowe niezgodnie z prawem. Udostępniaj
  cudze dane wrażliwe, własne dane wrażliwe w czacie niepublicznym albo informacje o wyrokach lub przestępstwach tylko
  wtedy, gdy zezwala na to prawo.
- Promować, ułatwiać dostęp do nielegalnych treści, usług lub działań albo zamieszczać do nich linki.
  {{#aiModeration}}

## Zasady ustalone przez właściciela witryny

{{aiModerationPolicy}}
{{/aiModeration}}
{{#hasFilters}}

## Filtry w tym czacie

{{#profanityFilter}}

- **Filtr wulgaryzmów:** Ten filtr może zastępować wykryte wulgaryzmy emotikoną lub blokować całą wiadomość, zanim pojawi
  się na czacie.
  {{/profanityFilter}}
  {{#customWordFilter}}
- **Niestandardowy filtr słów:** Ten filtr może zastępować słowa z niestandardowej listy witryny emotikoną lub blokować
  całą wiadomość, zanim pojawi się na czacie.
  {{/customWordFilter}}
  {{#externalLinkFilter}}
- **Filtr linków zewnętrznych:** Ten filtr może wyświetlać linki zewnętrzne jako zwykły tekst, zastępować je emotikoną
  albo blokować całą wiadomość, zanim pojawi się na czacie.
  {{/externalLinkFilter}}
  {{#personalDataFilter}}
- **Filtr danych osobowych:** Ten filtr może zastępować wykryte dane osobowe emotikoną lub blokować całą wiadomość, zanim
  pojawi się na czacie.
  {{/personalDataFilter}}
  {{/hasFilters}}
