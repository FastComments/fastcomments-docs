LTI 1.3 алат који већ није у itslearning App библиотеки мора да региструје itslearning. itslearning документација за програмере описује два пута:

- Регистрација у App библиотеку. itslearning додаје алат у своју глобалну App библиотеку када то затражи заједнички корисник. Захтев се подноси преко вашег локалног itslearning представништва.
- Регистрација само за сајт. Могућност регистрације сопствене апликације само за ваш сајт може да омогући ваша локална itslearning подршка.

Контактирајте свог контакта за itslearning подршку, затражите један од ових путева за FastComments и доставите вредности наведене у наставку.

#### Конфигурација FastComments алата

itslearning тражи од добављача алата следеће вредности:

| itslearning поље | FastComments вредност |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Ниво приватности

Подразумевани ниво приватности за алат у itslearning је Anonymous. Захтевајте ниво приватности који шаље име и имејл корисника. FastComments користи име као приказано име коментатора, а имејл за обавештења. Када име није послато, коментатори се приказују као "LMS User".

#### Deployment ID

itslearning може да генерише Deployment ID за сваки сајт корисника или да користи један глобални Deployment ID за алат. Захтевајте Deployment ID за ваш сајт.

#### Вредности које itslearning враћа

Након регистрације, itslearning доставља:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Задржите ове вредности за следећи корак.