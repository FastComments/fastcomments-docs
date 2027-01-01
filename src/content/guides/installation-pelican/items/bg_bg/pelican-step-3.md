Генерирайте сайта и стартирайте локалния сървър от основната папка на проекта:

[inline-code-attrs-start title = 'Преглед на сайта'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Отворете статия на `http://localhost:8000/`. Уиджетът се появява под статията.

Опцията `--autoreload` следи съдържанието, файла с настройки и темата. Тя не следи папките в `THEME_TEMPLATES_OVERRIDES`, затова рестартирайте командата след редакция на `theme_overrides/article.html`.

#### SITEURL в разработка и продукция

Проект, създаден с `pelican-quickstart`, има два файла с настройки:

- `pelicanconf.py` се използва за локална разработка и задава `SITEURL = ""`. Шаблонът тогава пропуска `url`, а уиджетът използва адреса на страницата в браузъра.
- `publishconf.py` се използва за публикувания сайт. Задайте `SITEURL` в този файл на адреса на сайта, включително `https://` и без наклонена черта в края.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` импортира настройките от `pelicanconf.py`, така че `THEME_TEMPLATES_OVERRIDES` не е нужно да се повтаря.

Генерирайте продукционната версия на сайта с `publishconf.py`, след което разположете папката `output` с обичайния си работен процес:

[inline-code-attrs-start title = 'Генериране на продукционния сайт'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` на статията е един и същ в двете версии, така че коментарите, публикувани в локалния преглед, се добавят към нишката на публикуваната статия.