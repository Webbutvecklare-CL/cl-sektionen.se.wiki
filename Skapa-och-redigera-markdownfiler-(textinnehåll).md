# Introduktion och varför
Om du ska lägga till eller ändra text på webbplatsen ska du leta upp eller skapa en mapp i `public/content` som heter detsamma som sidan där du vill att texten ska synas. Om du göra detta i GitHub klickar du sedan på pennan eller `Add file`. Där efter är det bara att skriva din text och sedan spara, filen ska sluta på .md.  
Om du lagt till en ny fil behöver du även lägga in den i koden för sidan. För att rendera textinnehållet använder du `<MarkdownRender>`-komponenten.

Vanlig plan text är rätt tråkigt så därför är det bra om du lägger in rubriker och underrubriker. Detta kan du göra medhjälp av ett språk som kallas markdown. Kolla på den här [lathunden](https://www.markdownguide.org/cheat-sheet/) för att se hur du gör för att skapa olika format osv. Längst ner hittar du ett exempel. Om du vill kolla hur det kommer se ut kan du gå in på https://markdownlivepreview.com/ (vissa formateringar har andra färger eller tjocklekar).

Tip (1): För att göra en ny rad utan mellan rum gör du två blanksteg på föregående rad.
Tip (2): Det går att skriva in vanlig html kod också, kanske inte alltid fungerar friktionsfritt dock.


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