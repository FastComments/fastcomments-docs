Інструмент LTI 1.3, якого ще немає в бібліотеці застосунків itslearning, має бути зареєстрований itslearning. Документація розробників itslearning описує два шляхи:

- Реєстрація в бібліотеці застосунків. itslearning додає інструмент до своєї глобальної бібліотеки застосунків, коли взаємний клієнт подає запит. Запит проходить через ваш локальний офіс itslearning.
- Реєстрація лише для сайту. Можливість зареєструвати власний застосунок лише для вашого сайту може бути активована вашою локальною службою підтримки itslearning.

Зверніться до вашого контакту підтримки itslearning, запросіть один із цих шляхів для FastComments та надайте значення, наведені нижче.

#### Конфігурація інструменту FastComments

itslearning запитує у постачальника інструменту такі значення:

| Поле itslearning | Значення FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Рівень приватності

Рівень приватності для інструменту в itslearning за замовчуванням — Anonymous. Запросіть рівень приватності, який передає ім'я та електронну пошту користувача. FastComments використовує ім'я як відображуване ім'я коментатора, а електронну пошту — для сповіщень. Якщо ім'я не передається, коментатори відображаються як "LMS User".

#### Deployment ID

itslearning може генерувати Deployment ID для кожного клієнтського сайту або використовувати один глобальний Deployment ID для інструменту. Запросіть Deployment ID для вашого сайту.

#### Значення, які itslearning повертає

Після реєстрації itslearning надає:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Збережіть їх для наступного кроку.