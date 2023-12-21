# När används notiser?
Notiser skickas när ett vanligt eller mottagningsinlägg publiceras och om publiceraren valt att skicka en notis. Admin kan även skicka test notiser och inläggs notiser i efterhand från `personalrummet/ntc`. Detta är dock främst för att testa men skulle kunna användas för att skicka en notis ifall någon ville göra det men glömde klicka i det valet när de publicerade.

# Hur fungerar det?
När ett inlägg publiceras skickas en förfrågan till serverns api som finns `pages/api/notifications.js`. Där kollar den om användaren är inloggad och om den exempelvis har tillåtelse att skicka anpassade notiser. Om det är en inläggs notis så hämtas data från inlägget som är sparat i Firebase, det går alltså inte ändra hur en inläggs notis ser ut från klienten. Därefter skickas notisen med hjälp av Firebase Cloud Messaging (FCM), läs mer [här](https://firebase.google.com/docs/cloud-messaging/js/client).

### Hur skickas notisen?
Det finns lite olika sätt att skicka notiser på via FCM men här ändvänds `sendEachForMulticast`-metoden. Den tar in två attribut: meddelandet och om det är dry run. Dry run innebär att en notis inte skickas men att responsen är den samma som om det skulle skickats, det går alltså se hur många som skulle få notisen. I meddelandet som är ett JavaScript objekt finns följande attribut:
```javascript
{
  topic: "custom",
  ...payload,
  fcmOptions: { analyticsLabel: "custom" },
}
```