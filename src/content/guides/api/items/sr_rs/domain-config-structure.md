Објекат `DomainConfig` представља конфигурацију за домен за једног tenant-а.

Структура објекта `DomainConfig` је следећа:

[inline-code-attrs-start title = 'Структура Domain Config-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Домен, не URL, као што је "fastcomments.com" или "www.example.com". Поддомен може бити укључен ако се жели ограничење на поддомен. Максимално 1000 карактера. **/
    domain: string
    /** From-Name који се користи приликом слања имејлова. **/
    emailFromName?: string
    /** From-Email који се користи приликом слања имејлова. Осигурајте да је SPF подешен тако да дозвољава mail.fastcomments.com да шаље имејлове у име домена коришћеног у овом атрибуту. **/
    emailFromEmail?: string
    /** READONLY. Када је објекат креиран. **/
    createdAt: string
    /** Лого везан за овај домен. Користи се у имејловима. Користите HTTPS. **/
    logoSrc?: string
    /** Мањи лого везан за овај домен. Користите HTTPS. **/
    logoSrc100px?: string
    /** URL за одјаву који се користи у подножју сваког послатог имејла. Мора бити https, на једном од ваших конфигурисаних домена или поддомену једног од њих. Подржава променљиву "[userId]". SSO корисници се на њега директно линкују. Остали корисници се прво одјављују преко FastComments-а, а затим се преусмеравају на њега. Погледајте "For Email Customization" испод. **/
    footerUnsubscribeURL?: string
    /** Хедери који се користе у сваком послатом имејлу. Корисно на пример за постављање хедера везаних за одјаву како би се побољшала достављивост. List-Unsubscribe унос подржава променљиву "[userId]" и користи се само за SSO кориснике. **/
    emailHeaders?: Record<string, string>
    /** Онемогућава све линкове за одјаву. Није препоручено, може нашкодити стопама достављивости. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM конфигурација. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура DKIM конфигурације'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Име домена у вашем DKIM запису. **/
    domainName: string
    /** DKIM key selector који треба користити. **/
    keySelector: string
    /** Јавни кључ, у PEM формату. Враћа се у GET одговорима. **/
    publicKey: string
    /** @deprecated Више се не враћа у API одговорима. Прихвата се при упису ради компатибилности уназад. **/
    privateKey?: string
}
[inline-code-end]

### За аутентификацију

Конфигурација домена се користи за одређивање који сајтови могу да хостују FastComments виџет за ваш налог. Ово је основни облик
аутентификације, што значи да додавање или уклањање било које Domain Configuration може утицати на доступност ваше FastComments инсталације
у продукцији.

Не уклањајте нити ажурирајте својство `domain` у `Domain Config`-у за домен који је тренутно у употреби, осим ако није намера да се тај домен онемогући.

Ово има исто понашање као уклањање домена са [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Такође имајте у виду да ће уклањање домена из `My Domains` интерфејса уклонити и сву одговарајућу конфигурацију за тај домен која је можда додата преко овог интерфејса.

### За прилагођавање имејлова

Линк за одјаву у подножју имејла, као и функција одјаве једним кликом коју нуде многи имејл клијенти, могу се конфигурисати преко овог API-ја дефинисањем `footerUnsubscribeURL` и `emailHeaders`, редом.

`footerUnsubscribeURL` такође може бити постављен и без API-ја, на страници [My Domains](https://fastcomments.com/auth/my-account/configure-domains) под **Show Advanced Options**, у одељку **Unsubscribe Page** за сваки домен.

`footerUnsubscribeURL` мора бити `https://` URL чији је хост један од ваших конфигурисаних домена, или поддомен једног од њих. На пример, ако је `example.com` конфигурисан, и `https://example.com/unsubscribed` и `https://www.example.com/unsubscribed` су дозвољени. Остали URL-ови се одбијају са кодом грешке `footer-unsubscribe-url-invalid`.

Понашање `footerUnsubscribeURL`-а зависи од корисника који прима имејл:

- **SSO корисници** се директно линкују на ваш URL, при чему се `[userId]` замењује њиховим SSO корисничким идентификатором. Ваш сајт је одговоран за њихову одјаву, на пример постављањем `optedInNotifications` на `false` на `SSOUser` објекту преко API-ја.
- **Сви остали корисници**, као што су гостујући коментатори, прво се линкују на FastComments, јер само FastComments може да верификује њихов захтев. FastComments их одјављује са свих имејла са обавештењима о коментарима, а затим их преусмерава на ваш URL, тако да можете приказати потврду на свом сајту. Пријава није потребна. Ако је линк истекао, FastComments приказује сопствену страницу са грешком уместо преусмеравања.

Одјава једним кликом из имејл клијената наставља да ради за сваког корисника. Корисници који нису SSO корисници увек добијају FastComments `List-Unsubscribe` и `List-Unsubscribe-Post` хедере, чак и ако `emailHeaders` дефинише своје, јер ваш endpoint нема начина да верификује њихове захтеве. Имејл клијенти шаљу захтеве једним кликом у позадини, тако да они никада нису преусмеравани.

### За DKIM

Након дефинисања ваших DKIM DNS записа, једноставно ажурирајте DomainConfig са вашом DKIM конфигурацијом користећи дефинисану структуру.