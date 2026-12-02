FastComments виџет се учитава само на доменима наведеним на [страници за конфигурацију домена](https://fastcomments.com/auth/my-account/configure-domains) вашег налога. Додајте сваки домен на коме се сајт отвора, укључујући продукцијске, staging и preview hostname-ове.

#### Preview URL-ови

Апликација без примарног домена сервира се на `*.pressdns.com` поддомену у preview режиму, а кеширање је онемогућено на preview URL-овима ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Да бисте тестирали FastComments на preview URL-у, додајте тај hostname на страницу за конфигурацију домена.

#### Staging сајтови

Pagely staging сајт је засебна апликација са сопственим примарним доменом, обично поддоменом као што је `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Додајте staging домен на страницу за конфигурацију домена.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) копира и фајлове и базу података, тако да staging сајт клониран из продукције задржава подешавања FastComments додатка. Staging сајт зато користи исти FastComments налог и учитава исте коментар нити као продукција, јер додаток идентификује сваку нит по WordPress post ID-ју. Коментари објављени на staging-у појављују се на продукцијском сајту. Уклоните тестне коментаре са FastComments странице за модерацију након тестирања.

Копирана база података такође садржи токен који повезује додатак са FastComments-ом, тако да staging сајт покреће сопствену синхронизацију коментара са истим налогом. Деактивирајте додатак на staging-у када се не тестира. Деактивација уклања токен из staging базе података и зауставља синхронизацију тамо. Не мења продукцијски сајт.

#### Domain алијаси

Ако сајт одговара на додатне домене додате у Atomic-у под `Domains` табом апликације ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), као што је `www.example.com`, додајте и сваки алијас на страницу за конфигурацију домена.