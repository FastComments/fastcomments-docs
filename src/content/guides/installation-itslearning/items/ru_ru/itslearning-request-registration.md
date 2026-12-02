Инструмент LTI 1.3, которого ещё нет в библиотеке приложений itslearning, должен быть зарегистрирован itslearning. В документации для разработчиков itslearning описаны два пути:

- Регистрация в библиотеке приложений. itslearning добавляет инструмент в свою глобальную библиотеку приложений, когда об этом просит общий клиент. Запрос проходит через ваш локальный офис itslearning.
- Регистрация только для сайта. Возможность зарегистрировать собственное приложение только для вашего сайта может быть включена вашей локальной поддержкой itslearning.

Свяжитесь с вашим контактным лицом в поддержке itslearning, запросите один из этих путей для FastComments и предоставьте значения, указанные ниже.

#### Конфигурация инструмента FastComments

itslearning запрашивает у поставщика инструмента следующие значения:

| Поле itslearning | Значение FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Уровень конфиденциальности

По умолчанию уровень конфиденциальности для инструмента в itslearning — Anonymous. Запросите уровень конфиденциальности, при котором передаются имя и email пользователя. FastComments использует имя в качестве отображаемого имени комментатора, а email — для уведомлений. Если имя не передаётся, комментаторы отображаются как «LMS User».

#### Deployment ID

itslearning может генерировать Deployment ID для каждого сайта клиента или использовать один глобальный Deployment ID для инструмента. Запросите Deployment ID для вашего сайта.

#### Значения, которые возвращает itslearning

После регистрации itslearning предоставляет:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Сохраните их для следующего шага.