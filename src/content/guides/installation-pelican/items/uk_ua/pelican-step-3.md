Згенеруйте сайт і запустіть локальний сервер із кореневої папки проєкту:

[inline-code-attrs-start title = 'Перегляд сайту'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Відкрийте статтю за адресою `http://localhost:8000/`. Віджет з'явиться під статтею.

Опція `--autoreload` стежить за вмістом, файлом налаштувань і темою. Вона не стежить за папками в `THEME_TEMPLATES_OVERRIDES`, тому після редагування `theme_overrides/article.html` перезапустіть команду.

#### SITEURL у розробці та продакшені

Проєкт, створений за допомогою `pelican-quickstart`, має два файли налаштувань:

- `pelicanconf.py` використовується для локальної розробки та встановлює `SITEURL = ""`. Тоді шаблон пропускає `url`, і віджет використовує адресу сторінки в браузері.
- `publishconf.py` використовується для опублікованого сайту. Встановіть у цьому файлі `SITEURL` на адресу сайту, включно з `https://` і без скісної риски в кінці.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` імпортує налаштування з `pelicanconf.py`, тому `THEME_TEMPLATES_OVERRIDES` не потрібно повторювати.

Згенеруйте продакшн-версію сайту з `publishconf.py`, а потім розгорніть папку `output` за допомогою вашого звичного робочого процесу:

[inline-code-attrs-start title = 'Генерація продакшн-сайту'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` статті однаковий в обох версіях, тому коментарі, опубліковані в локальному попередньому перегляді, додаються до гілки опублікованої статті.