Als bezoekers inloggen op je Lovable-app, laten ze met Secure SSO commentaar geven met hun app-account. Het `CommentWidget` element ontvangt dan ook een `sso` prop die ondertekende gegevens over de gebruiker bevat. Het formaat wordt beschreven in de [Secure SSO documentatie](/guide-customizations-and-configuration.html#sso-secure).

De handtekening is een HMAC-SHA256 hash die wordt aangemaakt met je [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Deze moet worden aangemaakt in servercode:

- Nieuwere Lovable-apps, die TanStack Start gebruiken, draaien servercode als serverfuncties in de app.
- Oudere React- en Vite-apps draaien servercode als edge functions.

Plaats het API secret niet in een component, in andere code die in de browser draait, of in een bericht in de projectchat. Voeg het toe in Lovable onder `More` → `Secrets`. Sla het niet op in een variabele die begint met `VITE_`, omdat Lovable deze waarden in de browsercode opneemt.

Na het toevoegen van het secret met de naam `FASTCOMMENTS_API_SECRET`, beschrijf je de functie in de projectchat:

[inline-code-attrs-start title = 'Prompt voor Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Controleer de gegenereerde code voordat je publiceert. Het API secret mag alleen in servercode worden gelezen, en de gebruiker moet afkomstig zijn van de server-side sessie. Een functie die gebruikersgegevens ondertekent die door de browser worden verzonden, zou een bezoeker in staat stellen als een andere gebruiker commentaar te geven.