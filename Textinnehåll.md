# Introduktion
Så gott som all text som går att läsa på de olika sidorna är sparade i markdown filer (.md). För varje sida med text finns en mapp i `public/content` med samma namn som sidan ex sidan "vfu" har en mapp `public/content/vfu`. I mappen för varje sida finns sedan 1 eller flera filer med all text som visas (eller kan visas) på sidan. Fördelarna med att göra det på det här sättet är att:
1. Det är lättare och tydligare att skriva eller ändra text än om det hade varit hårdkodat i html.
2. Det går att, på ett enkelt sätt, lägga till formatering på texter som rubriker, fetstil, färg osv.
3. Texterna blir organiserade och man behöver inte leta i olika html eller JavaScript dokument/filer.

För att se hur man gör kolla in [Skapa och redigera markdownfiler (textinnehåll)](https://github.com/Webbutvecklare-CL/cl-sektionen.se/wiki/Skapa-och-redigera-markdownfiler-(textinneh%C3%A5ll))

# Hur fungerar det
Som tidigare nämnt sparas alla filer i `public/content`. För att visa/rendera textinnehåll används komponenten `<MarkdownRender>`. Komponenten har två parametrar; source för filer som laddas in först när komponenten visas eller mdData som används när innehållet redan är inladdat. Innehållet är då vanlig text. (Komponenten kan läsa in vanliga textfiler eller andra typer av filer. Beroende innehållet kommer texten att visas som vanlig text. **Notera** att detta inte ska användas för vanligt text innehåll utan då ska .md-filer *alltid* användas.)

För att läsa in filerna från `public/content` används getStaticProps på den sidan där texten ska visas. Ta kontaktsidan som exempel:
Vi har JavaScript filen i `pages/kontakt.js` och allt textinnehåll i `public/content/kontakt`. I JavaScript-filen hittar vi längst ned följande kod:
```
export async function getStaticProps() {
  let contents = getContentData("kontakt"); // Läser in alla texter från mappen
  return {
    props: {
      contents, // Returnerar alla filer som ett objekt
    },
  };
}
```
Varje filnamn i mappen `public/content/kontakt` blir ett attribut i contents där värdet är själva textinnehållet i "ren" text. Contents ser alltså ut så här:
```
{allman: ""## Allmän kontakt\r\n\r\nFör allmänna...", naringsliv: "...", ovrigt: "...", skyddsombud: "..."}
```

För att komma åt och använda contents i koden för själva sidan gör som här: 
```
export default function Kontakt({ contents }) {
  return (
    <div id="contentbody">
      <h1>Kontakt</h1>
      <div className="contact">
        <MarkdownRender mdData={contents["allman"]} />
        <MarkdownRender mdData={contents["naringsliv"]} />
        <MarkdownRender mdData={contents["skyddsombud"]} />
        <MarkdownRender mdData={contents["ovrigt"]} />
      </div>
    </div>
  );
}
```