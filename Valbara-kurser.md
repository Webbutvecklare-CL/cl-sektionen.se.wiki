# Valbara kurser
På sidan för valbara kurser finns en lista med valbara kurser som tidigare studenter har läst eller kurser som KTH har listat som valbara.

## Lägga till kurser eller kommentarer
Alla kurser sparas i en .json fil i `public/content/data/courses.json`. Varje kurs har följande struktur:
```json
{
    "specialization": ["teda"],
    "type": "Matte",
    "id": "DD2350",
    "name": "Algoritmer, datastrukturer och komplexitet",
    "short": "ADK",
    "hp": 9.5,
    "comments": ["Kommentar 1", "Kommentar 2"]
  },
```

Så för att lägga till en ny kurs är det bara att kopiera en tidigare kurs och byta ut alla värden. För att lägga till en kommentar är det bara att länga till en sträng i listan.
För kurser utan kommentarer lägg till en kommentar där det står: `Det finns tyvärr inga kommentarer. Har du läst kursen? Skicka in en kommentar i formuläret nedan.`