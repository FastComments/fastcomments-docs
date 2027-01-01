Ако посетителите влизат в вашето Lovable приложение, Secure SSO им позволява да коментират с акаунта си от приложението. Елементът `CommentWidget` тогава получава и prop `sso`, който съдържа подписани данни за потребителя. Форматът е описан в [документацията за Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Подписът е HMAC-SHA256 хеш, създаден с вашия [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Той трябва да бъде създаден в сървърен код:

- По-новите Lovable приложения, които използват TanStack Start, изпълняват сървърния код като server functions в приложението.
- По-старите React и Vite приложения изпълняват сървърния код като edge functions.

Не поставяйте API secret в компонент, в друг код, който се изпълнява в браузъра, или в съобщение в чата на проекта. Добавете го в Lovable под `More` → `Secrets`. Не го съхранявайте в променлива, която започва с `VITE_`, защото Lovable включва тези стойности в кода за браузъра.

След като добавите секрета с име `FASTCOMMENTS_API_SECRET`, опишете функционалността в чата на проекта:

[inline-code-attrs-start title = 'Prompt за Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Прегледайте генерирания код, преди да публикувате. API secret трябва да се чете само в сървърен код, а потребителят трябва да идва от сървърната сесия. Функция, която подписва изпратени от браузъра данни за потребителя, би позволила на посетител да коментира като друг потребител.