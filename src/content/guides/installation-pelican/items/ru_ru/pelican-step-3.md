Сгенерируйте сайт и запустите локальный сервер из корневой папки проекта:

[inline-code-attrs-start title = 'Предпросмотр сайта'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Откройте статью по адресу `http://localhost:8000/`. Виджет появится под статьёй.

Опция `--autoreload` отслеживает контент, файл настроек и тему. Она не отслеживает папки в `THEME_TEMPLATES_OVERRIDES`, поэтому после редактирования `theme_overrides/article.html` перезапустите команду.

#### SITEURL в разработке и продакшене

Проект, созданный с помощью `pelican-quickstart`, имеет два файла настроек:

- `pelicanconf.py` используется для локальной разработки и задаёт `SITEURL = ""`. В этом случае шаблон опускает `url`, и виджет использует адрес страницы в браузере.
- `publishconf.py` используется для опубликованного сайта. Установите в этом файле `SITEURL` на адрес сайта, включая `https://` и без завершающего слэша.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` импортирует настройки из `pelicanconf.py`, поэтому `THEME_TEMPLATES_OVERRIDES` повторять не нужно.

Сгенерируйте продакшн-версию сайта с помощью `publishconf.py`, затем разверните папку `output` вашим обычным способом:

[inline-code-attrs-start title = 'Генерация продакшн-версии сайта'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` статьи одинаков в обеих версиях, поэтому комментарии, оставленные в локальном предпросмотре, добавляются в ветку опубликованной статьи.