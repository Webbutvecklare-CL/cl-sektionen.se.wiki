# Google Cloud och Firebase
Firebase är vår databas där alla användare, inlägg och bilder till TV och inlägg sparas. Google Cloud Platform är en samling av olika molntjänster såsom olika former av databaser, AI-tjänster och mycket mer. Firebase är i sin tur ett produktpaket som Google skapat för att göra det mer användarvänligt att använda tjänsterna från Google Cloud.

## Firebase
I Firebase används Storage (Bilder), Firestore (Inlägg och användardata), Authentication och Analytics.

### Hämta service account
För att kunna använda Firebase på server sidan behöver servern autentisera sig genom ett service account. Service account är en json-fil med en privat nyckel och lite annan information.
För att hämta filen följ dessa steg:
1. Gå in i Firebase projektet
2. Gå in i Project Settings
3. Tryck på Service Account
4. Generate new private key

För att använda denna ska den kopieras in i .env filen till nyckeln `NEXT_PUBLIC_FIREBASE_SERVICE_ACCOUNT`. Tänk på att göra om json filen till en sträng.

### Begräsningar
Gratisversionen av Firebase erbjuder generösa gränser för mängd förfrågningar och data som får göras och lagras, [gränser för Firestore](https://firebase.google.com/docs/firestore/quotas). Tänk på att försöka minimera mängden förfrågningar som görs när sidan genereras, laddas eller revalidatear. När dokument hämtas räknas varje dokument som en read. Ibland kan det därför vara bättre att lagra all data i ett dokument, som exempelvis [fcmTokens](https://github.com/Webbutvecklare-CL/cl-sektionen.se/wiki/Notiser#hur-prenumerera-anv%C3%A4ndaren-p%C3%A5-notiser).

## Google Cloud Console
Ibland behöver man ändra inställningar för vissa tjänster, aktivera API:er m.m. Detta gör man i [Google Cloud Console](https://console.cloud.google.com/). Viktigt är att ha koll på vilket projekt man arbetar i. Sektionen har två projekt "cl-sektionen" och "cl-sektionen-test". Den andra används för att testa funktioner innan de publiceras på den "vanliga" webbplatsen.

### Tillåt CORS för bilder lagrade i Storage
Om klienten försöker hämta en bild som är lagrad i Firebase Storage blir det ett CORS-error. För att lösa detta behöver man tillåta CORS (cross origin resource sharing) i Google Cloud. Detta gör man enligt följande:
1. Gå in på [Google Cloud Console](https://console.cloud.google.com/) och välj rätt projekt.
2. Sök efter `Cloud Shell Editor` och låt det ladda in. Du kan även testa denna länk: https://console.cloud.google.com/cloudshelleditor?cloudshell=true  Du borde fått upp ett fönster där du kan skapa och ändra filer.
3. Skapa en json fil, ex `cors.json`, direkt under ditt konto.
4. I filen kopiera in följande och byt ut domänerna vid behov:
```json
[
    {
      "origin": ["https://www.cl-sektionen.se", "https://cl-sektionen.se"],
      "method": ["GET"],
      "maxAgeSeconds": 3600
    }
]
```
5. Öppna terminalen genom att trycka på `Open terminal` eller liknande uppe till höger.
6. Kopiera in och kör följande kommando: `gsutil cors set cors.json gs://ditt-projekt.appspot.com`

Läs mer [här](https://groups.google.com/g/firebase-talk/c/oSPWMS7MSNA/m/RnvU6aqtFwAJ)

### Aktivera Google Sheet (eller annat) API
För att kunna hämta data från google spread sheets som görs för förtroendealda-sidan behöver man aktivera Google Sheet API. Följ dessa steg:
1. Gå in på [Google Cloud Console](https://console.cloud.google.com/) och tryck på API & Services eller följ denna länken: https://console.cloud.google.com/apis/dashboard.
2. Tryck på `+ ENABLE APIS AND SERVICES`
3. Sök upp det API:et du vill aktivera ex: Sheets och tryck in på det.
4. Tryck på `Enable` eller motsvarande.

Du kanske även behöver hämta en service account fil.

### Hämta service account
För att kunna använda Googles API:er behöver servern kunna autentisera sig det gör den via ett Service Account. För att hämta uppgifterna gör följande:
1. Gå in på och välj `credentials` eller följ denna länken: https://console.cloud.google.com/apis/credentials
2. Välj det Service Account som är heter: "App Engine default service account"
3. Tryck på `Keys`
4. Tryck på `Add key` sen `Generate new key` och välj JSON som typ.
5. En fil borde laddats ner med alla secrets.

När du har filen kan du kopiera in värdena i .env filen enligt README mallen.

Tänk på att denna filen eller innehållet är mycket känsligt och ger full tillgång till Google Cloud Projektet.
