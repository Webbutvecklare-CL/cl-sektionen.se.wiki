## Varför?

WEBP är ett modernare format på bilder, som ger oss en bättre upplevelse för både programmerare och användare. I snitt är en okomprimerad WEBP-bild 25% mindre än motsvarande PNG, vilket ger oss mer utrymme till roliga saker, och gör att sidan laddar snabbare. Alla datorer, mobiler och webbläsare ska kunna läsa in, spara och visa WEBP-bilder.

## Hur skapar man en WEBP?

Det finns flera sidor och sätt att konvertera en bild till WEBP. Enklast är sidan [cloudconvert](https://cloudconvert.com/webp-converter). Nackdel är att det är online, och potentiellt har gränser på filstorlek och antal filer per dag. 

Ett alternativ som är svårare men bäst, är Googles terminalverktyg för WEBP. Installera först [libwebp](https://developers.google.com/speed/webp/docs/precompiled), och följ sedan [instruktionerna här](https://web.dev/articles/codelab-serve-images-webp). Kommandot blir sedan följande:
* `cwebp -q 50 images/flower1.jpg -o images/flower1.webp`
* sökväg till cwebp, kvalitetsnivå uttryckt i procent, sökväg till ursprungliga filen, sökväg till output-filen

