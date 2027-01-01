Генеришите сајт и покрените локални сервер из кореног фолдера пројекта:

[inline-code-attrs-start title = 'Преглед сајта'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Отворите чланак на `http://localhost:8000/`. Виџет се појављује испод чланка.

Опција `--autoreload` прати садржај, фајл са подешавањима и тему. Не прати фолдере у `THEME_TEMPLATES_OVERRIDES`, тако да поново покрените команду након измене `theme_overrides/article.html`.

#### SITEURL у развоју и продукцији

Пројекат креиран помоћу `pelican-quickstart` има два фајла са подешавањима:

- `pelicanconf.py` се користи за локални развој и поставља `SITEURL = ""`. Шаблон тада изоставља `url`, а виџет користи адресу странице у прегледачу.
- `publishconf.py` се користи за објављени сајт. Поставите `SITEURL` у овом фајлу на адресу сајта, укључујући `https://` и без косе црте на крају.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` увози подешавања из `pelicanconf.py`, тако да `THEME_TEMPLATES_OVERRIDES` не треба понављати.

Генеришите продукцијску верзију сајта са `publishconf.py`, а затим деплојујте фолдер `output` својим уобичајеним радним током:

[inline-code-attrs-start title = 'Генерисање продукцијског сајта'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` чланка је исти у обе верзије, тако да се коментари објављени у локалном прегледу додају у нит објављеног чланка.