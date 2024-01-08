Notiser är ett bra sätt att se till att våra medlemmar får se nyheter och events. Det finns flera bra instruktioner för hur man implementera detta om man googlar efter "FCM web push" eller dy likt. 

En väldigt bra tutorial från Firebase är: [Engage users with Firebase Cloud Messaging](https://www.youtube.com/watch?v=P51dI2y7QHA) (Implementationen är lite annorlunda här men ändå snarlik)

## När används notiser?
Notiser skickas när ett vanligt eller mottagningsinlägg publiceras och om publiceraren valt att skicka en notis. Admin kan även skicka test notiser och inläggs notiser i efterhand från `personalrummet/ntc`. Detta är dock främst för att testa men skulle kunna användas för att skicka en notis ifall någon ville göra det men glömde klicka i det valet när de publicerade.

## Teknik som används
För att skicka notiserna används Firebase Cloud Messaging (FCM), läs mer [här](https://firebase.google.com/docs/cloud-messaging/js/client). Notiserna skickas då genom [Web Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API/Best_Practices), för mer information läs [här](https://web.dev/explore/notifications). Detta API:et gör det möjligt att skicka notiser till webbläsare, vilket är viktigt eftersom appen på mobilen är en PWA, dvs en webbläsare utklädd till en app. Detta har fungerat relativt länge på Android men kom nyligen i [iOS 16.4](https://support.apple.com/sv-se/HT213407#:~:text=Notiser%20f%C3%B6r%20webbappar%20har%20lagts%20till%20p%C3%A5%20hemsk%C3%A4rmen.) till iPhones. För att skicka en notis till en enhet krävs en token som är kopplad till enheten, dessa sparas i Firebase Database (Firestore). När användarens token ska hämtas behövs en nyckel som hämtas från firebase kallad VAPID-key, som hittas under Project Settings > Cloud Messaging > Web Push certificates.

## Hur prenumerera användaren på notiser?
Användaren kan prenumerera på notiser genom att klicka på klockan (`NotificationBell` i /components) som vissas för användaren som inte stängt av den och har möjligheten att få notiser. Krav för att kunna prenumerera på notiser:
* Modern webbläsare på datorn (PC och Mac)
* Modern webbläsare på Android
* Lagt till webbplatsen på startskärmen på en iPhone

När användaren vill prenumerera på notiser måste den först tillåta notiser från webbplatsen. Förfrågan skickas från webbplatsen efter användaren tryckt på en knapp och därefter kommer det upp en ruta där användaren får acceptera eller neka notiser. Om användaren tillåter notiser hämtas en FCM token som används för att identifiera enheten. I Firestore finns en collection "fcmTokens" och ett dokument "all" som har ett nyckel-värde-par för varje token där nyckeln är användarens token och värdet är användarens inställningar. Exempel på hur all dokumentet all ser ut:
```javascript
"dQCV-AFGSHU3PCIipVPtT": {
  enabled: true,
  lastUpdated: 2023-12-14T08:34:23.246Z,
  showBell: false,
  token: "dQCV-AFGSHU3PCIipVPtT",
  types: {
    event: true,
    information: false,
    mottagning: true
  }
}
```

Anledning till varför alla tokens sparas i ett dokument är för att minska antalet reads som behöver göras när notiser skickas, med denna strukturen görs bara en read per notis. Begränsningen är istället hur mycket data som får lagras i ett dokument, vilket är [1 MiB per dokument](https://firebase.google.com/docs/firestore/quotas#:~:text=6%20KiB-,Maximum%20size%20for%20a%20document,-1%20MiB%20(1%2C048%2C576) som i sin tur innebär att 3000 tokens med inställningar kan sparas.

För att följa FCM's [Best practices](https://firebase.google.com/docs/cloud-messaging/manage-tokens) och för att se till att användare som vill ha notiser får det gör automatiska uppdateringar av användarens token. Varje gång användaren går in på sidan görs en check ifall den har accepterat notiser men inte har några inställningar sparade i [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) eller det har gått 30 dagar sedan en uppdatering gjordes. Om det inte finns några inställningar sparade eller det gått mer än 30 dagar så hämtas enhetens token och om ny så uppdateras den annars uppdateras bara datumet för senaste uppdateringen. Därefter sparas även token och inställningarna i localStorage.

För att användare inte ska slippa få notiser från senare mottagningar tas prenumerationer på mottagningsenheter bort efter första oktober. Detta görs enbart via klienten och skulle behöva göras även på servern för att säkerställa att inga obehöriga få notiserna.

## Hur skickas notiserna?
När ett inlägg publiceras skickas en förfrågan till serverns api som finns `pages/api/notifications.js`. Där kollar den om användaren är inloggad och om den exempelvis har tillåtelse att skicka anpassade notiser. Om det är en inläggs notis så hämtas data från inlägget som är sparat i Firebase, det går alltså inte ändra hur en inläggs notis ser ut från klienten. Därefter skickas notisen med hjälp av FCM.

Det finns lite olika sätt att skicka notiser på via FCM men här ändvänds `sendEachForMulticast`-metoden. Den tar in två attribut: meddelandet och om det är dry run. Dry run innebär att en notis inte skickas men att responsen är den samma som om det skulle skickats, det går alltså se hur många som skulle få notisen. I meddelandet som är ett JavaScript objekt finns följande attribut:
```javascript
{
  tokens: ["Lista med alla tokens som ska få notisen"]
  topic: "Vilken typ av notis, ex custom eller post. Troligtvis inte nödvändig",
  ...payload, // Se nedan
  fcmOptions: { analyticsLabel: "custom" }, // För analys men oklart vad man hittar detta, länk med mer info finns nedan
}
```
Följaktligen har payload följande struktur:
```javascript
{
  data: {
    title: "Rubriken på notisen",
    body: "Kan vara längre text som syns om man förstora notisen",
    image: "Specificeras om det finns en bild som ska visas under texten",
    icon: "Stora ikonen som visas bredvid notisen", // (På vissa enheter visas även en mindre ikon kallad badge, se nedan)
    link: "Länk om ett tryck på notisen ska leda någonstans",
  },
}
```

Här kan du läsa mer om hur strukturen ska se ut: [MulticastMessage interface](https://firebase.google.com/docs/reference/admin/node/firebase-admin.messaging.multicastmessage.md#multicastmessage_interface). Mer information om analytics label finns här: [Understanding message delivery](https://firebase.google.com/docs/cloud-messaging/understand-delivery?platform=web).

### Hantera onåbara enheter
Efter att notiserna skickats returnerar `sendEachForMulticast` en [respons](https://firebase.google.com/docs/reference/admin/node/firebase-admin.messaging.batchresponse.md#batchresponse_interface) där det finns en lista med varje tokens respons. Om det inte gick att skicka en notis till en token tas den bort från listan med alla prenumeranter. Detta gör att det inte sparas tokens som inte är aktiva längre. Där efter skickas en respons tillbaka till klienten om att notisen skickats eller ej.

## Hur visas notisen?
Notiserna visas genom [Notification API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API). Det finns två olika sätt att visa notiserna på, det ena är i bakgrunden när användaren inte är inne i webbplatsen och det andra i förgrunden när den är inne på webbplatsen (I denna implementationen ser de likadana ut men ett alternativ skulle vara att exempelvis visa en [toast](https://web.dev/articles/building/a-toast-component) om användaren är inne på sidan). Förgrunds notiser visas genom att sätta en `messageListener` i "_app.js". Bakgrundsnotiser visas genom att använda en [service worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) som lyssnar efter notiser.

I båda fallen är det data angiven i payload (se ovan) som används, utöver det sätts även en [badge](https://developer.mozilla.org/en-US/docs/Web/API/Notification/badge) som är en lite ikon som visas navigationsfältet.

