Sidan är uppdelad i två avsnitt/sektioner: hedersmedlemmar och hedersorden.

# Hedersmedlemmar
Varje medlem representeras med ett "kort" med bild, namn och år. När användaren trycker på en medlem dyker motiveringen upp under. Kortet är en React komponent `Hedersmedlem` i samma fil som sidan `pages/hedersutmarkelser.js`. Komponenten tar in ett namnId och år som parametrar. NamnId ska ska vara på formatet Förnamn_Efternamn. 

## Lägga till en medlem
För att lägga till en hedersmedlem ska du följa nedanstående steg:
1. Ladda upp en bild på medlemmen i mappen `public/media/img/hedersmedlemmar`. Bilden ska vara 200x200 i webp-format och namnet ska vara `Förnamn_Eternamn`.
2. Lägg till en text i markdown-format i mappen `public/content/hedersutmarkelser`. Filen ska ha samma namn som bilden, dvs `Förnamn_Eternamn`.
3. Gå in i filen `pages/hedersutmarkelser.js`.
4. Inuti elementet `<div id="hedersmedlemmar-shelf">` kopiera in följande element `<Hedersmedlem nameId={"Förnamn_Eternamn"} year={20XX} />`
5. Gör en commit och gör en pull request till main.

# Hedersorden
Listan på hedersorden sparas i filen `public/content/data/hedersorden.md`. Listan är uppdelad i graderna platina, guld och silver. Under varje grad är det sedan uppdelat efter varje år. Denna filen läses in i getStaticProps och görs om till ett object med strukturen:
```
{
  Platina: 
    {2019: [namn...], 2020: [namn...]}, 
  Guld: {...},
  Silver: {...}
}
```
Varje år i respektive grad visas i en komponent `<NameList>`.

## Lägg till medlemmar i hedersorden
1. Öppna filen `public/content/data/hedersorden.md`
2. Lägg till ett år under varje grad.
3. Lägg in alla namn under respektive år.