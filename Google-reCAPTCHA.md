I exempelvis kontakt formuläret så är det bra om användaren är validerad för att inte spambotar ska skicka massa meddelanden. Detta kan lösas genom [Google reCAPTCA](https://www.google.com/recaptcha/about/). Genom att sektionen har ett Google Workspace får vi tillgång till Enterprice versionen vilket tillåter exempelvis en automatisk check(dvs ingen kryssruta). 

## Skapa token från användaren
För att använda reCAPTCHA ska följande kod finnas på sidan som ska valideras:
```javascript
<Script
  src={
    "https://www.recaptcha.net/recaptcha/enterprise.js?render=" + 
    process.env.NEXT_PUBLIC_RECAPTCHA_SITE_KEY
  }
/>
```
För att hämta SITE_KEY följ instruktionerna längre ned.

För att validera en request som en användare gör skickar de med en token som hämtas genom att köra följande kod:
```javascript
if (!window.grecaptcha) {
  console.error("Recaptcha kunde inte laddas");
  return;
}

const token = await window.grecaptcha.enterprise?.execute(
  process.env.NEXT_PUBLIC_RECAPTCHA_SITE_KEY,
  {
    action: "contact_form",
  }
);
```

## Validering av token
Token skickas med i användarens förfrågan. Därefter kontrolleras den mot googles system för att utvärdera hur trovärdig användaren är på en skala 0-1 där 1 är trovärdig. Följande kod är tagen från googles exempel, i nästa avsnitt visas var du kan hitta instruktionerna.
```javascript
const client = new RecaptchaEnterpriseServiceClient();

/**
 * Create an assessment to analyze the risk of a UI action. Note that
 * this example does set error boundaries and returns `null` for
 * exceptions.
 *
 * projectID: Google Cloud project ID
 * recaptchaKey: reCAPTCHA key obtained by registering a domain or an app to use the services of reCAPTCHA Enterprise.
 * token: The token obtained from the client on passing the recaptchaKey.
 * recaptchaAction: Action name corresponding to the token.
 */
async function createAssessment(token, action) {
  const projectID = process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID;
  const recaptchaKey = process.env.NEXT_PUBLIC_RECAPTCHA_SITE_KEY;
  const recaptchaAction = action;

  const projectPath = client.projectPath(projectID);

  // Build the assessment request.
  const request = {
    assessment: {
      event: {
        token: token,
        siteKey: recaptchaKey,
      },
    },
    parent: projectPath,
  };

  // client.createAssessment() can return a Promise or take a Callback
  const [response] = await client.createAssessment(request);

  // Check if the token is valid.
  if (!response.tokenProperties.valid) {
    console.log(
      "The CreateAssessment call failed because the token was: " +
        response.tokenProperties.invalidReason
    );

    return null;
  }

  // Check if the expected action was executed.
  // The `action` property is set by user client in the
  // grecaptcha.enterprise.execute() method.
  if (response.tokenProperties.action === recaptchaAction) {
    // Get the risk score and the reason(s).
    // For more information on interpreting the assessment,
    // see: https://cloud.google.com/recaptcha-enterprise/docs/interpret-assessment
    response.riskAnalysis.reasons.forEach((reason) => {
      console.log(reason);
    });
    return response.riskAnalysis.score;
  } else {
    console.log(
      "The action attribute in your reCAPTCHA tag " +
        "does not match the action you are expecting to score"
    );
    return null;
  }
}
```
Värdet från funktionen testats därefter för att se om det är över ett gränsvärde ex 0.7.

## Hämta RECAPTCHA_SITE_KEY
Gå till [Cloud Console API dashboard](https://console.cloud.google.com/apis/dashboard) och sök efter reCAPTCHA efter att tryckt på "reCAPTCHA Enterprise" (inte reCAPTCHA Enterprise API) tryck på "Enable". Därefter tryck på Create Key och följ instruktionerna. Därefter ska det finnas ett id (även kallad Key Id), det är den sökta RECAPTCHA_SITE_KEY.

För att läsa mer dokumentation och instruktioner om implementeringen av frontend och backend tryck på Overview och kolla i menyn till höger.

## Informations ruta
På sidor som är skyddade med reCAPTCHA ska det finnas information om googles användarvilkor och integritetspolicy. Detta brukar vara en lite blå ruta i högra hörnet. Den kan ersättas genom att skriva in följande css: `.grecaptcha-badge { visibility: hidden; }` men istället måste information läggas till någon annanstans synligt, läs mer [här](https://cloud.google.com/recaptcha-enterprise/docs/faq#id_like_to_hide_the_badge_what_is_allowed).