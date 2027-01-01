Document360 има опциону поставку Content Security Policy (CSP) која ограничава који спољни ресурси сајт базе знања може да учита. Ако је омогућена, додајте FastComments домене у политику. Ако није омогућена, ниједна измена није потребна.

1. У порталу базе знања, идите на `Settings` > `Knowledge base site` > `Security`.
2. Додајте `https://cdn.fastcomments.com` у поље `Script source`.
3. Додајте `https://fastcomments.com` у поље `Frame source`.
4. Кликните на `Save`.

Одвојите више домена у пољу зарезима.

За FastComments налоге у ЕУ региону, користите `https://cdn-eu.fastcomments.com` и `https://eu.fastcomments.com` уместо тога.

Ако се виџет не појављује, отворите конзолу за програмере у прегледачу на страници чланка и проверите да ли постоје поруке које помињу `Content-Security-Policy`.