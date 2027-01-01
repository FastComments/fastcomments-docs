Ako se posetioci prijavljuju u vašu Lovable aplikaciju, Secure SSO im omogućava da komentarišu sa svojim nalogom iz aplikacije. Element `CommentWidget` tada takođe dobija `sso` prop koji sadrži potpisane podatke o korisniku. Format je opisan u [Secure SSO dokumentaciji](/guide-customizations-and-configuration.html#sso-secure).

Potpis je HMAC-SHA256 heš kreiran pomoću vašeg [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Mora biti kreiran u server kodu:

- Novije Lovable aplikacije, koje koriste TanStack Start, izvršavaju server kod kao server funkcije u aplikaciji.
- Starije React i Vite aplikacije izvršavaju server kod kao edge funkcije.

Ne stavljajte API secret u komponentu, u bilo koji drugi kod koji se izvršava u pregledaču, ili u poruku u chat projekta. Dodajte ga u Lovable pod `More` → `Secrets`. Ne čuvajte ga u promenljivoj koja počinje sa `VITE_`, jer Lovable uključuje te vrednosti u kod pregledača.

Nakon dodavanja secret-a pod imenom `FASTCOMMENTS_API_SECRET`, opišite funkcionalnost u chat projekta:

[inline-code-attrs-start title = 'Prompt za Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Pregledajte generisani kod pre objavljivanja. API secret treba da se čita samo u server kodu, a korisnik treba da dođe iz server-side sesije. Funkcija koja potpisuje detalje korisnika poslate iz pregledača bi omogućila posetiocu da komentariše kao drugi korisnik.