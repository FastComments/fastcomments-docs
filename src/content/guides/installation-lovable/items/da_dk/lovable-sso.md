Hvis besøgende logger ind på din Lovable-app, lader Secure SSO dem kommentere med deres app-konto. `CommentWidget`-elementet modtager derefter også en `sso`-prop, der indeholder signerede data om brugeren. Formatet er beskrevet i [Secure SSO-dokumentationen](/guide-customizations-and-configuration.html#sso-secure).

Signaturen er en HMAC-SHA256-hash oprettet med din [FastComments API-hemmelighed](https://fastcomments.com/auth/my-account/api-secret). Den skal oprettes i serverkode:

- Nyere Lovable-apps, som bruger TanStack Start, kører serverkode som serverfunktioner i appen.
- Ældre React- og Vite-apps kører serverkode som edge-funktioner.

Læg ikke API-hemmeligheden i en komponent, i anden kode, der kører i browseren, eller i en besked i projekt-chatten. Tilføj den i Lovable under `More` → `Secrets`. Gem den ikke i en variabel, der starter med `VITE_`, fordi Lovable inkluderer disse værdier i browserkoden.

Efter at have tilføjet hemmeligheden med navnet `FASTCOMMENTS_API_SECRET`, beskriv funktionen i projekt-chatten:

[inline-code-attrs-start title = 'Prompt til Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Gennemgå den genererede kode, før du publicerer. API-hemmeligheden bør kun læses i serverkode, og brugeren bør komme fra den server-side session. En funktion, der signerer brugeroplysninger sendt fra browseren, ville give en besøgende mulighed for at kommentere som en anden bruger.