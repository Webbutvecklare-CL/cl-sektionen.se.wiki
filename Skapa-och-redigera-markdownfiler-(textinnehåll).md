# Introduktion och tips
Vanlig plan text är rätt tråkigt så därför är det bra om du lägger in rubriker och underrubriker. Detta kan du göra med hjälp av ett språk som kallas markdown. Kolla på den här [lathunden](https://www.markdownguide.org/cheat-sheet/) för att se hur du gör för att skapa olika format osv. Längst ner hittar du ett exempel. Om du vill kolla hur det kommer se ut kan du gå in på https://markdownlivepreview.com/ (vissa formateringar har andra färger eller tjocklekar).

Tip (1): För att göra en ny rad utan mellan rum gör du två blanksteg på föregående rad.  
Tip (2): Det går att skriva in vanlig html kod också, kanske inte alltid fungerar friktionsfritt dock.

# Ändra text
Säg att du vill ändra [övrigt-texten på kontaktsidan](https://www.cl-sektionen.se/kontakt#:~:text=cl%2Dsektionen.se-,%C3%96vrigt,-F%C3%B6r%20kontaktuppgifter%20till).
1. Leta upp `public/content/kontakt`. Finns [här](https://github.com/Webbutvecklare-CL/cl-sektionen.se/tree/dev/public/content).
2. Öppna filen ovrigt.md. 
3. Ändra den texten du vill ändra på. (Är du i GitHub trycker du på pennan först)
4. Spara och skicka commit eller pull request till dev-branchen.
5. Merga dev med main eller be webbansvariga att göra det.

# Lägg till ny text
1. Leta upp mappen `public/content`. Finns [här](https://github.com/Webbutvecklare-CL/cl-sektionen.se/tree/dev/public/content).
2. Gå in i (eller skapa en) mappen för sidan där du vill att texten ska finnas. Namnet på mappen ska vara detsamma som för sidan.
3. Skapa en fil i markdown-format (sluta på .md). På GitHub använder du eller `Add file`. Namnet ska vara utan åäö och kan lämpligtvis vara samma som första rubriken eller liknande.
4. I filen för sidan, ex `pages/kontakt`, skriver du in följande längst ned(om det inte redan finns):
```
export async function getStaticProps() {
  let contents = getContentData("kontakt"); // Läser in alla texter från mappen
  return {
    props: {
      contents,
    },
  };
}
```
5. Längst upp i filen för sidan skriver du:
´´´
import MarkdownRender from "../components/MarkdownRender";
import { getContentData } from "../utils/contents";
´´´
Ligger sidan i en mapp kan du behöva ändra filvägen.
6. I koden lägger du sedan till: 
```<MarkdownRender mdData={contents["namnet från punkt 3"]} />```
där du vill att texten ska visas. Tips: kolla [här](https://github.com/Webbutvecklare-CL/cl-sektionen.se/wiki/_new#hur-fungerar-det) hur det fungerar.

7. Spara och skicka commit eller pull request till dev-branchen.
8. Merga dev med main eller be webbansvariga att göra det.

# Exempel på markdown
```
# Rubrik 1
## Rubrik 2

Vanlig text skriv utan några krumelurer eller annat konstigt. Här är en lista:
- Listan börjar med ett -
  - Indenteringar görs med dubbla mellanslag innan
  1. De kan även vara numrerade
  2. :)
- Slut på lista

## Andra användbara knep
**Fetstil skrivs med dubbla stjärnor runt om det som ska vara fett**
*Understruket*
_*Fett och snett*_
[Länk](example.com)
```

# Rubrik 1
## Rubrik 2

Vanlig text skriv utan några krumelurer eller annat konstigt. Här är en lista:
- Listan börjar med ett -
  - Indenteringar görs med dubbla mellanslag innan
  1. De kan även vara numrerade
  2. :)
- Slut på lista

## Andra användbara knep
**Fetstil skrivs med dubbla stjärnor runt om det som ska vara fett**
*Understruket*
_*Fett och snett*_
[Länk](example.com)