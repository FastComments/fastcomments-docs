LTI 1.3 инструмент, който все още не е в библиотеката с приложения на itslearning, трябва да бъде регистриран от itslearning. Документацията за разработчици на itslearning описва два пътя:

- Регистрация в библиотеката с приложения. itslearning добавя инструмент към своята глобална библиотека с приложения, когато общ клиент го поиска. Заявката минава през вашия местен офис на itslearning.
- Регистрация само за даден сайт. Възможността да регистрирате собственото си приложение само за вашия сайт може да бъде активирана от местната поддръжка на itslearning.

Свържете се с вашия контакт за поддръжка на itslearning, заявете един от тези пътища за FastComments и предоставете стойностите по-долу.

#### Конфигурация на инструмента FastComments

itslearning изисква от доставчика на инструмента следните стойности:

| Поле в itslearning | Стойност в FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Ниво на поверителност

Нивото на поверителност на itslearning за даден инструмент по подразбиране е Anonymous. Заявете ниво на поверителност, което изпраща името и имейла на потребителя. FastComments използва името като показвано име на коментатора, а имейла — за известия. Когато не е изпратено име, коментаторите се показват като "LMS User".

#### Deployment ID

itslearning може да генерира Deployment ID за всеки клиентски сайт или да използва един глобален Deployment ID за инструмента. Заявете Deployment ID за вашия сайт.

#### Стойности, които itslearning връща

След регистрацията itslearning предоставя:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Запазете тези стойности за следващата стъпка.