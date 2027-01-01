Если посетители входят в ваше приложение Lovable, Secure SSO позволяет им комментировать, используя аккаунт приложения. Элемент `CommentWidget` при этом также получает проп `sso`, содержащий подписанные данные о пользователе. Формат описан в [документации Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Подпись — это хеш HMAC-SHA256, созданный с помощью вашего [API-секрета FastComments](https://fastcomments.com/auth/my-account/api-secret). Он должен создаваться в серверном коде:

- Более новые приложения Lovable, использующие TanStack Start, выполняют серверный код как server functions внутри приложения.
- Более старые приложения на React и Vite выполняют серверный код как edge functions.

Не помещайте API-секрет в компонент, в любой другой код, выполняющийся в браузере, или в сообщение в чате проекта. Добавьте его в Lovable в разделе `More` → `Secrets`. Не храните его в переменной, имя которой начинается с `VITE_`, так как Lovable включает эти значения в браузерный код.

После добавления секрета с именем `FASTCOMMENTS_API_SECRET` опишите функциональность в чате проекта:

[inline-code-attrs-start title = 'Промпт для Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Проверьте сгенерированный код перед публикацией. API-секрет должен считываться только в серверном коде, а пользователь должен браться из серверной сессии. Функция, подписывающая данные пользователя, отправленные из браузера, позволила бы посетителю комментировать от имени другого пользователя.