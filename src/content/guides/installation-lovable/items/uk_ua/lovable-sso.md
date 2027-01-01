Якщо відвідувачі входять у ваш застосунок Lovable, Secure SSO дозволяє їм коментувати за допомогою облікового запису застосунку. Тоді елемент `CommentWidget` також отримує проп `sso`, який містить підписані дані про користувача. Формат описано в [документації Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Підпис — це хеш HMAC-SHA256, створений за допомогою вашого [API secret FastComments](https://fastcomments.com/auth/my-account/api-secret). Він має бути створений у серверному коді:

- Новіші застосунки Lovable, які використовують TanStack Start, виконують серверний код як server functions у застосунку.
- Старіші застосунки React і Vite виконують серверний код як edge functions.

Не розміщуйте API secret у компоненті, в будь-якому іншому коді, що виконується в браузері, або в повідомленні в чаті проєкту. Додайте його в Lovable у розділі `More` → `Secrets`. Не зберігайте його в змінній, що починається з `VITE_`, оскільки Lovable включає ці значення в браузерний код.

Після додавання секрету з назвою `FASTCOMMENTS_API_SECRET` опишіть цю функціональність у чаті проєкту:

[inline-code-attrs-start title = 'Промпт для Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Перегляньте згенерований код перед публікацією. API secret має зчитуватися лише в серверному коді, а користувач має братися з серверної сесії. Функція, яка підписує дані користувача, надіслані з браузера, дозволила б відвідувачу коментувати від імені іншого користувача.