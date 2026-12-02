Уиджетът FastComments се зарежда само на домейни, изброени на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains) във вашия акаунт. Добавете всеки домейн, на който се отваря сайтът, включително production, staging и preview хостнеймове.

#### Preview URL адреси

Приложение без основен домейн се сервира на `*.pressdns.com` поддомейн в preview режим, а кеширането е изключено на preview URL адресите ([Разбиране на Preview режима](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). За да тествате FastComments на preview URL адрес, добавете този хостнейм на страницата за конфигурация на домейни.

#### Staging сайтове

Staging сайт на Pagely е отделно приложение със собствен основен домейн, обикновено поддомейн като `staging.example.com` ([Създаване на staging среда](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Добавете staging домейна на страницата за конфигурация на домейни.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) копира както файловете, така и базата данни, така че staging сайт, клониран от production, запазва настройките на плъгина FastComments. Staging сайтът тогава използва същия FastComments акаунт и зарежда същите коментарни нишки като production, защото плъгинът идентифицира всяка нишка по WordPress post ID. Коментари, публикувани на staging, се появяват на production сайта. Премахнете тестовите коментари от страницата за модериране на FastComments след тестването.

Копираната база данни съдържа и токена, който свързва плъгина с FastComments, така че staging сайтът извършва собствена синхронизация на коментари със същия акаунт. Деактивирайте плъгина на staging, когато не се тества. Деактивирането му премахва токена от staging базата данни и спира синхронизацията там. Това не променя production сайта.

#### Домейн псевдоними

Ако сайтът отговаря на допълнителни домейни, добавени в Atomic под таба `Domains` на приложението ([Добавяне на домейн псевдоними в Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), като например `www.example.com`, добавете всеки псевдоним и на страницата за конфигурация на домейни.