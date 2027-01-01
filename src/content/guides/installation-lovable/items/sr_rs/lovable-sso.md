Ако посетиоци буду пријављени на вашу Lovable апликацију, Secure SSO им омогућава да коментаришу помоћу свог налога из апликације. Елемент `CommentWidget` тада такође добија и `sso` prop који садржи потписане податке о кориснику. Формат је описан у [Secure SSO документацији](/guide-customizations-and-configuration.html#sso-secure).

Потпис је HMAC-SHA256 хеш креиран помоћу вашег [FastComments API секрета](https://fastcomments.com/auth/my-account/api-secret). Мора бити креиран у серверском коду:

- Новије Lovable апликације, које користе TanStack Start, извршавају серверски код као server functions у апликацији.
- Старије React и Vite апликације извршавају серверски код као edge functions.

Не стављајте API секрет у компоненту, у било који други код који се извршава у прегледачу или у поруку у пројектном ћаскању. Додајте га у Lovable под `More` → `Secrets`. Не чувајте га у променљивој која почиње са `VITE_`, јер Lovable укључује те вредности у код у прегледачу.

Након додавања секрета под називом `FASTCOMMENTS_API_SECRET`, опишите функционалност у пројектном ћаскању:

[inline-code-attrs-start title = 'Упит за Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Прегледајте генерисани код пре објављивања. API секрет треба да се чита само у серверском коду, а корисник треба да потиче из серверске сесије. Функција која потписује податке о кориснику послате из прегледача омогућила би посетиоцу да коментарише као други корисник.