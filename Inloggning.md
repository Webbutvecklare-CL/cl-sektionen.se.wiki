För att förtroendevalda ska kunna lägga upp inlägg osv kan de logga in med deras google konto.

## Aktivera authentication
Gå in i Firebase console > Build > Authentication > Get started. Därefter välj en lämplig auth provider ex google och tryck på enable.

### Hur sparas användarna
I Firestore finns en collection "users" där finns ett dokument för varje användare med användarens unika google id (UID) som id för dokumentet med följande struktur:
```javascript
{
  committee: "naringslivsnamnden",
  displayName: "Claes Clarsson",
  email: "webbunderhallare@cl-sektionen.se",
  permission: "admin"
}
```

## Personalrummet
För att användaren smidigt ska kunna navigera mellan olika sidor i personalrummet och fortsätta vara inloggad används en context provider kallad AuthContext. När en användare går in på en personalrumssida försöker auth context att automatiskt logga in användaren och hämtar användardata från Firestore med användarens UID.

Om användaren är inne i `/personalrummet` och inte är inloggad visas en knapp för att logga in. Då poppar ett fönster upp där användaren får logga in med sitt google konto. Den behöver godkänna åtkomst till kalendern för att det senare ska gå att lägga till event i sektionskalendern. Om användaren inte är inlagd i Firestore skapas ett nytt dokument med där committee och permission fälten är tomma. Därefter behöver någon admins lägga till dessa fälten manuellt i Firestore.