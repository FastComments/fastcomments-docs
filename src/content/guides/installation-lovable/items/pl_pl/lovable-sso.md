Jeśli odwiedzający logują się do Twojej aplikacji Lovable, Secure SSO pozwala im komentować przy użyciu konta z aplikacji. Element `CommentWidget` otrzymuje wtedy również prop `sso`, który zawiera podpisane dane o użytkowniku. Format jest opisany w [dokumentacji Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Podpis to hash HMAC-SHA256 utworzony przy użyciu Twojego [sekretnego klucza API FastComments](https://fastcomments.com/auth/my-account/api-secret). Musi być utworzony w kodzie serwerowym:

- Nowsze aplikacje Lovable, które używają TanStack Start, uruchamiają kod serwerowy jako funkcje serwerowe w aplikacji.
- Starsze aplikacje React i Vite uruchamiają kod serwerowy jako funkcje edge.

Nie umieszczaj sekretnego klucza API w komponencie, w żadnym innym kodzie wykonywanym w przeglądarce ani w wiadomości na czacie projektu. Dodaj go w Lovable w sekcji `More` → `Secrets`. Nie przechowuj go w zmiennej zaczynającej się od `VITE_`, ponieważ Lovable dołącza te wartości do kodu przeglądarki.

Po dodaniu sekretu o nazwie `FASTCOMMENTS_API_SECRET` opisz funkcję na czacie projektu:

[inline-code-attrs-start title = 'Prompt dla Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Przejrzyj wygenerowany kod przed publikacją. Sekretny klucz API powinien być odczytywany tylko w kodzie serwerowym, a użytkownik powinien pochodzić z sesji po stronie serwera. Funkcja podpisująca dane użytkownika wysłane przez przeglądarkę pozwoliłaby odwiedzającemu komentować jako inny użytkownik.