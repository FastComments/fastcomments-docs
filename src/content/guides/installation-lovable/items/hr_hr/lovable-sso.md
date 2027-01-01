Ako se posjetitelji prijavljuju u vašu Lovable aplikaciju, Secure SSO im omogućuje komentiranje s računom aplikacije. Element `CommentWidget` tada također prima `sso` prop koji sadrži potpisane podatke o korisniku. Format je opisan u [Secure SSO dokumentaciji](/guide-customizations-and-configuration.html#sso-secure).

Potpis je HMAC-SHA256 hash stvoren s vašim [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Mora se stvoriti u server kodu:

- Novije Lovable aplikacije, koje koriste TanStack Start, izvršavaju server kod kao server funkcije u aplikaciji.
- Starije React i Vite aplikacije izvršavaju server kod kao edge funkcije.

Ne stavljajte API secret u komponentu, u bilo koji drugi kod koji se izvršava u pregledniku, niti u poruku u chat projekta. Dodajte ga u Lovable pod `More` → `Secrets`. Ne pohranjujte ga u varijablu koja počinje s `VITE_`, jer Lovable te vrijednosti uključuje u kod preglednika.

Nakon dodavanja secret-a pod nazivom `FASTCOMMENTS_API_SECRET`, opišite značajku u chat projekta:

[inline-code-attrs-start title = 'Prompt za Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Pregledajte generirani kod prije objave. API secret treba čitati samo u server kodu, a korisnik treba doći iz server-side sesije. Funkcija koja potpisuje korisničke podatke poslane iz preglednika omogućila bi posjetitelju komentiranje kao drugi korisnik.