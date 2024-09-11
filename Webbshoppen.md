## Info
På den här sidan kan Försäljningsansvarig visa upp sina grejer på ett enkelt sätt. Listan på varor ligger i filen `constants/shoppingData.js`, och bilderna i mappen `public/media/shopping`.

## Ändra varor
1. Gå till `constants/shoppingData.js`
2. Lägg till en produkt på formatet nedan
`
{
    id: "unikt id för produkten, inga mellanslag eller konstiga tecken",
    name: "Titeln på varan, håll det ganska kort",
    price: "priset på varan",
    description: "En enklare beskrivning, kan vara en lagom lång mening",
},
`
3. Lägg till en bild på produkten i mappen `public/media/shopping`. Viktigt är att filen har ändelsen `.webp` och har samma namn som produktens id. Läs mer om `.webp` på [WEBP-formatet](https://github.com/Webbutvecklare-CL/cl-sektionen.se/wiki/WEBP-formatet).
4. Skicka in ändringarna

