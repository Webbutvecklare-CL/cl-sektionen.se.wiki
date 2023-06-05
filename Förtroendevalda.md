## Nämnd- och postbeskrivningar
Under varje nämnd finns en beskrivning för varje nämnd. Varje nämnd har en egen .md fil i mappen `public/content/fortroendevalda`.

## Mandatperiod
Sparas i en lista hårdkodad i `components/CommitteeInfo.js`.

## Kontaktinformation
Kontaktinformation till alla förtroendevalda finns i en csv-fil i `public/content/data/`. Denna fil kommer från ett [Google Spreadsheet](https://docs.google.com/spreadsheets/d/15vKkR2bmo36amKvxoGEwhiALw0sj1ZSPUCXxzYvMDh0/edit?usp=sharing)(behörighet behövs) som Webbunderhållare uppdaterar. Om något är fel går det att direkt ändra det i csv-filen men för att säkerställa att det ändras för framtida uppdateringar är det bra att kontakta Webbunderhållare.
### Uppdatera förtroendevalda
1. Gå in på spredsheetet och tryck på `Arkiv` längst upp till vänster därefter `Ladda ner` och slutligen `Kommaavgränsande värden (.csv)`.
2. Kopiera hela innehållet i den nedladdade filen (`ctrl+a` följt av `ctrl+c`).
3. Leta upp den gamla filen här i GitHub, eller tryck [här](https://github.com/Webbutvecklare-CL/cl-sektionen.se/blob/main/public/content/data/fortroendevalda.csv).
4. Tryck på pennan för att redigera filen och ersätt det gamla innehållet (`ctrl+a` följt av `ctrl+v`) med det du tidigare kopierade i steg 2.

Det går lika bra att ändra filen lokalt på din dator och sedan göra en commit men glöm inte att ändra filnamnet.
