Віджет FastComments завантажується лише на доменах, зазначених на [сторінці налаштування доменів](https://fastcomments.com/auth/my-account/configure-domains) вашого облікового запису. Додайте кожен домен, на якому відкривається сайт, включно з production, staging та preview хостнеймами.

#### Preview URL

Додаток без основного домену обслуговується на субдомені `*.pressdns.com` у режимі preview, і все кешування вимкнено на preview URL ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Щоб протестувати FastComments на preview URL, додайте цей хостнейм на сторінці налаштування доменів.

#### Staging-сайти

Staging-сайт Pagely — це окремий додаток зі своїм основним доменом, зазвичай субдоменом на кшталт `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Додайте staging-домен на сторінці налаштування доменів.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) копіює як файли, так і базу даних, тому staging-сайт, клонований з production, зберігає налаштування плагіна FastComments. Staging-сайт тоді використовує той самий обліковий запис FastComments і завантажує ті самі гілки коментарів, що й production, оскільки плагін ідентифікує кожну гілку за WordPress post ID. Коментарі, опубліковані на staging, з'являються на production-сайті. Після тестування видаліть тестові коментарі на сторінці модерації FastComments.

Скопійована база даних також містить токен, що з'єднує плагін із FastComments, тому staging-сайт виконує власну синхронізацію коментарів з тим самим обліковим записом. Деактивуйте плагін на staging, коли тестування не проводиться. Деактивація видаляє токен зі staging-бази даних і зупиняє синхронізацію там. Це не впливає на production-сайт.

#### Псевдоніми доменів

Якщо сайт відповідає на додаткові домени, додані в Atomic на вкладці `Domains` додатка ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), наприклад `www.example.com`, додайте кожен псевдонім також на сторінці налаштування доменів.