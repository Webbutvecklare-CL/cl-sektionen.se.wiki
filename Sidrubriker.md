# Sidrubriker
Varje sida ska ha en kort rubrik/titel.

För att rubriken inte ska ta upp så mycket plats på mobila enheter så ska h1-taggar ha klassen `page-title`.
Ex: `<h1 id="page-title">Valbara kurser</h1>`

På mobila enheter och övriga smala skärmar visas istället namnet på sidan i navigationsfältet istället. Texten som visas kommer från den text som visas för varje sidlänk i navigationsfältet. Listan på alla länkar och sidrubriker finns i listan `MENU_LIST` i filen `components/navbar/Navbar.js`. I den filen kan vi se att under utbildning hittar vi  `{ text: "Valbara kurser", href: "/valbara-kurser" }` vilket innebär att när man navigera till /valbara-kurser på mobila enheter så kommer texten "Valbara kurser" synas.

! Notera att detta inte per automatik innebär att rubriken i h1-taggen och texten för länken är den samma även om de borde vara det.

!! Observera även att detta fungera enbart på sidor som finns listade i navigationsfältet. Detta innebär att sidor som inte är länkade i navigationsfältet ska inte använda klassen `page-title`
